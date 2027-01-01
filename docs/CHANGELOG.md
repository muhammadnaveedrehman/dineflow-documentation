# DineFlow Changelog

Newest first. Dates and commits are recorded only where confirmed. `BE` = backend, `FE` = frontend, `DOC` = documentation.

## 2027-01-01
- Email: Mailjet SMTP authentication succeeded, but sending on the account is suspended. Email/SMTP work is paused, local and not committed. Activation links are still shared manually. No automated email delivery or password recovery by email is promised.
- Local frontend work (R1 to R7), not committed or deployed: guest QR branding; logo image link field; unsupported controls and the Design system sidebar entry hidden; Receipt settings tab hidden; Multi-Branch marketing wording; footer social links to the platforms' home pages; pricing page updates. Verification differs by item and not everything was checked in a browser; see [PROJECT_STATUS.md](PROJECT_STATUS.md).
- Related backend change for R1, not committed or deployed: the public QR API returns the restaurant's branding.
- Owner decisions: reservations are out of scope; the sample contact details stay for now; custom domain and indexing work are deferred.
- Pricing comparison labels committed and pushed earlier, separate from the work above: FE `4a942d2` ("Compare plans" no longer mentions module prices). Not rolled out.

## 2026-12-31
- Email built in the backend, local and not committed: Gmail SMTP with Nodemailer for password reset only; activation links stay manual and no new automatic email. Focused mail, account, sign-in, session and pricing tests passed on throwaway databases; smtp.gmail.com reached and a wrong password rejected. No real email sent; not tried on Vercel; no deployment.
- Home page: the How it works section now follows Pricing (FE `cc5143e`). Not rolled out.
- DW-07 pushed (FE `dc4a1d0`): `/features` and six feature pages, `/pricing`, `/about`, `/contact` (sample details), `/guides` with five guides, and draft `/terms` and `/privacy`. No backend change. Contact details and legal text must be completed before release. Not rolled out.
- Activity log page, Add branch and the branch selector checked against the real backend on a throwaway database (Premium Custom owner): sign-in entry listed, duplicate code refused, branch added, branch switched and Tables opened. No code change.
- Working branch selector pushed (FE `2c0e191`): owners and managers with more than one branch can switch branches from the header. No backend change. Not rolled out.
- DW-03 pushed (FE `b6ab559`): Owner-only Branches page with Add branch. No backend, price or entitlement change. Switching the working branch is still not possible. Not rolled out.
- DW-02 pushed (FE `9fb600a`): Owner-only Activity log page for packages with Activity log but without Staff management. Premium Complete unchanged; no backend change. Not rolled out.
- Tax and fiscal cleanup committed and pushed: BE `5cdbeb1`, FE `3235892`. Earlier "local only" notes below describe the state before this. No manual deployment; no Neon or production access.
- Final tax cleanup ([0008](decisions/0008-tax-and-fiscal-responsibility.md)): sales report and exports no longer show a tax column; the responsibility notice appears only beside the tax rate setting; migration `20261231090000_drop_fiscal` removes the six unused fiscal tables (applied locally only). Tax rate setting, bill tax and saved order figures unchanged. Local only (BE, FE), not committed or deployed.
- Fiscal and tax-service cleanup ([0008](decisions/0008-tax-and-fiscal-responsibility.md)): removed the fiscal screens, APIs, records code, credit notes, worker, Dashboard widget, and the tax report with its exports. The tax settings and the tax amount on bills are unchanged. Database tables kept, unused; no migration or database write (superseded by the final tax cleanup above, which removes them). Local only (BE, FE), not committed or deployed.
- Fiscal/PRA module withdrawn from sale ([decision 0014](decisions/0014-fiscal-module-withdrawn.md)): removed from Premium Custom and Premium Complete; 13 modules totalling 3,600, Custom maximum 5,599; Complete unchanged at 4,999. Published price lists and records kept; earlier fiscal records stay readable (superseded by the cleanup above, which removes the fiscal records code). No migration or database write at this step. Local only (BE, FE), not committed or deployed.
- Owner decision ([0008](decisions/0008-tax-and-fiscal-responsibility.md) amended): DineFlow only displays the tax amount on restaurant bills and offers no tax or PRA service; live PRA integration (phase 13) is not planned. Public website wording corrected locally (FE, not committed). No calculation, backend, price or entitlement change.
- Public website corrections (Batch A) committed and pushed: FE `e5da949`. Navigation and section links, verified feature descriptions and package labels, removal of the Point of Sale card and outdated "coming soon" wording, removal, before commit, of the standalone Activity Log card added earlier in the batch (Activity log stays listed under Premium Complete), expiry and application explanations, empty contact and social placeholders removed, page titles, description metadata and `robots.txt`. Typecheck, build and focused browser checks passed. No manual deployment.
- Known limitations recorded, no code or rule change: there is no Owner-facing "Add branch" screen; a Premium Custom package with Activity log but without Staff management has no complete Activity log screen.
- Phase 12, upgrade test on PostgreSQL 18.7 passed locally: 10 baseline migrations with synthetic data, then the other 15; data unchanged, schema identical to a fresh database. No Neon or production access, no code change. Phase 12 remains pending.
- Explicit Starter selection committed and pushed: BE `8b1f64a`, FE `06ecfaa`. No manual deployment or production migration.
- Phase 14 committed and pushed: BE `fb9906d`, FE `010fa01`. No manual deployment or production migration.
- Phase 14 (Dashboard data gaps) closed by the owner. Supported table numbers are 1 to 999; alphanumeric table names are not approved.
- Waiter table assignments checked in a browser across two branches (owner and manager). No code change.
- Fixed table order in Waiter assignments and in a waiter's "Assigned to you" list: numbers now sort as numbers (2 before 10), not as text. Frontend only.
- Same numeric order for the waiter's all-tables grid and the owner's Tables page (disabled tables still last there). Frontend only.

## 2026-12-30
- Waiter table assignments ([decision 0013](decisions/0013-waiter-table-assignments.md)): management tab, waiter section, history. Migration `20261230200000_table_assignments`, applied locally only. Committed 2026-12-31.
- Per-waiter activity on the waiter Tables screen and the owner Dashboard. No migration. Committed 2026-12-31. At this point, waiter assigned tables were not built: assignment rules are needed.
- Explicit Starter selection is stored at signup and shown in admin review; an application naming no package shows as a 14-day full Premium trial ([decision 0012](decisions/0012-requested-package-at-signup.md)). Trial and pricing unchanged. Migration `20261230180000_requested_starter`, applied locally only. Committed 2026-12-31.
- Scope clarification: staff attendance is not planned ([decision 0011](decisions/0011-staff-attendance-not-planned.md)). Staff management and shifts are unchanged.
- Documentation: project status, development rules, decision records, master plan and this changelog written; outdated READMEs corrected.
- Premium Custom changed to 1,999 base plus modules; all 14 modules 4,000 (was 5,999 with no base). Dashboard made independent of Reports, with module-aware widgets. Requested package mode saved. BE `daed652`, FE `536d9c9`.
- Module pricing, price lists, payment validation, package builder, signup selection, trial-expiry pricing rule. BE `12b849a`, FE `46a5078`.
- Premium Complete and Premium Custom module assignments. BE `f975b02`, FE `c0254b2`.
- Fiscal and tax work of the previous day verified and pushed. BE `c21f8d4`, FE `685bb17`.

## 2026-12-29
- Tax treatment options (original or discounted subtotal), tax reporting fixes, disclaimer, fiscal (PRA) foundation. No PRA submission.

## 2026-12-28
- Inventory, recipes, suppliers, purchases. BE `9b180cf`, FE `e384c72`.
- Expense management. BE `d11921b`, FE `fff4730`.
- Customer loyalty and Starter/Premium entitlements (committed 2026-12-29, BE `736f167`, FE `71b90e4`).
- Landing pricing set: Starter 1,999, second tier 4,999 (then named "Growth"). FE `8c1e504`.

## 2026-12-25
- Payment idempotency, QR item options, refunds; end-to-end browser testing; landing animations. FE `ab4e1d1`.
- Vercel Ignored Build Step set.
- Employee roles, cash register and waiter ordering delivered. BE `83f3b1a`, FE `1613921`.

## 2026-12-24
- Super Admin dashboard redesign and demo data. BE `c8d5c6b`, FE `f20a641`, `38c4b25`.

## 2026-12-23
- Design system and branding; landing page, signup and sign-in; account activation and password recovery; temporary Vercel test deployment prepared. BE `e6ba5bf`, `888714f`, `f412c01`; FE `bc13c04`, `273c5db`, `bc55d41`.

## 2026-12-22
- Restaurant web app features completed, including settings, reports, feedback and Super Admin UI.
- Backend built from foundation to Super Admin and subscriptions; frontend integrated; security hardening. BE `9299e80` to `d2e4060`.
- 14-day trial and 3-day grace behaviour established.

## 2026-12-21
- Guest QR interface fixes, kitchen display, staff management. FE `91edcbe`, `5151ad8`, `c37999f`.

## 2026-12-20
- Project started; frontend stack approved ([decision 0001](decisions/0001-frontend-stack.md)). DOC `04aa1aa` (initial), `cf63717`. BE initial `7012396`; FE initial `a1c9d50`.
- Foundation, design system, dashboard, orders, tables and QR, menu, guest ordering. FE `f8fe392` to `975e49c`.

## Unknown
- Dates and history of package prices before 2026-12-28.
- Whether the test deployment changed after the pushes of 2026-12-29 and 2026-12-30.
