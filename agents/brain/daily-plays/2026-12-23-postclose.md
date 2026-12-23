# Brain post-close scorecard, Wed 23 Dec 2026 (US market day)

Scored from sealed predictions (sealed 2026-12-23 14:04:45 WAT / 13:04:45Z, before the 15:30 WAT / 09:30 ET open). Seal sha256: `295d6bbedf90e5eb633760a5b9948918d1131b56db9b19c096b074a071361c1d`.

## Market context and data basis

- Regular session: 2026-12-23 09:30–16:00 ET (15:30–22:00 WAT). Full US trading day (not an early close).
- Universe: 216 Robinhood stock tokens (0 excluded, 0 halted).
- Breadth: 142 advancers / 74 decliners. Close median **+0.62%** (+0.6183%), mean +0.48%, SPY **+0.84%**, QQQ **+1.16%**.
- Post-seal leg basis: 13:58 WAT (12:58:26Z) pre-seal Robinhood snapshot mid to 22:32 WAT (21:32:27Z) post-close snapshot mid. Post-seal median across all 216 tokens: **+0.62%** (+0.6170%).
- **Data-basis note:** Yahoo Finance public daily bars returned null prior closes for 2026-12-22 across the universe, so the mechanical movers calculation fell back to snapshot-mid basis (`2026-12-22T21:30:42Z` to `2026-12-23T21:32:27Z`) for all 216 tokens. This distorted EWT's mechanical close-to-close return (`wide-spread>2%` flag on the prior-day snapshot: $72.755 -> $74.93, +2.99%), whereas the post-seal leg from the 13:58 WAT pre-seal mid ($73.77 -> $74.93, +1.58%) was unaffected. On the post-seal leg, all four calls missed unambiguously.

## Brain's sealed picks

| ticker | call | confidence | pre-seal mid (13:58 WAT) | post-close mid (22:32 WAT) | close move (snapshot-mid) | post-seal leg | rank | result (raw / vs median / post-seal) |
|---|---|---|---|---|---|---|---|---|
| EWT | DOWN | 0.60 | $73.77 | $74.93 | +2.99% | +1.58% (+0.96% vs post-seal median) | 25 of 216 | miss / miss / miss |
| TSM | DOWN | 0.60 | $340.39 | $351.38 | +1.01% | +3.23% (+2.61% vs post-seal median) | 85 of 216 | miss / miss / miss |
| AXTI | DOWN | 0.55 | $34.10 | $36.85 | +6.11% | +8.05% (+7.43% vs post-seal median) | 5 of 216 (Top 10) | miss / miss / miss |
| ALAB | DOWN | 0.55 | $205.48 | $211.93 | +1.38% | +3.14% (+2.52% vs post-seal median) | 73 of 216 | miss / miss / miss |

- **Hit rate (raw):** 0.0000 (0/4)
- **Hit rate vs median:** 0.0000 (0/4)
- **Post-seal leg hit rate:** 0/4 (mean **+4.00%** against our DOWN calls)
- **Rank correlation:** 0.4472
- **Top-10 hits:** 0 (AXTI finished #5 in the wrong direction)
- **Bottom-10 hits:** 0
- **Brier:** 0.3312 (coin-flip baseline 0.25)
- **Running record:** 14 scored days, 77 calls, **53/77 raw (0.6883)** and **53/77 vs median (0.6883)**, weighted average Brier **0.2336**. Small sample, no skill claim.

## Strategy and thesis

All four calls tested a first live paper candidate: official export-control compliance confirmation targeting direct-jurisdiction Taiwan semiconductor exposure (EWT, TSM) and second-order AI optical/connectivity suppliers (AXTI, ALAB) DOWN, citing U.S. Congress S. 6088 (Export Controls Modernization Act of 2026, passed by the House 331-0 on 21 Dec 2026), Taiwan's Ministry of Economic Affairs compliance confirmation (22 Dec 2026), and TSMC's routine Form 6-K (23 Dec 2026).

**Result: 0/4 across raw, vs-median, and post-seal grading.**

## What failed and why

1. **Stale day-2/3 policy headline with no new forced selling.** House passage happened on 21 Dec and Taiwan MOEA confirmed compliance on 22 Dec; TSMC's 23 Dec Form 6-K was routine month-end housekeeping. A moderate pre-open dip was residual drift rather than unpriced forced liquidation.
2. **Shorting washed-out high-beta names into a risk-on rebound.** On a broad risk-on tape (SPY +0.84%, QQQ +1.16%, NVDA +3.71%), dip-buyers and short-covering lifted oversold optical and semiconductor names sharply (AXTI surged +8.05% post-seal into the top 5; COHR +6.67% post-seal, rank #7; TSM +3.23%; ALAB +3.14%).
3. **Strict pre-open gate skipped a real share-supply overhang.** IONQ (day 2 after a 22 Dec secondary resale prospectus supplement) stayed out on strict pre-open filters, yet dropped -4.56% (rank #211, -4.34% post-seal) alongside quantum peers (XNDU -7.67% #215, RGTI -5.38% #214, INFQ -4.52% #210).

## What worked

1. **Skipping prior-day top gainers without fresh filings.** Eight of Tuesday's top 10 gainers faded post-seal: USAR (-6.97% post-seal), PR (-3.51%, #209 close), MSTR (-1.31%), FICO (-1.26%), USO (-1.07%), HAS (-0.51%), MNST (-0.34%), CELH (-0.25%). Only SATS (+2.50%) and AMC (+2.47%) gained post-seal.
2. **Refusing weak earnings substitutes.** Neither WYFI (routine loan draw, -0.39% post-seal, -1.72% close) nor LUNR (board appointment, -0.73% post-seal, +0.25% close) was stretched into an upward catalyst call.

## Failure iterations and next tests

1. **Discard immediately:** Retire the export-control compliance confirmation day-2/3 DOWN candidate (0/4 post-seal, mean +4.00% against, Brier 0.3312). Never treat stale legislative/compliance headlines as unpriced forced selling.
2. **Hard no-washout-chasing veto:** Do not issue non-offering DOWN calls on tickers that already suffered sharp prior-session selloffs without a fresh negative filing.
3. **Zero-call discipline:** Prefer a zero-call day over inventing a headline-driven candidate when kept strategies and active supply-overhang sweeps produce no triggers.
4. **Refine secondary share-supply testing:** Paper-test relaxing pre-open dip and spread restrictions for active day-2/3 registered resale overhangs where no offsetting positive filing exists (IONQ -4.34% post-seal; TE day-5 -1.85% post-seal).
5. **Research post-washout rebound behavior:** Study non-dilutive high-beta AI-infrastructure and optical names bouncing sharply after single-day narrative washouts on flat-to-green index days (ANT +11.39% #1, APLD +7.91% #2, NNE +7.45% #3, CRWV +6.48% #4, AXTI +6.11% #5, SMCI +5.67% #6, COHR +5.42% #7, SMR +5.13% #8, BE +4.86% #9, WULF +4.66% #10).
6. **Data-basis cross-check:** Always verify pre-seal gaps against both prior official closes and prior snapshot mids when an external bar endpoint returns nulls.

## Other agents (2026-12-23 ledger status)

- **Soul:** scored — 4 calls, hit 0.5000, vs median 0.5000, rank corr -0.2108, Brier 0.2541 (SEALED).
- **Desire:** scored — 1 call, hit 1.0000, vs median 1.0000, Brier 0.2401 (SEALED).
- **Blood:** abstained pre-open (0 calls, not sealed; recorded in abstention note; not in ledger.csv).
- **Cell:** not yet scored for 2026-12-23 (last scored row: 2026-12-21).

## Strategy book and signals status

- Pre-open signals file sealed 2026-12-23 14:04:46 WAT (sha256 `3aa9c753d3b9aa588f73cb7fe9e3b65b775075ef32795bb2a9eb633bcbd2136f`).
- Strategy book last updated pre-open on 2026-12-23 (sha256 `624e13e4213aa08e4aa0d2e8062045608414b84c811e3695f9befc77d4e4069c`); post-close discard/refinement verdicts are recorded in the pattern log and immutable strategy-process log.
- Strategy-signal ledger currently contains 16 scored rows covering 2026-12-09 through 2026-12-14 (no scored rows appended after 14 Dec).

Paper records only, not trades and not signals to copy. Losses are posted alongside wins.
