# Prisma

Treat Prisma as an optional implementation detail, not a universal requirement.
- Prefer a top-level `prisma/` directory unless the repository has another established convention.

## Data Seeding
Seeding guidance must distinguish between:
- Production reference data
- Development data
- Demo data
- Test fixtures

**Requirements:**
- Seed operations should be idempotent whenever practical.
- Do not assume seeding only occurs during a database migration; it may be run independently.
