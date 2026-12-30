# 0008. Tax and fiscal responsibility

- Status: Accepted (final legal wording still to be supplied)
- Date: 2026-12-29 (tax treatment), confirmed 2026-12-30 (responsibility)
- Decider: Project owner

## Context

DineFlow calculates tax and prepares fiscal records, but restaurants carry the legal obligations.

## Approved decision

- The restaurant is responsible for tax registration, applicable rates, compliance, returns, filing and payment.
- DineFlow provides configurable calculations and reports. It is not a tax adviser or filing service and does not declare any rate or treatment legally correct.
- Tax can be calculated on the original subtotal (default) or on the discounted subtotal. The setting affects new orders only.
- Each order keeps the tax treatment, rate, name and amount that applied to it. Historical orders and fiscal documents are not recalculated.
- PRA integration must not be described as operational without evidence of a real integration.

## Consequences

The in-product disclaimer is marked draft. Tax rates and legal rules are not invented by developers.

## Related

Plan phases 10 and 13.
