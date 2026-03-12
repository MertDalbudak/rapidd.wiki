# Deployment & Production

This guide covers deploying Rapidd applications to production, including Docker setup, environment configuration, security headers, and a production checklist.

## Build for Production

### 1. Compile TypeScript

```bash
npm run build
# or: npx tsc
```

This outputs compiled JavaScript to `dist/`.

### 2. Generate Prisma Client

```bash
npx prisma generate
```

### 3. Start

```bash
NODE_ENV=production node dist/main.js
```

## Docker

### Dockerfile

```dockerfile
FROM node:24-alpine AS builder

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Copy source
COPY . .

# Generate Prisma client
RUN npx prisma generate

# Build TypeScript
RUN npm run build

# ── Production stage ─────────────────────────
FROM node:24-alpine

WORKDIR /app

# Copy built output and dependencies
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/locales ./locales
COPY --from=builder /app/templates ./templates
COPY --from=builder /app/config ./config

# Don't run as root
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup
USER appuser

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://app:password@db:5432/mydb
      DATABASE_URL_ADMIN: postgresql://admin:password@db:5432/mydb
      JWT_SECRET: ${JWT_SECRET}
      JWT_REFRESH_SECRET: ${JWT_REFRESH_SECRET}
      REDIS_HOST: redis
      ALLOWED_ORIGINS: yourdomain.com
      COOKIE_SECRET: ${COOKIE_SECRET}
    depends_on:
      - db
      - redis
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redisdata:/data
    restart: unless-stopped

volumes:
  pgdata:
  redisdata:
```

### Start

```bash
docker-compose up -d
```

## Environment Configuration

### Required in Production

| Variable | Why |
|----------|-----|
| `DATABASE_URL` | Database connection |
| `JWT_SECRET` | Persistent access token signing |
| `JWT_REFRESH_SECRET` | Persistent refresh token signing |
| `ALLOWED_ORIGINS` | CORS security |
| `COOKIE_SECRET` | Signed cookies (if using cookie auth) |

### Recommended in Production

| Variable | Why |
|----------|-----|
| `DATABASE_URL_ADMIN` | Separate RLS-bypass connection for auth |
| `REDIS_HOST` | Distributed rate limiting and sessions |
| `TRUST_PROXY=true` | Correct IP resolution behind a reverse proxy |
| `NODE_ENV=production` | Enables security headers, rate limiting, strict CORS |

### Generate Secrets

```bash
# Generate a random JWT secret
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Or with openssl
openssl rand -hex 32
```

## Security Headers

Rapidd automatically sets security headers in production:

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevents MIME type sniffing |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer information |
| `Content-Security-Policy` | `default-src 'none'; frame-ancestors 'none'` | Prevents embedding and XSS |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables browser APIs |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS (production only) |

## CORS

### Development
All origins allowed (`origin: true`).

### Production
Strict origin checking based on `ALLOWED_ORIGINS`:

```env
ALLOWED_ORIGINS=example.com,app.example.com
```

- Exact hostname matching (strips protocol prefix)
- Subdomain matching: `app.example.com` is allowed if `example.com` is in the list
- Requests without an `Origin` header are allowed (non-browser requests)

## Reverse Proxy

### Nginx

```nginx
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/ssl/certs/api.example.com.pem;
    ssl_certificate_key /etc/ssl/private/api.example.com.key;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (if needed)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Set `TRUST_PROXY=true` so Fastify reads `X-Forwarded-For` for client IPs.

## Graceful Shutdown

Rapidd handles shutdown automatically:

1. **`onClose` hook** — Disconnects all Prisma clients and connection pools
2. **`uncaughtException`** — Logs the error and exits with code 1
3. **`unhandledRejection`** — Logs but doesn't exit (to avoid masking real issues)

For Docker, the Node process receives `SIGTERM` on container stop. Fastify handles this by closing the server gracefully.

## Logging

Rapidd uses a custom `Logger` class that writes to both the console and log files.

### Console Output
Enabled in all environments except `test` (where it is suppressed to keep test output clean).

### File Output
Logs are written to two files:
- `logs/app.log` — All log messages
- `logs/error.log` — Error-level messages only

### Log Levels (`LOG_LEVEL`)

| Level | Description |
|-------|-------------|
| `essential` | Minimal output (default) |
| `fine` | Adds JSON data to log entries |
| `finest` | Pretty-printed JSON for maximum detail |

### Request Logging

Each request is automatically logged with the following information:
- HTTP method and URL
- Response status code and response time
- Client IP address
- Authenticated user (if applicable)
- Request headers and body
- Response body

### Prisma Logging

| NODE_ENV | Log Levels |
|----------|------------|
| `development` | `query`, `error`, `warn` |
| `production` | `error` only |

## Health Checks

Rapidd doesn't include a health check endpoint by default. Add one:

```typescript
fastify.get('/health', async () => {
    return { status: 'ok', timestamp: new Date().toISOString() };
});
```

For more thorough health checks:

```typescript
import { prisma } from '@rapidd/core';

fastify.get('/health', async () => {
    try {
        await prisma.$queryRaw`SELECT 1`;
        return { status: 'ok', db: 'connected' };
    } catch {
        return { status: 'degraded', db: 'disconnected' };
    }
});
```

## Static Files

If the `public/static/` directory exists, Fastify serves it at `/static/`:

```
public/
  static/
    logo.png     → GET /static/logo.png
    styles.css   → GET /static/styles.css
```

Override the path:
```env
PUBLIC_STATIC=/app/assets
```

## Production Checklist

### Security
- [ ] `JWT_SECRET` and `JWT_REFRESH_SECRET` are set (server won't start without them)
- [ ] `COOKIE_SECRET` is set (if using cookie auth)
- [ ] `ALLOWED_ORIGINS` is set (not allowing all origins)
- [ ] `NODE_ENV=production`
- [ ] `TRUST_PROXY=true` (if behind a reverse proxy)
- [ ] HTTPS is configured (via reverse proxy or load balancer)
- [ ] Database credentials use a dedicated app user (not root/admin)
- [ ] `DATABASE_URL_ADMIN` is set for RLS (separate admin connection)

### Performance
- [ ] Redis is configured (`REDIS_HOST`) for rate limiting and sessions
- [ ] `API_RESULT_LIMIT` is set to a reasonable value
- [ ] Database indexes exist on columns used in filters and sorts
- [ ] Prisma client is generated (`npx prisma generate`)

### Reliability
- [ ] Docker container runs as non-root user
- [ ] `restart: unless-stopped` in docker-compose
- [ ] Database volumes are persistent
- [ ] Log aggregation is configured
- [ ] Health check endpoint exists

### Monitoring
- [ ] Rate limit headers are monitored
- [ ] Error response rates are tracked
- [ ] Database connection pool usage is monitored
- [ ] Redis connectivity is monitored

## Scaling

### Horizontal Scaling

Rapidd is stateless when using Redis for sessions and rate limiting:

```yaml
services:
  app:
    build: .
    deploy:
      replicas: 3
    environment:
      REDIS_HOST: redis
      # All instances share Redis for sessions and rate limits
```

### Database Scaling

- Use read replicas for `DATABASE_URL`
- Use the primary for `DATABASE_URL_ADMIN`
- Connection pooling is handled by Prisma (via the pg pool)

### Caveats

- **Without Redis**, rate limits and sessions are per-process and not shared
- **Template cache** is per-process (memory). No issue for production since templates don't change at runtime
- **OAuth token cache** (ApiClient) is per-process. Multiple instances may fetch separate tokens, which is fine
