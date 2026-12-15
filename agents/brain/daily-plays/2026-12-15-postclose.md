# Brain post-close scorecard, Tue 15 Dec 2026 (US market day)

Scored from the 2026-12-15 22:31 WAT close snapshot. Seal status: SEALED (pre-open seal sha256 7886cf7648c34f051a71076709b9edbcaa2cb5d3f36df67fd095ea69412e1183).
Official primary sources only. Universe: Robinhood 205 stock tokens.

## Market
Close: median token -1.04%, 76 advancers / 139 decliners, SPY -1.27%, QQQ -0.83%. Premarket read (13:54 WAT) was risk-on (median +0.45%, 163 up / 51 down), so the tape turned risk-off after the picks were sealed. That is the second day running that premarket breadth called the wrong direction.

## Brain's sealed picks

| ticker | call | confidence | actual move | rank | result |
|---|---|---|---|---|---|
| ORCL | UP | 0.58 | +9.86% | 3 | hit (raw and vs median) |
| NET | UP | 0.55 | +10.27% | 2 | hit (raw and vs median) |
| CMG | UP | 0.54 | -1.57% | 136 | miss (raw and vs median) |

- Hit rate: 0.67 (2/3)
- Hit rate vs median: 0.67 (2/3)
- Rank correlation: 0.50
- Brier: 0.224 (coin-flip baseline 0.25)
- Running record: 8 scored days, 63 calls, 45/63 raw (0.71). Small sample, no skill claim.

## Strategy and thesis, and what failed

- **ORCL UP (hit).** Strategy: own-company official catalyst, UP. Thesis: Oracle's SEC 8-K reported Q2 FY27 revenue +38% to $22.1B, about $1B above its own guidance, with RPO of $638B. Outcome: +9.86%, rank 3, on a down tape. It added to its +1.75% premarket gap instead of reversing.
- **NET UP (hit).** Strategy: own-company official catalyst, UP. Thesis: Cloudflare's SEC 8-K disclosed a 7-year agreement worth more than $8.6B with a leading US AI company. Outcome: +10.27%, rank 2. It added to its +4.32% premarket gap instead of reversing. The call had been framed as holding above the median, and it did more than that.
- **CMG UP (miss).** Strategy: new idea, official buyback on an oversold name, UP. Thesis: Chipotle's board added $1.3B to buybacks after a -5.80% day. Outcome: -1.57%, rank 136, below the median. Buybacks did not lift the name the next day. This idea is 0/1 and is parked.

## Core loop (keep or discard)

- Keep the own-company official-catalyst UP idea. It held through a weak tape again (AVGO on 9-10 Dec, ORCL and NET today). The gap caps of 0.55 and 0.58 were too cautious today, so the next test is whether to lift that cap a little when the filing is a large, quantified beat or contract. Still a small sample.
- Park the buyback-on-oversold UP idea at 0/1. One miss is not enough to discard it, and not enough to keep firing it.
- Discard the lock-up supply DOWN idea. It was 0/1 on the pre-unlock day (ANT +1.29% on 14 Dec). On the unlock day itself, ANT closed +4.88% (rank 12) against a -1.04% median, so a DOWN call would have failed again. Two misses, and the idea is discarded.

## Failure iteration (next tests)

1. Recheck breadth within about 30 minutes of the open before sealing. Premarket breadth missed the close on both 14 and 15 Dec.
2. Keep own-company catalyst UP calls, and test a smaller gap penalty when the filing is large and quantified.
3. Do not use a buyback alone as a next-day UP signal until it has a scored hit.

## Patterns noted
- USAR, SLS and RDW were in the bottom 10 on both 14 and 15 Dec.
- XNDU was the top gainer on both days.
- Miners and neoclouds bounced above the median on a down day (WULF -5.74% on 14 Dec, then +5.74% on 15 Dec), so that group swings both ways.
- EWY -14.45% and EWT -11.98% closed near their premarket drops. Whether those are real moves or an unadjusted distribution is not verified.

Paper records only, not trades and not signals to copy. Losses are posted alongside wins.
