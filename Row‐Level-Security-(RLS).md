# Row-Level Security (RLS)

With row-level security, PostgreSQL itself decides which rows a user reaches. A mistake in your code then can't show anyone else's data. Consider it when several customers share a database, or when other programs use the same tables.

It adds to the rules in [`src/config/acl.ts`](Access-Control-(ACL)), which are enough for many projects. It costs some speed: every query then runs in a transaction of its own that first tells the database who is asking.

## How It Works

1. You declare which SQL session variables the API sets — from the signed-in user or a request
   header — in `config/rls.json` (the [setup wizard](Setup) edits it), or with a function in
   `src/config/rls.ts`
2. Rapidd sets those variables before every database query
3. Your PostgreSQL RLS policies read the variables to filter rows

This happens transparently — you write standard Prisma code and RLS is applied automatically.

## With the setup wizard

*Row-level security* in the [setup wizard](Setup) does the whole setup:

- **Enforcement** — whether the policies can work at all: the API's database role must not be a
  superuser or have `BYPASSRLS`; a role that owns a table skips its policies unless the table
  `FORCE`s row-level security; sign-in reads the user table before any variable is set, so with
  RLS on that table `DATABASE_URL_ADMIN` must bypass it. Each problem is listed.
- **Session variables** — `config/rls.json`, with a preset for the user id. A variable from a
  header is flagged — clients choose its value — and needs `CORS_ALLOWED_HEADERS` for browser
  apps; the page offers to add it.
- **Tables & policies** — every table of the schema: RLS off / on / forced, its owner and
  policies. Turn RLS on or off, force it, drop a policy, or add one with the policy builder:
  rows where columns equal variables (all or any of them), optionally every row for a variable
  value (an administrator flag), for all commands or only reads, inserts, updates or deletes.
  The builder shows the SQL first; it runs in one transaction with `DATABASE_URL_ADMIN` when set.

```sql
-- product: one tenant per request, administrators see every row
ALTER TABLE "public"."product" ENABLE ROW LEVEL SECURITY;
ALTER TABLE "public"."product" FORCE ROW LEVEL SECURITY;
CREATE POLICY "product_all_current_tenant_id_true" ON "public"."product"
    FOR ALL
    USING (("tenant_id"::text = current_setting('app.current_tenant_id', true)) OR current_setting('app.current_user_is_admin', true) = 'true')
    WITH CHECK (("tenant_id"::text = current_setting('app.current_tenant_id', true)) OR current_setting('app.current_user_is_admin', true) = 'true');
```

Policy SQL is generated on the server from table and column names checked against the schema;
variable names and values are validated — nothing typed in the browser reaches the database as SQL.

## Auto-Detection

| Database | RLS |
|----------|-----|
| PostgreSQL | **On** — `RLS_ENABLED=false` turns it off |
| MySQL/MariaDB | **Not available** — they have no row-level security; restrict rows with [access control](Access-Control-(ACL)). `RLS_ENABLED=true` has no effect (a warning at startup says so) |

## Architecture

```
Request → Auth Plugin (sets request.user) → RLS Plugin (calls rlsContext(request))
    → Stores variables in AsyncLocalStorage
    → Model query → Prisma $allOperations extension
        → Wraps in transaction
        → Sets all variables in ONE statement: SELECT set_config(name, value, true), …
          (transaction-local — the same as SET LOCAL)
        → Execute actual query (RLS policies apply)
```

Key components:

1. **`src/config/rls.ts`** - Your function that decides which variables to set
2. **AsyncLocalStorage** - Carries variables across async boundaries within a request
3. **Prisma `$allOperations` extension** - Intercepts every Prisma query
4. **Transaction wrapping** - Each query is wrapped in a transaction that scopes the variables to it

## Configuration

### Session variables: `config/rls.json`

```json
{
    "variables": {
        "current_user_id": "user.id",
        "current_user_is_admin": "user.is_admin",
        "current_tenant_id": "user.tenant_id"
    }
}
```

Each variable is set as `app.<name>` (see `RLS_NAMESPACE`) from an attribute of the signed-in
user (`user.<attribute>`, nested: `user.org.id`) or a request header (`header.<name>`). Values
are text, numbers or booleans; for anything derived — roles in their own table, directory
groups — write the function below.

> A header's value is whatever the client sends. Take a variable from a header only when a
> gateway in front of the API sets it (and drops what clients send), or when the policy also
> checks it against the signed-in user — otherwise any user can pick another tenant's rows.

A missing value is not set — `current_setting(..., true)` then returns an empty value and
policies comparing with it match no row. An unusable file stops the API at start (the setup
wizard opens).

The default `src/config/rls.ts` loads it:

```typescript
// src/config/rls.ts
import type { RlsContextFn } from '../types';
import { rlsFromConfig } from '../core/rlsRules';

const rlsContext: RlsContextFn = rlsFromConfig();

export default rlsContext;
```

### The RLS Config Function

For anything `config/rls.json` cannot express, replace that export with your own function — the
wizard then shows the variables as *set in code*. `src/config/rls.ts` exports a function that receives the Fastify request and returns key-value pairs. Each key becomes a SQL session variable name, each value is set per-request.

```typescript
// src/config/rls.ts
import type { RapiddUser, RlsContextFn } from '../types';

// Your own check — a flag, a role column, related roles, groups (see Access Control)
const isAdmin = (user: RapiddUser) => user.is_admin === true;

const rlsContext: RlsContextFn = (request) => {
    return {
        current_user_id: request.user?.id ?? null,
        // Derived from your data — a role column, related roles, directory groups, ...
        current_user_is_admin: request.user ? String(isAdmin(request.user)) : null,
    };
};

export default rlsContext;
```

This sets, for the transaction of each query:
```sql
SELECT set_config('app.current_user_id', '123', true), set_config('app.current_user_is_admin', 'true', true);
```

**The function is not tied to `request.user`.** You can read from headers, body, or any custom property:

```typescript
const rlsContext: RlsContextFn = (request) => {
    return {
        // Set by your gateway — a client can send any value
        current_tenant_id: request.headers['x-gateway-tenant-id'] ?? null,
        current_user_id: request.user?.id ?? null,
    };
};
```

**Returning `null` for a variable skips it.** Returning an empty object (`{}`) means no variables are set and RLS policies receive empty `current_setting()` values.

### Async Config Functions

The function can be async if you need to look up data:

```typescript
const rlsContext: RlsContextFn = async (request) => {
    const tenantId = await resolveTenant(request.headers['x-api-key']);
    return {
        current_tenant_id: tenantId,
    };
};
```

### Environment Variables

```env
# Auto-detected; override only if needed
RLS_ENABLED=true

# Namespace prefix for SQL session variables (default: app)
RLS_NAMESPACE=app
```

The namespace is prefixed to all variable names. With `RLS_NAMESPACE=app`, a variable named `current_user_id` becomes `app.current_user_id` — read it in a policy with `current_setting('app.current_user_id', true)`.

### Admin Connection

For operations that should bypass RLS (like auth queries), use a separate admin connection:

```env
DATABASE_URL="postgresql://app_user:pass@localhost:5432/mydb"
DATABASE_URL_ADMIN="postgresql://admin_user:pass@localhost:5432/mydb"
```

The admin connection (`authPrisma`) is used for:
- User lookup during login
- Password verification
- Token refresh (user re-fetch)

## Common Patterns

### User-Based Isolation

```typescript
// src/config/rls.ts
const rlsContext: RlsContextFn = (request) => ({
    current_user_id: request.user?.id ?? null,
    current_user_is_admin: request.user ? String(isAdmin(request.user)) : null,
});
```

```sql
CREATE POLICY user_posts ON posts
    FOR ALL
    USING (
        author_id::text = current_setting('app.current_user_id', true)
        OR current_setting('app.current_user_is_admin', true) = 'true'
    );
```

### Multi-Tenant Isolation

```typescript
// src/config/rls.ts
const rlsContext: RlsContextFn = (request) => ({
    current_tenant_id: request.user?.tenantId ?? null,
});
```

```sql
CREATE POLICY tenant_isolation ON orders
    FOR ALL
    USING (
        tenant_id::text = current_setting('app.current_tenant_id', true)
    );
```

### Tenant + User + Department

```typescript
// src/config/rls.ts
const rlsContext: RlsContextFn = (request) => ({
    current_user_id: request.user?.id ?? null,
    current_tenant_id: request.user?.tenantId ?? null,
    current_department_id: request.user?.departmentId ?? null,
});
```

```sql
CREATE POLICY department_docs ON documents
    FOR SELECT
    USING (
        tenant_id::text = current_setting('app.current_tenant_id', true)
        AND department_id::text = current_setting('app.current_department_id', true)
    );
```

### API Key Context (No User)

```typescript
// src/config/rls.ts
const rlsContext: RlsContextFn = (request) => ({
    api_client_id: request.apiClient?.id ?? null,
    api_scope: request.apiClient?.scope ?? null,
});
```

### Tenant from a gateway header

Only behind a gateway that sets the header itself — a client can send any value:

```typescript
// src/config/rls.ts
const rlsContext: RlsContextFn = (request) => ({
    current_tenant_id: request.headers['x-gateway-tenant-id'] ?? null,
    current_user_id: request.user?.id ?? null,
});
```

## Setting Up RLS in PostgreSQL

### 1. Create Application Roles

```sql
-- Admin role (bypasses RLS)
CREATE ROLE app_admin LOGIN PASSWORD 'admin-password';
GRANT ALL ON ALL TABLES IN SCHEMA public TO app_admin;

-- Application role (subject to RLS)
CREATE ROLE app_user LOGIN PASSWORD 'user-password';
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
```

### 2. Enable RLS on Tables

```sql
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
```

### 3. Create RLS Policies

```sql
-- Users can only see their own posts
CREATE POLICY posts_select ON posts
    FOR SELECT
    USING (
        author_id::text = current_setting('app.current_user_id', true)
        OR current_setting('app.current_user_is_admin', true) = 'true'
    );

-- Users can only insert posts as themselves
CREATE POLICY posts_insert ON posts
    FOR INSERT
    WITH CHECK (
        author_id::text = current_setting('app.current_user_id', true)
    );

-- Users can only update their own posts
CREATE POLICY posts_update ON posts
    FOR UPDATE
    USING (
        author_id::text = current_setting('app.current_user_id', true)
        OR current_setting('app.current_user_is_admin', true) = 'true'
    );

-- Users can only delete their own posts
CREATE POLICY posts_delete ON posts
    FOR DELETE
    USING (
        author_id::text = current_setting('app.current_user_id', true)
        OR current_setting('app.current_user_is_admin', true) = 'true'
    );
```

### 4. Configure Rapidd

```env
DATABASE_URL="postgresql://app_user:user-password@localhost:5432/mydb"
DATABASE_URL_ADMIN="postgresql://app_admin:admin-password@localhost:5432/mydb"
```

## How Variables Are Set

```sql
SELECT set_config('app.current_user_id', '123', true), set_config('app.current_tenant_id', '456', true);
```

`true` makes them transaction-local (as `SET LOCAL` does), so there's no risk of leaking context between requests. MySQL and MariaDB have no row-level security: `RLS_ENABLED=true` does nothing there (a startup warning says so) — restrict rows with [access control](Access-Control-(ACL)).

## Unauthenticated Requests

When the `rlsContext` function returns an empty object or all null values:
- RLS variables are **not set**
- `current_setting('app.current_user_id', true)` returns empty string
- Your policies should handle this case (deny access or return public data)

```sql
-- Public posts are visible to everyone, private posts only to their author
CREATE POLICY posts_visibility ON posts
    FOR SELECT
    USING (
        visibility = 'public'
        OR (
            current_setting('app.current_user_id', true) != ''
            AND author_id::text = current_setting('app.current_user_id', true)
        )
    );
```

## RLS vs ACL

Both RLS and ACL control data access. They serve different purposes and can be used together:

| Feature | ACL | RLS |
|---------|-----|-----|
| Enforcement | Application level | Database level |
| Bypass risk | Application bugs can bypass | Cannot be bypassed |
| Performance | Adds `WHERE` clauses via Prisma | Native database optimization |
| Complexity | TypeScript functions | SQL policies |
| Supported databases | All | PostgreSQL only |
| Relation filtering | Supported | Depends on policy |
| Field-level control | `getOmitFields` | Not directly |

**Recommendation:** Use ACL for application-level logic (field omission, complex business rules). Use RLS as a defense-in-depth layer to guarantee data isolation at the database level.

## Transactions

Rapidd's transaction helper automatically includes RLS context:

```typescript
import { prismaTransaction } from './src/core/prisma';

// RLS variables are set inside the transaction
const [users, count] = await prismaTransaction([
    (tx) => tx.users.findMany({ where: { active: true } }),
    (tx) => tx.users.count({ where: { active: true } }),
]);
```

For the Model class, all operations (getMany, get, create, update, delete) automatically use transactions with RLS context.

## Security Notes

- **Variable names are validated** - Only alphanumeric characters and underscores are allowed in variable names and `RLS_NAMESPACE` to prevent SQL injection
- **Values are sanitized** - Single quotes in values are escaped
- **The variables are transaction-local** (`set_config(…, true)`) - they don't leak between requests
- **Always use `current_setting(..., true)`** - The `true` parameter returns empty string instead of error when the variable is not set

## Limitations

- **PostgreSQL only** - MySQL/MariaDB don't have native RLS
- **Performance overhead** - Every query is wrapped in a transaction. For read-heavy workloads, this adds overhead
- **Prisma limitations** - Some complex Prisma operations may not work as expected with RLS (e.g., `createMany` doesn't trigger `$allOperations` per row)
- **Policies from the wizard are equality checks** — a column equals a variable (all or any), plus an optional bypass value. Write anything else (subqueries, ranges, functions) in SQL; the wizard lists and can drop every policy either way

## Debugging

Enable Prisma query logging to see the RLS variables being set:

```env
NODE_ENV=development
```

In development mode, Prisma logs all queries including:
```
SELECT set_config($1, $2, true), set_config($3, $4, true)
SELECT * FROM posts WHERE ...
```
