# Row-Level Security (RLS)

Rapidd supports database-enforced Row-Level Security for PostgreSQL. RLS policies run inside the database, providing an additional security layer that can't be bypassed by application bugs.

## How It Works

1. Rapidd stores the authenticated user's ID and role in PostgreSQL session variables
2. Your RLS policies read these variables to filter rows
3. Every query automatically includes the user context, enforced at the database level

This happens transparently — you write standard Prisma code and RLS is applied automatically.

## Auto-Detection

| Database | RLS Default |
|----------|-------------|
| PostgreSQL | **Enabled** |
| MySQL/MariaDB | **Disabled** (MySQL doesn't support RLS) |

Override with:
```env
RLS_ENABLED=true   # Force enable
RLS_ENABLED=false  # Force disable
```

## Architecture

```
Request → Auth Plugin (sets request.user) → RLS Plugin (sets AsyncLocalStorage context)
    → Model query → Prisma $allOperations extension
        → Wraps in transaction
        → SET LOCAL app.current_user_id = '123'
        → SET LOCAL app.current_user_role = 'user'
        → Execute actual query (RLS policies apply)
```

Key components:

1. **AsyncLocalStorage** - Carries user context across async boundaries within a request
2. **Prisma `$allOperations` extension** - Intercepts every Prisma query
3. **Transaction wrapping** - Each query is wrapped in a transaction to scope the `SET LOCAL` variables

## Configuration

### Environment Variables

```env
# Auto-detected; override only if needed
RLS_ENABLED=true

# PostgreSQL session variable names
RLS_NAMESPACE=app              # Namespace prefix
RLS_USER_ID=current_user_id    # Variable for user ID
RLS_USER_ROLE=current_user_role # Variable for user role
```

These map to PostgreSQL configuration parameters:
- `app.current_user_id` - The authenticated user's ID
- `app.current_user_role` - The authenticated user's role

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
        OR current_setting('app.current_user_role', true) = 'admin'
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
        OR current_setting('app.current_user_role', true) = 'admin'
    );

-- Users can only delete their own posts
CREATE POLICY posts_delete ON posts
    FOR DELETE
    USING (
        author_id::text = current_setting('app.current_user_id', true)
        OR current_setting('app.current_user_role', true) = 'admin'
    );
```

### 4. Company/Tenant Scoped Example

For multi-tenant applications:

```sql
-- Orders belong to companies; users see only their company's orders
CREATE POLICY orders_tenant ON orders
    FOR ALL
    USING (
        company_id::text IN (
            SELECT company_id::text FROM users
            WHERE id::text = current_setting('app.current_user_id', true)
        )
        OR current_setting('app.current_user_role', true) = 'admin'
    );
```

### 5. Configure Rapidd

```env
DATABASE_URL="postgresql://app_user:user-password@localhost:5432/mydb"
DATABASE_URL_ADMIN="postgresql://app_admin:admin-password@localhost:5432/mydb"
```

## How Variables Are Set

For PostgreSQL:
```sql
SET LOCAL app.current_user_id = '123';
SET LOCAL app.current_user_role = 'user';
```

`SET LOCAL` scopes the variable to the current transaction, so there's no risk of leaking user context between requests.

For MySQL (if enabled manually):
```sql
SET @app_current_user_id = '123';
SET @app_current_user_role = 'user';
```

MySQL uses session variables (`@`) since it doesn't have `SET LOCAL`.

## Variable Cleanup

After each transaction, Rapidd attempts to reset variables:

- PostgreSQL: `RESET app.current_user_id`
- MySQL: `SET @app_current_user_id = NULL`

This is a safety measure; `SET LOCAL` already scopes to the transaction.

## Unauthenticated Requests

When no user is authenticated (`request.user` is null):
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
| Bypass risk | Application misconfiguration can bypass | Cannot be bypassed |
| Performance | Adds `WHERE` clauses via Prisma | Native database optimization |
| Complexity | TypeScript functions | SQL policies |
| Supported databases | All | PostgreSQL only |
| Relation filtering | Supported | Depends on policy |
| Field-level control | `getOmitFields` | Not directly |

**Recommendation:** Use ACL for application-level logic (field omission, complex business rules). Use RLS as a defense-in-depth layer to guarantee data isolation at the database level.

## Transactions

Rapidd's transaction helper automatically includes RLS context:

```typescript
import { prismaTransaction } from '@rapidd/core';

// RLS variables are set inside the transaction
const [users, count] = await prismaTransaction([
    (tx) => tx.users.findMany({ where: { active: true } }),
    (tx) => tx.users.count({ where: { active: true } }),
]);
```

For the Model class, all operations (getMany, get, create, update, delete) automatically use transactions with RLS context.

## Custom RLS Variable Names

If your existing RLS policies use different variable names:

```env
RLS_NAMESPACE=myapp
RLS_USER_ID=user_id
RLS_USER_ROLE=user_role
```

This generates:
```sql
SET LOCAL myapp.user_id = '123';
SET LOCAL myapp.user_role = 'admin';
```

Make sure your policies match:
```sql
USING (author_id::text = current_setting('myapp.user_id', true))
```

## Security Notes

- **Variable names are validated** - Only alphanumeric characters and underscores are allowed in `RLS_NAMESPACE`, `RLS_USER_ID`, and `RLS_USER_ROLE` to prevent SQL injection
- **Values are sanitized** - Single quotes in user IDs/roles are escaped
- **`SET LOCAL` is transaction-scoped** - Variables don't leak between requests
- **Always use `current_setting(..., true)`** - The `true` parameter returns empty string instead of error when the variable is not set

## Limitations

- **PostgreSQL only** - MySQL/MariaDB don't have native RLS
- **Performance overhead** - Every query is wrapped in a transaction. For read-heavy workloads, this adds overhead
- **Prisma limitations** - Some complex Prisma operations may not work as expected with RLS (e.g., `createMany` doesn't trigger `$allOperations` per row)
- **No automatic policy generation** - You must write SQL policies manually based on your schema

## Debugging

Enable Prisma query logging to see the RLS variables being set:

```env
NODE_ENV=development
```

In development mode, Prisma logs all queries including:
```
SET LOCAL app.current_user_id = '123'
SET LOCAL app.current_user_role = 'user'
SELECT * FROM posts WHERE ...
```
