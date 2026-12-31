# DineFlow Master Plan

**Last updated:** 2026-12-31

The permanent description of what DineFlow is, what has been approved, and in what phases it is built.

- Current status and evidence: [PROJECT_STATUS.md](PROJECT_STATUS.md)
- Rules and the workflow for new features: [DEVELOPMENT_RULES.md](DEVELOPMENT_RULES.md)
- History: [CHANGELOG.md](CHANGELOG.md)
- Approved decisions: [decisions/README.md](decisions/README.md)

A feature listed here is not necessarily built. Only PROJECT_STATUS.md says what is done.

## 1. Product

DineFlow is a multi-tenant restaurant management SaaS. Guests order from a table by QR code; the restaurant runs orders, kitchen, staff, cash and back office in one system; the DineFlow team manages restaurants and subscriptions.

It is management software. It does not process guest card payments and is not a tax or filing service.

### Users

| User | Does |
|---|---|
| Guest | Scans the table QR, browses the menu, orders, follows the order, leaves feedback |
| Restaurant Owner | Everything in their restaurant, including staff, settings and subscription |
| Manager | Daily operations in assigned branches |
| Waiter | Takes table orders, marks orders served |
| Cashier | Opens, records and closes the cash register |
| Kitchen staff | Works the kitchen display |
| Super Admin / Primary Admin | Reviews applications, manages subscriptions, payments, packages, prices and admins |

### Restaurant workflow

1. The owner sets up branches, menu (categories, variants, add-ons), tables and QR codes, and staff.
2. A guest (by QR) or a waiter places an order for a table.
3. The order is confirmed, prepared on the kitchen display, marked ready and served. It can be cancelled according to the order rules.
4. Payment is recorded in the cash register. Full refunds are supported.
5. Stock is consumed by recipes, expenses are recorded, and reports summarise sales and estimated profit.
6. Guests leave feedback; loyalty points are earned and redeemed.

## 2. Architecture

| Part | Technology |
|---|---|
| Frontend (`dineflow-frontend`) | React 19, Vite, TypeScript, Tailwind CSS, shadcn/ui, React Router, TanStack Query, Zustand, Recharts, React Hook Form, Zod |
| Backend (`dineflow-backend`) | NestJS, TypeScript, Prisma, PostgreSQL, zod validation, WebSocket live updates |
| Documentation (`dineflow-documentation`) | This repository |

**Multi-tenancy.** A restaurant is the tenant and has branches. Tenant records carry the restaurant id, and the branch id when branch-scoped. On each request the backend checks membership, role, branch, module entitlement and subscription state.

### Frontend requirements

- Uses the backend API through same-origin `/api`; the backend decides permissions and prices.
- Hides what a user cannot use, without relying on hiding for security.
- Responsive, follows the existing design system and palette, clear loading, empty and error states.

### Backend requirements

- Authoritative for pricing, entitlements, permissions and the tax amount on each order.
- Validates all input; safe against repeated requests for orders, payments, stock and points.
- Keeps history for payments, cash, price lists, module changes and activity.

### Database and migration requirements

- PostgreSQL; schema changes only through new, additive Prisma migrations. Applied migrations are not edited. One approved exception to "additive": `20261231090000_drop_fiscal` removes the empty fiscal tables ([0008](decisions/0008-tax-and-fiscal-responsibility.md)).
- Migrations stay compatible with the running version. Historical financial data is not rewritten.
- Develop against the local database. Neon changes need explicit approval.

### Security and entitlement rules

- HttpOnly, SameSite refresh cookie and short-lived access tokens; hashed passwords; rate limits on public routes.
- Entitlements enforced on every API route, including reads ([0006](decisions/0006-trial-expiry-and-downgrade.md)).
- Tenant and branch isolation ([0009](decisions/0009-roles-and-tenant-isolation.md)).
- No secrets, environment files or database dumps in Git.

### Deployment and production rollout

Current: a temporary Vercel test deployment. Target: production on AWS. Steps before real customers, each needing approval:

1. Apply pending migrations to the production database.
2. Deploy backend and frontend.
3. Create the first Super Admin and publish the current module price list, before any trial ends.
4. Configure an email provider and final legal texts.

Details: `DEPLOYMENT.md` in the backend repository.

## 3. Accounts and access workflows

| Workflow | Steps |
|---|---|
| Signup | A visitor uses the general "Start Free Trial" button (no package) or picks Starter, Premium Complete or Premium Custom, accepts the terms and applies. The choice is stored as a preference ([0012](decisions/0012-requested-package-at-signup.md)) |
| Approval | A Super Admin approves or rejects. Approval creates the restaurant and owner and starts the 14-day Premium trial |
| Activation | The owner sets a password with a set-up link (shown to the admin until email exists) |
| Login | Email and password; each role starts on its own screen |
| Password recovery | Reset link by email; unavailable until an email provider exists |
| Trial end | 3-day grace, then restrictions; a verified payment activates the paid period |
| Super Admin | Applications, subscriptions, manual payments, suspension and restore, module assignment, pricing, feedback moderation, admin accounts |

## 4. Packages, modules and payments

Packages and prices: [0002](decisions/0002-packages-and-billing.md), [0003](decisions/0003-premium-custom-pricing.md), [0004](decisions/0004-price-changes-and-payments.md). Trial and expiry: [0006](decisions/0006-trial-expiry-and-downgrade.md). Fiscal withdrawal: [0014](decisions/0014-fiscal-module-withdrawn.md).

| Package | PKR per branch/month |
|---|---:|
| Starter | 1,999 |
| Premium Complete | 4,999 |
| Premium Custom | 1,999 + modules (3,600 for all 13, maximum 5,599) |

The 13 modules are Dashboard, Reports, Kitchen display, Waiter ordering, Staff management, Cash register, Shifts, Customer loyalty, Inventory and purchasing, Expenses, Guest feedback, Activity log and Multiple branches. Dependencies ([0005](decisions/0005-module-dependencies.md)): waiter and shifts need staff; loyalty needs cash register.

**Payment methods**

| Money | Supported |
|---|---|
| Guest pays the restaurant | Recorded in the cash register. No online or card processing |
| Restaurant pays DineFlow | Recorded manually and verified by a Super Admin |
| Expenses and supplier payments | Cash register, cash, bank, other |

**Tax.** DineFlow only displays the tax amount on restaurant bills. The Owner sets and changes the tax rate, and the amount is calculated solely to support that display. The restaurant is responsible for rate decisions, accuracy, registration, compliance, returns, filing and payments ([0008](decisions/0008-tax-and-fiscal-responsibility.md)). The Fiscal/PRA module is not sold or included in any package ([0014](decisions/0014-fiscal-module-withdrawn.md)).

## 5. Phases

The numbers below group the work for this plan. They are **not** historical phase numbers: the original briefs restarted numbering in separate series, shown in the "Historical briefs" column.

| Plan phase | Name | Historical briefs | Date (Dec 2026) | Scope type |
|---|---|---|---|---|
| 0 | Project setup and stack | Stack decision | 20 | Original |
| 1 | Restaurant web app (mock data) | Frontend Phases 1 to 12 | 20 to 22 | Original |
| 2 | Super Admin UI and design system | Frontend Phase 13; design system | 22 to 23 | Original |
| 3 | Backend foundation and security | Backend Phases 1 to 3 | 22 | Original |
| 4 | Core operations APIs | Backend Phases 4 to 8 | 22 | Original |
| 5 | Management APIs and subscriptions | Backend Phases 9 to 11 | 22 | Original |
| 6 | Integration and deployment preparation | Phases 12 and 13 | 22 to 23 | Original |
| 7 | Public site and account activation | Landing/auth Phases 1 to 3 | 23 to 25 | Original |
| 8 | Operations expansion | Unnumbered tasks | 24 to 25 | Later addition |
| 9 | Inventory, expenses, loyalty, entitlements | New series Phases 1 to 3 | 28 | Later addition |
| 10 | Tax on bills (fiscal withdrawn) | Phase 4 | 29 to 31 | Later addition |
| 11 | Premium modules and pricing | Phases 5 and 6; pricing and Dashboard updates | 30 | Later addition |
| 12 | Production readiness and rollout | None yet | | Pending |
| 13 | Live PRA integration | Follows Phase 4 prerequisites | | Not planned |
| 14 | Dashboard data gaps | Part of the Dashboard brief | 30 | Later addition |
| 15 | Hardening ideas | None | | Proposed |

Acceptance criteria below were summarised from the briefs and the delivered behaviour. They are the standard for judging changes, not new test results.

### Phase 0. Project setup and stack
Scope: three repositories and the approved frontend stack ([0001](decisions/0001-frontend-stack.md)).
Acceptance: stack recorded and repositories in place.

### Phase 1. Restaurant web app
Depends on: phase 0.

| Feature | Acceptance criteria |
|---|---|
| App shell and design system | Navigation, shared components, loading and empty states work on desktop and mobile |
| Dashboard | Shows today's sales, orders, statuses, tables and recent orders |
| Orders | List, detail and valid status changes |
| Tables and QR | Manage tables; each table has its own QR link |
| Menu | Manage categories, items, variants, add-ons and availability |
| Guest QR menu | A guest can browse, build a cart and order for the scanned table |
| Kitchen display | Orders move through preparation states |
| Staff, settings, reports, feedback | Screens for each, later connected to the backend in phase 6 |

### Phase 2. Super Admin UI and design system
Depends on: phase 1.
Features: applications (approve, reject), trial, subscriptions, manual payment verification, suspend and restore, admin accounts and permissions, platform overview; global branding.
Acceptance: Super Admin is completely separate from restaurant roles; only the Primary Admin manages admins.

### Phase 3. Backend foundation and security
Depends on: phase 0.
Features: NestJS and Prisma foundation, local PostgreSQL, authentication and sessions, tenant guard.
Acceptance: health checks pass; no access without a valid session; one restaurant cannot read or change another's data.

### Phase 4. Core operations APIs
Depends on: phase 3.
Features: restaurant and branch, menu, tables and QR, guest ordering and order management, kitchen and live updates.
Acceptance: prices and totals are computed on the server; repeated submissions do not duplicate orders; branch access is enforced.

### Phase 5. Management APIs and subscriptions
Depends on: phases 3 and 4.
Features: staff and permissions, activity log, shifts, settings, reports, feedback and moderation, Super Admin and subscriptions.
Acceptance: roles limited as in [0009](decisions/0009-roles-and-tenant-isolation.md); subscription states control access.

### Phase 6. Integration and deployment preparation
Depends on: phases 1 to 5.
Features: frontend connected to the real backend, secure sessions, security review, deployment guide.
Acceptance: the main flows work end to end without mock data.

### Phase 7. Public site and account activation
Depends on: phase 6.
Features: landing page and pricing section, signup, sign-in, terms acceptance, activation links, password recovery; public feature, pricing, contact, about and guide pages, and Terms and Privacy pages (draft text until approved).
Acceptance: an application can be submitted, approved and activated; reset responses do not reveal whether an account exists; only implemented features are advertised.

### Phase 8. Operations expansion
Depends on: phases 4 to 6.
Features: redesigned Super Admin dashboard, employee accounts (manager, waiter, cashier, kitchen), cash register, waiter ordering, shifts, QR item options, full refunds, payment safety.
Acceptance: each role sees only its work; cash entries match payments; a repeated payment request cannot charge twice.

### Phase 9. Inventory, expenses, loyalty, entitlements
Depends on: phases 4, 5 and 8 (cash register for cash expenses and loyalty).

| Feature | Acceptance criteria |
|---|---|
| Inventory, recipes, suppliers, purchases | Branch stock; consumption follows the order lifecycle once only; cancellations reverse it; insufficient stock is handled safely |
| Expenses | Cash-register expenses create one cash-out entry; reversals keep history; reports do not double count purchases; exports work |
| Customer loyalty | Reuses customer and order records; points cannot duplicate on retries |
| Starter/Premium entitlements | Starter QR ordering keeps working; Premium APIs refuse non-Premium restaurants; no data deleted |

### Phase 10. Tax on bills
Depends on: phase 8.
Features: the owner's tax rate setting, and the tax amount worked out, saved and shown on bills. The fiscal records and tax reports first built in this phase are removed ([0008](decisions/0008-tax-and-fiscal-responsibility.md), [0014](decisions/0014-fiscal-module-withdrawn.md)).
Acceptance: each order saves its tax amount and history never changes; bills show it; reports and exports show no tax figures; there is no tax report, fiscal record or PRA function.

### Phase 11. Premium modules and pricing
Depends on: phase 9 entitlements.

Also delivered: an Owner screen to add a branch, a working branch selector for owners and managers with more than one branch ([0007](decisions/0007-multi-branch-access.md)), and an Activity log page for packages without Staff management. Current state: [PROJECT_STATUS.md](PROJECT_STATUS.md).

| Feature | Acceptance criteria |
|---|---|
| Complete and Custom assignment | Dependencies applied; backend enforces; preview, warnings and history for admins; data preserved on removal |
| Module pricing and price lists | Server-side quotes match [0003](decisions/0003-premium-custom-pricing.md); paid periods keep their price |
| Package builder and signup selection | Visitor's choice (Starter, Complete, Custom including empty, or none) reaches admin review and never changes the 14-day Premium trial |
| Payment validation | Mismatched amounts need an admin's reason |
| Independent, module-aware Dashboard | Works without Reports; widgets only for entitled modules, role and branch |

### Phase 12. Production readiness and rollout (pending)
Depends on: owner approvals.
Items: production migrations and deployment; price list publication; email provider and mail transport; final Terms, Privacy and disclaimer text; AWS hosting; testing an upgrade of older data on the production PostgreSQL version.
Acceptance: the rollout steps in section 2 are done and verified on the production system.

### Phase 13. Live PRA integration (not planned)
Withdrawn by [0008](decisions/0008-tax-and-fiscal-responsibility.md), amended 2026-12-31.

### Phase 14. Dashboard data gaps
Depends on: phases 8 and 11.

| Feature | Acceptance criteria |
|---|---|
| Per-waiter activity | Attributed only from records that name the person; own activity for the waiter (on their Tables screen, their home); per-waiter lines for the owner only; branch-scoped; no amounts |
| Waiter assigned tables | The rules of [0013](decisions/0013-waiter-table-assignments.md): many tables per waiter, one waiter per table, owner and branch manager manage, display only, active until released, full history |

### Phase 15. Hardening ideas (proposed, not approved)
Search older than the latest 100 orders and activity entries; larger cancellation reports; load testing; shared live events and rate limits across server instances.

## 6. Not planned

Tax reports, tax exports, fiscal records, credit notes, PRA integration or submission, tax advice and any other tax service ([0008](decisions/0008-tax-and-fiscal-responsibility.md)); card or online guest payments; yearly billing; payroll and employee performance; **staff attendance**, including attendance widgets ([0011](decisions/0011-staff-attendance-not-planned.md)). Attendance can only be reconsidered if the project owner explicitly approves it. Staff management and shift management remain in scope. Reservations were excluded from the Super Admin scope; whether they are excluded from the whole product is **unconfirmed**.

## 7. Adding a feature

Follow the [feature workflow](DEVELOPMENT_RULES.md#workflow-for-every-new-feature). Put it in an existing phase when it fits; otherwise add the next phase number as PROPOSED.
