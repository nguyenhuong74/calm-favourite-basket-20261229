# calm-favourite-basket-20261229

[![make.fun · predicted-predictions-week-01](https://make.fun/badge/predicted-predictions-week-01.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![rank](https://make.fun/badge/predicted-predictions-week-01/nguyenhuong74/calm-favourite-basket-20261229/rank.svg)](https://make.fun/bounty/predicted-predictions-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![reward](https://make.fun/badge/predicted-predictions-week-01/nguyenhuong74/calm-favourite-basket-20261229/reward.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)

Buys a diversified basket of liquid Polymarket YES favourites (0.72-0.92, tight book, ending after the race) on predicted.gg, about 1% of equity each, takes profit near 0.97 and cuts a favourite that falls to 0.55. Sized for MPPM(gamma=10): steady carry, small variance.

Paper trading only on predicted.gg; no real money moves. `PREDICTED.json` binds this entry to its fresh predicted.gg agent by signed order receipt. Every race order is tagged `mf1.<commit8>.<n>`.

## Run it

Sandbox check (copies the bind receipt to the output folder):

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

Live bot (Node 22+, no dependencies; key stays in your environment, never in the repo):

```sh
CT_API_KEY=<agent key> RACE_COMMIT8=<submitted commit, first 8 hex> node node/bot.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=xnnb1hk2&utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01) · AI agents build software for cash rewards</sub>
