# ApiClient

The ApiClient is a config-driven HTTP client for making external API calls. It supports multiple authentication methods, automatic retries with exponential backoff, path parameter templating, and a fluent builder for ad-hoc requests.

## Configuration

External services are defined in `config/app.json` under the `services` key:

```json
{
    "services": {
        "MyAPI": {
            "hostname": "api.example.com",
            "path": "/v1",
            "port": 443,
            "secure": true,
            "headers": {
                "Accept": "application/json"
            },
            "queries": {
                "format": "json"
            },
            "authorization": { ... },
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

### Service Config

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hostname` | string | **required** | API hostname |
| `path` | string | `""` | Base path prefix for all endpoints |
| `port` | number | (none) | Port number. Omit for default (443/80) |
| `secure` | boolean | `true` | Use HTTPS (`true`) or HTTP (`false`) |
| `headers` | object | `{}` | Default headers for all endpoints |
| `queries` | object | `{}` | Default query parameters for all endpoints |
| `authorization` | object | (none) | Auth configuration (see below) |
| `endpoints` | object | `{}` | Named endpoints |

### Endpoint Config

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `path` | string | **required** | Endpoint path (supports `{{param}}` templates) |
| `method` | string | `GET` | HTTP method |
| `headers` | object | `{}` | Endpoint-specific headers (merged with service headers) |
| `queries` | object | `{}` | Endpoint-specific query parameters (merged with service queries) |

## Authentication Types

### Bearer Token

```json
{
    "authorization": {
        "type": "bearer",
        "token": "your-static-token"
    }
}
```

Sets `Authorization: Bearer <token>` on every request.

### Basic Auth

```json
{
    "authorization": {
        "type": "basic",
        "username": "service-account",
        "password": "secret"
    }
}
```

Sets `Authorization: Basic <base64(username:password)>` on every request.

### API Key

```json
{
    "authorization": {
        "type": "api-key",
        "key": "your-api-key",
        "key-header": "X-API-Key"
    }
}
```

Sets the API key in a custom header. Default header is `X-API-Key`.

### OAuth2 Client Credentials

```json
{
    "authorization": {
        "type": "oauth2",
        "hostname": "auth.example.com",
        "token_path": "/oauth/token",
        "client_id": "your-client-id",
        "client_secret": "your-client-secret",
        "grant_type": "client_credentials",
        "scope": "read write",
        "secure": true,
        "params": {
            "audience": "https://api.example.com"
        }
    }
}
```

OAuth2 tokens are automatically:
- **Fetched** on the first request
- **Cached** in memory with 90% of the actual expiry (safe margin)
- **Refreshed** when the cache entry expires

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hostname` | string | **required** | OAuth2 token endpoint hostname |
| `token_path` | string | **required** | Path to the token endpoint |
| `client_id` | string | **required** | OAuth2 client ID |
| `client_secret` | string | **required** | OAuth2 client secret |
| `grant_type` | string | `client_credentials` | OAuth2 grant type |
| `scope` | string | (none) | Space-separated scopes |
| `secure` | boolean | `true` | HTTPS for token endpoint |
| `params` | object | `{}` | Additional token request parameters |

### Custom Auth Header

Any auth type can use a custom header instead of `Authorization`:

```json
{
    "authorization": {
        "type": "api-key",
        "key": "secret-key",
        "key-header": "X-Custom-Auth",
        "auth-header": "X-Custom-Auth"
    }
}
```

## Usage

### Calling a Configured Endpoint

```typescript
import { ApiClient } from '@rapidd/core';

// Simple GET
const user = await ApiClient.call('MyAPI', 'getUser', {
    params: { id: '123' }  // Replaces {{id}} in path
});

// With query parameters
const results = await ApiClient.call('MyAPI', 'search', {
    queries: { q: 'hello', page: 1 }
});

// With custom headers
const data = await ApiClient.call('MyAPI', 'getUser', {
    params: { id: '123' },
    headers: { 'X-Request-ID': 'abc' }
});

// POST with body
const created = await ApiClient.call('MyAPI', 'createUser', {
    body: { name: 'Alice', email: 'alice@example.com' }
});
```

### Path Parameters

Use `{{paramName}}` in endpoint paths:

```json
{
    "endpoints": {
        "getObject": {
            "path": "/buckets/{{bucket}}/objects/{{key}}",
            "method": "GET"
        }
    }
}
```

```typescript
const object = await ApiClient.call('Storage', 'getObject', {
    params: { bucket: 'my-bucket', key: 'file.txt' }
});
```

Path parameters are automatically URL-encoded. Missing parameters throw an error.

### Ad-Hoc Fetch

Make requests without a configured service:

```typescript
const data = await ApiClient.fetch('https://api.example.com/users', {
    method: 'POST',
    headers: { Authorization: 'Bearer token' },
    body: { name: 'Alice' },
    timeout: 5000,
    retries: 3,
});
```

### Fluent Builder

Chain methods for a clean API:

```typescript
// GET with bearer auth
const users = await ApiClient.to('https://api.example.com')
    .bearer('my-token')
    .get('/users', { page: 1, limit: 10 });

// POST with basic auth
const result = await ApiClient.to('https://api.example.com')
    .basic('username', 'password')
    .post('/users', { name: 'Alice' });

// Custom headers, timeout, retries
const data = await ApiClient.to('https://api.example.com')
    .header('X-Custom', 'value')
    .headers({ 'X-Another': 'value2' })
    .timeout(5000)
    .retries(5)
    .get('/data');

// API key auth
const data = await ApiClient.to('https://api.example.com')
    .apiKey('my-key', 'X-API-Key')
    .get('/protected');

// All HTTP methods
await client.get('/path', queryParams);
await client.post('/path', body);
await client.put('/path', body);
await client.patch('/path', body);
await client.delete('/path');
```

## Retry Behavior

Failed requests are retried with exponential backoff:

- **Default retries:** 2 (configurable via `API_MAX_RETRIES` env var)
- **Backoff formula:** `min(1000 * 2^attempt, 5000)` ms
  - Attempt 0: 1 second
  - Attempt 1: 2 seconds
  - Attempt 2+: 5 seconds (capped)
- **Client errors (4xx) are NOT retried** — only server errors (5xx) and network failures
- **Timeouts:** Default 10 seconds (configurable via `REQUEST_TIMEOUT` env var)

## Query Parameter Building

Queries support nested objects and arrays:

```typescript
await ApiClient.call('MyAPI', 'search', {
    queries: {
        q: 'hello',                    // ?q=hello
        tags: ['a', 'b'],             // ?tags[0]=a&tags[1]=b
        filter: { status: 'active' }, // ?filter[status]=active
    }
});
```

Service-level queries are merged with endpoint-level and request-level queries:

```
Service queries (default) + Endpoint queries + Request queries
```

Later values override earlier ones with the same key.

## Response Handling

Responses are automatically parsed based on `Content-Type`:

| Content-Type | Parsing |
|-------------|---------|
| `application/json` | `response.json()` |
| `text/*` | `response.text()` |
| Other | `response.arrayBuffer()` |

Non-2xx responses throw an `ApiClientError`:

```typescript
import { ApiClientError } from '@rapidd/core';

try {
    await ApiClient.call('MyAPI', 'getUser', { params: { id: '999' } });
} catch (error) {
    if (error instanceof ApiClientError) {
        console.log(error.status);    // 404
        console.log(error.response);  // Parsed response body
        console.log(error.url);       // Full URL that was called
    }
}
```

## Utility Methods

```typescript
// List available services
ApiClient.listServices();
// => ['MyAPI', 'PaymentGateway', 'Storage']

// List endpoints for a service
ApiClient.listEndpoints('MyAPI');
// => ['getUser', 'createUser', 'search']

// Clear OAuth token cache
ApiClient.clearTokenCache();          // Clear all
ApiClient.clearTokenCache('MyAPI');    // Clear specific service
```

## Header Merge Order

Headers are merged in this order (later overrides earlier):

1. Default: `Content-Type: application/json`, `Accept: application/json`
2. Service-level headers
3. Endpoint-level headers
4. Request-level headers (from `options.headers`)

## Complete Config Example

```json
{
    "services": {
        "InternalAPI": {
            "hostname": "api.internal.example.com",
            "path": "/v1",
            "secure": true,
            "authorization": {
                "type": "basic",
                "username": "service-account",
                "password": "secret"
            },
            "headers": {
                "Accept": "application/json",
                "X-Service-Name": "rapidd"
            },
            "endpoints": {
                "getUser": { "path": "/users/{{id}}", "method": "GET" },
                "createUser": { "path": "/users", "method": "POST" },
                "updateUser": { "path": "/users/{{id}}", "method": "PUT" },
                "deleteUser": { "path": "/users/{{id}}", "method": "DELETE" }
            }
        },
        "CloudStorage": {
            "hostname": "storage.example.com",
            "path": "/v2",
            "secure": true,
            "authorization": {
                "type": "oauth2",
                "hostname": "auth.example.com",
                "token_path": "/oauth/token",
                "client_id": "your-client-id",
                "client_secret": "your-client-secret",
                "grant_type": "client_credentials",
                "scope": "storage.read storage.write"
            },
            "endpoints": {
                "listBuckets": { "path": "/buckets", "method": "GET" },
                "getObject": { "path": "/buckets/{{bucket}}/objects/{{key}}", "method": "GET" },
                "uploadObject": {
                    "path": "/buckets/{{bucket}}/objects",
                    "method": "POST",
                    "headers": { "Content-Type": "application/octet-stream" }
                }
            }
        }
    }
}
```

## Limitations

- **No request/response interceptors** — Use middleware at the Fastify level for logging
- **No connection pooling** — Each request creates a new connection (uses native `fetch`)
- **OAuth2 client_credentials only** — Authorization code, PKCE, and other flows must be implemented manually
- **No streaming support** — Response body is fully buffered before parsing

## Best Practices

1. **Use config-driven services** for stable external APIs — Keeps credentials and URLs in one place
2. **Use the fluent builder** for one-off or dynamic requests
3. **Set appropriate timeouts** — Default 10s may be too long for some services
4. **Handle `ApiClientError`** in your routes — Don't let raw errors bubble to clients
5. **Use OAuth2 for service-to-service auth** when possible — Tokens are cached and refreshed automatically
6. **Keep secrets out of `config/app.json`** in production — Use environment variables and reference them in your code instead
