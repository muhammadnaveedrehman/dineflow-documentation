# DineFlow Project Status

**Last updated:** 2027-01-01. Read before any task. Phases are defined in [PROJECT_MASTER_PLAN.md](PROJECT_MASTER_PLAN.md).

Compiled from implementation reports, commit history and project discussions. No tests or audit were run to write it. The 2027-01-01 update used Git in the three repositories and the results already reported for each change.

| Label | Meaning |
|---|---|
| COMPLETE | Built and verified when delivered. Do not reverify without a related change or bug |
| IMPLEMENTED | Built; verification or a real-world dependency is incomplete |
| PARTIALLY COMPLETE | Part of the approved scope is missing |
| PENDING | Approved or required, not done |
| BLOCKED | Waiting on something outside the code |
| PROPOSED | An idea, not approved |
| NOT PLANNED | Deliberately excluded or not approved |
| UNCONFIRMED | Evidence is insufficient |

## Summary

| Phase | Status |
|---|---|
| 0 to 6. Setup, web app, backend, integration | COMPLETE |
| 7. Public site and activation | PARTIALLY COMPLETE (email paused, final legal text missing; local website corrections not committed) |
| 8. Operations expansion | COMPLETE |
| 9. Inventory, expenses, loyalty, entitlements | COMPLETE |
| 10. Tax on bills | IMPLEMENTED (fiscal, tax reports and fiscal tables removed; pushed, not rolled out) |
| 11. Premium modules and pricing | IMPLEMENTED (production price list; fiscal withdrawal pushed, not rolled out) |
| 12. Production readiness and rollout | PENDING |
| 13. Live PRA integration | NOT PLANNED ([0008](decisions/0008-tax-and-fiscal-responsibility.md), amended 2026-12-31) |
| 14. Dashboard data gaps | COMPLETE, closed by the owner on 2026-12-31 (pushed: BE `fb9906d`, FE `010fa01`; not rolled out) |
| 15. Hardening ideas | PROPOSED |

## Approved scope decisions

- Starter: core QR ordering only. Advanced restaurant-management modules are Premium.
- 14-day full Premium trial.
- No reservations and no online customer payment processing.
- Tax: DineFlow only displays the Owner-configured tax amount on bills. The restaurant is solely responsible for tax registration, rates, correctness, compliance, filing and payment. DineFlow provides no tax advice or tax services, no tax reports or exports, no fiscal-record preparation and no PRA integration or submission. Fiscal/PRA functionality is out of scope.
- No email automation and no promise of password recovery by email.
- Sample contact details stay unchanged for now.
- Terms and Privacy are drafts and need owner and lawyer review.
- Custom domain purchase, domain setup and indexing work are deferred.

## Local work, not committed (2027-01-01)

Implemented on the owner's machine only: **not committed, not pushed, not deployed**. R1 to R7 are the labels of these tasks, not DW numbers.

| Ref | Implemented locally | Verified by | Browser verified |
|---|---|---|---|
| R1 | Guest QR menu uses the restaurant's saved description, logo and colours, with DineFlow defaults and a generated logo as fallback. FE `customer`; BE `tables/public-qr.service.ts`, `test/settings.test.mjs` | FE and BE typecheck; backend settings, tables and ordering tests 63/63 on a throwaway database | No |
| R2 | Settings: an `https` "Logo image link" field with preview replaces the logo upload. DineFlow does not upload or store the image | As R1 | No |
| R3 | Unsupported controls hidden: kitchen Access tab, menu Popular button and column, Active sessions tab, Transfer table button, cancellation requests panel and summary card. `/kitchen/screen` still opens by address | Typecheck | No |
| R4 | Settings Receipt tab hidden, including the receipt fields and toggles. Receipt code, backend fields and saved values are kept; tax is unchanged | Typecheck | No |
| R5 | Multi-Branch card: "Add more branches and switch between them from one account. Pricing is per branch." (no "Coming soon"). Footer icons link to the Facebook, Instagram, LinkedIn and X home pages; DineFlow has no official profiles yet | Typecheck | No |
| R6 | Pricing page: Starter, Premium Complete and Premium Custom cards; Starter and Premium comparison from the backend catalogue without module prices; Custom maximum PKR 5,599 and the Complete comparison; Billing section with a "Terms of Service (Draft)" link; the self-pointing "See pricing" link hidden | Typecheck | Yes, at 320, 390 and 1366 px: no horizontal overflow, links, no console errors. The last link label change: typecheck only |
| R7 | Design system entry hidden from the sidebar (Owner and Manager); `/design-system` still opens by address | Typecheck | No |

Reported during R3 as leftovers outside the approved list, not changed and not rechecked: the menu popular filter and "Not marked popular" text, and "open table sessions" in the Tables page description.

The Billing section promises 30 days' notice of a new price. The software sends no such notice, and how it is given is not decided.

## Remaining-work register (authoritative)

Baseline set by the owner on 2026-12-31. This is the only list of remaining work; do not start another status file.

**Every session:** read this register, the [rules](DEVELOPMENT_RULES.md) and related [decisions](decisions/README.md), and check Git before starting. Work only on an explicitly authorised task. Do not ask the owner to repeat a recorded decision, and do not add rejected or unapproved features. A partly done task stays open with what is left written down. When a task is finished, record the date, commit and evidence, move it to the history below, keep the other entries, and report the whole register.

| ID | Task | Status | Completed | Commit |
|---|---|---|---|---|
| DW-01 | Documentation update | Pending approval | | |
| DW-02 | Activity Log Custom dependency | COMPLETE, pushed; not rolled out | 2026-12-31 | FE `9fb600a` |
| DW-03 | Owner-facing Add Branch screen (adding only) | COMPLETE, pushed; not rolled out | 2026-12-31 | FE `b6ab559` |
| DW-04 | Public website Batch B, owner decisions | PARTIALLY COMPLETE (local, not committed); the rest waits for the owner | | |
| DW-05 | Public website Batch C, Terms and Privacy | Lawyer and owner review pending | | |
| DW-06 | Production price list | Pending approval | | |
| DW-07 | Public pages | COMPLETE, pushed; not rolled out. `/contact` shows SAMPLE details and legal text is a draft. Later corrections (R5, R6) are local, not committed | 2026-12-31 | FE `dc4a1d0` |

**DW-01. Documentation update.** Keep the documentation matching Git and source evidence.
- Depends on: nothing. Approval: commit and push.
- Evidence so far: status checked against the three repositories and this register added, 2026-12-31 (`f60f4c9`).

**DW-04. Public website Batch B.** Needs owner answers; nothing is to be invented.
- Decided and done locally (R5, R6): temporary social links, Multi-Branch wording, pricing presentation. Decided: sample contact details stay for now; activation links are shared manually; domain and indexing are deferred.
- Still open: real contact details and legal business name (later); official social profiles; domain and website indexing; the "Most Popular" badge and marketing copy. Email automation stays paused.
- Approval: the answers, then implementation, commit and push. The earlier PRA label question is closed by [0008](decisions/0008-tax-and-fiscal-responsibility.md).

**DW-05. Public website Batch C.** Final Terms and Conditions and Privacy Policy.
- Depends on: owner input and lawyer review. Approval: the final text before publishing; no claim of legal compliance without it. Frontend and backend change together.
- Evidence: drafts in `legal-drafts/` (outside the repositories), updated on 2026-12-31 to remove fiscal and tax report wording, with topics checked against the four reviewed websites. `/terms` and `/privacy` show this text **marked as a draft** (FE `dc4a1d0`); the version label is still `draft-1`. Open owner decisions: refunds and cancellation, liability limit, retention after closure, breach notice, legal identity, courts, hosting countries. When the final text is approved, set a new terms version in frontend and backend.
- Read-only review (2027-01-01): missing are third-party services and external image links, and a privacy contact; the gaps in refunds, liability, retention, notices and courts remain. The saved competitor research does not record legal topics clause by clause, so a topic-by-topic comparison of the four sites is **Needs verification**. Nothing in the legal text was changed.

**DW-06. Production price list.** Publish before the first trials end ([0004](decisions/0004-price-changes-and-payments.md)). Separate from public marketing prices.
- Depends on: production running the current code (13 modules), so O-2. Approval: explicit, for any production data.

**DW-07. Public pages** (from the four-site website review).
- Scope (owner, 2026-12-31): the home page sections stay; then also a Contact page with sample data, and the other pending pages.
- Done and pushed (FE `dc4a1d0`): `/features`, six `/features/...` pages, `/pricing` (module prices from the backend; removed from this page in the local R6 work), `/about`, `/contact`, and footer and home page links. Evidence: build; unit tests 24/24 (before the later pages); browser checks at 390 and 1366 px.
- **Before release:** replace the sample contact details in `FE landing/contact-details.ts` (email, phone, business name, address, hours) and set `isSample` to false. `/contact` shows four cards (email, phone, address, hours) and says they are samples; the owner keeps them for now.
- Also pushed: `/guides` with five guides (dated 2026-12-31, author DineFlow), and draft `/terms` and `/privacy` (DW-05).
- `/faq` and `/how-it-works` stay as home sections.

### Open items outside the six-task baseline

Recorded so they are not lost. They have no DW number unless the owner adds one.

| Ref | Item | Status |
|---|---|---|
| O-2 | Production rollout: Neon migrations, deployment | Not authorised |
| O-3 | Email provider and delivery | Paused. Mailjet: SMTP authentication succeeded, but sending on the account is suspended (support ticket submitted). Password-reset email code is local, not committed; no real email has been received |
| O-4 | AWS hosting | Not started |
| O-5 | Load test and hardening ideas | Proposed, not approved |

### Completion history (do not reopen)

| Work | Completed | Commits | Evidence and reference |
|---|---|---|---|
| Competitor website research (four sites) | Done; no commit | Outside the repositories | `research/dineflow-public-website-research.md` |
| Public website Batch A | 2026-12-31 | FE `e5da949`; DOC `02ab7d5` | Phase 7 |
| Phase 14: per-waiter activity, assigned tables | 2026-12-31 | BE `fb9906d`; FE `010fa01`; DOC `02d7587` | Phases 12 to 15 section, [0013](decisions/0013-waiter-table-assignments.md) |
| DW-02: Activity log page without Staff management | 2026-12-31 | FE `9fb600a` | Build; unit tests 24/24; stubbed browser check of Custom, Complete and no `activity`. Not checked at mobile width. Also checked against the real backend on a throwaway database, 2026-12-31. [0005](decisions/0005-module-dependencies.md) |
| DW-03: Owner Branches page with Add branch | 2026-12-31 | FE `b6ab559` | Build; stubbed browser check at 390 and 1366 px. Also checked against the real backend on a throwaway database, 2026-12-31. [0007](decisions/0007-multi-branch-access.md), [0004](decisions/0004-price-changes-and-payments.md) |
| Working branch selector (was O-6) | 2026-12-31 | FE `2c0e191` | Build; stubbed browser check at 390 and 1366 px. Also checked against the real backend on a throwaway database, 2026-12-31. [0007](decisions/0007-multi-branch-access.md) |
| Explicit Starter selection | Pushed | BE `8b1f64a`; FE `06ecfaa` | Phase 11, [0012](decisions/0012-requested-package-at-signup.md) |
| Public label corrections ("Compare plans") and How it works below Pricing | Pushed | FE `4a942d2`, `cc5143e` | Not rolled out |
| PostgreSQL 18.7 upgrade test | 2026-12-31 | DOC `934fc2c` | Phases 12 to 15 section |
| Tax and fiscal scope decisions and cleanup (was O-1) | 2026-12-31, pushed; not rolled out | BE `5cdbeb1`, FE `3235892`; DOC `e92e951`, `e7ec549` | Phase 10, [0008](decisions/0008-tax-and-fiscal-responsibility.md), [0014](decisions/0014-fiscal-module-withdrawn.md) |

## Git, database and production (applies to all phases)

| Repository | Latest commit on `main` | Note |
|---|---|---|
| `dineflow-backend` | `5cdbeb1` | Pushed. Uncommitted (16 entries on 2027-01-01): the paused email/SMTP work and the R1 branding change |
| `dineflow-frontend` | `4a942d2` | Pushed. Uncommitted (2027-01-01): 25 modified files (R1 to R7 work and the [protected files](DEVELOPMENT_RULES.md#protected-files) `.env.example`, `src/features/customer/customer-layout.tsx`, `src/features/customer/utils/hours.ts`, `src/vite-env.d.ts`) and the untracked `.claude/` folder |
| `dineflow-documentation` | `7ba099f` | Pushed. Uncommitted: this file and `CHANGELOG.md` |

- **Local database:** all 26 migrations applied (the last is `20261231090000_drop_fiscal`, `5cdbeb1`); `20261230180000_requested_starter` (`8b1f64a`) and `20261230200000_table_assignments` (`fb9906d`) are committed. None of these three is known to be on Neon; `20261231090000_drop_fiscal` has been applied to the local database only.
- **Neon:** not inspected. Migrations from `20261224090000_employee_roles` onward are presumably not applied. It holds test data only, per the owner (2026-12-28).
- **Production:** not rolled out. A temporary Vercel test deployment exists; on 2026-12-29 its backend still ran code from before 2026-12-25. Ignored Build Step is set on both projects, so pushes are not expected to deploy. State after the latest pushes is **UNCONFIRMED**.

Code references: `BE` is `dineflow-backend/src/`, `FE` is `dineflow-frontend/src/features/`.

## Phases 0 to 2: setup and frontend (COMPLETE)

| Feature | Code | Recorded evidence |
|---|---|---|
| Stack decision | [0001](decisions/0001-frontend-stack.md) | Documentation commit `cf63717` |
| Shell, design system | FE `design-system` | Production build passed |
| Dashboard | FE `dashboard` | Browser checks 34/34 |
| Tables and QR | FE `tables` | 67/67 |
| Menu | FE `menu` | 88/88 |
| Guest QR menu | FE `customer` | 121/121 |
| Orders, kitchen, staff, settings, reports, feedback, Super Admin UI | FE `orders`, `kitchen`, `staff`, `settings`, `reports`, `feedback`, `admin` | Delivered and later verified through integration (phase 6); separate figures not recorded here |

Commits: `a1c9d50` to `1d8e72c`. The original mock-data versions were replaced by real API calls in phase 6.

## Phases 3 to 6: backend and integration (COMPLETE)

Backend suite totals grew with each phase; each figure is the whole suite at that time.

| Feature | Code | Recorded evidence | Commit |
|---|---|---|---|
| Foundation, database | BE `config`, `prisma`, `health` | Health check | `9299e80`, `af372d5` |
| Authentication, tenancy | BE `auth`, `tenancy` | 21/21 | `daf30c0`, `d2e4060` |
| Restaurant and branch | BE `restaurants`, `branches` | 36/36 | `5049dc2` |
| Menu | BE `menu` | 57/57 | `5824b7a` |
| Tables and QR | BE `tables` | 76/76 | `9706c98` |
| Ordering | BE `ordering` | 107/107 | `f846acb` |
| Kitchen, live updates | BE `kitchen`, `live` | 134/134 | `920bfbe` |
| Staff, activity | BE `staff`, `activity`, `shifts` | 170/170 | `73fc158` |
| Settings, reports, feedback | BE `settings`, `reports`, `feedback` | 214/214 | `8d6b29b`, `4569a81` |
| Super Admin, subscriptions | BE `admin`, `subscriptions`, `applications` | 254/254 | `3145ef7` |
| Frontend integration | FE all; `c48577a`, `1b1b396` | 91/91 | |

Migrations: `20261222070546_init` to `20261223100000_super_admin_subscriptions`.

Limitations: activity-log and order search cover the latest 100 entries (recorded at integration, not rechecked); cancellations report capped at 1,000.

## Phase 7: public site and activation (PARTIALLY COMPLETE)

| Feature | Status | Notes |
|---|---|---|
| Landing page, signup, sign-in, legal acceptance | COMPLETE | FE `landing`, `register`, `auth` |
| Activation links | COMPLETE | Link is shown to the admin |
| Password reset | IMPLEMENTED | Reports "not available" until SMTP is configured. No recovery by email is promised |
| Email delivery | PARTIALLY COMPLETE | Paused: Mailjet sending is suspended. SMTP through Nodemailer, password reset only (BE `mail`, local, not committed; the code's default host is still `smtp.gmail.com`). Tested against a fake SMTP server (2026-12-31). Activation links stay manual; price notices are not sent. Not tried on Vercel |
| Final Terms and Privacy text | PENDING | `/terms` and `/privacy` show draft text, version `draft-1`, not approved. Needs owner input and lawyer review |
| Public website corrections, Batch A | COMPLETE | FE `landing`, `auth`, `index.html`, `public/robots.txt`. Commit `e5da949`, pushed; not rolled out |
| Contact details and legal business identity | PENDING | `/contact` exists with sample details, kept for now by the owner. Legal business identity needs owner input |
| Domain | PENDING | Deferred by the owner, with indexing work |
| Approval-link delivery method | IMPLEMENTED | Shared manually by the Super Admin; the link is valid for 7 days |
| Public tax wording | IMPLEMENTED | Owner decision [0008](decisions/0008-tax-and-fiscal-responsibility.md): DineFlow only displays the tax amount on bills. Landing page and package builder corrected locally (2026-12-31); sign-up needs no wording change now that the module is gone. Pushed (`3235892`), not deployed |
| Fiscal module withdrawn from sale | IMPLEMENTED | Owner decision [0014](decisions/0014-fiscal-module-withdrawn.md), see phase 11. Pushed, not rolled out |
| Production price list publication | PENDING | Owner approval, see phases 11 and 12 |

Commits: `bc13c04`, `e6ba5bf`, `888714f`, `ab4e1d1`, `8c1e504`. Migration: `20261223140000_password_reset_terms`. Evidence: backend 289/289 and browser 15/15 (2026-12-23).

Batch A (2026-12-31, commit `e5da949`, nine frontend files): corrected navigation and section links (including direct links such as `#pricing`); feature descriptions and package labels checked against the product; removed the Point of Sale card and the outdated "coming soon" wording for inventory and expenses; removed the standalone Activity Log card before commit (it was added earlier in the batch; Activity log stays in the Premium Complete list); Multi-Branch stays "Coming soon"; the expiry FAQ explains the read-only sections; the application and owner set-up steps are explained without naming a delivery method; empty contact and social placeholders removed; page titles, description and social text metadata added; `robots.txt` disallows private paths.

Batch A evidence: typecheck and production build pass. Browser checks at 390, 768 and 1366 px: first run 46 passed and 1 failed (header wrapping at 768 px); after the header correction the targeted width checks passed (390, 768, 1023, 1024 and 1366 px), and the other 46 were not rerun. After removing the Activity Log card, checks at 390, 768 and 1366 px passed. The application success message was checked with the request answered by a stub, so no data was written. Not checked: dark mode and the security headers on a deployment.

Not changed by Batch A: the "Most Popular" label on Premium Complete, the package builder's content, prices and legal placeholders. The Multi-Branch "Coming soon" wording was replaced later in local work (R5).

## Phase 8: operations expansion (COMPLETE)

| Feature | Code |
|---|---|
| Super Admin dashboard redesign | BE `admin`; FE `platform`, `admin` |
| Employee roles, cash register, waiter ordering, shifts | BE `staff`, `cash`, `shifts`; FE `staff`, `register`, `service`, `shifts` |
| QR item options, full refunds, payment idempotency | BE `ordering`, `cash` |

Commits: backend `c8d5c6b`, `83f3b1a`; frontend `f20a641`, `38c4b25`, `1613921`. Migrations: `20261224090000` to `20261226090000_qr_options_refunds`. Evidence: backend 339/339 and browser end-to-end 65/65 (2026-12-25).

## Phase 9: inventory, expenses, loyalty, entitlements (COMPLETE)

| Feature | Code | Migration | Commits (BE; FE) | Evidence |
|---|---|---|---|---|
| Inventory, recipes, suppliers, purchases | `inventory` | `20261228090000_inventory_purchasing` | `9b180cf`; `e384c72` | 359/359 |
| Expenses | `expenses` | `20261228150000_expense_management` | `d11921b`; `fff4730` | 366/366, frontend 9/9, browser 15/15 |
| Loyalty and entitlements | `loyalty` | `20261229090000_customer_loyalty` | `736f167`; `71b90e4` | 388/388, loyalty 12/12 |

## Phase 10: tax on bills (IMPLEMENTED)

| Feature | Status | Notes |
|---|---|---|
| Tax settings and the tax amount on bills | COMPLETE | BE `settings`, `ordering`, `loyalty`; FE `settings`, `orders`, `tables`, `customer` |
| Responsibility notice beside the tax rate setting | IMPLEMENTED | Wording is draft |
| Tax figures in the sales report and exports | NOT PLANNED | Removed locally 2026-12-31 |
| Tax report and exports | NOT PLANNED | Removed locally 2026-12-31 |
| Fiscal records, screens, APIs, worker | NOT PLANNED | Removed locally 2026-12-31 |

Originally delivered: backend `c21f8d4`; frontend `685bb17`; migrations `20261229150000_fiscal_invoicing`, `20261229180000_tax_treatment` (evidence then: fiscal 9/9, frontend browser 42/42, manual check 2026-12-30).

Cleanup (2026-12-31, [0008](decisions/0008-tax-and-fiscal-responsibility.md)): pushed in BE `5cdbeb1`, FE `3235892`; not deployed. Removed the fiscal code, the tax report and its exports, the sales report's tax column, and the six fiscal tables with their triggers, functions and types (migration `20261231090000_drop_fiscal`, applied to the local database; it stops without changing anything if a fiscal table holds a row). Order tax data is unchanged. Super Admin price history shows no fiscal line; the stored price lists keep it.

Evidence (focused tests only): on disposable databases the upgrade with empty tables succeeded with no schema drift, and refused to run with a row present; `tax` 4/4, `reports` 14/14, `api-sweep` 11/11, `loyalty` 12/12, `settings` 13/13, `modules` 20/20, `qr-refunds` 11/11; `pricing` 26/26 and `management` 15/15 from the earlier cleanup step; frontend unit 24/24, typecheck and build; browser checks of the sales report, tax setting and notice, a historical bill, price history and package builder (first run 7/8: the sales table is not drawn for a period without sales; its check passed on a 30-day range). The tax rate was set and changed in the API tests, not in the browser. The full backend suite was not run.

Release notes: ship frontend and backend together. Once this migration is applied, backend code that still has fiscal functions fails on refunds and payment reversals, so do not roll back past this change. Neon was not inspected.

## Phase 11: Premium modules and pricing

| Feature | Status | Notes |
|---|---|---|
| Complete/Custom assignment and enforcement | COMPLETE | BE `subscriptions`, `tenancy`; FE `admin` |
| Pricing, price lists, payment validation, builder | COMPLETE | List published locally only |
| Requested package mode, empty Custom | COMPLETE | BE `applications`; FE `register`, `admin` |
| Explicit Starter selection ([0012](decisions/0012-requested-package-at-signup.md)) | COMPLETE | FE `landing`, `auth`, `admin`; BE `applications`. Pushed: BE `8b1f64a`, FE `06ecfaa`; not rolled out |
| Independent Dashboard | COMPLETE | |
| Module-aware Dashboard widgets | COMPLETE | Delivered widgets checked with stubbed data on screen and real backend access rules; waiter additions are in phase 14 |
| Production price list | PENDING | Before trials end |

Commits: backend `f975b02`, `12b849a`, `daed652`; frontend `c0254b2`, `46a5078`, `536d9c9`. Migrations: `20261230100000_module_assignments`, `20261230120000_pricing`, `20261230140000_requested_modules`, `20261230160000_requested_mode`.

Evidence: full backend 427/427 after module assignment (before pricing). Latest focused: `modules` 20/20, `pricing` 26/26, `trial-pricing` 6/6, `packages` 10/10, `saas` 24/24; frontend unit 24/24 (Phase 6) and `modules.test.ts` 11/11; typecheck and build pass; `requested_mode` compatibility, admin review/approval in a real browser and branch isolation probes passed (2026-12-30). The full suites have not been run since the Custom pricing and Dashboard changes.

Explicit Starter evidence (2026-12-30): `requested-package` 5/5, `trial-pricing` 6/6, `pricing` 26/26, `saas` 24/24, `pending-applications` 5/5 on disposable databases; migration on existing null/Complete/Custom rows left them unchanged; frontend typecheck and build pass; real browser flow from the four signup entries to admin review and a Starter approval.

Fiscal withdrawal (2026-12-31, [0014](decisions/0014-fiscal-module-withdrawn.md)): 13 modules, 3,600 together, Custom maximum 5,599, Complete unchanged at 4,999. BE `subscriptions`; FE `admin`, `landing`. Committed and pushed on 2026-12-31 (BE `5cdbeb1`, FE `3235892`); not deployed, and Neon not changed. This step needed no migration or database write. Before the change the local database held no fiscal assignment, application, profile, record or price snapshot; Neon was not inspected. Evidence: on disposable databases `pricing` 26/26, `trial-pricing` 6/6, `modules` 20/20, `fiscal` 13/13, `api-sweep` 11/11, `requested-package` 5/5; frontend unit 32/32 and typecheck; browser checks of the package builder, sign-up and Super Admin pricing 10/10. The full backend suite was not run.

The remaining fiscal code and the fiscal tables were removed later the same day, see phase 10; the changes and test figures in the paragraph above are from before that.

Known limitations (found by reading the code on 2026-12-31, not run in a browser). Each needs a separate owner-approved task; approved dependencies ([0005](decisions/0005-module-dependencies.md)), prices and entitlements are unchanged.

- **Multi-Branch:** an owner can add a branch (DW-03) and owners and managers with more than one branch can switch the working branch (FE `2c0e191`). The public card wording is corrected locally (R5), not committed. The interface cannot rename, deactivate or reactivate a branch.
- **Activity log in Premium Custom:** resolved 2026-12-31 (FE `9fb600a`): without Staff management the Owner has a separate Activity log page.

Waiter activity (2026-12-30): read from order status history, for today in the restaurant's time zone. A waiter sees their own on their Tables screen; the owner also sees one line per waiter on the Dashboard; a manager sees no other person's activity. Evidence: `waiter-activity` 4/4, `roles` 19/19, `api-sweep` 11/11 on disposable databases; typecheck and build pass; both screens checked in a real browser on desktop and mobile. Only order actions are recorded: other table service leaves no trace and is not shown.

Assigned tables evidence (2026-12-30): `table-assignments` 8/8 (including simultaneous requests, roles, branch and restaurant isolation, order taking unaffected), `waiter-activity` 4/4, `api-sweep` 11/11 on disposable databases; typecheck and build pass; assign, reassign, release, history and two waiters' screens checked in a real browser on desktop and mobile. The waiter list refreshes every 30 seconds, not instantly. Multiple branches (2026-12-31, real browser, throwaway two-branch data, 23/23 checks): the owner's selector lists both branches; tables, eligible waiters, assignments and history stay with their branch; a manager of one branch gets no selector, sees only that branch even when the other is forced in browser storage, and is refused (403, or 404 through their own branch) on direct requests for the other.

Numeric table order (2026-12-31): Waiter assignments, "Assigned to you", the waiter's table grid (and menu table picker) and the owner's Tables page sort numbers as numbers (2 before 10); disabled tables stay last on the owner's page. Frontend only. Browser checks: 9/9 for the assignment lists, then 11/11 for the grid and the Tables page (order, disable/enable, QR, table selection, branch filtering); sorting cases 4/4; typecheck and build pass.

Table numbers: the owner supports whole numbers 1 to 999 only (2026-12-31); custom alphanumeric table names are not approved. The Add/Edit form enforces this. The API still accepts 1 to 20 letters, numbers, spaces, hyphens or underscores, and the owner's Tables page would show such a name by its digits only (`T2` or `VIP` as "Table 0"). Such names can only be created outside the form; no change is approved.

Phase 14 closed by the owner on 2026-12-31: per-waiter activity and assigned tables are complete. Staff attendance is not part of it ([0011](decisions/0011-staff-attendance-not-planned.md)).

Limitations:
- The branch comparison is hidden without Multi-Branch in the interface only ([0007](decisions/0007-multi-branch-access.md)).
- Admin review does not show the Premium Complete price.
- An empty selection on an application made before 2026-12-30 may have come from the general button or the Starter card; admin review shows it as a 14-day full Premium trial.
- Before deploying: `20261230180000_requested_starter` must be applied. Code older than this change cannot read a `STARTER` application, so do not roll the backend back once one exists.
- Some source comments still say "Basic trial"; behaviour is a Premium trial.

## Phases 12 to 15: not done

| Item | Status | Needed |
|---|---|---|
| Neon migrations and production deployment | PENDING | Owner approval |
| Production price list | PENDING | Publish after deployment, before trials end; otherwise first Custom payments are blocked and cannot be backdated |
| Email provider | PARTIALLY COMPLETE | Paused: Mailjet sending is suspended; code is local, not committed |
| Legal and disclaimer wording | PENDING | Text from the business owner |
| AWS hosting | PENDING | Not started |
| Upgrade test with older data on PostgreSQL 18.7 | COMPLETE | Run locally on 2026-12-31, see below. Does not complete phase 12 |
| Load test | PROPOSED | Other tests use PostgreSQL 17 |
| PRA submission, receipt number and QR | NOT PLANNED | [0008](decisions/0008-tax-and-fiscal-responsibility.md), amended 2026-12-31 |
| Per-waiter activity | COMPLETE | Pushed. BE `ordering` (`staff-orders/activity`); FE `service`, `dashboard`. No migration |
| Waiter assigned tables ([0013](decisions/0013-waiter-table-assignments.md)) | COMPLETE | Pushed. BE `table-assignments`; FE `tables` (Waiter assignments tab), `service` (Assigned to you). Migration `20261230200000_table_assignments`, applied locally only |
| Hardening ideas | PROPOSED | See master plan phase 15 |
| Online guest payments, yearly billing, payroll | NOT PLANNED | |
| Staff attendance, including Dashboard widgets | NOT PLANNED | [0011](decisions/0011-staff-attendance-not-planned.md); only if the owner explicitly approves it later |
| Reservations | NOT PLANNED | Out of scope (owner) |

PostgreSQL 18.7 upgrade test (2026-12-31): a temporary local server with the official Windows binaries, synthetic data only. Baseline: the 10 migrations up to `20261223140000_password_reset_terms`, matching the schema committed with it (`e6ba5bf`). 29 tables, 274 rows (seven restaurants: Starter paid, Premium paid with two branches, trial, expired, in grace, older yearly, no subscription record). The other 15 migrations applied with `prisma migrate deploy` without errors (25 in total).

Results: no drift from `schema.prisma` (`d893998`) and a schema dump identical to a freshly migrated database; every baseline column of every row unchanged; no module assignment, price list or price snapshot created; historical orders default to unpaid, no discount, tax on the original subtotal; `STARTER` accepted on applications and refused on module assignments. The current backend on the upgraded data gave Premium Complete to paid, trial, grace, yearly and no-record Premium restaurants, Starter only to the Starter and expired ones, and served the historical orders; subscriptions, payments and orders were unchanged afterwards. A first verification run reported 7 failures because the test script expected 14 Premium features instead of 19 (5 Starter plus 14 modules); after correcting the script, the whole upgrade was rerun on a new database with no failures.

Limits: the baseline is what Neon is presumed to hold, Neon itself was not inspected; small data volume, so nothing is known about migration duration or locks; Windows server, not Neon's Linux; the baseline has no price snapshot or cash register tables, so only payment amounts stand for historical prices and the paid-order backfill of `20261225090000` had no rows to act on; guest QR ordering for expired restaurants and older code against the new schema were not tested.

## Serverless test hosting limitations

Live events are per instance, sockets reconnect every 300 seconds, and sign-in rate limits are much weaker. Use test data only.
