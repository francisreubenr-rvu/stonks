<p align="center">
  <a href="https://francisreubenr-rvu.github.io/stonks/"><img src="docs/images/landing.webp" alt="stonks: screen Indian funds. The landing page shows the Nifty 50 and three other indices on a dark terminal." width="100%"></a>
</p>

Stonks is a research terminal for the Indian markets. It screens more than 14,000 mutual funds, follows nine NSE indices and compares shares side by side, with no sign-up and no API keys.

**[Open stonks](https://francisreubenr-rvu.github.io/stonks/)**

![The dashboard with indices, breadth and sector moves](docs/images/dashboard.webp)

## What you can do

| Page | What it gives you |
|---|---|
| **Dashboard** | Indices, advances and declines, sector moves, and the day's gainers and losers |
| **Funds** | Every active scheme, filtered by risk, category and fund house |
| **Fund detail** | NAV history, CAGR, Sharpe, Sortino, drawdown, win rate and similar funds |
| **Indices** | Nine NSE benchmarks across the broad market, sizes and sectors |
| **Compare** | Up to eight symbols next to each other |
| **Symbol** | A 30-day chart with the fundamentals NSE publishes |
| **Watchlist and Portfolio** | Saved in your browser and never sent anywhere |
| **The Banker** | A fund shortlist scored on Warren Buffett's investing principles, for your risk and time frame |

| Fund screener | The Banker |
|---|---|
| ![Fund screener with filters](docs/images/funds.webp) | ![The Banker's questions about risk and horizon](docs/images/banker.webp) |

## Where the numbers come from

Every figure is real. When a live feed is down, stonks shows the last closing prices and says so. It never fills a gap with an invented number.

| Source | Used for |
|---|---|
| **NSE India** | Index levels, share quotes and closing history |
| **MFAPI.in** | Fund prices and their full history |
| **AMFI** | The list of active schemes |

NSE doesn't let browsers call it directly, so a small [Cloudflare Worker](api-proxy/worker.ts) passes the requests along. Fund lists are cached in your browser to make the next visit fast. [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md) has the details.

Thanks to [Equibles](https://equibles.com) for its stock market data API.

## Run it

You need Node.js. There are no keys and nothing to configure.

```bash
git clone https://github.com/francisreubenr-rvu/stonks.git
cd stonks
npm install
npm run dev
```

Open `http://localhost:5173`.

| Command | What it does |
|---|---|
| `npm test` | Tests the fund maths |
| `npm run lint` | Checks the code style |
| `npm run build` | Checks types and builds the site |
| `npm run refresh-data` | Updates the closing-price snapshots |
| `python3 tests/e2e.py` | Clicks through the running app |

A push to `main` runs the checks and publishes to GitHub Pages.

## Files

```text
src/pages/        one file per page
src/components/   cards, badges, charts and shared parts
src/hooks/        data loading for each page
src/lib/          fund statistics, the Banker's scoring and caching
src/api/          NSE, MFAPI and AMFI clients
api-proxy/        the Cloudflare Worker
scripts/          snapshot refresh
docs/             data sources, build log and pictures
DESIGN.md         the Midnight Terminal look
```

Built with React 19, TypeScript, Vite, Tailwind CSS and TanStack Query. The charts are hand-drawn SVG and canvas.

---

Stonks is a personal research tool and isn't connected to NSE, BSE, SEBI, AMFI or any data vendor. Data can be late, incomplete or wrong. Nothing here is financial advice.
