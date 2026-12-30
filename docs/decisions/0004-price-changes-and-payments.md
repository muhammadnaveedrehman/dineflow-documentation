# 0004. Price changes, billing periods and subscription payments

- Status: Accepted
- Date: 2026-12-30
- Decider: Project owner (items marked "as built" were not separately stated)

## Context

Prices can change while restaurants are inside a paid period or a trial.

## Approved decision

- A paid period keeps its saved price. Price snapshots of existing periods are never changed.
- A new price applies from the next renewal, with 30 days' advance notice.
- A Custom restaurant's first paid month uses the price list in force on its trial expiry date. If no list was in force, the payment is blocked: no fallback to another list and no backdating.
- A payment amount must match the backend quote. A different amount needs an authorised admin's reason.
- Module or branch additions within a paid period are not charged until the next renewal.
- Subscription payments are recorded manually and verified by a Super Admin. There is no payment gateway.
- As built: price lists are permanent records, published by the Primary Admin.

## Consequences

- The production price list must be published before the first trials end, or those first Custom payments are blocked.
- Price-change emails are only sent once an email provider exists.

## Related

Plan phase 11.
