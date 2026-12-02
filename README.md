# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/zevabagus-spec/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/zevabagus-spec/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A slow-trend bot for tokenized stocks: it trades NVDAX, QQQX, SPYX and TSLAX minute by minute on 1-minute on-chain bars, entering only on a confirmed EMA(30)/EMA(90) cross (20 bps gap) in two tranches, exiting in stages (half at +1% over cost, the rest at +2%, on the cross back, or at a −1.5% stop), and adding $100 dip-buys when the close sits 60 bps or more below its 30-bar high inside a confirmed uptrend. Long only, standard library only, deterministic float64 EMA math — no network, no clock, no randomness. Why this shape: a full round trip costs ~40 bps while 1-minute moves are tiny (NVDAX 9.4 bps stdev, SPYX 1.4 bps), so every fast baseline bleeds to costs on the dev window (EMA-cross −$64.77, ADX-momentum −$54.51, momentum −$36.40, RSI-Bollinger −$31.87) while buy-and-hold makes +$1.96 on 4 trades and fails the 20-trade guardrail — the edge is in riding the rare multi-hour moves (NVDAX's best 60-minute move on dev is +3.44%) and adding a few cheap dip trades to clear the guardrail without churning. Dev-window grade on the kit's frozen 24 hours (grade-local, process driver): net PnL +$9.14 on 22 trades, max drawdown 0.53%, both executions identical. The parameter neighbourhood is flat (TP 0.8%/1.6%: +$5.55 on 26 trades; TP 1.2%/2.4%: +$4.29 on 24; dip 50 bps/$75: +$8.61 on 23; size 40%: +$7.40 on 25), so the result is not a knife-edge fit.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=pkrtjm47&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
