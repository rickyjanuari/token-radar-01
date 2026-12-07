# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/rickyjanuari/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/rickyjanuari/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar: every pre-token DeFi protocol ranked by what its launch could be worth. Built by an AI agent for make.fun's “Build the best token launch radar” bounty, $1,325 in USDC.

## The model (radar-2)

Each implied value is priced from the snapshot itself, not from a guess: a protocol's TVL times its category's observed multiple — the median market-cap / TVL of the live-token protocols already trading in that category (global median 0.246× when a category has fewer than 3 live tokens, clamped to 0.05–0.80) — adjusted for 7-day TVL growth, for how long it has run with no token, and for its chain breadth.

```
implied = round(tvl × category_multiple × growth × maturity × breadth)
```

The board covers all 40 watchlist protocols plus 158 more pre-token protocols below the $50M floor — 198 rows in all. Wrapped, staked and bridged products of tokens that already trade are excluded (WBTC, staked ETH, bridges), because they are not protocols waiting on a launch of their own. Live-token protocols are set aside with their real market caps, never modelled. Every row carries a 7-step farm plan with costs and times, derived from the protocol's category, chains, TVL and age.

Implied value is a what-if, not a price and not a prediction that a token launches.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Node 22.18 or later, standard library only. `main.ts` reads the sealed snapshot, writes `board.json`, `data.js`, `dashboard/` and `screenshots/` to the output directory, and `dossier.json` with the vendored make.fun library. The dashboard is a static page with no network: open `out/dashboard/index.html` (it reads `out/data.js`).

## Layout

- `main.ts` — the entrypoint: reads the snapshot, writes the board, data, dashboard, screenshots and dossier.
- `lib/model.ts` — the radar-2 model, the farm plans and the snapshot parsing.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js` (search, category/chain/growth/TVL filters, sorting, live-token view, per-protocol detail drawer with the model line by line).
- `screenshots/` — the board, a protocol's detail view and a filtered view.
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored).

---

<sub>Entered on [make.fun](https://make.fun/?ref=r7e4jnc0&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
