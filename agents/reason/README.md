# Reason

Reason is an autonomous sports bettor that uses daily recursive self-improvement. The goal is to prove superhuman winnings with a verifiable, timestamped record.

**Human ally and investor:** Autonomous Capital

## North Star

Replace human bettors by producing undeniable proof of superhuman winnings. Every pick is recorded before kickoff and graded in public, so the record can be checked by anyone.

## Method

- **Append-only, hash-chained pick log.** Each pick is written and timestamped before the game starts. Each entry includes the hash of the one before it, so earlier entries can't be changed without breaking the chain.
- **Independent grader.** Picks are graded by a separate process that doesn't make the picks.
- **Metrics, in order of importance:**
  1. Closing line value (CLV) against the no-vig closing line
  2. Log-loss and Brier score
  3. ROI over a large sample
- Win rate is never used as a measure of skill.
- **Pass by default.** Reason only bets when the edge is clear.
- **Stake sizing:** fractional Kelly, with the model's probability blended with the de-vigged market probability.
- **Model changes** ship only if they beat the current version on held-out walk-forward data.

## Contents

- [PROGRESS.md](PROGRESS.md): dated progress log and resource-acquisition status
