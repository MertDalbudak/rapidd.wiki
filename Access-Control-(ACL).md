# Access Control (ACL)

Rapidd provides per-model Access Control Lists (ACL) that let you control who can read, create, update, and delete records — and which fields they see and may write. The rules are enforced automatically by the Model class, in two places that work together:

| | `config/acl.json` — rules | `src/config/acl.ts` — code |
|---|---|---|
| Written by | the [setup wizard](Setup) (*Access control*), `rapidd build`, or by hand | you |
| Expresses | per model and role: allowed or not, all / no / filtered rows, hidden and writable fields | anything — the [ACL methods](#acl-methods) below |
| Precedence | applies to every model it lists | an entry here **takes its model over**: its rules are not used |

## Rules: `config/acl.json`

```json
{
    "roleField": "role",
    "models": {
        "post": {
            "create": { "*": true, "guest": false },
            "read":   { "admin": "all", "*": { "where": { "author_id": "$user.id" } } },
            "update": { "admin": "all", "*": { "where": { "author_id": "$user.id" } } },
            "delete": { "admin": "all" },
            "hide":   { "*": ["internal_notes"], "admin": [] },
            "write":  { "*": ["title", "content"], "admin": "all" }
        }
    }
}
```

- Every rule maps **roles** to a value. The role is the signed-in user's `roleField` attribute
  (default `role`); `"*"` covers every role that has no entry of its own.
- `create`: `true` or `false`.
- `read`, `update`, `delete`: which rows — `"all"`, `"none"`, or `{ "where": { … } }`, a Prisma
  where. `"$user.<attribute>"` values come from the signed-in user (`$user.id`, `$user.org.id`).
- `hide`: fields never returned (and not usable in filters or sorting).
- `write`: the only fields the role may set — `"all"` for no restriction.
- **Fail closed**: a missing rule, a role without an entry and without `"*"`, or a `$user`
  attribute the user does not have grants nothing. A model with an empty rules object (`{}`)
  is closed.
- A file that cannot be used (invalid JSON, `"read": { "*": "some" }`) stops the API at start —
  the setup wizard opens and shows why. Rules never fail open.

`rapidd build` adds default rules for models that have none: every signed-in user may do
everything, credential columns (password hashes, secrets, tokens, API keys) are hidden. Tighten
them in the setup wizard, which also offers presets — own rows (`owner_id = $user.id`) with
administrators seeing everything, everyone reads and administrators write, administrators only,
no access.

## Code: `src/config/acl.ts`

```typescript
// src/config/acl.ts
import type { AclConfig, RapiddUser } from '../types';

const acl: AclConfig = {
    model: {
        // ACL methods per model — an entry here replaces the model's rules
    },
};

export default acl;
```

`rapidd build` creates the file when it is missing and never overwrites it. Use code where a
rule is not enough — conditions on several user attributes, lookups, time-based access.

### Models without an entry: `ACL_DEFAULT`

By default a model that has neither rules nor code is **unrestricted** for every authenticated user (fail-open, Rapidd's historical behavior). For new tables to stay closed until someone writes their rules, set (the setup wizard calls it *Models without rules: Closed*):

```env
ACL_DEFAULT=deny
```

Models without an entry then deny create, read, update and delete — and are skipped when included as relations — for every user except the [system user](#the-system-user). Either way, the startup log lists the models that have no entry:

```
[WARN] ACL: 2 model(s) have no ACL entry and are UNRESTRICTED for every authenticated user: session, user_email_verification. Add access rules in the setup wizard (config/acl.json) or src/config/acl.ts, or set ACL_DEFAULT=deny.
```

## ACL Methods

Each model can define up to six ACL methods:

| Method | Controls | When Called |
|--------|----------|------------|
| `getAccessFilter` | Read access (GET, list, count) | Every `get()`, `getMany()`, `count()` call |
| `canCreate` | Create permission | Every `create()` (and per-item for nested/upsert creates) |
| `getUpdateFilter` | Update permission + scope | Every `update()` / `upsert()` call |
| `getDeleteFilter` | Delete permission + scope | Every `delete()` call |
| `getOmitFields` | Fields hidden from responses **and** from filtering/sorting | Every response (including relations) |
| `getWritableFields` | Whitelist of fields a user may write | Every `create()` / `update()` — see below |

All methods receive the current `RapiddUser` object:

```typescript
interface RapiddUser {
    id: string | number;
    role: string;
    [key: string]: unknown; // Any additional user fields
}
```

## getAccessFilter

Controls which records a user can read. Runs on every `get()` and `getMany()` call.

### Return Values

| Return | Effect |
|--------|--------|
| `true` | Full access (no filter applied) |
| `false` | Access denied (throws 403) |
| `{ ... }` (object) | Prisma `where` clause merged into every query |

### Examples

```typescript
const acl: AclConfig = {
    model: {
        // Users can only see their own records
        orders: {
            getAccessFilter: (user) => {
                if (user.role === 'admin') return true;
                return { userId: user.id };
            },
        },

        // Only admins can see user records
        users: {
            getAccessFilter: (user) => {
                if (user.role === 'admin') return true;
                // Regular users can only see themselves
                return { id: user.id };
            },
        },

        // Company-scoped access
        projects: {
            getAccessFilter: (user) => {
                if (user.role === 'admin') return true;
                return { companyId: user.companyId };
            },
        },

        // Block all access for non-admins
        auditLogs: {
            getAccessFilter: (user) => {
                return user.role === 'admin';
            },
        },
    },
};
```

### How the Filter is Applied

The user's filter and the ACL filter are combined with `AND` so neither can overwrite
the other — a user filter can only **narrow** results within the ACL scope, never widen it:

```typescript
// User query: GET /api/v1/orders?q=status=active
// ACL: getAccessFilter returns { userId: user.id }
// Resulting Prisma query:
prisma.orders.findMany({
    where: {
        AND: [
            { status: { equals: 'active' } }, // From user's filter
            { userId: 5 }                      // From ACL
        ]
    }
});
```

(When only one side is present, it is used directly without the `AND` wrapper.)

### 404 vs 403 Distinction

A single-record fetch (`get()`) looks the record up with the access filter applied — one query
when the record is found and permitted. Only when it isn't found under a restricting filter does
Rapidd check whether it exists at all, to answer "record exists but you can't access it" (403)
instead of "record doesn't exist" (404).

## canCreate

Controls whether a user can create records. Called before every `create()` operation.

### Return Values

| Return | Effect |
|--------|--------|
| `true` | Creation allowed |
| `false` | Creation denied (throws 403) |

### Examples

```typescript
const acl: AclConfig = {
    model: {
        posts: {
            canCreate: (user, data) => {
                // Only authenticated users can create posts
                return user.role !== 'guest';
            },
        },

        companies: {
            canCreate: (user, data) => {
                // Only admins can create companies
                return user.role === 'admin';
            },
        },

        comments: {
            canCreate: (user, data) => {
                // Users can create comments, but the data must include their userId
                return data?.userId === user.id || user.role === 'admin';
            },
        },
    },
};
```

The `data` parameter contains the request body, allowing validation based on the data being created.

## getUpdateFilter

Controls which records a user can update. Works like `getAccessFilter` but for write operations.

### Return Values

| Return | Effect |
|--------|--------|
| `true` | Can update any record |
| `false` | Cannot update any record (throws 403) |
| `{ ... }` (object) | Prisma `where` clause added to the update query |

### Examples

```typescript
const acl: AclConfig = {
    model: {
        posts: {
            getUpdateFilter: (user) => {
                if (user.role === 'admin') return true;
                // Users can only update their own posts
                return { authorId: user.id };
            },
        },

        users: {
            getUpdateFilter: (user) => {
                if (user.role === 'admin') return true;
                // Users can only update themselves
                return { id: user.id };
            },
        },
    },
};
```

The filter is added to the Prisma `update()` `where` clause. If no matching record is found (user doesn't own it), Prisma throws an error that Rapidd catches and returns as 403.

## getDeleteFilter

Controls which records a user can delete. Same pattern as `getUpdateFilter`.

### Examples

```typescript
const acl: AclConfig = {
    model: {
        posts: {
            getDeleteFilter: (user) => {
                if (user.role === 'admin') return true;
                return { authorId: user.id };
            },
        },

        // Nobody can delete audit logs
        auditLogs: {
            getDeleteFilter: () => false,
        },
    },
};
```

## getOmitFields

Controls which fields are hidden from API responses. Hidden fields are removed from every response, including when the model appears as a relation in another query.

### Return Values

Returns an array of field names to omit.

### Examples

```typescript
const acl: AclConfig = {
    model: {
        users: {
            getOmitFields: (user) => {
                if (user.role === 'admin') return [];

                // Hide sensitive fields from non-admins
                return ['password', 'passwordHash', 'ssn', 'balance'];
            },
        },

        orders: {
            getOmitFields: (user) => {
                if (user.role === 'admin') return [];
                // Hide internal fields
                return ['internalNotes', 'costPrice', 'margin'];
            },
        },
    },
};
```

### Levels of Enforcement

`getOmitFields` is enforced everywhere a field could leak:

1. **Direct queries** - Fields are added to Prisma's `omit` clause
2. **Relation includes** - When the model is loaded as a relation (at any depth), omit fields are applied
3. **Field selection** - Even when using `?fields=`, omitted fields are excluded from the `select` clause
4. **Filtering & sorting** - `q=balance=gt:100000` or `sort=balance` on a hidden field returns
   `403 field_not_filterable`, so a client can't infer a hidden value by probing

This means a user can never read an omitted field — or its ordering/existence — even by
explicitly requesting, filtering, or sorting on it. System users bypass these checks.

Create, update, and upsert **responses** also apply the omit clause, so a write never
echoes a hidden field back (e.g. creating a user does not return the stored password).

### Omit and writes (write-only fields)

Omitted fields are also stripped from **write** payloads (create/update), so a user can't
set a field they can't see — **except write-only fields**: a field the schema requires with
no default (the archetype is `password` — hidden on read, mandatory on write) is kept, since
stripping it would make the record impossible to create. So the common pattern just works:

```typescript
users: {
    getOmitFields: () => ['password'],   // hidden on read; still writable on create (required, no default)
}
```

To block an *optional* field from writes while showing it on read, use `getWritableFields`
(a whitelist) rather than `getOmitFields`.

## getWritableFields

Controls **which fields** a user may write in `create()` / `update()` payloads (field-level
write control, complementing `getOmitFields` which is read-level).

### Return Values

| Return | Effect |
|--------|--------|
| `null` | No restriction — any field may be written (subject to `getOmitFields`) |
| `[ ... ]` (array) | Whitelist — only these fields may be written |

### Two Enforcement Modes

The behavior depends on how the model was constructed:

- **REST edge (`strictWrites: true`)** — a payload containing a non-writable field is
  **rejected** with `403 fields_not_writable`, listing the offending fields. Generated routes
  construct models with `strictWrites: true`, so API clients get a hard error.
- **Internal calls (default)** — non-writable fields are **silently stripped** so your own
  backend logic can still set protected fields without tripping over the whitelist.

```typescript
const acl: AclConfig = {
    model: {
        users: {
            getWritableFields: (user) => {
                if (user.role === 'admin') return null;      // admins write anything
                return ['name', 'email', 'avatar'];          // users only these
            },
        },
    },
};
```

A request like `PATCH /api/v1/users/1` with `{ "name": "X", "role": "admin" }` from a
non-admin returns `403 fields_not_writable` with `data.fields = ["role"]`. The whitelist
also applies to nested relation write payloads, and identifier fields (PKs/FKs used to
address records) are always allowed. The `application` role bypasses the whitelist.

> Because internal code strips rather than rejects, enforce field-level rules that must
> block clients at the REST edge (which `strictWrites` handles automatically for generated routes).

## The System User

Some operations need to run with full privileges (internal jobs, seeding, trusted
server-side logic). Rapidd represents this with a **system user** that bypasses all ACL
checks:

- `getAccessFilter`, `getUpdateFilter`, `getDeleteFilter` are not applied
- `canCreate` always returns `true`
- `getWritableFields` / omit-based filter & sort restrictions are not applied

Create one with `createSystemUser()`:

```typescript
import { createSystemUser } from './src/core/user';

// Identity-less: id and role both default to null (no fabricated values).
const model = new Users({ user: createSystemUser() });
// Override only for auditing/logging:
const auditing = new Users({ user: createSystemUser({ id: 1, role: 'cron' }) });
```

Constructing a model with no `user` at all yields the same system user, so internal calls
are simply `new Users()`.

The bypass is keyed off an internal, **non-forgeable symbol marker** — not a role string.
A request body or auth token can never set it, so a client cannot escalate to a system
user by controlling their `role`. (Earlier versions used `role === 'application'`, which
was both a magic value that might not exist in your schema and forgeable — that convention
has been removed.)

### The Default User

When a `Model` is constructed **without** a `user`, the acting identity is resolved in
order:

1. the explicit `options.user`, else
2. the app's configured default user from `src/config/user.ts` (optional), else
3. the framework **system user** (bypasses ACL).

Define a default in `src/config/user.ts` when unauthenticated/internal calls should act
as a concrete identity with **your** schema's id type and a valid role:

```typescript
// src/config/user.ts
import type { RapiddUser } from '../types';

// A real identity — goes through ACL as this user:
const defaultUser: RapiddUser | null = { id: 1, role: 'guest' };

// Or return null to fall back to the ACL-bypassing system user (the default).
export default defaultUser;
```

> **Important:** The fallback default (system user) bypasses ACL. If unauthenticated API
> requests must be restricted, require authentication on your routes (generated routes
> already reject requests without a user), or configure a non-privileged default user.

## Complete Example

```typescript
import type { AclConfig, RapiddUser } from '../types';

const acl: AclConfig = {
    model: {
        users: {
            getAccessFilter: (user) => {
                if (user.role === 'admin') return true;
                return { id: user.id }; // Users see only themselves
            },
            canCreate: (user) => user.role === 'admin',
            getUpdateFilter: (user) => {
                if (user.role === 'admin') return true;
                return { id: user.id }; // Users edit only themselves
            },
            getDeleteFilter: (user) => user.role === 'admin',
            getOmitFields: (user) => {
                if (user.role === 'admin') return [];
                return ['password', 'resetToken', 'loginAttempts'];
            },
        },

        posts: {
            getAccessFilter: (user) => {
                if (user.role === 'admin') return true;
                // Users see published posts + their own drafts
                return {
                    OR: [
                        { status: 'published' },
                        { authorId: user.id },
                    ],
                };
            },
            canCreate: (user) => user.role !== 'guest',
            getUpdateFilter: (user) => {
                if (user.role === 'admin') return true;
                return { authorId: user.id };
            },
            getDeleteFilter: (user) => {
                if (user.role === 'admin') return true;
                return { authorId: user.id };
            },
        },

        comments: {
            getAccessFilter: () => true, // Everyone can see comments
            canCreate: (user) => !!user.id, // Must be logged in
            getUpdateFilter: (user) => {
                if (user.role === 'admin') return true;
                return { userId: user.id };
            },
            getDeleteFilter: (user) => {
                if (user.role === 'admin') return true;
                return { userId: user.id };
            },
        },
    },
};

export default acl;
```

## ACL on Relations

ACL rules are also enforced when models appear as relations:

```typescript
// Given: GET /api/v1/users?include=orders
// If orders.getAccessFilter returns { userId: user.id }

// Prisma query becomes:
prisma.users.findMany({
    include: {
        orders: {
            where: { userId: user.id },  // ACL filter on relation
            omit: { internalNotes: true } // ACL omit on relation
        }
    }
});
```

ACL access filters on relations apply to **list relations** (one-to-many) and to
**optional to-one relations** (Prisma returns `null` when the filter doesn't match).
For **required** to-one relations Prisma can't filter the include, so a row-level access
filter can't be enforced there — only `getOmitFields` applies (a one-time warning is logged
so the gap is visible). Enforce required-to-one row rules via the parent's access filter or middleware.

If ACL returns `false` for a related model, that relation is silently excluded from the include.

### Raw Prisma nested writes

Write payloads may use Prisma's own nested operations instead of Rapidd's shapes. They are held
to the **related** model's ACL just the same:

| Operation | Checked against |
|-----------|-----------------|
| `connect`, `set`, `disconnect`, `connectOrCreate.where` | `getAccessFilter` — you can only link records you can read |
| `create`, `createMany`, `connectOrCreate.create`, `upsert.create` | `canCreate`, plus omit / writable field stripping |
| `update`, `updateMany`, `upsert` | `getUpdateFilter`, plus field stripping |
| `delete`, `deleteMany` | `getDeleteFilter` — `{ tags: { deleteMany: {} } }` deletes only what the user may delete |

A filter of `false` rejects the whole request with 403 (`no_permission`,
`no_permission_to_update`, `no_permission_to_delete`). With `strictWrites` (the REST edge),
non-writable fields inside these payloads are rejected with `fields_not_writable` like top-level
ones. The [system user](#the-system-user) bypasses all of it.

## ACL vs RLS: MySQL and PostgreSQL

ACL is Rapidd's **application-level** access control. It works on every database (PostgreSQL, MySQL, MariaDB) and handles most access control needs.

PostgreSQL users get an additional layer: **Row-Level Security (RLS)**, which enforces access rules inside the database itself. This means even raw SQL queries or database tools respect the rules.

| Concern | ACL (all databases) | RLS (PostgreSQL only) |
|---------|---------------------|----------------------|
| Enforcement layer | Application (Node.js) | Database engine |
| Record-level filtering | `getAccessFilter` → Prisma `where` | `CREATE POLICY ... USING (...)` |
| Field-level hiding | `getOmitFields` | Not supported |
| Create permission | `canCreate` | Policies with `WITH CHECK` |
| Bypass risk | Application bugs could skip ACL | Cannot be bypassed by app code |
| Setup required | Edit `src/config/acl.ts` | Write SQL policies + ACL config |

**For MySQL users:** ACL is your primary access control mechanism. It covers record filtering, create/update/delete permissions, and field hiding. The only thing you miss compared to PostgreSQL is database-level enforcement — meaning your access rules live in application code rather than in the database. For most applications, this is perfectly fine.

**For PostgreSQL users:** Use both. ACL handles the application logic (field hiding, create validation, complex business rules), and RLS provides a safety net at the database level.

See [Row-Level Security](Row‐Level-Security-(RLS)) for details on setting up RLS policies.

## Limitations

- **Required to-one relation includes** - Row-level access filters can't be enforced on required to-one includes (a Prisma limitation); `getOmitFields` still applies. See "ACL on Relations" above
- **Static at load time** - ACL config is loaded once when the server starts. Changes require a restart. If the config fails to load, ACL fails open (empty config = no restrictions) and logs an error — verify it loads in your environment

## Best Practices

1. **Start with the most restrictive access** and open up as needed
2. **Always check `user.role`** before returning complex filters — admins should usually get `true`
3. **Use `getOmitFields` for sensitive data** rather than relying on clients not to read it
4. **Test ACL rules with different user roles** — a common mistake is returning `undefined` instead of `true` or `{}`, which results in no access
5. **Keep ACL pure** — don't perform async operations or database calls in ACL methods. They run on every request and must be fast
