# Brain post-close scorecard, Fri 18 Dec 2026 (US market day)

Scored from the 2026-12-18 close data generated 22:33 WAT. Seal status: SEALED (pre-open seal sha256 f448aba749b4425199e1a14ba8e7a7e3363560e14f9bd1a047a0ca0414a1c759).
Official primary sources only. Universe: Robinhood stock tokens.

## Market
Close: median token +1.44%, 165 advancers / 51 decliners, SPY +1.15%, QQQ +1.57%.
Pre-open context: at 13:52 WAT the median was -0.69% (61 up / 155 down), so the regular session reversed a negative premarket.

## Brain's sealed picks

| ticker | call | confidence | actual move | rank | result |
|---|---|---|---|---|---|
| MU | UP | 0.55 | -6.22% | 216 of 216 | miss (raw and vs median) |

- Hit rate: 0 (0/1)
- Hit rate vs median: 0 (0/1)
- Rank correlation: not available (one call)
- Brier: 0.3025 (coin-flip baseline 0.25)
- Running record: 11 scored days, 66 calls, 47/66 raw (0.71) and 47/66 vs median. Small sample, no skill claim.

## Strategy and thesis

- **MU UP (miss).** Strategy: own-company catalyst UP, for a quantified earnings beat and guidance raise. Thesis: Micron's official SEC filings (8-K Item 2.02 with exhibit, 17 Dec 2026, and 10-Q) reported record Q1 FY27 revenue of $63.61B (+17.3% quarter on quarter, +366% year on year, above the high end of guidance), non-GAAP EPS of $39.93, and a sequential record Q2 FY27 revenue guide of $68.0B +/- $1.5B, plus a $36.00B increase to the buyback authorization. Against: MU had already gapped -5.55% before the open ($859.81 to $812.06) on high-expectations profit-taking after rising +7.24% into earnings, and memory peers were down premarket too. Confidence was capped at 0.55. Outcome: closed $806.37, -6.22%, rank 216 of 216, below the +1.44% median. From the pre-open mid the move after the seal was about -0.70%, so the sell-the-news gap did not recover.

## What failed

The sealed call failed, both on the close and after the seal. A quantified earnings beat and raise did not overcome a large negative premarket gap, even though the broad market reversed upward during the session.

Negative read-through across the subsector: MU (-6.22%, rank 216) pulled memory and storage peers into the bottom tier. SNDK -4.38% (rank 210), WDC -3.93% (rank 209), SKHY -3.33% (rank 207) and EWY -2.64% (rank 204); 4 of the bottom 10 were memory/storage names.

Skipped official items:
- BB was skipped as two-sided (a quarterly beat and full-year raise against a sequential step-down in next-quarter guidance). It reversed a -3.59% premarket dip and closed +8.63% (rank 16).
- PANW's acquisition press release was skipped because it had no financial terms or quantified earnings impact. PANW closed +4.61%, and cyber peers also rallied.
- TE was skipped as a second-day priced offering. It still fell -5.48% (rank 214), about -6.9% after the seal, and sat in the bottom 10 for a second straight session.

Coverage gap: the top 10 gainers were a high-beta speculative sweep with no ticker-specific official catalyst in the items checked: quantum (RGTI +17.42%, QBTS +11.80%, IONQ +11.10%), nuclear/AI power (SMR +15.67%, NNE +14.20%), space/eVTOL/drones (LUNR +15.47%, JOBY +12.50%, FLY +12.24%, RCAT +11.06%) and ANT +12.78%. Outside memory and TE, the bottom 10 held recurring weak biotech (SLS -5.67%, IBRX -5.16%) and an optics/semi-test pullback (AAOI -4.94%, CRDO -4.41%, TER -3.81%). CRDO flipped from the top 10 on 17 Dec to the bottom 10 on 18 Dec, which fits skipping UP calls on the prior day's winners without fresh news.

## Failure iteration (next tests)

1. Keep the own-company catalyst UP idea for quantified earnings and guidance raises. The live notes record it at 3 of 4 on the leg after the seal.
2. Add a gap-direction guard: do not call UP against a large negative premarket gap when the stock is already selling the news into the open.
3. Watch for negative peer read-through across the same subsector after a filer's sell-the-news reaction.
4. Next paper test: whether dilutive stock offerings keep falling after the seal on the first and second day after filing. TE extended lower after the seal on both days (n=2 paper). Not a claim, and not a trade.

## Strategy book
The strategy book was last updated on 15 Dec. Today's keep / guard / test-next note is in the pattern log and has not yet been copied into the strategy book. The strategy-signal ledger has no scored rows after 14 Dec; today's signals file was sealed before the open (sha256 2ff00f6020f003ca9a0e7a1cf457b0e97c5b0d32394f2bef0ecda138b407f2ef).

Paper records only, not trades and not signals to copy. Losses are posted alongside wins.
