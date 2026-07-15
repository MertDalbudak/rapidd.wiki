# Rate Limiting

Rapidd includes a rate limiter that supports Redis (for production) with automatic fallback to in-memory storage. Rate limiting is enabled by default in production and can be configured per-path.

## How It Works

- Rate limits are enforced **per IP address + path** combination
- Uses a sliding window algorithm
- Redis provides distributed rate limiting across multiple instances
- Automatically falls back to in-memory when Redis is unavailable
- Rate limiting is **only active in production** (`NODE_ENV=production`)

## Configuration

### Environment Variables

```env
# Enable/disable rate limiting (default: true)
RATE_LIMIT_ENABLED=true

# Default window: 15 minutes (in milliseconds)
RATE_LIMIT_WINDOW_MS=900000

# Default max requests per window
RATE_LIMIT_MAX_REQUESTS=100

# Redis (optional — falls back to memory if not set)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB_RATE_LIMIT=0
```

### Disable Rate Limiting

```env
RATE_LIMIT_ENABLED=false
```

Or programmatically:

```typescript
const app = await buildApp({ rateLimit: false });
```

## Per-Path Configuration

Create `config/rate-limit.json` to set limits per path:

```json
{
    "/auth/login": {
        "maxRequests": 10,
        "windowMs": 300000
    },
    "/auth/refresh": {
        "maxRequests": 20,
        "windowMs": 60000
    },
    "/api/v1/search": {
        "maxRequests": 50,
        "windowMs": 60000
    },
    "/api/v1/upload": {
        "maxRequests": 5,
        "windowMs": 3600000
    }
}
```

### Path Config Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `maxRequests` | number | `RATE_LIMIT_MAX_REQUESTS` | Max requests in the window |
| `windowMs` | number | `RATE_LIMIT_WINDOW_MS` | Window duration in milliseconds |
| `ignoreSuccessfulRequests` | boolean | `false` | Only count failed requests (reserved for future use) |

Paths not in the config file use the default limits.

## Response Headers

Every response includes rate limit headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1700001234567
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed in the window |
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | Unix timestamp (ms) when the window resets |

## Rate Limit Exceeded

When a client exceeds the limit:

- **Status:** `429 Too Many Requests`
- **Body:** `{ "status_code": 429, "message": "Rate limit exceeded", "key": "rate_limit_exceeded" }`
- The message is translated based on the request's `Accept-Language` header; `key` is the stable machine-readable identifier

## Redis Implementation

When Redis is available, rate limiting uses a Lua script for atomic operations:

1. Remove expired entries from a sorted set (`ZREMRANGEBYSCORE`)
2. Count current entries (`ZCARD`)
3. If under limit, add new entry (`ZADD`)
4. Set TTL on the key (`EXPIRE`)

This is atomic and race-condition-free, making it safe for distributed deployments.

### Redis Key Format

```
rate_limit:{ip} - {path}
```

Example: `rate_limit:192.168.1.100 - /api/v1/users`

## Memory Fallback

When Redis is unavailable:

- Uses an in-memory `Map<string, { count: number; resetTime: number }>`
- Expired entries are cleaned up on each request
- Rate limits are **per-process** (not shared across instances)

### Automatic Fallback

The rate limiter automatically switches between Redis and memory:

1. **Starts with Redis** (if `REDIS_HOST` is set)
2. **Falls back to memory** if Redis connection fails or times out
3. **Reconnects to Redis** when it becomes available again
4. **Max retries:** 60 attempts with exponential backoff (up to 10 seconds between retries)

## Development Mode

Rate limiting is **disabled in development** by default. The plugin hook checks:

```typescript
if (process.env.NODE_ENV !== 'production') return;
```

This means you won't hit rate limits during local development, regardless of configuration.

## Programmatic Access

```typescript
import { RateLimiter, getRateLimiter } from '@rapidd/core';

// Get the global rate limiter instance
const limiter = getRateLimiter();

// Close the rate limiter (cleanup Redis connection)
await limiter.close();
```

## Example: Strict Login Protection

```json
{
    "/auth/login": {
        "maxRequests": 5,
        "windowMs": 300000
    }
}
```

This allows only 5 login attempts per IP every 5 minutes — effective brute-force protection.

## Limitations

- **IP-based only** — No user-based or token-based rate limiting. Behind a shared proxy, all users share the same rate limit
- **No rate limit bypass** — No API key or admin exemption mechanism
- **Path matching is exact** — `/api/v1/users` and `/api/v1/users/123` are separate rate limits. No wildcard/glob matching
- **Development mode skipped** — Rate limits are never enforced outside production
- **Memory fallback doesn't scale** — In-memory limits are per-process and not shared across cluster workers

## Best Practices

1. **Set strict limits on auth endpoints** — Login, refresh, and password reset should have low limits (5-10 per 5 minutes)
2. **Use Redis in production** — Memory fallback doesn't scale across instances
3. **Monitor `X-RateLimit-Remaining`** — Clients should respect rate limit headers and implement backoff
4. **Don't rely solely on rate limiting for security** — Combine with authentication, ACL, and CORS
5. **Set `TRUST_PROXY=true` in production** — Without it, all requests behind a reverse proxy appear to come from the same IP
