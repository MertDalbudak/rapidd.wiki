# Rapidd Wiki

Welcome to the Rapidd documentation. Rapidd is a code-first REST API framework for TypeScript that turns your database schema into a fully-featured API with authentication, access control, and more.

## Table of Contents

### Getting Started
- **[Getting Started](Getting-Started)** - Installation, setup, and your first API
- **[Setup Wizard](Setup)** - Configure everything in the browser on first start

### Core Concepts
- **[Configuration](Configuration)** - Environment variables, `config/app.json`, and project structure
- **[Query API](Query-API)** - Filtering, sorting, pagination, relations, and field selection
- **[Authentication](Authentication)** - Local, LDAP / Active Directory, OpenID Connect / OAuth2 (Entra ID, Keycloak, ...), WebDAV; rotating sessions
- **[Access Control (ACL)](Access-Control-(ACL))** - Per-model read/write/delete permissions and field omission
- **[Model Middleware](Model-Middleware)** - Before/after hooks for CRUD operations
- **[Row-Level Security (RLS)](Row‐Level-Security-(RLS))** - Database-enforced per-user access via PostgreSQL RLS

### Utilities
- **[ApiClient](ApiClient)** - Config-driven HTTP client with auth, retries, and fluent builder
- **[File Uploads](File-Uploads)** - Multipart uploads with MIME validation and type presets
- **[Rate Limiting](Rate-Limiting)** - Redis + in-memory fallback, per-path configuration
- **[Internationalization (i18n)](Internationalization-(i18n))** - Multi-language support with parameter interpolation

### Deployment
- **[Deployment & Production](Deployment-&-Production)** - Docker, health checks, graceful shutdown, logging, and production checklist

---

## Quick Reference

| Feature | Status | Database |
|---------|--------|----------|
| CRUD API generation | Built-in | PostgreSQL, MySQL/MariaDB |
| Authentication (local, LDAP/AD, OIDC, WebDAV) | Auto-detected / env | Any |
| Row-Level Security | Auto-enabled | PostgreSQL only |
| Rate Limiting | Redis + memory fallback | Any |
| i18n | 10 languages included | N/A |

## Architecture Overview

```
your-project/
  prisma/
    schema.prisma          # Your database schema (source of truth)
  src/
    config/
      acl.ts               # Access control rules
      auth.ts              # Identity providers & mapping (optional — env vars cover most setups)
      rls.ts               # Row-level security context
    middleware/
      model.ts             # Before/after CRUD hooks
    models/                # Generated model subclasses
    orm/
      Model.ts             # Base model with ACL + middleware
      QueryBuilder.ts      # REST -> Prisma query translation
    plugins/
      auth.ts              # Authentication plugin
      language.ts          # Language resolution plugin
      rateLimit.ts         # Rate limiting plugin
      request.ts           # Request decorators (model, parseListQuery)
      response.ts          # Reply decorators (sendList, sendError, handleError, sendResponse)
      rls.ts               # RLS context plugin
      security.ts          # Security headers plugin
      upload.ts            # File upload plugin
    core/
      env.ts               # Environment variable management
      errors.ts            # Error classes (ErrorResponse, ErrorBasicResponse)
      i18n.ts              # LanguageDict translation system
      prisma.ts            # Prisma client setup, RLS, adapters
      dmmf.ts              # Schema introspection
    auth/
      Auth.ts              # Sessions, tokens, provider orchestration
      providers/           # local, LDAP, OIDC, WebDAV
      stores/              # Redis / memory session stores
    utils/
      ApiClient.ts         # HTTP client for external APIs
      Logger.ts            # Logging (text / JSON, request ids, redaction)
    app.ts                 # Fastify app factory (plugin registration)
    server.ts              # startServer(): listen + graceful shutdown
  routes/
    api/v1/                # Auto-generated REST routes
  locales/                 # Translation JSON files
  config/
    app.json               # Services, auth strategies per path, languages
    rate-limit.json        # Per-path rate limit config
  .env                     # Environment configuration
  main.ts                  # Entry point
```