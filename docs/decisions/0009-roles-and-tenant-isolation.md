# 0009. Roles and tenant isolation

- Status: Accepted
- Date: 2026-12-21 to 2026-12-30
- Decider: Project owner (items marked "as built" were not separately stated)

## Context

One system serves many restaurants and several kinds of user.

## Approved decision

- Super Admin accounts are separate from restaurant accounts. Only the Primary Super Admin manages critical admin permissions.
- Owner: full access to their own restaurant and branches.
- Manager: daily operations in assigned branches. No subscription, billing, ownership or critical settings.
- Waiter, cashier and kitchen accounts do their own work in assigned branches and need the matching module (`waiter`, `cashRegister`, `kitchen`).
- Restaurants are isolated from each other. The server checks access on every request.
- As built: activity logs of all staff and employee management are Owner only; reports are Owner and Manager.

## Consequences

A new feature must reuse these roles and checks, not add a separate permission system.

## Related

Plan phases 3, 5 and 8.
