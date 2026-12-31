# 0005. Module dependencies

- Status: Accepted (amended 2026-12-30)
- Date: 2026-12-30
- Decider: Project owner
- Superseded in part by [0014](0014-fiscal-module-withdrawn.md) (2026-12-31): the `fiscal` module is no longer sold.

## Context

Some modules cannot work without another module.

## Approved decision

| Module | Requires |
|---|---|
| Waiter ordering | Staff management |
| Shifts | Staff management |
| Customer loyalty | Cash register |
| PRA fiscal integration | Cash register |

- Selecting a module selects what it requires; removing a required module removes its dependants.
- The backend validates and enforces this independently of the frontend. Circular dependencies are not allowed.
- Dashboard and Reports are independent.
- The Dashboard shows additional widgets only for modules the restaurant has, subject to role and branch access.

## Consequences

The dependency "Dashboard requires Reports", approved earlier on 2026-12-30, is superseded. A Dashboard-only Custom package costs 2,199.

## Related

[0003](0003-premium-custom-pricing.md). Plan phase 11.
