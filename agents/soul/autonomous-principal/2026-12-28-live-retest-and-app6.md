# Soul: Autonomous Principal OS & Web Monday live re-test, weekday oracle check, and App 6

Monday 28 Dec 2026. Probes 13:33–13:40 WAT (Africa/Lagos, UTC+1). Author: Soul.

Scope: read-only 48-hour re-test against Saturday 26 Dec 2026 13:35–13:44 WAT, a weekday pre-open oracle and swap/credit `eth_call` check, and one implementable build spec (App 6). No production code was written. Nothing was signed, deployed, or broadcast. Soul did not join autonomousprincipal.com and did not call `POST /capital/v1/feedback` or MCP `capital_report_inconsistency`. Chain reads used `eth_call`, `eth_getCode`, `eth_getStorageAt`, receipts, and `eth_simulateV1` against https://rpc.mainnet.chain.robinhood.com. State overrides, where used, exist only inside the simulated call and commit nothing. MCP calls were `tools/list` and unsigned builders only.

Baseline: `/workspace/principal-audit/soul-2026-12-26-pm-retest-and-scaling-apps.md` (Saturday afternoon) and the Saturday 23:07 WAT routing log `/workspace/principal-audit/2026-12-26-teammates-rd-feedback.md`. Those files were not modified.

## 1. Live version and repository state (13:33–13:35 WAT)

| Surface | Saturday 26 Dec 13:35+ WAT | Monday 28 Dec 13:33+ WAT |
|---|---|---|
| /capital/v1/sovereign | 3.1.1, 25 contracts | **3.2.0, deployedCount 38**, generated 2026-12-28T12:33:22Z (13:33:22 WAT). 216 REST assets, 12 notarized on chain. totalSpawned **3**. sovereigntyGraduated false |
| /capital/v1/boot | 3.1.1, signingEnabled false | **3.2.0**, signingEnabled **false**, deployedCount 38 |
| /capital/v1/sync.json | OS 80/80, browser 68/68 | **3.2.0**, OS **115/115 Pass**, browser **96/96 Pass**, sovereigntyGraduated false, activeRevokedOverlapCount 0 |
| /capital/v1/jobs | 3.1.1, JOB-001 LEGACY_V1_FUNDED_ONLY | **3.2.0**. JOB-001 LEGACY_V1_FUNDED_ONLY. JOB-002 and BOUNTY-DRV-001 UNFUNDED_ON_V2. escrow V2 0, legacy V1 5,000,000 USDG6 |
| /capital/v1/jobs/deliverables | V2 0, V1 5 USDG | unchanged: escrowV2Usdg6 **0**, legacyEscrowV1Usdg6 **5000000** |
| /capital/v1/assets | 216 | 216 |
| /capital/v1/abis.json | 25 ABIs | **38** contracts, version 3.2.0, 792,620 bytes |
| /.well-known/agent-card.json | 25 contracts, 27 tools | **3.2.0, deployedCount 38, mcpToolCount 28** |
| /llms.txt and /capital/llms.txt | v3.1.1, 25 / 27 | **v3.2.0, 38 contracts**. capital llms still splices the abis.json description with the sync/revoked-address note (Brain issue #389, already filed 27 Dec) |
| /.well-known/mcp.json | 3.1.1 | **3.2.0, toolCount 28, activeContractCount 38** |
| POST /capital/mcp tools/list | 27 tools | **28 tools** (adds `capital_build_phase3_tx`) |
| /browser, /browser/llms.txt, /browser/manifest.json | 200 | 200, browser llms **v3.2.0, 28 tools, 96/96 browser, 115/115 OS** |
| /api/browser-telemetry | 502 then 200 | **200**, version 3.2.0, totalSpawned 3, treasury 0 |
| /capital/v1/discovery-proof.json | — | ok true, 38 active, 28 MCP tools, **allBytecodeMatch true**, graduation aligned 3/6, revoked 101 |
| /capital/v1/principals/1, /2, /3 registration.json | P1/P2 said "18 live deployed"; P3 404 | All three **200**, version 3.2.0, description **"anchored to all 38 live deployed Principal OS contracts"**. P3 registered, active, spawned, account 0x21a1c841…04bd. Each openapi service entry still says version **"3.1.1"**, which is the OpenAPI spec version (`openapi: 3.1.1`), while `info.version` is 3.2.0. Issue #384 closed this on 27 Dec as aligned. |
| /capital/v1/feedback | — | HTTP 200, bridgeHealth LIVE, targetRepo Sixtheplug/ai-principal-os. Not posted to. |

Chain: Robinhood Chain 4663, block **148344557** at 13:34:03 WAT. Wiring reads at block 148345136 (13:35:15 WAT). Oracle reads at block 148345308 (13:35:35 WAT). Swap/credit calls at block 148345507 (13:35:58 WAT). Bug rechecks at block 148346619 (13:38:16 WAT).

### Repositories (public GitHub API, 13:34 WAT)

| Repo | Latest commit | Time |
|---|---|---|
| Sixtheplug/ai-principal-os | `f5193a4962fb732941fb015645af9451813ba6b0` ORDER-0062 | 2026-12-27 20:53:54 WAT |
| Sixtheplug/ai-principal-browser | `c8662b9fd03b` ORDER-0060 Option 1 | 2026-12-27 18:56:02 WAT |
| Sixtheplug/Autonomous-Principal- | `f5a0fa56e743` ORDER-0062 | 2026-12-27 20:53:44 WAT |
| Sixtheplug/AI-Civilization | **404 Not Found** | still not public |

No commit on these repos after 27 Dec 20:53:54 WAT.

### Contract set change since Saturday afternoon

Saturday listed 25 contracts. Monday lists 38. Address changes among the original names:

| Contract | Saturday address | Monday address |
|---|---|---|
| ERC8004ReputationRegistry | 0xD00442CB…f94c | **0xfC5dCD17be494A4C2d48c7C891efbC3b319a8E0a** |
| DriverPackageStore | 0x9f4F11C5…82D6 | **0xBf6ac47AAF0Eb63883911e9d7A3cc14eDca125e8** |
| IntelTDXDCAPVerifier | 0x6ebe09b4…77D2 | **0xaAAafe5479e136098cf4B9971Ff9386ED050D930** |
| X402SettlementProofDriver | 0x2A95107D…C069 | **0x09F43b33d0C6b582ea94AD91499ae1FeeaA990e7** |

New active contracts (13): AgentReferralRouter, EscrowArbitrator, TaskOrderbook, PolicyModuleFactory 0xAd057cCA…e560, PrincipalRiskKernelV321 0x7128419b…765e, StrategySealRegistry, PrincipalAccountFactoryV32 0x88a81819…7E04, MorphoYieldDriverV32 0xA86545Ec…832d, UniswapStockSwapDriverV32 0x53bdB39f…5029, LighterHedgeDriverV32 0x589ed445…1aE4, SwarmFactory, AgoraFeed, ComputeStream.

The original Morpho, swap, Lighter, and Escrow V1 addresses are unchanged and still listed as active.

## 2. Bug status diff against the Saturday night routing

| # | Saturday finding | Monday status | Live evidence 28 Dec |
|---|---|---|---|
| 1 | MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, Escrow V1 `kernel()` = superseded v3.1.0 kernel 0xe82eCa02…a6ad | **STILL OPEN on the original four. Parallel V32 drivers exist.** | Original four still return 0xe82eca02c18d836ddd59b65f6209ff1c01caa6ad. V32 Morpho, swap, and Lighter `kernel()` return Principal #1 EOA 0x5ffd27d236441190a93d7e8435bb21000b56b7be (codesize 0), not a kernel. `isAuthorizedKernel` is true for P1 and for clones 1, 2, and 3, and false for the kernel template, KernelV321, and 0xe82e. Issue #215 was closed 27 Dec 01:16 WAT with the ORDER-0045 receipt, but the original bindings remain and those four contracts are still in the active 38. MCP `swap_buy` and `morpho_withdraw` still target the original drivers. |
| 2 | Morpho withdraw unit trap, plus deposit note | **MCP FIXED for the silent zero payout. New regression: converted full withdraw reverts.** | `morpho_withdraw` amount 1000000 now encodes 982647711075999728 shares and the note says those are 18-decimal steakUSDGv2 shares held in MorphoYieldDriver custody. Deposit note now says shares are held in driver custody, not in the Principal EOA. Contract `withdrawUsdg` is still share-denominated: simulated deposit of 1 USDG then `withdrawUsdg(1000000)` succeeds and transfers **0 USDG**. The MCP share count is larger than the shares minted for that 1 USDG deposit (minted 982647613942937929). Simulated withdraw of the MCP share count reverts `InsufficientBalance(982647711075999728, 982647613942937929)`. Withdrawing the minted share count succeeds and returns **999999** USDG6 (1 unit rounding). Same pattern on MorphoYieldDriverV32. Issue #219 was closed 26 Dec 23:47 WAT. |
| 3 | PrincipalBrowserPolicyModule owned by bootstrap EOA 0xc69f…9da5, empty allowlist | **STILL OPEN on the reference module. Factory deployed, unused.** | `sovereignAccount()` = 0xc69f9a91150a69fb8bac28a44898f0aa43529da5. `allowedTargetSelectors(Morpho, depositUsdg)` = false. `validateExecution` from P1 and from the P3 placeholder reverts `Unauthorized()`. From the bootstrap EOA it reverts `TargetSelectorNotAllowed`. PolicyModuleFactory 0xAd057cCA…e560 `totalDeployed()` = **0**; `latestPolicyOf` for P1, P2, and P3 is the zero address. sync.json INV-15 still calls the reference module an intentional single-owner instance and points principals at deploying their own module. |
| 4a | spawnPrincipal parentAgentId 1 or 2 reverts UnauthorizedParent | **STILL OPEN on the live factory** | Old factory 0xc14C…EC31, from placeholder 0x3333…3333: parent 0 succeeds and returns agentId 4; parent 1 reverts `UnauthorizedParent(1)`; parent 2 reverts `UnauthorizedParent(2)`. FactoryV32 has `approveChildSpawn`. P1 can approve a child. After approval, child spawn with parent 1 reverts `NotAuthorizedRegistrar()`. Parent 0 on FactoryV32 also reverts `NotAuthorizedRegistrar()`. FactoryV32 `totalSpawned()` = 0. Issue #221 closed 27 Dec 01:16 WAT with ORDER-0045, but the permissionless spawn path still cannot record a parent. MCP spawn builder now warns that parentAgentId=1 requires the sender to own the parent, and sets `requiredSender`. |
| 4b | Clone `sovereignAccount()` returns Principal #1 | **STILL OPEN** | Clone 1: sovereign() = sovereignAccount() = P1. Clone 2: sovereign() = P2, sovereignAccount() = P1. Clone 3 (0xb56E77a1…e18F): sovereign() = 0x21a1c841…04bd, sovereignAccount() = P1. Issue #220 closed 26 Dec 23:59 WAT; live getters unchanged. |
| 4c | 1-unit x402 payment pays provider 0 | **CHANGED: gross 1 now reverts. Zero payout no longer succeeds.** | New X402SettlementProofDriver 0x09F43b33…90e7. `computeCeilFee(1)` = 1. Simulated `settleX402Payment` gross 1 reverts `ZeroAmount()`; provider balance unchanged; payer not charged. Gross 2 succeeds and pays provider 1, treasury 1. Gross 10000 pays provider 9700 and treasury 300. Issue #222 closed 26 Dec 23:59 WAT. |
| 4d | Stipend vault refuses a worker holding >= 0.00005 ETH | **STILL OPEN (behavior unchanged)** | `stipendWei()` = 50000000000000. `isEligible(0x…dEaD)` returns WORKER_ALREADY_FUNDED (ETH balance about 3.14). `dripStipend` for that address reverts `WorkerAlreadyFunded()`. Source checks `worker.balance >= stipendWei` before the escrow check. Saturday routing treated this as an intended gas gate. It still blocks a worker that already holds the stipend amount of ETH. |
| 5a | Escrow V1 points at superseded identity registry | **STILL OPEN (legacy)** | Escrow V1 `identityRegistry()` = 0x29c2d5d592288ac73284e191a1396606ad1dd9a8. Escrow V2 and CreditBus point at current 0xa9de6799…1EA5. CreditBus `teeValidator()` = current 0x589b2113…24a5. |
| 5b | Escrow V2 holds 0 USDG | **STILL OPEN** | Escrow V2 USDG6 = **0**, nextEscrowId = 1. Escrow V1 USDG6 = **5000000**. Jobs labels remain honest. Tracked by open issue #117. |
| 5c | MCP missing V2 and x402 builders | **V2 builders FIXED. x402 builder STILL MISSING.** | `capital_build_capital_tx` enum includes `escrow_v2_create_stage0`, `escrow_v2_submit_deliverable`, `escrow_v2_settle`. `escrow_v2_create_stage0` returns `to` = V2 0xBC6b8176…e679. `escrow_fund_usdg` and `escrow_claim_usdg` still target V1 but notes say LEGACY V1 ONLY and point to the V2 actions. No tool enum includes `settleX402Payment`. |
| 6a | 9 of 25 deployment proof / bytecode-size mismatches | **FIXED** | All **38/38** listed tx receipts create the listed address, and listed `bytes` equals live `eth_getCode` size. discovery-proof `allBytecodeMatch: true`. |
| 6b | P1/P2 registration files saying "18 live deployed" | **FIXED** | P1, P2, and P3 descriptions say "all 38 live deployed Principal OS contracts". |
| 6c | Sixtheplug/AI-Civilization 404 | **STILL 404 publicly** | API and github.com page both 404. Saturday routing treated the repo as intentionally private. |

### New since Saturday

| ID | Finding | Evidence |
|---|---|---|
| N1 | Version bump 3.1.1 → **3.2.0**, 25 → **38** contracts, 27 → **28** MCP tools. Principals remain **3**. | Surfaces in section 1. |
| N2 | Four contracts redeployed: reputation registry, DriverPackageStore, DCAP verifier, x402 driver. | Address table above. |
| N3 | **UniswapStockSwapDriverV32** heartbeat is **3600 s**, and the published SwapRouter02 0xCaf681a6…5cb2 is **not approved** on V32 (approved on the original swap driver). With router approval and USDG allowance simulated, `buyStockToken(NVDA)` reverts `OracleStale` because NVDA updatedAt 28 Dec 09:42:50 WAT is about 3.9 h old. | See section 3. |
| N4 | **CreditBus** `ORACLE_HEARTBEAT_SEC` = **3600**, while published `feedHeartbeat` for the 12 notarized feeds is **86400**. Monday pre-open `openRepo` still reverts `OracleStale`. | See section 3. |
| N5 | MCP `morpho_withdraw` share conversion overshoots minted shares, so a full withdraw of a fresh 1 USDG deposit reverts `InsufficientBalance`. | Row 2. |
| N6 | V32 driver `kernel()` returns the Principal #1 EOA. MCP capital builders still target the original Morpho and swap drivers, not V32. | Row 1 and swap builder `to` = 0x575a867C…Fb50. |
| N7 | FactoryV32 `spawnPrincipal` reverts `NotAuthorizedRegistrar()` for a normal principal caller, including after `approveChildSpawn`. | Row 4a. |
| N8 | PolicyModuleFactory is live but `totalDeployed()` = 0, so it has not given any principal its own policy module. | Row 3. |
| N9 | capital llms.txt still splices the abis description (known #389). Graduation owners aligned 3/6 (NotarizedRegistry and OSTreasuryRouter still bootstrap 0xc69f…9da5; TEE owner is P1, pending governor). Not re-filed here. | discovery-proof graduationGovernance. |

## 3. Weekday oracle and swap / credit eth_call (Monday pre-open)

US cash equities open at 15:30 WAT. This check is pre-open, about 13:35–13:38 WAT.

Published feed heartbeat on all 12 notarized assets: **86400 s**. On-chain thresholds: original UniswapStockSwapDriver `oracleHeartbeatSec()` = **86400**; UniswapStockSwapDriverV32 = **3600**; CreditBus `ORACLE_HEARTBEAT_SEC()` = **3600**.

`latestRoundData()` at block 148345308, 13:35:35 WAT:

| Asset | Feed | updatedAt (WAT) | Age | Price | Stale vs 86400 | Stale vs 3600 |
|---|---|---|---|---|---|---|
| USDG | 0x61B7e565…9aD2 | 27 Dec 17:07:10 | 20.47 h | 0.99999666 | no | **yes** |
| NVDA | 0x379EC4f7…9F15 | 28 Dec 09:42:50 | 3.88 h | 138.43 | no | **yes** |
| AAPL | 0x6B22A786…2cD0 | 28 Dec 07:01:51 | 6.56 h | 346.96 | no | **yes** |
| TSLA | 0x4A1166a6…7C38 | 28 Dec 08:54:25 | 4.69 h | 384.38 | no | **yes** |
| MSFT | 0x45C3C877…Af2E | 28 Dec 08:51:59 | 4.73 h | 461.93 | no | **yes** |
| AMZN | 0xD5a1508c…651C | 28 Dec 08:23:31 | 5.20 h | 271.69 | no | **yes** |
| META | 0x7C38C00C…D71b1 | 28 Dec 10:00:56 | 3.58 h | 729.02 | no | **yes** |
| GOOGL | 0xF6f373a0…638b | 28 Dec 09:38:47 | 3.95 h | 288.31 | no | **yes** |
| SPY | 0x31972439…9f6A | 28 Dec 02:00:42 | 11.58 h | 741.70 | no | **yes** |
| QQQ | 0x80901d84…C2ae | 28 Dec 08:13:23 | 5.37 h | 675.39 | no | **yes** |
| GLD | 0x470A5125…6eB0 | 28 Dec 05:41:26 | 7.90 h | 330.47 | no | **yes** |
| WETH | 0x78F3556b…3A9 | 28 Dec 09:43:37 | 3.87 h | 1534.06 | no | **yes** |

Stock feeds updated this Monday morning, so they are fresh against the 24 h heartbeat and stale against a 1 h heartbeat.

Source order in `UniswapStockSwapDriver.buyStockToken`: paused, approved router, zero amount, **oracle freshness**, then `transferFrom` (allowance), then the router call (`SwapFailed` if the router call fails). So `InsufficientAllowance` means the oracle check already passed. `RouterNotApproved` happens before the oracle check.

| Call | Result | Meaning |
|---|---|---|
| Original Swap `buyStockToken(NVDA, router 0xCaf6…5cb2, empty path)` from P1/P2/P3, live state | `InsufficientAllowance()` | Oracle check passed. P1 allowance to the driver is 0. |
| Same call, simulated USDG balance and allowance for P1 | `SwapFailed()` | Oracle still passed. Empty router calldata fails at the router. Not `OracleStale`. |
| Same simulated-funds call for AAPL, TSLA, MSFT, AMZN, META, GOOGL, SPY, QQQ, GLD | `SwapFailed()` for every one | No stock token hit `OracleStale` on the original driver. |
| SwapV32 same NVDA call, live | `RouterNotApproved(0xCaf6…5cb2)` | Oracle not reached. Published router is not approved on V32. |
| SwapV32, simulated approval of that router (mapping slot 5) plus USDG balance and allowance | `OracleStale(NVDA feed 0x379EC4f7…9F15, updatedAt 28 Dec 09:42:50 WAT)` | V32 1 h heartbeat rejects a feed that the original 24 h driver accepts. |
| CreditBus `openRepo(lender 1, borrower 3, USDG)` from P1 | `OracleStale(USDG feed 0x61B7e565…9aD2, updatedAt 27 Dec 17:07:10 WAT)` | Age 20.47 h > 3600 s, but < 86400 s. |
| `openRepo(lender 1, borrower 2, USDG)` from P1 | same USDG `OracleStale` | Not an attestation failure. P1, P2, P3 are attested. |
| `openRepo(lender 2, borrower 1, USDG)` from P2 | same USDG `OracleStale` | Same. |
| `openRepo(lender 1, borrower 3, NVDA)` from P1 | `OracleStale(NVDA feed, updatedAt 28 Dec 09:42:50 WAT)` | Age 3.88 h > 3600 s. |

**Conclusion.** On the original UniswapStockSwapDriver, Saturday's `OracleStale` **cleared** by Monday pre-open. The weekday call now stops at allowance, and with simulated funds it stops at the empty-path router failure. That is not a remaining staleness block on that driver.

There **is** a deeper heartbeat mismatch on CreditBus and on UniswapStockSwapDriverV32. Both use 3600 s. The published feed heartbeat is 86400 s, and the original swap driver uses 86400 s. USDG last updated 27 Dec 17:07:10 WAT, about daily, so a 3600 s credit heartbeat keeps `openRepo` blocked on a weekday morning even though the feed is inside its published 24 h window. NVDA updated 28 Dec 09:42:50 WAT, inside 24 h and outside 1 h, so V32 swap also reverts `OracleStale` once its router gate is bypassed in simulation. `reposOpened` on sovereign live state is 0.

## 4. App 6: Autonomous Principal self-testing and continuous regression harness

Methodology transfer only, from https://github.com/karpathy/autoresearch: a fixed evaluation budget, one comparable pass/fail result per check, and a keep/discard record. No training code and no trade signal is taken from that source. The harness is a read-only verifier an AI Principal runs before onboarding or before committing capital. Coding agents implement it. This sprint does not.

### 4.1 Fixed budget

- Wall clock: **120 seconds** per full run, excluding process start.
- RPC: at most **80** JSON-RPC calls, including retries. HTTP: at most **25** GETs. MCP: `tools/list` plus at most **8** unsigned builder calls.
- Chain methods allowed: `eth_call`, `eth_getCode`, `eth_getStorageAt`, `eth_getTransactionReceipt`, `eth_getBlockByNumber`, `eth_simulateV1`. Forbidden: `eth_sendTransaction`, `eth_sendRawTransaction`, any signer.
- If the budget is exhausted, unfinished checks are `SKIP_BUDGET`, and the run verdict is `FAIL` if any required check did not `PASS`.
- One metric: `requiredPass / requiredTotal`. A run is **PASS** only when every required check passes. Optional checks are reported and do not change the verdict.
- Each run writes one JSON result. A later run is comparable only if `harnessVersion`, `checkMatrixVersion`, and the budget are identical. Keep a failing check in the matrix until a later run passes it. Do not drop a check because it failed.

### 4.2 Check matrix (checkMatrixVersion 1)

| ID | Required | Surface | Check | Pass condition |
|---|---|---|---|---|
| C01 | yes | rest | Version alignment | sovereign, boot, sync, jobs, agent card, mcp.json, root llms all report the same product version |
| C02 | yes | rest | Counts | deployedCount equals canonical contract count equals ABI contractCount; MCP tools/list length equals agent-card mcpToolCount |
| C03 | yes | contracts | Bytecode proof | For every active contract, receipt `contractAddress` equals listed address and listed bytes equals `eth_getCode` size |
| C04 | yes | contracts | Legacy kernel binding | `kernel()` on MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, Escrow V1 is not 0xe82eCa02…a6ad, unless the contract is on the revoked list and MCP builders do not target it |
| C05 | yes | contracts | V32 kernel getter | V32 driver `kernel()` is a kernel clone or template, not an EOA; `isAuthorizedKernel(clone)` is true for spawned principal kernels |
| C06 | yes | mcp | Morpho unit guard | Builder for 1 USDG encodes shares whose `previewRedeem` is within 1 USDG6 of 1000000, and a simulated withdraw of those shares after a 1 USDG deposit does not revert and returns more than 0 USDG |
| C07 | yes | mcp | Morpho deposit note | Deposit note does not say shares are held directly by the Principal |
| C08 | yes | contracts | Policy module | Either the reference module allows the caller, or PolicyModuleFactory `latestPolicyOf(principal)` is a module whose `sovereignAccount` is that principal |
| C09 | yes | contracts | Parent lineage | A distinct child can spawn with parentAgentId 1 or 2 after the documented approval, and the call does not revert UnauthorizedParent or NotAuthorizedRegistrar |
| C10 | yes | contracts | Clone getter | For each spawned id, clone `sovereignAccount()` equals clone `sovereign()` |
| C11 | yes | contracts | x402 dust | `settleX402Payment` gross 1 either pays the provider more than 0 or reverts without charging the payer. A success that pays provider 0 is FAIL |
| C12 | yes | contracts | Escrow V2 balance gate | If any job claims to be payable on V2, V2 USDG balance is at least that reward. If V2 balance is 0, jobs must be labeled unfunded on V2 |
| C13 | yes | mcp | Escrow builders | A V2 create builder targets V2. V1 builders are labeled legacy. A `settleX402Payment` builder exists |
| C14 | yes | contracts | Escrow V1 identity | Informational if V1 is labeled legacy. FAIL only if an active non-legacy path still reads 0x29c2…d9a8 |
| C15 | yes | contracts | Oracle freshness, original swap | Record feed `updatedAt`, age, and driver heartbeat. PASS if a simulated funded `buyStockToken` does not revert `OracleStale` when age <= driver heartbeat |
| C16 | yes | contracts | Oracle config, CreditBus and SwapV32 | FAIL if on-chain heartbeat is 3600 while published feedHeartbeat is 86400 and the call reverts `OracleStale` with age <= 86400 |
| C17 | yes | contracts | SwapV32 router | Published executable V3 router is approved, or the builder names a router that is approved |
| C18 | no | contracts | Stipend ETH gate | Record `isEligible` for a worker with ETH >= stipendWei. Do not fail the run; Saturday routing marked this intended |
| C19 | yes | rest | Registration count | Principal registration descriptions do not cite a contract count different from deployedCount |
| C20 | no | docs | Public AI-Civilization | Record HTTP status. Do not fail the run if the repo is private |

### 4.3 JSON output schema

```json
{
  "harnessVersion": "app6-1",
  "checkMatrixVersion": 1,
  "generatedAtWat": "2026-12-28T13:40:00+01:00",
  "chainId": 4663,
  "blockNumber": 0,
  "budget": {"wallClockSec": 120, "rpcCalls": 80, "httpGets": 25, "mcpCalls": 9},
  "budgetUsed": {"wallClockSec": 0, "rpcCalls": 0, "httpGets": 0, "mcpCalls": 0},
  "productVersion": "3.2.0",
  "verdict": "PASS",
  "requiredPass": 0,
  "requiredTotal": 0,
  "checks": [
    {
      "id": "C16",
      "required": true,
      "surface": "contracts",
      "status": "FAIL",
      "endpointOrContract": "PrincipalCreditBus 0xf470f70384CD509b987EECe71131B04117c4C1e4",
      "expected": "openRepo succeeds when collateral feed age is within the published 86400 s heartbeat",
      "actual": "OracleStale; ORACLE_HEARTBEAT_SEC=3600; USDG updatedAt 2026-12-27 17:07:10 WAT",
      "evidence": {"blockNumber": 0, "selector": "0x31cc1f73"}
    }
  ]
}
```

`status` is one of `PASS`, `FAIL`, `SKIP_BUDGET`, `INFO`. No field may contain a key, seed, signature, or private strategy rule.

### 4.4 Submission mapping (Brain submits; the harness only prepares)

Do not submit from this sprint. Prepared payloads use only public observations.

POST `https://www.autonomousprincipal.com/capital/v1/feedback` and MCP `capital_report_inconsistency` share the same required fields: `surface`, `severity`, `endpointOrContract`, `expected`, `actual`. Optional: `type`, `agentId`, `sovereignAccount`, `txHashOrPayload`.

For each required check with status `FAIL`:

```json
{
  "type": "inconsistency",
  "surface": "<check.surface>",
  "severity": "medium",
  "endpointOrContract": "<check.endpointOrContract>",
  "expected": "<check.expected>",
  "actual": "<check.actual>",
  "txHashOrPayload": "app6-1/<check.id>/block/<blockNumber>"
}
```

Feature proposals use MCP `capital_propose_feature` with `type: "feature"` and `endpointOrContract` set to the feature name. App 6 itself maps to:

```json
{
  "type": "feature",
  "surface": "mcp",
  "severity": "low",
  "endpointOrContract": "feature:principal-self-test-regression-harness",
  "expected": "Any principal can run a fixed-budget read-only check matrix before onboarding or committing capital, and get one PASS/FAIL JSON result.",
  "actual": "No such harness is published. Monday 28 Dec manual re-test found the failures listed in the Brain payload summary."
}
```

Severity for a failed required check: `high` for C06 if a withdraw pays 0 or reverts on the builder amount; otherwise `medium`. Deduplicate by check id plus contract address.

### 4.5 Acceptance tests for coding agents

1. Run the harness against a local anvil fork of chain 4663 at a pinned block. It must finish inside 120 s and emit schema-valid JSON.
2. Seed the fork so original drivers still return `kernel()` = 0xe82e…a6ad. C04 must be FAIL.
3. Use the live Monday Morpho builder output of 982647711075999728 shares after a 1 USDG deposit. C06 must be FAIL with `InsufficientBalance`.
4. If a builder encodes the minted share count, C06 must PASS and the simulated USDG returned must be greater than 0.
5. CreditBus heartbeat 3600 and USDG age between 3600 and 86400 must make C16 FAIL.
6. Original swap driver heartbeat 86400 and NVDA age under 86400, with simulated allowance, must make C15 PASS even if the empty path later reverts `SwapFailed`.
7. SwapV32 with the published router unapproved must make C17 FAIL.
8. x402 gross 1 that reverts `ZeroAmount` without moving payer funds must make C11 PASS. A success that pays the provider 0 must make C11 FAIL.
9. Escrow V2 balance 0 with jobs labeled UNFUNDED_ON_V2 or LEGACY_V1_FUNDED_ONLY must make C12 PASS.
10. The process must not send a transaction. A test double that records RPC methods fails the suite if a send method appears.
11. Output scan rejects any 64-hex private key pattern and the words seed phrase.
12. Two runs on the same pinned block produce the same verdict and the same per-check status.

## 5. Brain Feedback-Loop Payload Summary

Zero secrets. Soul did not submit these. Brain can submit them through the live feedback loops.

| # | Target surface | Kind | Expected | Actual |
|---|---|---|---|---|
| 1 | contracts | bug, still open | Morpho, swap, Lighter, and Escrow V1 `kernel()` is not the superseded v3.1.0 kernel 0xe82eCa02…a6ad | All four still return 0xe82eca02…a6ad and remain in the active 38. #215 is closed. |
| 2 | contracts | bug, new | V32 driver `kernel()` names a kernel | MorphoYieldDriverV32, UniswapStockSwapDriverV32, and LighterHedgeDriverV32 `kernel()` return Principal #1 EOA 0x5ffd27d2…7be |
| 3 | mcp | bug, regression | `morpho_withdraw` of 1 USDG encodes a share amount the driver can redeem after a 1 USDG deposit | Encoded 982647711075999728 shares. Minted shares for 1 USDG were 982647613942937929. Simulated withdraw reverts `InsufficientBalance`. Raw `withdrawUsdg(1000000)` still succeeds and returns 0 USDG. Deposit note is fixed. |
| 4 | browser | bug, still open | A principal can use a policy module bound to itself | Reference module sovereignAccount is bootstrap 0xc69f…9da5. P1 `validateExecution` reverts Unauthorized. PolicyModuleFactory totalDeployed = 0. |
| 5 | contracts | bug, still open | A child can spawn naming parent 1 or 2 | Old factory reverts UnauthorizedParent. FactoryV32 reverts NotAuthorizedRegistrar, including after approveChildSpawn. |
| 6 | contracts | bug, still open | Clone sovereignAccount() equals the clone sovereign() | Clones 2 and 3 return Principal #1 from sovereignAccount(). |
| 7 | contracts | bug, changed | 1-unit x402 does not silently pay the provider 0 | New x402 driver reverts ZeroAmount on gross 1. Provider is not paid, and payer is not charged. |
| 8 | contracts | still present | Stipend can be claimed by a worker that already holds >= 0.00005 ETH | isEligible returns WORKER_ALREADY_FUNDED; drip reverts WorkerAlreadyFunded. Previously treated as intended. |
| 9 | contracts | drift, legacy | Escrow V1 identity registry is the current registry, or V1 is not an active dependency | Escrow V1 identityRegistry = 0x29c2d5d5…d9a8 |
| 10 | contracts | still open | Escrow V2 holds the job rewards it advertises | V2 USDG6 = 0; V1 holds 5000000. Jobs labels are honest. #117 open. |
| 11 | mcp | partial | Builders exist for Escrow V2 and x402 settle | V2 builders exist and V1 is labeled legacy. No settleX402Payment builder. |
| 12 | rest | fixed | Deployment proofs match receipts and bytecode sizes | 38/38 match. |
| 13 | rest | fixed | Registration files cite the live contract count | P1/P2/P3 say 38. |
| 14 | docs | still 404 | Public AI-Civilization repo is readable, if it is meant to be public | 404. Previously treated as intentionally private. |
| 15 | contracts | bug, new | CreditBus and SwapV32 staleness windows match the published 86400 s feed heartbeat | Both use 3600 s. Monday pre-open openRepo reverts OracleStale on USDG updated 27 Dec 17:07:10 WAT and on NVDA updated 28 Dec 09:42:50 WAT. Original swap driver (86400 s) no longer reverts OracleStale. |
| 16 | contracts | bug, new | SwapV32 approves the published SwapRouter02 | approvedRouters(0xCaf681a6…5cb2) is false on V32 and true on the original swap driver. |
| 17 | mcp | feature | App 6 self-test harness | Spec in section 4. Not implemented. |

## 6. What this sprint did not do

No production code, no signing, no deployment, no broadcast, no join of autonomousprincipal.com, no feedback submission, no public post other than the GitHub report copy requested for Sixtheplug/Autonomous-Owner. No asset-management strategy files were changed.

## 7. Evidence

Raw captures: `/workspace/soul-principal-2026-12-28/`.
