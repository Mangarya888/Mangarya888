# Hi, I'm Komang Arya Wiguna

**Information Systems Student · Bali, Indonesia**

I build reliable, multi-tenant web applications with a focus on **database-first security**, **clean editorial interfaces**, and **practical operational workflows** that solve messy real-world problems.

## Flagship Project

### [PeopleInsight HRIS (`v3.1.0`)](https://github.com/Mangarya888/People-Insight-HRIS)

**Multi-Company HRIS & Exception-Driven HR Business Intelligence** · [Live App](https://peopleinsight.vercel.app)

A production-grade HRIS platform supporting multiple subsidiaries across timezones (`WIB`, `WITA`, `WIT`, `SGT`) and currencies (`IDR` PPh 21 TER + BPJS & `SGD` CPF) in a single workspace.

- **Database-First Security:** **44** PostgreSQL migrations, **82/82** public tables with active Row-Level Security (`100%`), **226** hardened `SECURITY DEFINER` RPCs, and real-time session revocation via Supabase Edge Functions (v4).
- **Operational & BI Depth:** Shift-aware morning anomaly triage, 7-day visual roster matrix with standby replacement recommendations, unified HR action queue with team leave-collision alerts, pre-payroll readiness & `Δ %` net variance checks, H-7 backdated sick leave, and a 13-template export center (`Preview`, `CSV`, `XLSX`, `PDF`).
- **Craft & Engineering Discipline:** **81/81** test suites (**353/353** Vitest tests passing), zero-`<iframe>` responsive HTML payslip previews, global & section `ErrorBoundary`, HSTS/CSP headers, and a `392.55 kB` production entry chunk (`< 500 kB`).

## Core Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript (`strict`), Vite, Tailwind CSS, Recharts, Lucide Icons |
| **Backend & Data** | Supabase, PostgreSQL, Row-Level Security (RLS), PL/pgSQL RPCs, Deno Edge Functions, Realtime |
| **Quality & Ops** | Vitest, Testing Library, ESLint, Playwright E2E Verification, Vercel |

## Engineering Principles

- **Security at the Data Layer:** Never rely solely on frontend route hiding—enforce tenant and department boundaries directly in PostgreSQL RLS.
- **Clarity Over Clutter:** Favor scannable editorial hierarchies, fewer clicks, and zero-jargon interfaces over bloated dashboards.
- **Verified Delivery:** Pair every release with automated regression tests, strict TypeScript/lint gates, and read-only production verification.

## Connect

- **GitHub:** [@Mangarya888](https://github.com/Mangarya888)
- **Live Flagship Demo:** [peopleinsight.vercel.app](https://peopleinsight.vercel.app)
