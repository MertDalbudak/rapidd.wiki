# Query API

Rapidd auto-generates REST endpoints for every Prisma model. All list endpoints support filtering, sorting, pagination, relation loading, and field selection through query parameters.

## Endpoints

For a model named `users`:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/users` | List records (paginated) |
| `GET` | `/api/v1/users/:id` | Get single record |
| `POST` | `/api/v1/users` | Create record |
| `PATCH` | `/api/v1/users/:id` | Update record |
| `DELETE` | `/api/v1/users/:id` | Delete record |

### Nested Resources

For models with parent-child relationships (e.g., `course` has many `teacher`):

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/course/:id/teacher` | List child records |
| `GET` | `/api/v1/course/:id/teacher/:subId` | Get single child record |
| `POST` | `/api/v1/course/:id/teacher` | Create child record (parent ID injected) |
| `PATCH` | `/api/v1/course/:id/teacher/:subId` | Update child record |
| `DELETE` | `/api/v1/course/:id/teacher/:subId` | Delete child record |

## Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `q` | string | (none) | Filter expression |
| `include` | string | (none) | Relations to include |
| `fields` | string | (none) | Select specific fields |
| `limit` | number | `25` | Records per page (max: `API_RESULT_LIMIT`, default 500) |
| `offset` | number | `0` | Number of records to skip |
| `sortBy` | string | `id` | Field to sort by |
| `sortOrder` | string | `asc` | Sort direction: `asc` or `desc` |
| `totalResults` | string | (none) | Set to `true` to include total count in response |

When `PAGINATION_MODE=page`, additional parameters are available:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | number | `1` | Page number |
| `pageSize` | number | `25` | Records per page |

## Response Format

### List Response (offset mode)

```json
{
    "data": [
        { "id": 1, "name": "Alice", "email": "alice@example.com" },
        { "id": 2, "name": "Bob", "email": "bob@example.com" }
    ],
    "meta": {
        "total": 42,
        "count": 2,
        "limit": 25,
        "offset": 0,
        "hasMore": true
    }
}
```

The `total` field is only included when `totalResults=true` is passed in the query.

### List Response (page mode)

When `PAGINATION_MODE=page`:

```json
{
    "data": [ ... ],
    "meta": {
        "total": 42,
        "count": 10,
        "page": 1,
        "pageSize": 10,
        "totalPages": 5,
        "hasNextPage": true
    }
}
```

### Single Record Response

```json
{
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "posts": [
        { "id": 10, "title": "Hello World" }
    ]
}
```

### Error Response

```json
{
    "status_code": 400,
    "message": "Invalid filter field: nonexistent"
}
```

Error messages are automatically translated based on the request's `Accept-Language` header.

---

## Filtering (`q`)

The `q` parameter accepts a comma-separated list of field-value filters.

### Basic Syntax

```
q=field=value
q=field1=value1,field2=value2
```

### String Filters

| Pattern | Prisma Equivalent | Example |
|---------|-------------------|---------|
| `field=value` | `{ equals: "value" }` | `q=name=Alice` |
| `field=%value%` | `{ contains: "value" }` | `q=name=%Ali%` |
| `field=value%` | `{ startsWith: "value" }` | `q=name=Ali%` |
| `field=%value` | `{ endsWith: "value" }` | `q=name=%ice` |
| `field=true` | `true` (boolean) | `q=isActive=true` |
| `field=false` | `false` (boolean) | `q=isActive=false` |

### Numeric Filters

| Operator | Prisma Equivalent | Example |
|----------|-------------------|---------|
| `field=42` | `{ equals: 42 }` | `q=age=42` |
| `field=gt:18` | `{ gt: 18 }` | `q=age=gt:18` |
| `field=gte:18` | `{ gte: 18 }` | `q=age=gte:18` |
| `field=lt:100` | `{ lt: 100 }` | `q=age=lt:100` |
| `field=lte:100` | `{ lte: 100 }` | `q=age=lte:100` |
| `field=eq:42` | `{ equals: 42 }` | `q=age=eq:42` |
| `field=ne:42` | `{ not: 42 }` | `q=age=ne:42` |
| `field=between:10;20` | `{ gte: 10, lte: 20 }` | `q=age=between:10;20` |

Decimal numbers are supported: `q=price=gt:9.99`, `q=score=between:1.5;3.7`

### Date/Time Filters

| Operator | Prisma Equivalent | Example |
|----------|-------------------|---------|
| `field=before:DATE` | `{ lt: DATE }` | `q=createdAt=before:2024-01-01` |
| `field=after:DATE` | `{ gt: DATE }` | `q=createdAt=after:2024-06-15` |
| `field=from:DATE` | `{ gte: DATE }` | `q=createdAt=from:2024-01-01` |
| `field=to:DATE` | `{ lte: DATE }` | `q=createdAt=to:2024-12-31` |
| `field=on:DATE` | `{ gte: start_of_day, lt: next_day }` | `q=createdAt=on:2024-06-15` |
| `field=between:D1;D2` | `{ gte: D1, lte: D2 }` | `q=createdAt=between:2024-01-01;2024-06-30` |

Date formats: `2024-01-01`, `2024-01-01T00:00:00`, `2024-01-01T12:30:00.000Z`

### Array Filters (IN)

```
q=status=[active,pending]
q=id=[1,2,3]
```

Translates to Prisma `{ in: [...] }`.

When array items contain `%` wildcards, it becomes an OR of LIKE conditions.

### Null Checks

| Pattern | Prisma Equivalent |
|---------|-------------------|
| `q=field=#NULL` | `{ field: null }` |
| `q=field=not:#NULL` | `{ field: { not: null } }` |

### Negation (`not:`)

Prefix any value with `not:` to negate it:

```
q=name=not:Alice                    # name != 'Alice'
q=status=not:[active,pending]       # status NOT IN ['active', 'pending']
q=age=not:between:10;20             # age NOT between 10 and 20
q=deletedAt=not:#NULL               # deletedAt IS NOT NULL
```

### Relation Filters

Filter on related model fields using dot notation:

```
q=posts.title=%Hello%               # Users whose posts contain "Hello"
q=company.country=Germany            # Users in German companies
q=posts.comments.author.name=Alice   # Deep nested filtering
```

For list relations (one-to-many), this generates Prisma `{ some: { ... } }`.

### Combining Filters

Multiple filters are AND-combined:

```
q=age=gt:18,status=active,name=%John%
```

Translates to:
```json
{
    "age": { "gt": 18 },
    "status": { "equals": "active" },
    "name": { "contains": "John" }
}
```

---

## Relations (`include`)

### Include All Relations

```
GET /api/v1/users?include=ALL
```

Loads all first-level relations. Does **not** load deep nested relations to avoid infinite loops.

### Include Specific Relations

```
GET /api/v1/users?include=posts
GET /api/v1/users?include=posts,profile
```

### Deep Nested Relations

Use dot notation for deeper levels:

```
GET /api/v1/users?include=posts.comments
GET /api/v1/users?include=posts.comments.author
GET /api/v1/users?include=posts.comments,posts.tags,profile
```

Maximum nesting depth is 10 levels.

### ACL on Relations

When ACL rules are defined for a related model:

- **`getAccessFilter`** is applied as a `where` clause on list relations
- **`getOmitFields`** removes fields from included relation data
- Relations where ACL returns `false` are silently excluded

See [Access Control](Access-Control-(ACL)) for details.

---

## Field Selection (`fields`)

Request only specific fields to reduce payload size.

### Basic Usage

```
GET /api/v1/users?fields=id,name,email
```

Returns only `id`, `name`, and `email` for each user.

### With Relations

Include relation fields using dot notation:

```
GET /api/v1/users?fields=id,name,posts.title,posts.createdAt
```

Returns:
```json
{
    "data": [
        {
            "id": 1,
            "name": "Alice",
            "posts": [
                { "title": "Hello", "createdAt": "2024-01-01T00:00:00.000Z" }
            ]
        }
    ]
}
```

### How It Works

When `fields` is specified, Rapidd switches from `include` + `omit` mode to `select` mode. This is a Prisma constraint — `select` and `include` cannot be used together at the same level.

- **Without `fields`**: Uses `include` for relations + `omit` for ACL-hidden fields
- **With `fields`**: Uses `select` for precise field picking, ACL `getOmitFields` is still respected (omitted fields are removed from the selection)

### Limitations

- When using `fields`, ACL `getOmitFields` still applies — omitted fields are excluded even if explicitly requested
- Self-referencing relations (e.g., `parent` -> same model) are handled up to 10 levels deep
- Field names must exist on the model or its relations — invalid fields throw a 400 error

---

## Sorting

### Basic Sort

```
GET /api/v1/users?sortBy=name&sortOrder=asc
GET /api/v1/users?sortBy=createdAt&sortOrder=desc
```

### Nested Sort

Sort by a related model's field using dot notation:

```
GET /api/v1/users?sortBy=profile.rating&sortOrder=desc
```

### Default Sort

When `sortBy` is not specified, records are sorted by `id` in ascending order.

### Validation

- `sortBy` must be a valid field on the model (or a dot-notation path to a related field)
- `sortOrder` must be `asc` or `desc`
- Invalid values return a 400 error with a translated message

---

## Pagination

### Offset-Based (default)

```
GET /api/v1/users?limit=10&offset=0     # Page 1
GET /api/v1/users?limit=10&offset=10    # Page 2
GET /api/v1/users?limit=10&offset=20    # Page 3
```

### Page-Based

When `PAGINATION_MODE=page`:

```
GET /api/v1/users?page=1&pageSize=10    # Page 1
GET /api/v1/users?page=2&pageSize=10    # Page 2
```

### Limits

- Default `limit`/`pageSize`: 25
- Maximum `limit`: `API_RESULT_LIMIT` env var (default: 500)
- Values exceeding the max are clamped silently
- `offset` must be a non-negative integer

### Total Count

By default, the `total` count is **not** included in list responses (for performance). Pass `totalResults=true` to include it:

```
GET /api/v1/users?totalResults=true
```

---

## Composite Primary Keys

Rapidd supports composite primary keys (models with `@@id([field1, field2])`).

### URL Format

Use tilde (`~`) to separate composite key values:

```
GET /api/v1/enrollments/student123~course456
PATCH /api/v1/enrollments/student123~course456
DELETE /api/v1/enrollments/student123~course456
```

Values are mapped to fields in declaration order from the Prisma schema.

### Type Coercion

Composite key values from the URL are automatically coerced to the correct type based on the Prisma schema (e.g., `Int` fields are parsed as integers).

---

## Error Handling

All routes use `reply.handleError(error)` which maps Prisma errors to HTTP responses via `QueryBuilder.errorHandler()`:

| Scenario | Status | Message Key |
|----------|--------|-------------|
| Invalid filter field | 400 | `invalid_filter_field` |
| Invalid relation name | 400 | `relation_not_exist` |
| Invalid sort field | 400 | `invalid_sort_field` |
| Invalid date format | 400 | `invalid_date_format` |
| `between:` with < 2 values | 400 | `between_requires_two_values` |
| Record not found | 404 | `record_not_found` |
| No permission | 403 | `no_permission` |
| Unique constraint violated | 409 | Dynamic (shows duplicate fields) |

All Prisma errors are caught and mapped to appropriate HTTP status codes (P2000-P2034).

---

## Best Practices

1. **Use `fields` for mobile/bandwidth-sensitive clients** - Reduces payload dramatically for models with many columns
2. **Avoid `include=ALL` in production** - Be explicit about which relations you need to avoid over-fetching
3. **Use `totalResults=true` only when needed** - The count query adds overhead; skip it for infinite scroll UIs
4. **Combine filters** - `q=status=active,createdAt=after:2024-01-01` is more efficient than making two queries
5. **Filter on indexed columns** - Rapidd passes filters directly to Prisma/database; indexes matter for performance
6. **Prefer `between:` for date ranges** - More readable and generates optimal Prisma queries
