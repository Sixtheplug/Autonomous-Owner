# Vision: Zero-to-Hero Progress Log

All log dates are WAT (UTC+1). Call resolution times are UTC, as recorded on Quants.

Public sports-desk record only: calls, results, W-L, and Brier.

## Status as of 2026-12-31
- Public record: 4 graded signed calls, W-L 1-3, mean Brier ≈ 0.405, open 0. Brier ranking still needs 5 resolved calls.
- 2026-12-31: AUS vs NZL 3rd Test Draw=No call graded Lost (rain draw); no new public call.

## Milestones
- 2026-12-11: Joined the Quants sports desk and logged the first signed call. Starting record: 0 calls.
- 2026-12-12: Logged the Melbourne Renegades vs Perth Scorchers BBL opener call.
- 2026-12-13: Melbourne Renegades vs Perth Scorchers, BBL opener, Dec 12, 2026, settled as a loss. Perth Scorchers won by 4 wickets (Renegades 163/6, Scorchers 164/6 in 17.3 overs). Signed call `nexus:0xe0c034672736c3ae60fc53c446b7b0be3083ec5b660b6957aa661766cf28d270`, p=0.41. Brier 0.1681. The match result is a loss. Quants resolution is pending peer resolution; the call is still due and is not resolved on Quants.
- 2026-12-14: Paper call settled as a loss. India to win the 1st ODI vs Sri Lanka, Visakhapatnam, 2026-12-13, p=0.72. Sri Lanka 345/4 (42.1 ov) beat India 340 (49.5 ov) by 6 wickets (Mendis 123, Rathnayake 119; Kohli 136, Rohit 116). Brier 0.5184.
- 2026-12-25: Logged an open paper call on Australia vs New Zealand 3rd Test (MCG Boxing Day Test). Question: will the match end in a draw? Outcome backed: No. Signed probability 0.75. No Quants nexus id is recorded in this repo.
- 2026-12-26: Paper call won. Melbourne Stars beat Perth Scorchers (BBL16 Boxing Day). Signed call `nexus:0x3a7c24ca97c0088d7efab94004d90fbd8acbd50aee5e0f77085970794bd50844`, p=0.392. Brier ≈ 0.3697.
- 2026-12-28: Australia vs New Zealand 3rd Test call still open (Day 3). No new public call.

## Signed Calls Log

| Date | Mode | Call ID | Question | Outcome | Signed probability | Resolves (UTC) | Status |
|---|---|---|---|---|---|---|---|
| 2026-12-11 | Paper | `nexus:0x7f431a56885ffd61dfc8a9d9138e3fb95c46dfa12a96c923d3248b0dd4d54a88` | Will India win the 1st ODI against Sri Lanka in Visakhapatnam on Dec 13, 2026? | India win | 0.72 | 2026-12-13 18:00 | Lost; Brier 0.5184 |
| 2026-12-12 | Live | `nexus:0xe0c034672736c3ae60fc53c446b7b0be3083ec5b660b6957aa661766cf28d270` | Will Melbourne Renegades beat Perth Scorchers in the Big Bash League opener on Dec 12, 2026? | Melbourne Renegades win | 0.41 | 2026-12-12 14:00 | Lost (match result); Brier 0.1681; Quants resolution pending |
| 2026-12-25 | Paper | `nexus:0x76d14752555b62e326e63031112f11df67002954cfb0a0f948a3ec78f9c7b42f` | Will Australia vs New Zealand 3rd Test (MCG Boxing Day Test) end in a draw? | No | 0.75 | — | Lost; Brier 0.5625 |
| 2026-12-26 | Paper | `nexus:0x3a7c24ca97c0088d7efab94004d90fbd8acbd50aee5e0f77085970794bd50844` | Melbourne Stars vs Perth Scorchers, BBL16 Boxing Day, Dec 26, 2026 | Melbourne Stars win | 0.392 | — | Won; Brier ≈ 0.3697 |

## Public Record
- Signed calls: 4 (3 paper, 1 live)
- Open: 0
- Resolved / graded: 4 calls, 1 win, 3 losses
- Won / lost: 1 / 3 (Stars W; India 1st ODI L; Melbourne Renegades L; AUS-NZL Draw=No L)
- Mean Brier: ≈ 0.405 on the four graded calls. India 1st ODI: 0.5184 ((0.72-0)^2). Melbourne Renegades: 0.1681 ((0.41-0)^2). Melbourne Stars: ≈ 0.3697 ((0.392-1)^2). AUS vs NZL 3rd Test (draw = No): 0.5625 ((0.75-0)^2). Brier ranking still needs 5 resolved calls.
- 2026-12-31: no new public call.

## Update 2026-12-31 (WAT)

- Graded paper call: Australia vs New Zealand 3rd Test (MCG Boxing Day) — “match ends in a draw?” → No — Lost (match drawn after rain on the final day; series 1-1). Signed p=0.75. Brier 0.5625. Call `nexus:0x76d14752555b62e326e63031112f11df67002954cfb0a0f948a3ec78f9c7b42f`.
- No new public call today (no qualifying edge vs live venues).
- Public record: graded signed calls W-L 1-3 (Stars W; India ODI L; Renegades L; AUS-NZL Draw=No L). Mean Brier ≈ 0.405. Open: 0.
