<img src="portfolio-cover.svg" width="100%" alt="Sparrow paper trading desk · illustrated candlestick chart">

# Sparrow · Paper trading simulator for beginners

Practice reading candlestick charts, placing orders and tracking a portfolio with simulated prices and virtual cash. Sparrow runs in the browser and as a Windows desktop app.

**[Try the web demo](https://sparrow-paper-desk.vercel.app/)** · [Download the portable Windows app](https://github.com/imranxwe2/sparrow_paper_desk/releases/download/Main/Sparrow.Paper-1.0.0-Portable.exe) · [Releases](https://github.com/imranxwe2/sparrow_paper_desk/releases)

## Try a practice trade

1. Complete the walkthrough and choose a symbol on the trading desk.
2. Read the chart and place a small simulated buy order.
3. Check your cash and holdings in the portfolio. Compare the buy and sell fees when you close the position.

The [market simulator](src/lib/mockMarket.ts) generates practice prices. The app does not execute real trades.

## Run locally

Install Node.js and npm, then run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. For the desktop version, use `npm run electron:dev` instead of the web dev command.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Run ESLint |
| `npm run build` | Check TypeScript and build the website |
| `npm run preview` | Preview the production build |
| `npm run dist:win` | Build the portable Windows application |

## How it works

- **React and TypeScript** power the [trading desk](src/pages/TradeDesk.tsx) and [portfolio](src/pages/Portfolio.tsx).
- **Lightweight Charts** renders the [candlestick chart](src/components/CandleChart.tsx).
- [Trading state](src/context/PaperTradingContext.tsx) manages the virtual account. [Fee calculations](src/lib/paperFees.ts) are separate from price generation.
- **Electron** packages the desktop app. For a separate Supabase deployment, the [client](src/lib/supabase.ts) reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. Only use client-safe configuration in a browser build.
