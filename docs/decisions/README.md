# Decision Records

Approved architecture and business decisions, one file per decision, named `NNNN-short-title.md`.

## Rules

- Record a decision only with reliable evidence that the project owner approved it.
- Each record has: title, status, date, context, approved decision, consequences, related modules or plan phases.
- Do not rewrite an accepted decision. Add a new record that supersedes it and mark the old one `Superseded by NNNN` in this index.

## Index

| # | Decision | Status |
|---|---|---|
| [0001](0001-frontend-stack.md) | Frontend technology stack | Accepted; its frontend-only scope is superseded by 0010 |
| [0002](0002-packages-and-billing.md) | Packages and billing model | Accepted |
| [0003](0003-premium-custom-pricing.md) | Premium Custom pricing | Accepted; `fiscal` price and totals superseded by 0014 |
| [0004](0004-price-changes-and-payments.md) | Price changes, billing periods, subscription payments | Accepted |
| [0005](0005-module-dependencies.md) | Module dependencies | Accepted; `fiscal` dependency superseded by 0014 |
| [0006](0006-trial-expiry-and-downgrade.md) | Trial, expiry and downgrade | Accepted |
| [0007](0007-multi-branch-access.md) | Multi-Branch access | Accepted |
| [0008](0008-tax-and-fiscal-responsibility.md) | Tax and fiscal responsibility | Accepted (amended 2026-12-31); legal wording draft |
| [0009](0009-roles-and-tenant-isolation.md) | Roles and tenant isolation | Accepted |
| [0010](0010-backend-stack-and-integration.md) | Backend stack and one integrated system | Accepted |
| [0011](0011-staff-attendance-not-planned.md) | Staff attendance is not planned | Accepted |
| [0012](0012-requested-package-at-signup.md) | The package requested at signup | Accepted |
| [0013](0013-waiter-table-assignments.md) | Waiter table assignments | Accepted |
| [0014](0014-fiscal-module-withdrawn.md) | The Fiscal/PRA module is withdrawn from sale | Accepted |

Records 0002 to 0010 were written on 2026-12-30 from earlier approvals; their dates are the dates of those approvals.
