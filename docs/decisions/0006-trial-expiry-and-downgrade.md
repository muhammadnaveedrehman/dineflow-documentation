# 0006. Trial, expiry and downgrade

- Status: Accepted
- Date: 2026-12-22 (trial and expiry), 2026-12-28 (entitlements)
- Decider: Project owner

## Context

Access must be defined for new, expired and downgraded restaurants.

## Approved decision

- New restaurants get a 14-day free trial with full Premium access, starting at approval.
- Assigning Starter during a running trial does not end Premium access before the trial expires.
- After expiry there is a 3-day grace period. Then QR ordering is disabled and Premium features are restricted. The owner can still sign in.
- Data is never deleted by downgrade or expiry, and access returns after upgrade.
- A restaurant without a subscription record follows its stored plan.
- Starter keeps Owner and Manager accounts. Waiter, cashier and kitchen accounts cannot be used.
- During a downgrade, an open cash session may only be closed.
- The whole feedback module, including guest ratings and replies, is Premium.
- Entitlements are enforced on backend APIs, including read routes.
- A saved Custom assignment applies when Premium is active, and applies again on renewal.
- An existing Premium restaurant without a module assignment has Premium Complete.

## Consequences

Source comments that describe the trial as a "Basic trial" are outdated; the behaviour is Premium.

## Related

Plan phases 9 and 11.
