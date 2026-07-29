---
name: node-api-engineering
description: Skill for Node.js API development (Express or similar). Trigger when working on server APIs, database integrations, routes, or backend operational concerns.
---

# Node API Engineering

This skill applies to Node.js backend development. It focuses on clean architectural boundaries, robust error handling, and safe data flow.

## 1. Project Organization
- Do not force a strict `routes -> controllers -> handlers` structure globally.
- Preserve the architectural intent: transport concerns, application operations, domain logic, and infrastructure concerns.
- Support valid structures matching the repository context (e.g., `route -> service`, `serverless entrypoint -> application service -> adapter`, etc.).
- Prefer feature-oriented organization for medium and large applications, and layer-oriented for small projects. Do not reorganize an existing repository solely to satisfy this skill.

## 2. Transport and API Boundaries
- Routes and controllers must handle HTTP parsing, authentication context, request validation, status codes, response serialization, and forwarding errors.
- See [API Boundaries](references/api-boundaries.md) for details on validation, trust boundaries, and separating application/domain logic from HTTP.

## 3. Error Handling
See [Errors](references/errors.md) for requirements around centralized error mapping, safe responses, and preserving error context.

## 4. Barrel Files
- Use `index.ts` barrel files only at intentional module boundaries.
- Do not create barrel files solely to shorten imports.
- Avoid barrels that export unrelated utilities, create circular dependencies, hide module ownership, or expose unintended internal APIs.

## 5. Configuration
- Require validated environment variables.
- Ensure no secrets are committed to source.
- Maintain explicit configuration boundaries.
- Ensure clear startup failures for missing required configuration.

## 6. Persistence and Prisma
- Include appropriate guidance for data consistency and performance. See [Persistence](references/persistence.md).
- Treat Prisma as an optional implementation detail. See [Prisma](references/prisma.md) for database and seeding guidance.

## 7. Operational Concerns
Keep the following backend operational needs in mind:
- Structured logging
- Request correlation
- Graceful shutdown
- Database disconnection
- Health checks
- Background job failure handling
- Authentication and authorization boundaries
