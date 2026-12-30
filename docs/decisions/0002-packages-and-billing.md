# 0002. Packages and billing model

- Status: Accepted
- Date: 2026-12-28 to 2026-12-30
- Decider: Project owner

## Context

The first subscription scope (2026-12-22) named "Basic and Premium" plans with monthly and yearly billing. Pricing was fixed later.

## Approved decision

Prices are in PKR, per branch per month.

| Package | Price | Contains |
|---|---:|---|
| Starter | 1,999 | QR ordering package: menu, guest QR ordering, order receiving, tables, basic settings |
| Premium Complete | 4,999 (fixed) | Starter plus every Premium module |
| Premium Custom | 1,999 base plus chosen modules | Starter plus the chosen modules, see [0003](0003-premium-custom-pricing.md) |

- Premium Complete is never priced as the sum of module prices.
- The backend keeps the stored plan values `BASIC` (Starter) and `PREMIUM`. Complete and Custom are module assignment modes of Premium, not separate plans.
- Billing is monthly only. There are no approved yearly prices. Older yearly records stay readable.

## Consequences

- The "monthly and yearly" wording of the original Super Admin scope is superseded.
- On 2026-12-28 the landing page decision showed two plans, Starter and "Growth" (4,999), and excluded a custom plan. The second tier is now Premium Complete and Premium Custom was approved on 2026-12-30.
- Package prices before 2026-12-28 are not recorded here.

## Related

Plan phases 9 and 11.
