# 0008. Tax and fiscal responsibility

- Status: Accepted (amended 2026-12-31; final legal wording still to be supplied)
- Date: 2026-12-29 (tax treatment), 2026-12-30 (responsibility), 2026-12-31 (scope of DineFlow's tax function)
- Decider: Project owner

## Context

Restaurants carry every legal tax obligation. On 2026-12-31 the owner narrowed what DineFlow does about tax.

## Approved decision (2026-12-31)

DineFlow's tax functionality is limited to the tax on restaurant bills:

- the restaurant owner sets and changes the tax rate;
- the system works out each order's tax amount from that rate and saves it on the order;
- the customer's bill shows it;
- after a loyalty discount, the bill's tax is worked out again as the order's saved treatment says.

These are internal requirements of showing tax on a bill, not a tax service.

The restaurant is solely responsible for deciding applicable tax rates and amounts, tax registration, tax accuracy, compliance, returns, filing and payments.

DineFlow does not provide tax advice, any tax service, tax reports, tax exports, fiscal records, credit notes, PRA integration or submission.

### Public wording

**Tax Display on Bills**

> DineFlow displays the tax amount on restaurant bills. The restaurant is solely responsible for determining applicable taxes, tax registration, tax accuracy, compliance, returns, filing and payments.
>
> DineFlow does not provide tax advisory, tax filing or PRA integration services.

## Superseded wording

The following, from the earlier version of this record, no longer applies:

- "DineFlow calculates tax and prepares fiscal records."
- "DineFlow provides configurable calculations and reports."
- "PRA integration must not be described as operational without evidence of a real integration." PRA integration is now not offered at all.

## Product behaviour after the cleanup (2026-12-31)

- Kept: the owner's tax settings, the calculation and saving of each order's tax, the loyalty recalculation, and the saved tax on historical bills.
- The sales report and its exports have no tax column.
- There is no tax report or tax export.
- The restaurant's responsibility notice (draft) appears only beside the owner's tax rate setting. The public website keeps the approved public wording above.
- The fiscal screens, APIs, records code, worker and database tables are removed. The migrations that once created the tables stay in history.
- The Fiscal/PRA module is not sold or included in any package ([0014](0014-fiscal-module-withdrawn.md)).
- All of this is local: not committed or deployed, and nothing was applied to Neon or production.

## Consequences

- Public website wording describes only the display of tax on bills.
- Live PRA integration (plan phase 13) is not to be built.
- Tax rates and legal rules are not invented by developers.

## Related

Plan phases 10 and 13.
