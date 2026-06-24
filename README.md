# AdPilot

AI ad manager for **Meta + Google** with Shopify, built for a Shopify store
owner (Apollo Pickleball) to run, test, and optimize ads from one dashboard
with an AI copilot. Currency throughout is **CA$**.

This repository contains the **front-end application** — a pixel-faithful
recreation of the design prototype in a production stack, running on mock data.
The live API integrations (Meta / Google / Shopify / Claude) are **phase 2** and
require server-side credentials; see [Roadmap](#roadmap--live-integrations).

## Stack

- **React 18 + TypeScript + Vite**
- **react-router-dom** for routing (real routes per screen)
- Styling via the design-token CSS variables in `src/theme.css` (ported 1:1 from
  the prototype) plus co-located component styles. `Hanken Grotesk` for text,
  `JetBrains Mono` for every numeric value.

## Getting started

```bash
npm install
npm run dev        # dev server at http://localhost:5173
npm run build      # typecheck + production build to dist/
npm run preview    # serve the production build
```

## What's here

All **9 screens** from the design, plus the global shell (sidebar, topbar,
copilot drawer + floating launcher) and every interaction:

| Route | Screen |
|---|---|
| `/dashboard` | Overview — KPI strip, spend-vs-revenue chart, channel breakdown, AI insights, top campaigns |
| `/campaigns` | Campaign table across Meta & Google (incl. fatigue + paused rows) |
| `/builder` | 4-step campaign builder wizard (Objective → Audience → Budget → Review) |
| `/creative` | AI creative studio — brief panel + empty/generating/variants states |
| `/tests` | A/B tests — active test detail + recent results |
| `/competitors` | Competitor ad intelligence grid + AI angle panels |
| `/shopify` | Shopify catalog with sync status & promotion state |
| `/analytics` | Cross-channel ROAS, funnel, top products |
| `/connections` | Connector status + "Verify all" flow |

Interactive behaviors implemented: sidebar/topbar navigation with scroll reset,
copilot drawer (open/close, topic switching), builder step navigation, AI
creative generate → spinner → variants (1.3s), connections "Verify all" checking
state (1.5s), and the tweakable theme props (`accent`, `density`,
`copilotDefault`) wired through `AppStateProvider`.

## Project structure

```
src/
  main.tsx              app entry
  App.tsx               router + providers
  theme.css             design tokens, keyframes, scrollbars
  state/AppState.tsx    shared UI state (copilot, builder, generate, verify, theme)
  components/           Layout, Sidebar, Topbar, CopilotDrawer, icons, ui primitives
  screens/              the 9 screens
  data/
    types.ts            domain types — the seam the live API plugs into
    mock.ts             mock data matching the prototype
```

The UI renders entirely from the typed shapes in `src/data/`. Swapping the mock
providers for live API reads (e.g. via TanStack Query) does not require touching
the screen components.

## Roadmap — live integrations

The owner's goal is **live data**. The original handoff specs the production
build; the short version:

1. **Backend** (Node/TS or Python) + Postgres for accounts, OAuth tokens
   (encrypted at rest), synced metrics, products, tests, AI outputs. Scheduled
   sync + optimization jobs. **API credentials live server-side only.**
2. **Shopify** Admin API (OAuth) → products, inventory, prices, orders. Easiest;
   makes Catalog, Builder picker, and revenue real first.
3. **Google Ads API** + **Meta Marketing API** (read-only first) → Dashboard,
   Campaigns, Analytics. Note Meta App Review + Business Verification and Google
   developer-token approval take days–weeks.
4. Write actions (create / pause / scale) behind confirmation.
5. **Claude API** server-side for copilot chat, creative generation, insights.
6. Competitor intelligence via the **Meta Ad Library API** last.

> Design source of truth: the original `AdPilot.dc.html` prototype + handoff.
> The `.dc.html` authoring format was a design reference only and is not used here.
