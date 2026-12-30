# 0010. Backend stack and one integrated system

- Status: Accepted (supersedes the "frontend only, mock data" scope of 0001)
- Date: 2026-12-22 (stack), 2026-12-28 (integration rule)
- Decider: Project owner

## Context

[0001](0001-frontend-stack.md) covered the first, frontend-only stage. It is kept unchanged as history; its technology choices still apply.

## Approved decision

- Backend: Node.js, TypeScript, NestJS, PostgreSQL, Prisma, in `dineflow-backend`.
- Multi-tenant: a restaurant is the tenant and has one or more branches.
- All modules share one database, authentication, permissions and workflows. New modules reuse existing records instead of duplicating customers, menu items, orders, branches or staff.

## Consequences

The frontend uses the real backend API. Production hosting is planned on AWS; Vercel is used for temporary testing.

## Related

Plan phases 3 to 6 and 9.
