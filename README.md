# Kana Labs Swap

The interface for a Web3 trading app, with a token swap screen and a trading screen with charts.

This is the front end only. The wallet address is a sample, and no trades are made.

## Features

- **Swap screen** with token and chain selection
- **Trading screen** with a TradingView chart, payoff chart and order console
- Animated switching between the two

## Tech stack

Next.js 15, React 19, TypeScript, Tailwind CSS v4, Motion and Recharts.

## Run it

```bash
git clone https://github.com/thedirtyastro/kana-labs-swap.git
cd kana-labs-swap
npm install
npm run dev        # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm start` | Serves the production build |

The build needs internet access, because it downloads fonts from Google.

## Project structure

```
src/app/page.tsx      Switches between the swap and trading screens
src/components/       Swap form, charts, console, tables and navigation
src/Widget/           TradingView chart widget
public/images/        Icons and token images
```
