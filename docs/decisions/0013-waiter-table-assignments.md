# 0013. Waiter table assignments

- Status: Accepted
- Date: 2026-12-30
- Decider: Project owner

## Context

The Dashboard brief asked for a waiter's assigned tables. No table-to-waiter assignment existed.

## Approved decision

1. One waiter can have many active table assignments.
2. One table has at most one active waiter.
3. The owner manages assignments in any branch.
4. A manager manages assignments only in their assigned branches.
5. Assignments are display only. They do not limit who may accept or handle an order at any table.
6. An assignment stays active until it is manually released.
7. Reassignment closes the active assignment and creates a new one.
8. History is complete: who assigned, reassigned or released, and when.

## Consequences

- As built: part of the Waiter module; a waiter sees only their own; kitchen and cashier have no access; after subscription expiry assignments are read only, like order taking.
- An assignment is not ended automatically when a waiter is deactivated, loses the branch or changes role, or when a table is taken out of use. The management screen flags it so that it can be released.
- The database allows only one active row per table.

## Related

[0009](0009-roles-and-tenant-isolation.md). Plan phase 14.
