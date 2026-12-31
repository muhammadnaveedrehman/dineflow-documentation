# 0003. Premium Custom pricing

- Status: Accepted (supersedes the earlier list without a base fee)
- Date: 2026-12-30
- Decider: Project owner
- Superseded in part by [0014](0014-fiscal-module-withdrawn.md) (2026-12-31): `fiscal` is no longer sold; 13 modules total 3,600 and the maximum is 5,599. The text below is the earlier approval.

## Context

Premium Custom lets a restaurant buy selected modules. The first approved price list had no base fee and its 14 modules totalled 5,999. The owner replaced it the same day.

## Approved decision

- Price = **1,999 core base** (always includes Starter QR ordering) + selected modules + modules they require, each counted once.
- A selection with no modules is valid, costs 1,999, and stays Premium Custom. It is never treated as Complete.
- All 14 modules total 4,000, so the maximum is 5,999.

| Module | Key | PKR | Superseded PKR |
|---|---|---:|---:|
| Dashboard | `dashboard` | 200 | 250 |
| Reports | `reports` | 200 | 500 |
| Kitchen display | `kitchen` | 300 | 400 |
| Waiter ordering | `waiter` | 200 | 300 |
| Staff management | `staff` | 300 | 400 |
| Cash register | `cashRegister` | 400 | 650 |
| Shifts | `shifts` | 200 | 300 |
| Customer loyalty | `loyalty` | 300 | 550 |
| PRA fiscal integration | `fiscal` | 400 | 600 |
| Inventory and purchasing | `inventory` | 500 | 750 |
| Expenses | `expenses` | 200 | 400 |
| Guest feedback | `feedback` | 200 | 200 |
| Activity log | `activity` | 200 | 199 |
| Multiple branches | `multiBranch` | 400 | 500 |

- The backend is authoritative for prices and dependencies. The frontend shows backend quotes.
- The package a visitor chose at signup, including an empty Custom selection, is preserved for review and approval.

## Consequences

- Older price lists stay in history and are not used for new Custom quotes.
- The current list has been published in the local database only. Production publication is not approved yet.

## Related

[0004](0004-price-changes-and-payments.md), [0005](0005-module-dependencies.md). Plan phase 11.
