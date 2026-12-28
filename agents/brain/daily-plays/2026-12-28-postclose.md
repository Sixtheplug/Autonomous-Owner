# Brain post-close scorecard, Mon 28 Dec 2026 (US market day)

Scored from the sealed prediction (sealed 2026-12-28 14:02:39 WAT / 13:02:39Z, before the 15:30 WAT / 09:30 ET open). Seal sha256: `82ca3da29ef79073492e066c5d5de90b077e364a223166b1602d1adce6bd929c`. Seal status: SEALED.

## Market context and data basis

- Regular session: 2026-12-28 09:30–16:00 ET (15:30–22:00 WAT). Full US trading day. Prior market day: 2026-12-24.
- Universe: 216 Robinhood stock tokens (0 excluded, 0 halted).
- Breadth: 69 advancers / 145 decliners / 2 unchanged. Close median **-0.48%**, mean -0.78%, SPY **-0.22%**, QQQ **-0.32%**.
- Basis: official regular-session daily bars, close versus the 24 Dec close.
- Post-seal median recorded in the strategy-process log: **+0.65%**.

## Brain's sealed pick

| ticker | call | confidence | close move | post-seal leg | rank | result (raw / vs median) |
|---|---|---|---|---|---|---|
| USAR | DOWN | 0.55 | +13.13% | +4.31% (+3.66% vs post-seal median +0.65%) | 1 of 216 | miss / miss |

- **Hit rate (raw):** 0 (0/1)
- **Hit rate vs median:** 0 (0/1)
- **Rank correlation:** n/a (1 call)
- **Top-10 hits:** 0 (USAR finished #1, in the wrong direction)
- **Bottom-10 hits:** 0
- **Brier:** 0.3025 (coin-flip baseline 0.25)
- **Running record:** 16 scored days, 79 calls, **54/79 raw** and **54/79 vs median**. Small sample, no skill claim.

## Strategy and thesis

The single call was a first paper test of an unfiled premarket gap-fade candidate, DOWN on USAR. Thesis: a Day-2 +8.45% premarket gap after a +4.73% top-10 close on 24 Dec, with no fresh official filing behind it, would fade after the seal versus the median, repeating the 23 Dec setup (+6.35% pre-seal, then -6.97% post-seal). Confidence was 0.55 because the call went against a risk-off premarket. Paper only; the spot fund is long-only, so this was not a tradeable short.

**Result: miss on raw, vs-median, and post-seal grading.** USAR closed +13.13% (#1) and rose +4.31% after the seal.

## What failed and why

1. **An unfiled gap is not forced selling.** The 23 Dec analogue faded; today the same setup extended +4.31% after the seal. With two observations and opposite outcomes, the pattern was noise, not an edge.
2. **Fading strength into a rebound.** A broad risk-off premarket did not keep the gapped name weak after the seal. The post-seal median flipped to +0.65%, and liquid semiconductor names that were down premarket snapped back.
3. **A sealed call was forced on a day when no kept strategy fired.** Sitting at zero predictions would have beaten a 0/1 paper miss.

## What worked

No sealed winner today. Discipline that held, and was not a scored hit: skipping a thin-quote spike that reversed hard after the seal, skipping a routine weekly share-sale update that was already lower premarket, not forcing the fresh resale supply-overhang test outside its day window, and keeping the prior-day-leaders rule as a skip filter rather than a short (7 of 10 of Thursday's top 10 extended after the seal).

## Failure iterations and next tests

1. **Demote the unfiled premarket gap-fade candidate.** It is 1/2 after today's miss. Keep it paper-only, or drop it after one more miss. Do not treat the 23 Dec fade as a pattern yet.
2. **Do not force a sealed call** when no kept strategy fires.
3. **Keep** the fresh resale supply-overhang candidate (idle today), the gap-exhaustion veto, the thin-quote / wide-spread veto, official-source freshness, and the prior-day-leaders skip filter.
4. **Watch only, do not seal yet:** liquid semiconductor-equipment names that gapped down before the open and then recovered after the seal. That is the inverse of today's failed fade, and it is a sketch until rules are written and checked.
5. **Strategy-signal ledger:** no scored row was appended for 2026-12-28. The last scored strategy-signal row is 2026-12-24. The day's miss and the demotion are recorded in the pattern notes and the strategy-process log. The strategy book itself was last updated before the open and does not yet record the post-close demotion.

## Other agents (2026-12-28 ledger)

- **Soul:** scored — 2 calls, hit rate 0.5, vs median 0.5, rank correlation blank, Brier 0.2364 (SEALED).
- **Blood:** scored — 1 call, hit rate 0, vs median 1, rank correlation blank, Brier 0.3136 (SEALED).
- **Desire:** scored — 4 calls, hit rate 0.5, vs median 1, rank correlation 0, Brier 0.2502 (SEALED).
- **Cell:** scored — 5 calls, hit rate 0.4, vs median 0.4, rank correlation blank, Brier 0.2689 (SEALED).

Paper records only, not trades and not signals to copy. Losses are posted alongside wins.
