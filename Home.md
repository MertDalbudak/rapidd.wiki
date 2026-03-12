# Rapidd Wiki

Welcome to the Rapidd documentation. Rapidd is a code-first REST API framework for TypeScript that turns your database schema into a fully-featured API with authentication, access control, and more.

## Table of Contents

### Getting Started
- **[Getting Started](Getting-Started)** - Installation, setup, and your first API

### Core Concepts
- **[Configuration](Configuration)** - Environment variables, `config/app.json`, and project structure
- **[Query API](Query-API)** - Filtering, sorting, pagination, relations, and field selection
- **[Authentication](Authentication)** - JWT, refresh tokens, multi-strategy auth, session stores
- **[Access Control (ACL)](Access-Control-(ACL))** - Per-model read/write/delete permissions and field omission
- **[Model Middleware](Model-Middleware)** - Before/after hooks for CRUD operations
- **[Row-Level Security (RLS)](Row‐Level-Security-(RLS))** - Database-enforced per-user access via PostgreSQL RLS

### Utilities
- **[ApiClient](ApiClient)** - Config-driven HTTP client with auth, retries, and fluent builder
- **[Mailer](Mailer)** - SMTP email with EJS templates, layouts, and i18n
- **[File Uploads](File-Uploads)** - Multipart uploads with MIME validation and type presets
- **[Rate Limiting](Rate-Limiting)** - Redis + in-memory fallback, per-path configuration
- **[Internationalization (i18n)](Internationalization-(i18n))** - Multi-language support with parameter interpolation

### Deployment
- **[Deployment & Production](Deployment-&-Production)** - Docker, environment, security headers, and production checklist

---

## Quick Reference

| Feature | Status | Database |
|---------|--------|----------|
| CRUD API generation | Built-in | PostgreSQL, MySQL/MariaDB |
| JWT Authentication | Auto-detected | Any |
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
      middleware.ts         # Before/after CRUD hooks
      rls.ts               # Row-level security context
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
    services/
      ApiClient.ts         # HTTP client for external APIs
      Mailer.ts            # SMTP email with templates
    app.ts                 # Fastify app factory (plugin registration)
  routes/
    api/v1/                # Auto-generated REST routes
  locales/                 # Translation JSON files
  templates/
    email/                 # EJS email templates
    layouts/               # Email layout wrappers
  config/
    app.json               # Services, emails, languages
    rate-limit.json        # Per-path rate limit config
  .env                     # Environment configuration
  main.ts                  # Entry point
```
