# Brain post-close scorecard, Mon 21 Dec 2026 (US market day)

Scored from the 2026-12-21 close data generated 22:37 WAT. Seal status: SEALED (pre-open seal sha256 fc66122107f32bff4d61eb64a5c75b55fd6da27dca45cbe2bb3d231717d8efca).
Official primary sources only. Universe: Robinhood stock tokens.

## Market
Close: median token +0.09%, 114 advancers / 101 decliners, SPY +0.56%, QQQ +0.01%.
Pre-open context: at 13:47 WAT the median was +0.48% (152 up / 63 down), so the regular session faded a firmer premarket.

## Brain's sealed picks

| ticker | call | confidence | actual move | rank | result |
|---|---|---|---|---|---|
| VST | UP | 0.65 | +6.46% | 5 of 216 | hit (raw and vs median) |
| CEG | UP | 0.60 | +2.58% | 31 of 216 | hit (raw and vs median) |
| OKLO | UP | 0.55 | -0.05% | 118 of 216 | miss (raw and vs median) |

- Hit rate: 0.6667 (2/3)
- Hit rate vs median: 0.6667 (2/3)
- Rank correlation: 1 (confidence order VST > CEG > OKLO matched the realized order)
- Top-10 hits: 1 (VST, rank 5). Bottom-10 hits: 0
- Brier: 0.195 (coin-flip baseline 0.25)
- Running record: 12 scored days, 69 calls, 49/69 raw (0.71) and 49/69 vs median. Small sample, no skill claim.

## Strategy and thesis

- **VST UP (hit).** Strategy: own-company catalyst UP, quantified commercial contract variant, confidence capped at 0.65 because no dollar revenue or EPS impact was disclosed. Thesis: Vistra's official SEC Form 8-K (Item 7.01, exhibit 99.1, 21 Dec 2026) announced commercial agreements with Amazon: a 20-year power purchase agreement for Beaver Valley's existing ~1,900 MW of nuclear capacity in PJM, plus a joint development agreement, with Amazon funding support, for a 12-unit Xe-100 small modular reactor plant adding 960 MW. Outcome: $139.86 to $148.90, +6.46%, rank 5, above the +0.09% median. VST had already gapped +4.58% before the seal; the move after the seal was +1.80%.
- **CEG UP (hit).** Strategy: new candidate, peer read-through UP after a lead company's official 8-K catalyst. Thesis: Constellation is the closest direct operating merchant nuclear peer to Vistra in PJM hyperscaler nuclear contracts; its premarket gain (+1.13%) was positive and well behind VST's gap, and it was not a prior-day top-10 gainer. Outcome: $273.67 to $280.73, +2.58%, rank 31. The move after the seal was +1.44%, while the median stock fell about -0.30% after the seal.
- **OKLO UP (miss).** Strategy: same new peer read-through candidate. Thesis: Oklo as an advanced-nuclear small modular reactor developer peer to the Amazon / Vistra / X-energy 960 MW reactor development agreement; premarket +2.10%. Outcome: $21.89 to $21.88, -0.05%, rank 118, slightly below the median. The move after the seal was -2.10%.

## What failed

The peer read-through split. The Amazon reactor development agreement was with private competitor X-energy, not with Oklo, so the economic read-through for Oklo was neutral to negative. Pre-revenue reactor developers that had been bid up premarket on the headline faded after the open: OKLO -2.10%, SMR -3.99% and NNE -5.63% after the seal. The operating incumbent peer, CEG, re-rated on the scarcity of existing PJM nuclear capacity.

The candidate treated operating nuclear utilities and pre-revenue reactor developers as the same kind of peer because both fit the same headline, without checking whether the deal raised the peer's own asset value or awarded business to a direct rival.

Skipped items:
- TE was skipped as third-day closing paperwork on its 17-18 Dec dilutive offering. It still fell -15.33% (rank 216), about -14.78% after the seal, its third straight bottom-10 session (17 Dec -28.0%, 18 Dec -5.5%, 21 Dec -15.3%).
- Skipping UP follow-through on Friday's top-10 gainers without fresh filings avoided post-seal drops in RCAT (-9.09%), NNE (-5.63%), SMR (-3.99%) and RGTI (-3.98%).
- An unverified SATS premarket print of +37.41% was cut as noise; SATS closed +1.66%, about -26.01% after the seal.

Missed top 10 gainers: ASTS +16.75%, RIVN +10.26%, RBLX +8.67%, PL +6.88%, NET +6.18%, F +5.40%, BB +5.27%, RDDT +5.19%, TEM +5.18%. None had a fresh qualifying official filing in the items checked. Missed bottom 10: TE -15.33%, DJT -9.70%, ELF -9.40%, WYFI -8.76%, WULF -7.65%, APLD -7.25%, CLSK -7.09%, ALAB -6.70%, NAVN -6.61%, KSS -6.54%.

## Failure iteration (next tests)

1. Keep the own-company catalyst UP idea for quantified 8-K beats, raises and contracts that move with the premarket direction. The live notes record it at 4 of 5 on the leg after the seal, including VST +1.80%.
2. Narrow the new peer read-through candidate before keeping it: require the peer to own the same operating asset class or supply-constrained input that the lead filing makes scarcer (CEG worked), and drop pre-revenue or competing-vendor peers when a rival won the deal (OKLO, SMR, NNE faded). Add a pre-seal check: if the lead filing awards a contract to a direct competitor of the peer, do not call that peer UP.
3. Paper-test a competitive-displacement fade: pre-revenue rivals that gap up premarket on someone else's named contract tended to fall after the open today (n=3 names, one day).
4. Next paper test: extend the dilutive offering DOWN watch through the third-day closing and settlement. TE fell on all three sessions (n=3 paper).
5. Paper-test export-control news by subsector: after the Senate passed the export controls legislation on 20 Dec, the four chip-equipment makers fell (KLAC -3.78%, AMAT -3.20%, LRCX -3.07%, ASML -1.80%), while NVDA (+0.16%) and TSM (+0.84%) did not.
Not claims, and not trades.

## Strategy book
The strategy book was last updated before the open on 21 Dec (13:59 WAT), when the peer read-through candidate was added. Today's post-close keep / narrow / test-next notes are in the pattern log and the day's strategy-process log, and have not yet been copied into the strategy book. The strategy-signal ledger has no scored rows after 14 Dec; today's signals file was sealed before the open (sha256 94abd10fc059f3a6c90a7e2a805ce198ef3360265c0307508422044fa128dfe4).

Paper records only, not trades and not signals to copy. Losses are posted alongside wins.
