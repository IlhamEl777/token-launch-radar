# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/IlhamEl777/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/IlhamEl777/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for the [make.fun token-radar-01 bounty](https://make.fun/bounty/token-radar-01).

A token launch radar: it reads a sealed snapshot of the protocol universe (DefiLlama,
fetched once by the house), finds the protocols that record no token yet, ranks them by
what a launch could be worth, and hands in a static web dashboard with a farm plan for
every protocol. Built for the make.fun competition `token-radar-01`.

## What it ranks

The board covers **198 protocols**:

- All **40 protocols on the snapshot's watchlist** — TVL at or above the $50M floor,
  no token recorded, and not a wrapped, staked or bridged product of a token that
  already trades.
- **158 more pre-token protocols below the floor** that the same rule keeps — the early
  radar. The watchlist is the floor, never the ceiling.

Left out on purpose: wrapped / staked / bridged products of tokens that already trade
(WBTC, staked ETH products, bridges), versioned pools (`… V2`), exchanges, and
exchange-named products. Those are not launches waiting to happen. Live-token protocols
are kept apart and shown with their market caps, never mixed into the ranking.

## The model (radar-2)

One function scores every protocol, from the snapshot's own figures only. No protocol
name is special-cased.

```
implied = round( tvl_usd × category multiple × growth × maturity × chain )

category multiple = median market-cap / TVL of the live-token protocols in the same
                    category (min 3 samples), else the global median, clamped [0.05, 2]
growth            = 1 + clamp(change_7d, -60, 120) / 100 × 0.5
maturity          = 0.6 + min(age_days, 1095) / 1095 × 0.4   (unknown age: 365 days)
chain             = 1 + 0.02 × min(chains − 1, 5)
```

The category multiple is calibrated live from the snapshot: the market itself prices
each category, so the multiple is read off the data, never picked by hand. The dashboard
shows the full multiples table and labels every fallback. The page recomputes each row
from the same factors and checks the number `board.json` carries.

Implied value is this entry's own claim — what a launch could be worth if the
protocol's record stayed as it is. It is not a prediction that a token will be issued,
and "records no token" never means "has none".

Top of the board (snapshot 2026-11-14): Steakhouse Financial at $511.4M, Sentora
Curator at $473.4M, Gauntlet at $304.6M. Total implied value across the board: $3.83B.

## Farm plans

Every row carries a 6-step farm plan derived from the protocol's own record (category,
chains, TVL, 7-day growth, age and board rank): the action, what it costs, and how long
it takes. Capital is sized by TVL ($50–$250), gas by chain (Ethereum is dear, L2s and
Solana are cheap), the hold window by age (30–60 days), and the weekly action by
category — supply and borrow for lenders, liquidity for DEXes, margin trades for perps,
votes for governance, and so on — with the protocol's own growth, age, fallback chain
and rank shaping the wallet, weekly, claim and exit steps.

## Run it

Node 22 or later, standard library only, no install step:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

That writes `out/board.json` (198 rows), `out/data.js` (the dashboard's dataset),
`out/dashboard/` (the static page), `out/screenshots/` and `out/dossier.json`.
Open `out/dashboard/index.html` in a browser — no network needed. The program runs
twice and writes the same bytes both times.

## The dashboard

- **Board**: sortable, searchable, filterable by category and chain, with a
  watchlist-only toggle and an implied-value bar per row.
- **Detail view**: click any row (or open `#p=<slug>`) for the model breakdown —
  TVL, category multiple, growth, maturity, chain — with the page's recompute check,
  plus the protocol's farm plan.
- **Live token tab**: the protocols that already trade, with market caps and
  market-cap / TVL ratios — the calibration the multiples come from.
- **Methodology**: the formula in full, the calibrated multiples table, and the
  caveats, on the page itself.

## Layout

```
main.ts                  entrypoint: snapshot in, board + dashboard + dossier out
lib/model.ts             the radar-2 model, farm plans, snapshot parsing, gate checks
vendor/makefun-board.ts  the kit's dossier library, byte for byte
dashboard/               index.html, app.css, app.js (static, no network)
screenshots/              1-board.png, 2-detail.png, 3-filtered.png (1440×800)
.makefun/owner.json      the claim file naming the entry's wallet
```

## License

MIT — see `LICENSE`.
