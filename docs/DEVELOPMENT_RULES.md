# DineFlow Development Rules

Mandatory for every task, in every repository, for people and AI assistants.

## Before starting

Read [PROJECT_STATUS.md](PROJECT_STATUS.md), the relevant phase of [PROJECT_MASTER_PLAN.md](PROJECT_MASTER_PLAN.md) and related [decisions](decisions/README.md).

## Rules

1. Develop and test locally first.
2. No production deployment without explicit approval.
3. No production database or Neon migration without explicit approval.
4. No Git commit or push without explicit approval. No amend or force-push unless that operation is authorised.
5. Preserve working functionality and the existing architecture.
6. Do not modify protected frontend files without permission (list below).
7. Never commit secrets, credentials, `.env` files or database dumps. Stage files by name, not `git add .` or `-A`.
8. No unnecessary backups.
9. Do not reverify unchanged features that have valid PASS evidence.
10. Run focused tests for new or affected functionality.
11. Run full test suites only when technically justified.
12. Do not modify unrelated functionality.
13. Keep Starter and Premium entitlements consistent with the approved decisions.
14. Do not invent business rules, prices, dependencies or permissions.
15. Ask the project owner when an important business decision is unclear.

Approval for one task is not approval for another. A push to `main` can deploy to Vercel, and a backend production build also migrates Neon: say so whenever a push is considered.

Also: no destructive database operation without approval; the owner has confirmed the Vercel Ignored Build Step, so do not reverify it; never claim a check that was not performed.

## Protected files

In `dineflow-frontend`:

- `.env.example`
- `src/features/customer/customer-layout.tsx`
- `src/features/customer/utils/hours.ts`
- `src/vite-env.d.ts`

## Sources of truth

In this order. Report a conflict instead of silently resolving it, and keep the approved decision.

1. The project owner's approved decisions and requirements.
2. [Decision records](decisions/README.md).
3. Other documentation, after checking it is current.
4. The frontend and backend code.
5. Git history and implementation reports.
6. Assumptions are never written as facts.

## Workflow for every new feature

1. Check the master plan and status.
2. Choose the existing phase, or a new one.
3. Record it as **PROPOSED** until the scope is approved.
4. On approval, update the master plan and mark it **PENDING**.
5. Record new business or technical decisions in [decisions/](decisions/README.md).
6. Implement.
7. Verify the new or affected functionality only.
8. Update the status with the actual result and evidence.
9. Update the [changelog](CHANGELOG.md).
10. Record commit hashes only after the commit exists.

- Do not reopen completed phases without a reason.
- Do not mark COMPLETE without enough implementation and verification evidence; otherwise use PARTIALLY COMPLETE or IMPLEMENTED.
- If a feature changes a business rule, add a superseding decision record and explain the impact.
