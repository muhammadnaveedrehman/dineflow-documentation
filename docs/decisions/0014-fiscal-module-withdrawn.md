# 0014. The Fiscal/PRA module is withdrawn from sale

- Status: Accepted
- Date: 2026-12-31
- Decider: Project owner

## Context

[0008](0008-tax-and-fiscal-responsibility.md) limits DineFlow's tax function to displaying the tax amount on bills. The Fiscal/PRA module (`fiscal`, PKR 400) was still on sale.

## Approved decision

- The module is removed from Premium Custom selection and from Premium Complete.
- Its PKR 400 price is removed from the current module price catalogue.
- Premium Complete stays at PKR 4,999.
- There are 13 modules. They total 3,600, so the Premium Custom maximum is 1,999 + 3,600 = **5,599**.
- Other modules, dependencies and prices are unchanged.
- Historical published price lists, payment records and customer records are not deleted or altered.
- Super Admin price history does not show the Fiscal/PRA line; the stored price lists keep it.

This supersedes the `fiscal` row and the 4,000 and 5,999 totals of [0003](0003-premium-custom-pricing.md), and the `fiscal` dependency of [0005](0005-module-dependencies.md).

## As built

- No package, catalogue or screen has `fiscal`. The fiscal screens, APIs, records code, worker and database tables are removed (see [0008](0008-tax-and-fiscal-responsibility.md)); migration `20261231090000_drop_fiscal`.
- A published price list is never edited. One made with 14 modules totalling 4,000 still prices Custom: the `fiscal` price is left out. Screens show the 13 modules only; the stored list keeps its original figures. New lists name the 13 modules and total 3,600.
- An older assignment or application naming `fiscal` keeps that name in its record; it grants and charges nothing. Paid periods keep their saved price.
- The local database held no fiscal data when the code was removed, so the migration removed empty tables only.
- All of this is local: not committed or deployed, and the migration has not been applied to Neon or production.

## Consequences

A Custom restaurant that had `fiscal` assigned would be quoted PKR 400 less from its next renewal. None exists in the local database; production was not inspected.

## Related

Plan phases 10, 11 and 13.
