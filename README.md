# Axiom Pulse

Axiom Pulse is a high-frequency market pulse dashboard built with Next.js 14 that showcases real-time token intelligence. It demonstrates how to combine React Server Components, client-side interactivity, Redux Toolkit state management, and simulated WebSocket streams to build a responsive trading operations panel.

## What’s Inside

- **Live market columns** – Three synchronized columns (“New Pairs”, “Final Stretch”, “Migrated”) present curated token cohorts with sortable metrics.
- **Realtime pipeline** – Mock tokens load via React Query, hydrate Redux, and are then kept fresh through a SocketService that emits randomized updates to mimic an exchange firehose.
- **Rich token detail modal** – Clicking a card opens a modal with liquidity, price deltas, holder distribution, and social/audit signals for quick due diligence.
- **Performance-focused UI** – Tailwind CSS styling, skeleton loaders, virtualized scroll areas, and minimized priority images keep Time To Interactive low.
- **Safety net** – A custom `ErrorBoundary` ensures production-friendly fallbacks for unexpected UI regressions.

## Tech Stack

- **Framework:** Next.js 14 (App Router) with TypeScript
- **State & Data:** Redux Toolkit, React Query, custom WebSocket service
- **Design System:** Tailwind CSS, bespoke icon set, modular UI primitives (Modal, Popover, Tooltip)
- **Build Tooling:** PostCSS, ESLint, SWC; ready for deployment on any Next-compatible platform

## Project Structure

```
app/              # Next.js routes, layout, and providers
components/       # Token cards, detail modals, header, error boundary, UI primitives
store/            # Redux slices for market data, tokens, and UI state
services/         # socketService simulating live market updates
constants.ts      # MOCK_TOKENS generator feeding deterministic demo data
lib/              # Utility helpers and Redux store setup
```

## Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```
2. **Run the development server**
   ```bash
   npm run dev
   ```
3. **Visit the dashboard**
   Navigate to `http://localhost:3000` to explore the live market view.

> The project does not rely on external APIs; all data is generated locally, so there are no environment variables required for a basic run.

## Available Scripts

- `npm run dev` – Start Next.js in development mode.
- `npm run build` – Create an optimized production bundle.
- `npm run start` – Serve the production build.
- `npm run lint` – Run ESLint over the codebase.
