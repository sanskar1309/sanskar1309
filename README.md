# Sanskar Maharwade

Frontend engineer, 3 years. I build the screens people use at work all day: compliance
dashboards, incident reporting, onboarding portals that hold up across four locales.

**Vue 3 · Nuxt · Inertia** at work, on production SaaS and RegTech platforms.
**React · Next.js App Router · TypeScript** across everything below.

Nagpur, India · open to remote · [Portfolio](https://sanskarmaharwade.vercel.app/) · [LinkedIn](https://linkedin.com/in/sanskar-maharwade) · rmaharwade@gmail.com

---

## Things I've built

**[Maritime Vessel Intelligence](https://github.com/sanskar1309/Maritime-Vessel-Intelligence)** · [live](https://maritime-vessel-intelligence.vercel.app/)
Browser-based fleet simulation holding **60fps while tracking 10,000 vessels**, using
TypedArray-backed ring buffers and an O(n) tick pipeline. No backend, no Web Workers.
Weighted multi-signal anomaly detection for AIS blackouts, course reversals and
suspicious stops. *React · TypeScript · Mapbox GL JS · Vitest*

**[Pipeforge](https://github.com/sanskar1309/pipeforge)** · [live](https://pipeforge-beta.vercel.app/)
Drag-and-drop DAG pipeline designer with 9 typed nodes, including a streaming LLM node
proxied through FastAPI. **Dual cycle detection**: client-side DFS for instant visual
feedback, authoritative server-side DFS before execution. Typed handles resolve from
live `{{ varName }}` template parsing. *React 18 · ReactFlow · Zustand · FastAPI*

**[PulseBoard](https://github.com/sanskar1309/saas-analytics-dashboard)** · [live](https://pulseboard-theta.vercel.app/)
SaaS analytics dashboard on a server-rendered Neon Postgres layer via Drizzle ORM, with
TanStack Query caching and Recharts visualisations. GitHub Actions CI and seeded demo
credentials, so you can click in without signing up. *Next.js · TypeScript · Drizzle*

**[Developer Portfolio CMS](https://github.com/sanskar1309/developer-portfolio-cms)** · [live](https://sanskarmaharwade.vercel.app/)
The CMS behind my portfolio. Next.js 16 App Router with Server Components and Server
Actions, NextAuth 5 JWT sessions, edge middleware gating every `/admin/*` route, and
Supabase Storage uploads over CDN. *Next.js 16 · Prisma · Supabase · NextAuth 5*

---

## Day job

Frontend at **Ranium Systems**, mostly on a RegTech compliance platform operating across
190+ jurisdictions: a 435-component Nuxt case management dashboard, plus onboarding and
verification portals sharing a Vue 3 component library documented in Storybook.

Currently rebuilding a compliance-training platform from legacy Laravel 5.6 + Vue 2 onto
Vue 3 with script-setup TypeScript, Inertia 3 and Tailwind 4.

---

## Stack

**Frontend** React · Next.js (App Router) · TypeScript · Vue 2/3 · Nuxt 2/3 · Inertia.js · SSR/SSG/ISR · Server Components
**UI** Tailwind CSS v3/v4 · shadcn/ui · PrimeVue · Storybook · design systems · i18n · WCAG
**State** Zustand · Redux · TanStack Query · Pinia · Vuex
**Data** Node.js · Laravel · PostgreSQL · Prisma · Drizzle ORM · Supabase · Neon · FastAPI
**Tooling** npm-workspace monorepos · Vite · Vitest · CI/CD · Git · Claude Code · Cursor
