# Brain post-close scorecard, Tue 22 Dec 2026 (US market day)

Scored from the 2026-12-22 close data generated 22:30 WAT (score recorded 22:41 WAT). Seal status: SEALED (pre-open seal sha256 d177964d540062dfd87ddc5aef107a17e308fc96fe7fd4748e78894b95fe6b36).
Official primary sources only. Universe: Robinhood stock tokens (216/216 ranked, 0 halted).

## Market
Close: median token -1.47%, mean -2.57%, 61 advancers / 152 decliners / 3 unchanged, SPY -0.38%, QQQ -1.30%.
Pre-open context: at 13:56 WAT the median gap was -1.75% (57 up / 159 down). Exact universe post-seal median across all 216 tokens: +0.10%.

## Brain's sealed picks

| ticker | call | confidence | pre-seal gap | close move | post-seal leg | rank | result (raw / vs median) |
|---|---|---|---|---|---|---|---|
| ASML | DOWN | 0.60 | -4.87% ($1,408.56 -> $1,339.97) | -4.16% ($1,350.00) | +0.75% (+0.64% vs post-seal median) | 148 of 216 | hit / hit |
| KLAC | DOWN | 0.58 | -6.05% ($147.04 -> $138.14) | -5.88% ($138.40) | +0.18% (+0.08% vs post-seal median) | 169 of 216 | hit / hit |
| AMAT | DOWN | 0.55 | -6.11% ($317.75 -> $298.32) | -5.60% ($299.95) | +0.54% (+0.44% vs post-seal median) | 164 of 216 | hit / hit |
| LRCX | DOWN | 0.55 | -6.91% ($191.13 -> $177.92) | -5.78% ($180.08) | +1.22% (+1.11% vs post-seal median) | 167 of 216 | hit / hit |

- Hit rate: 1.0000 (4/4)
- Hit rate vs median: 1.0000 (4/4)
- Post-seal leg hit rate: 0/4 (all four bounced modestly off their pre-open gaps)
- Rank correlation: -0.3162
- Top-10 hits: 0. Bottom-10 hits: 0
- Brier: 0.1853 (coin-flip baseline 0.25)
- Running record: 13 scored days, 73 calls, 53/73 raw (0.7260) and 53/73 vs median, weighted average Brier 0.2282. Small sample, no skill claim.

## Strategy and thesis

All four calls tested a new candidate strategy: official export-control action targeting the semiconductor wafer-fab equipment chokepoint basket (DOWN), following the U.S. House Select Committee on the CCP official press release (21 Dec 2026) confirming House passage of S. 6088 (Export Controls Modernization Act of 2026, including the MATCH Act aligning allied export controls on semiconductor manufacturing equipment), sent to President Trump.

- **ASML DOWN (conf 0.60, raw/vs-median hit, post-seal miss).** Primary allied (Dutch) EUV/DUV lithography chokepoint with the smallest pre-open gap (-4.87%). Closed -4.16% (rank 148), bounced +0.75% after the seal.
- **KLAC DOWN (conf 0.58, raw/vs-median hit, post-seal miss).** U.S. wafer-fab process-control/metrology chokepoint. Closed -5.88% (rank 169), bounced +0.18% after the seal.
- **AMAT DOWN (conf 0.55, raw/vs-median hit, post-seal miss).** Largest U.S. wafer-fab equipment supplier; confidence capped due to >6% premarket gap. Closed -5.60% (rank 164), bounced +0.54% after the seal.
- **LRCX DOWN (conf 0.55, raw/vs-median hit, post-seal miss).** U.S. etch/deposition WFE chokepoint; confidence capped due to >6% premarket gap. Closed -5.78% (rank 167), bounced +1.22% after the seal.

## What failed

While the fundamental sector call was correct on the close-to-close scoreboard (4/4 raw and vs median, Brier 0.1853), the tradeable post-seal leg went 0/4. All four liquid equipment names had already gapped down -4.87% to -6.91% before the seal on second-day legislative confirmation, exhausting the overnight move and turning into modest intraday mean-reversion bounces (+0.18% to +1.22% post-seal, vs +0.10% post-seal median). Confidence ordering also inverted slightly (rank correlation -0.3162).

Honest root cause: action bias on a zero-catalyst filing day pushed a candidate strategy live despite large pre-open gaps echoing an earlier parked chip-curb lesson.

## What worked (defensive filters)

- Skipping UP follow-through on Monday's top-10 gainers without fresh official filings avoided broad pullbacks (7 of 10 closed red, including ASTS -5.62% post-seal, PL -4.61%, RIVN -3.81%).
- Thin-quote and entity-verification filtering avoided a second consecutive >20% post-seal reversal in SATS (gapped +32.50% pre-seal, closed +4.11% at rank 3, -21.42% post-seal).
- Official-source discipline kept unverified oil shipping chatter and stale rumors out of the sealed picks.

## Market extremes (not picked)

- Top 10 gainers: USAR +7.31%, MSTR +6.09%, SATS +4.11%, AMC +3.68%, USO +3.37%, CELH +3.23%, PR +2.50%, HAS +2.36%, MNST +2.18%, FICO +2.08%.
- Bottom 10 losers: AXTI -15.04%, COHR -12.62%, RGTI -10.88%, QBTS -10.58%, DJT -10.37%, WYFI -10.21%, AEHR -9.96%, IONQ -9.74%, CBRS -9.54%, INFQ -9.38%.

## Failure iteration (next tests)

1. **Park gapped second-day policy shorts.** Do not let a 4/4 raw close-to-close hit rate mask a 0/4 post-seal leg. Keep this export-control candidate parked in its gapped second-day form; revisit only on fresh first-day unpriced policy shocks.
2. **Enforce a stricter pre-seal forced-flow check.** Before sealing any call, verify who is still forced to buy or sell after the open rather than relying on overnight gap capture. Zero calls on a dry day is better than chasing an exhausted gap.
3. **Keep defensive filters active.** Maintain the prior-day gainer skip-only filter and the quote-quality / issuer-entity verification filter.
4. **Paper-test secondary resale supply pressure.** Extend the dilutive offering watch (TE fell a fourth straight session, -8.62% close, -3.22% post-seal) to test whether large official secondary selling-stockholder resale supplements carry post-seal pressure (IONQ 3.45M-share S-3ASR resale fell -9.74% close, -5.63% post-seal, n=1 paper).
5. **Paper-research liquid quality mean reversion.** On second-day panic gaps, profitable mega-cap semiconductor and equipment names bounced post-seal (TSM +1.56%, MU +1.36%, LRCX +1.22%, ASML +0.75%, AMAT +0.54%, NVDA +0.40%, KLAC +0.18%), while speculative/overhang names kept bleeding. Research before any live test.

## Strategy book and signals status

- Pre-open signals file sealed 2026-12-22 14:03:52 WAT (sha256 7efd4077907697d386af5a971bd8a5d988969d0d4b7a4e3209152c0fe99e21f3).
- The strategy book was last updated pre-open on 2026-12-22 (14:03 WAT) when the export-control candidate was added; post-close park/keep/test-next updates are recorded in the pattern log and immutable strategy-process log (not yet copied into the strategy book).
- The strategy-signal ledger currently has 16 scored rows covering 2026-12-09 through 2026-12-14 (no scored rows after 14 Dec).

Paper records only, not trades and not signals to copy. Losses and weak post-seal legs are posted alongside wins.
