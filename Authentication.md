# Authentication

Rapidd provides JWT-based authentication with access/refresh token rotation, bcrypt password hashing, and pluggable session storage. Auth is **automatically enabled** when a user table is detected in your Prisma schema.

## How Auto-Detection Works

On startup, Rapidd scans your Prisma schema (DMMF) and looks for:

1. **User table** - Models named `users`, `user`, `accounts`, `User`, `Users` (case-insensitive)
2. **Password field** - Fields named `password`, `hash`, `passwd`, `passwordHash`
3. **Identifier fields** - Unique string fields like `email`, `username`

If no user table is found, auth is gracefully disabled and all auth routes return `401 authentication_not_available`.

You can override any auto-detected value via environment variables:

```env
DB_USER_TABLE=accounts
DB_USER_PASSWORD_FIELD=hash
DB_USER_IDENTIFIER_FIELDS=email,username
```

## Auth Routes

When auth is enabled, these routes are automatically registered:

### POST /auth/login

Authenticate a user and receive tokens.

**Request:**
```json
{
    "user": "alice@example.com",
    "password": "secret123"
}
```

The `user` field is checked against all configured identifier fields (e.g., both `email` and `username`).

**Response:**
```json
{
    "user": {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "role": "admin"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

The password field is never included in the response.

When the `cookie` strategy is enabled, the access token is also set as an HTTP-only cookie.

### POST /auth/logout

Invalidate the current session.

**Headers:** `Authorization: Bearer <accessToken>`

**Response:**
```json
{
    "message": "logged_out"
}
```

When using the cookie strategy, the cookie is cleared.

### POST /auth/refresh

Exchange a refresh token for new access + refresh tokens.

**Request:**
```json
{
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response:**
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

A new session is created for the refreshed token. The old session remains valid until its TTL expires.

### GET /auth/me

Get the current authenticated user.

**Headers:** `Authorization: Bearer <accessToken>`

**Response:**
```json
{
    "user": {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "role": "admin"
    }
}
```

## Auth Strategies

Rapidd supports four authentication strategies. They are checked in order on every request until one succeeds.

### Bearer (default)

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

Standard JWT bearer token. This is the default and recommended strategy.

### Basic

```
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

HTTP Basic authentication. Credentials are verified against the database on every request (no session). Useful for server-to-server communication.

### Cookie

Token is read from a signed HTTP-only cookie. The cookie is set automatically on login.

```env
AUTH_STRATEGIES=bearer,cookie
AUTH_COOKIE_NAME=token
COOKIE_SECRET=your-cookie-secret
# Auth-cookie SameSite policy: strict (default) | lax | none
AUTH_COOKIE_SAME_SITE=lax
```

Auth cookies have their own `AUTH_COOKIE_SAME_SITE` (default `strict`); the framework's
other signed cookies use `COOKIE_SAME_SITE`. Use `lax` if your login flow involves
cross-site top-level navigation (e.g. OAuth redirects).

### Custom Header

Token is read from a custom header:

```env
AUTH_STRATEGIES=bearer,header
AUTH_CUSTOM_HEADER=X-Auth-Token
```

```
X-Auth-Token: eyJhbGciOiJIUzI1NiIs...
```

### Combining Strategies

Multiple strategies are checked in order:

```env
AUTH_STRATEGIES=bearer,cookie,header
```

The first strategy that successfully authenticates sets `request.user`.

### Per-Route Strategy Override

Individual routes can override the global strategy:

```typescript
fastify.get('/api/special', {
    config: {
        auth: {
            strategies: ['basic'],
            cookieName: 'special-token',
            customHeaderName: 'X-Special-Auth'
        }
    }
}, async (request, reply) => {
    // This route only accepts Basic auth
});
```

## JWT Token Structure

### Access Token

```json
{
    "sub": 1,
    "sessionId": "uuid-session-id",
    "user": {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "role": "admin"
    },
    "iat": 1700000000,
    "exp": 1700086400
}
```

- Algorithm: HS256
- Default expiry: 1 day (`AUTH_ACCESS_TOKEN_EXPIRY`)
- Contains the full sanitized user object (password excluded)
- Contains a `sessionId` that links to the session store

### Refresh Token

```json
{
    "sub": 1,
    "type": "refresh",
    "iat": 1700000000,
    "exp": 1700604800
}
```

- Algorithm: HS256
- Default expiry: 7 days (`AUTH_REFRESH_TOKEN_EXPIRY`)
- Uses a separate secret (`JWT_REFRESH_SECRET`) when configured
- Contains only the user ID and token type

## Session Storage

Sessions are stored server-side to enable logout and session management.

### Redis (recommended for production)

```env
AUTH_SESSION_STORAGE=redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB_AUTH=1
```

### Memory (default fallback)

```env
AUTH_SESSION_STORAGE=memory
```

In-memory sessions are lost on restart and don't scale across instances. Use only for development.

### Automatic Fallback

The session store has built-in resilience:

1. **Tries Redis first** (if configured)
2. **Falls back to memory** if Redis is unavailable
3. **Periodic health checks** (every 30 seconds) attempt to reconnect to Redis
4. **Automatically switches back** to Redis when it becomes available again

This means your app never crashes due to Redis downtime — it gracefully degrades.

## Route Protection

### Require Authentication

```typescript
fastify.get('/api/protected', async (request, reply) => {
    fastify.requireAuth(request); // Throws 401 if not authenticated
    return { secret: 'data' };
});
```

### Require Specific Role

```typescript
fastify.get('/api/admin', {
    preHandler: [fastify.requireRole('admin')]
}, async (request, reply) => {
    return { admin: 'data' };
});

// Multiple roles
fastify.get('/api/staff', {
    preHandler: [fastify.requireRole('admin', 'manager')]
}, async (request, reply) => {
    return { staff: 'data' };
});
```

### Access User in Routes

The authenticated user is available on every request:

```typescript
fastify.get('/api/profile', async (request, reply) => {
    const user = request.user; // null if not authenticated
    if (!user) {
        return reply.sendError(401, 'not_authenticated');
    }
    return { user };
});
```

## Password Hashing

Rapidd uses bcrypt for password hashing. The `Auth` class exposes helpers:

```typescript
import { Auth } from '@rapidd/core';

const auth = new Auth();

// Hash a password
const hash = await auth.hashPassword('secret123');

// Compare a password
const valid = await auth.comparePassword('secret123', hash);
```

Salt rounds are configurable via `AUTH_SALT_ROUNDS` (default: 10).

## Customizing User Queries

Control which user fields are returned:

```typescript
import { buildApp, Auth } from '@rapidd/core';

const auth = new Auth({
    // Only select specific fields
    userSelect: {
        id: true,
        email: true,
        name: true,
        role: true,
        avatarUrl: true,
    },
    // Or include relations
    userInclude: {
        profile: true,
        company: true,
    },
});

const app = await buildApp();
```

`userSelect` and `userInclude` are mutually exclusive (Prisma constraint).

## Programmatic Usage

The `Auth` class can be used directly in your code:

```typescript
import { Auth } from '@rapidd/core';

const auth = new Auth({
    userModel: 'users',
    identifierFields: ['email', 'username'],
    passwordField: 'password',
    jwt: {
        secret: process.env.JWT_SECRET,
        accessExpiry: '1h',
        refreshExpiry: '30d',
    },
    strategies: ['bearer', 'basic'],
    saltRounds: 12,
});

await auth.initialize();

// Generate tokens manually
const accessToken = auth.generateAccessToken(user, sessionId);
const refreshToken = auth.generateRefreshToken(user);

// Verify tokens
const decoded = auth.verifyToken(token);
const refreshDecoded = auth.verifyToken(refreshToken, true);
```

## Limitations

- **Single user model** - Auth works with one user table. If you have multiple user types, use a `role` field
- **JWT secrets required in production** - In development, secrets are auto-generated for convenience (with a console warning). In production (`NODE_ENV=production`), the server throws an error at startup if `JWT_SECRET` or `JWT_REFRESH_SECRET` is not set
- **No OAuth2 provider support built-in** - Rapidd handles JWT auth. For social login (Google, Facebook), implement the OAuth flow in custom routes and call `auth.generateAccessToken()` after verifying the external token
- **No email verification flow** - Rapidd provides the Mailer utility, but the verification flow (send email, confirm link) must be implemented in custom routes/middleware
- **Session store is session-only** - There's no built-in "remember me" or persistent login. Use longer `AUTH_REFRESH_TOKEN_EXPIRY` values for that

## Best Practices

1. **Set `JWT_SECRET` and `JWT_REFRESH_SECRET` in production** - The server will **refuse to start** in production without explicit JWT secrets. Generate them with: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
2. **Use Redis for sessions in production** - Memory sessions don't survive restarts or scale across instances
3. **Keep access tokens short-lived** - 15 minutes to 1 hour is typical. Use refresh tokens for longevity
4. **Use `bearer` + `cookie` strategies together** for web apps - API clients use Bearer, browsers use cookies
5. **Set `COOKIE_SECRET`** when using cookie strategy - Unsigned cookies are vulnerable to tampering
