# 0001: Frontend technology stack

- **Status:** Accepted
- **Date:** 2026-12-20
- **Decider:** Project owner

## Context

DineFlow is a restaurant management system (RMS). The first phase is a **frontend-only** application that runs on realistic mock data. There is no backend, database, Docker or Redis in this phase. The stack needs to support a dashboard-style interface with forms, tables, charts, routing and server-style data fetching, so the UI can later switch from mock data to a real API with little change.

## Decision

The frontend uses the following stack.

| Technology | Purpose in DineFlow |
|---|---|
| **Vite** | Build tool and dev server. Fast startup and hot reload, plain static build output. |
| **React** | UI library. Component-based views for orders, tables, menu and reports. |
| **TypeScript** | Static typing across components, mock data and future API contracts. Catches mistakes at build time. |
| **Tailwind CSS** | Utility-first styling. Keeps styles next to markup and gives a consistent design scale without a large custom stylesheet. |
| **shadcn/ui** | Accessible, copy-in UI components (dialogs, tables, menus, inputs) built on Radix UI and Tailwind. The code lives in our repository, so we can adapt it freely. |
| **React Router** | Client-side routing between screens (dashboard, orders, kitchen, menu, reports) and route-level layouts. |
| **Zustand** | Small client-state store for UI state that is not server data, such as the current cart or order draft, selected table, filters and sidebar state. |
| **TanStack Query** | Data fetching, caching and loading and error states. In this phase it reads from a mock data layer. Later it points at a real API without rewriting components. |
| **Recharts** | Charts for sales, order volume, peak hours and similar reports. |
| **React Hook Form** | Performant form handling for order entry, menu editing and settings. |
| **Zod** | Schema validation for forms and for the shape of data coming in. Types are inferred from the schemas, so validation and TypeScript types stay in sync. |

## Scope constraints

- The application is frontend-only. All data comes from a typed mock data layer with realistic restaurant data (menu items, tables, orders, staff, sales history).
- The mock layer sits behind functions that return promises, consumed through TanStack Query. Replacing it with a real API later should not require changing the components.
- No backend, database, Docker or Redis is installed or implemented in this phase.

## Consequences

- One language (TypeScript) is used throughout, with a mainstream ecosystem and plenty of documentation.
- Server state (TanStack Query) and client state (Zustand) are kept separate on purpose, to avoid one large global store.
- shadcn/ui components are copied into the repository, so we own and maintain that code. There is no versioned component package to upgrade.
- Vite builds a purely client-side app, so there is no server-side rendering. This suits an internal, logged-in tool.
- Backend technology is a separate decision and will be recorded in its own decision record.