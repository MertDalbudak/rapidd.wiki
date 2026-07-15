# Configuration

Rapidd is configured through environment variables (`.env`) and `config/app.json`. Every setting has a sensible default, so the only required variable is `DATABASE_URL`.

## Environment Variables

### Database (Required)

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | **required** | Prisma connection string. Must start with `postgresql://`, `postgres://`, `mysql://`, or `mariadb://` |
| `DATABASE_URL_ADMIN` | same as `DATABASE_URL` | Separate connection that bypasses RLS. Used for auth queries |
| `DATABASE_PROVIDER` | auto-detected | Override auto-detection: `postgresql` or `mysql` |

### Server

| Variable | Default | Description |
|----------|---------|-------------|
| `NODE_ENV` | `development` | `development`, `production`, or `test` |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `3000` | Server port |
| `ALLOWED_ORIGINS` | (none) | Comma-separated list of allowed CORS origins. In development, all origins are allowed (`origin: true`) |
| `COOKIE_SECRET` | (none) | Secret for signed cookies. Required when using cookie auth strategy |
| `COOKIE_SAME_SITE` | `strict` | SameSite policy for cookies: `strict`, `lax`, or `none` (`none` requires HTTPS). Auth cookies use `AUTH_COOKIE_SAME_SITE` |
| `TRUST_PROXY` | `true` in production | Enable `X-Forwarded-For` header parsing |

### Authentication

All auth settings are auto-configured when a user table is detected. Override only when needed.

| Variable | Default | Description |
|----------|---------|-------------|
| `JWT_SECRET` | auto-generated | Secret for signing access tokens. **Required in production** — server refuses to start without it |
| `JWT_REFRESH_SECRET` | auto-generated | Secret for signing refresh tokens. **Required in production** |
| `AUTH_SESSION_STORAGE` | `redis` | Session store: `redis` or `memory` |
| `AUTH_SESSION_TTL` | `86400` (24h) | Session time-to-live in seconds |
| `AUTH_SALT_ROUNDS` | `10` | bcrypt salt rounds for password hashing |
| `AUTH_ACCESS_TOKEN_EXPIRY` | `1d` | Access token lifetime (e.g., `1h`, `7d`, `30m`) |
| `AUTH_REFRESH_TOKEN_EXPIRY` | `7d` | Refresh token lifetime |
| `DB_USER_TABLE` | `users` (auto-detected) | Override the user model name (e.g., `accounts`) |
| `DB_USER_PASSWORD_FIELD` | auto-detected | Override the password field name (e.g., `hash`) |
| `DB_USER_IDENTIFIER_FIELDS` | auto-detected | Comma-separated login identifier fields (e.g., `email,username`) |
| `AUTH_STRATEGIES` | `bearer` | Comma-separated auth strategies: `bearer`, `basic`, `cookie`, `header` |
| `AUTH_COOKIE_NAME` | `token` | Cookie name when using cookie strategy |
| `AUTH_CUSTOM_HEADER` | `X-Auth-Token` | Header name when using header strategy |

### API Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `API_RESULT_LIMIT` | `500` | Maximum records returned per query (hard cap) |
| `API_INCLUDE_RESULT_LIMIT` | `API_RESULT_LIMIT` | Max rows loaded per included list relation (`0` disables the cap) |
| `MAX_FILTER_CONDITIONS` | `100` | Max leaf conditions in a single `q` filter (incl. boolean groups) |
| `MAX_FILTER_ARRAY_LENGTH` | `1000` | Max elements in an array filter (`id=[1,2,3]`) |
| `REQUEST_TIMEOUT` | `10000` | Default timeout in ms for ApiClient requests |
| `API_MAX_RETRIES` | `2` | Default retry count for ApiClient requests |
| `PAGINATION_MODE` | `offset` | Pagination style: `offset` (limit/offset) or `page` (page/pageSize) |

### Rate Limiting

| Variable | Default | Description |
|----------|---------|-------------|
| `RATE_LIMIT_ENABLED` | `true` | Enable/disable rate limiting globally |
| `RATE_LIMIT_WINDOW_MS` | `900000` (15min) | Default rate limit window |
| `RATE_LIMIT_MAX_REQUESTS` | `100` | Default max requests per window |

### Redis

Redis is optional. When `REDIS_HOST` is not set, rate limiting and sessions fall back to in-memory storage.

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_HOST` | (none) | Redis server hostname. When unset, memory fallback is used |
| `REDIS_PORT` | `6379` | Redis server port |
| `REDIS_PASSWORD` | (none) | Redis password |
| `REDIS_DB_RATE_LIMIT` | `0` | Redis database index for rate limiting |
| `REDIS_DB_AUTH` | `1` | Redis database index for session storage |

### Row-Level Security

| Variable | Default | Description |
|----------|---------|-------------|
| `RLS_ENABLED` | auto (`true` for PostgreSQL, `false` for MySQL) | Override auto-detection |
| `RLS_NAMESPACE` | `app` | Namespace prefix for SQL session variables |

RLS variables are configured in `src/config/rls.ts` — not via environment variables. See [Row-Level Security](Row‐Level-Security-(RLS)) for details.

### Logging

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `essential` | Logging verbosity: `essential`, `fine`, or `finest` |
| `LOG_DIR` | `logs` | Directory for log files |

## config/app.json

The `config/app.json` file configures external services, email providers, and supported languages.

### Structure

```json
{
    "services": { ... },
    "emails": { ... },
    "languages": [ ... ]
}
```

### Services

Define external API services for use with `ApiClient`. See [ApiClient](ApiClient) for full documentation.

```json
{
    "services": {
        "MyAPI": {
            "hostname": "api.example.com",
            "path": "/v1",
            "secure": true,
            "headers": {
                "Accept": "application/json"
            },
            "authorization": {
                "type": "bearer",
                "token": "your-token"
            },
            "endpoints": {
                "getUser": {
                    "path": "/users/{{id}}",
                    "method": "GET"
                }
            }
        }
    }
}
```

### Emails

Define SMTP configurations for the Mailer utility. See [Mailer](Mailer) for full documentation.

```json
{
    "emails": {
        "default": {
            "host": "smtp.example.com",
            "port": 587,
            "secure": false,
            "user": "noreply@example.com",
            "password": "your-smtp-password",
            "from": "\"My App\" <noreply@example.com>",
            "name": "My App"
        }
    }
}
```

### Languages

Array of supported language codes. The first entry that has a matching locale file becomes the default.

```json
{
    "languages": [
        "en_US",
        "de_DE",
        "fr_FR",
        "es_ES",
        "tr_TR"
    ]
}
```

Language codes must match filenames in the `locales/` directory (e.g., `locales/en_US.json`).

## Path Conventions

Rapidd uses `process.cwd()` as the project root. The following paths are derived automatically:

| Path | Default | Override |
|------|---------|----------|
| Routes | `routes/` (dev) or `dist/routes/` (prod) | `ROUTES_PATH` env var or `buildApp({ routesPath })` |
| Locales | `locales/` | `STRINGS_PATH` env var |
| Public/Static | `public/static/` | `PUBLIC_PATH` / `PUBLIC_STATIC` env vars |
| Email templates | `templates/email/` | Hardcoded |
| Email layouts | `templates/layouts/` | Hardcoded |
| Config file | `config/app.json` | Hardcoded |

## Plugin Registration Order

Rapidd registers Fastify plugins in this order:

1. **Body parsing** (`@fastify/formbody`)
2. **Static files** (`@fastify/static`) — only if `public/static/` exists
3. **Cookies** (`@fastify/cookie`) — signed, httpOnly, secure in production, sameSite: strict
4. **CORS** (`@fastify/cors`) — strict origin checking in production, `origin: true` in development
5. **Security headers** — X-Content-Type-Options, CSP, Referrer-Policy, etc.
6. **Language resolution** — resolves `request.language` from cookies/headers
7. **Request utilities** — decorates `request.model` and `request.parseListQuery()`
8. **Response utilities** — decorates `reply.sendList()`, `reply.sendError()`, `reply.handleError()`, `reply.sendResponse()`, and `request.getTranslation()`
9. **Authentication** — JWT validation, session management, auth routes
10. **RLS context** — sets row-level security variables per-request
11. **Rate limiting** (optional) — Redis-backed with memory fallback

## TypeScript Configuration

Recommended `tsconfig.json`:

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "commonjs",
        "lib": ["ES2022"],
        "outDir": "./dist",
        "rootDir": ".",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "forceConsistentCasingInFileNames": true,
        "resolveJsonModule": true,
        "declaration": true,
        "declarationMap": true,
        "sourceMap": true
    },
    "include": ["src/**/*", "routes/**/*", "main.ts"],
    "exclude": ["node_modules", "dist", "__test__"]
}
```

## Best Practices

1. **Always set `JWT_SECRET` and `JWT_REFRESH_SECRET` in production** - The server refuses to start without them. In development, secrets are auto-generated with a console warning
2. **Use `DATABASE_URL_ADMIN`** when using RLS - The admin connection bypasses RLS for auth queries
3. **Set `ALLOWED_ORIGINS`** in production - Development mode allows all origins by default
4. **Use Redis in production** - In-memory rate limiting and sessions don't scale across instances
5. **Keep `API_RESULT_LIMIT` reasonable** - Large limits can cause memory issues with deeply nested includes
