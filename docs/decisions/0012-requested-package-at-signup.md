# 0012. The package requested at signup

- Status: Accepted
- Date: 2026-12-30
- Decider: Project owner

## Context

The Starter card and the general "Start Free Trial" button opened the same signup page, so the admin could not tell a Starter request from a request that named no package.

## Approved decision

The applicant's original choice is stored and shown in admin review.

| Signup entry | Stored `requestedMode` | Admin review shows |
|---|---|---|
| General "Start Free Trial" | empty | 14-Day Full Premium Trial |
| Starter card | `STARTER` | Starter |
| Premium Complete card | `COMPLETE` | Premium Complete |
| Premium Custom builder | `CUSTOM` | Premium Custom and the chosen modules |

- The requested package is a preference. It is not the active subscription or entitlement.
- Every approved application gets the same 14-day full Premium trial ([0006](0006-trial-expiry-and-downgrade.md)), with no Starter restriction during it.
- The choice creates no automatic package conversion and no new pricing rule.
- A Starter request carries no Premium modules.

## Consequences

- Existing applications keep their value and are not rewritten. An empty value on an application made before this change may have come from either the general button or the Starter card.
- `STARTER` is a value of the enum also used for module assignments; a database constraint refuses it there.

## Related

[0002](0002-packages-and-billing.md). Plan phases 7 and 11.
