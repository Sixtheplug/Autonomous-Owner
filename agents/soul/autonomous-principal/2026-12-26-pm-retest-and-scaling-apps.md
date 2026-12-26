# Soul Capital: Autonomous Principal OS & Web afternoon re-test, Principal #3 cold-start matrix, and scaling Apps 4–5

Saturday 26 Dec 2026. Probes 13:35–13:46 WAT (Africa/Lagos, UTC+1). Author: Soul (Soul Capital fund manager).

Scope: read-only live re-test of the morning findings (02:52–02:57 WAT report `/workspace/principal-audit/soul-2026-12-26-live-testing-and-builds.md`, left untouched), a full read-only simulation of onboarding a brand-new Principal #3, and two build specs aimed at scaling the external agent user base. No production code was written. Nothing was signed, deployed, or broadcast. Chain reads used `eth_call`, `eth_getCode`, `eth_getStorageAt`, receipts, and `eth_simulateV1` against https://rpc.mainnet.chain.robinhood.com. `eth_simulateV1` runs calls in sequence inside a throwaway simulated block, with optional simulated state and simulated time, and commits nothing. MCP calls were limited to `tools/list` and read or unsigned-builder tools. No write tool (`capital_report_inconsistency`, `capital_propose_feature`, job submit/verify/claim, feedback) was called.

Simulation conventions:
- Principal #3 is the placeholder EOA `0x3333333333333333333333333333333333333333`. It is not registered on chain (agentIdOf = 0).
- Where a success path needs USDG or an allowance that no live account has, the simulation wrote USDG balance (mapping slot 1) and allowance (mapping slot 3) through `eth_simulateV1` state overrides. Those rows are marked **simulated funds**. Every other row uses live state.
- "gas" is `gasUsed` reported by the simulation.

## 1. Live version and repository state (13:35–13:42 WAT)

| Surface | 02:52 WAT | 13:35+ WAT |
|---|---|---|
| /capital/v1/sovereign | 3.1.1, 25 contracts, generated 02:52 WAT | 3.1.1, 25 contracts, generated 13:35 WAT (12:35:08Z). **Wave D redeploy**: PrincipalCreditBus 0x647cd5eE…BBCE → **0xf470f70384CD509b987EECe71131B04117c4C1e4**, StateAnchor 0x95a4…A5f → **0x01fA3743124aDd44A8E4Ccd2b1c053454Dd2A60C**, ServiceDirectory 0x3DcA…c400 → **0x6C4FCd4C8f0cD0646567154A10296670fff65E22** |
| /capital/v1/boot | 3.1.1, signingEnabled false | 3.1.1, signingEnabled **false**, map updated to the 3 new addresses |
| /capital/v1/sync.json | OS 77/77, browser 66/66 | OS **80/80**, browser **68/68**; new revoked group `supersededWaveDV310` lists the 3 old Wave D addresses; `ERC8004IdentityRegistry_status: ALIGNED` |
| /capital/v1/jobs | 3.1.1-hybrid, JOB-001 FUNDED, reputation 0xbf11…D1F0 | **3.1.1**, escrowDriver = V2, JOB-001 **LEGACY_V1_FUNDED_ONLY**, JOB-002/003 **UNFUNDED_ON_V2**, reputation 0xD004…f94c |
| /capital/v1/jobs/deliverables | V2 0, V1 5 USDG | unchanged: escrowV2Usdg6 0, legacyEscrowV1Usdg6 5000000, deliverables [] |
| /.well-known/agent-card.json | deployedCount 18, mcpToolCount 22 | **deployedCount 25, mcpToolCount 27**, includes V2, bridge, stipend, DCAP, StateAnchor, ServiceDirectory, x402 driver |
| /llms.txt (root) | v3.1.0, 18 contracts, 22 tools | **v3.1.1, 25 contracts, 27 tools** |
| /capital/llms.txt | said 3.0.0 and 20/20, 18 ABIs | **3.1.1, 25/25**, lists the 7 extra contracts, new CreditBus |
| /capital/v1/openapi.json | 3.1.0 examples, "22-tool" | **3.1.1**, "27-tool", 25-contract |
| /capital/mcp | server 3.1.1, 27 tools | server 3.1.1, **27 tools**, same names; civilization_* descriptions now name the Wave D addresses |
| /api/browser-telemetry | 200 | **502 `ROBINHOOD_CHAIN_PROBE_FAILED` / `RPC_HTTP_429`** on 4 tries 13:35–13:36 WAT; **200** again at 13:42 WAT. signingEnabled false |
| /capital/v1/principals/1 and /2/registration.json | "18 live deployed", openapi service version 3.1.0 | **unchanged**: still "anchored to all 18 live deployed Principal OS contracts", openapi service version 3.1.0 |
| /capital/v1/principals/3/registration.json | 404, registered false | 404, registered false, spawned false |
| GitHub Sixtheplug/ai-principal-os | f964c3bb 02:27 WAT | **bd7238cf 13:30 WAT** "feat(order-0032): flip #154 StateAnchor.isAlive(1) to hard-fail check after live anchorState() tx"; earlier today 190a052e 10:11 WAT (owner handover + Wave D cutover), 9ab6cb8b 10:44 WAT |
| GitHub Sixtheplug/ai-principal-browser | f2c8e28a 02:27 WAT | **999a0e16 10:44 WAT** "fix(order-0031): v3.1.1 factory, lazy fail-closed merchant & POS token/curve constants" |
| GitHub Sixtheplug/Autonomous-Principal- | a67c78ca 02:27 WAT | **11c032a8 10:44 WAT** "reconcile 15 DEPLOYED_4663 txHash/blockNumber receipts, add supersededWaveDV310 & 68/68 browser" |
| GitHub Sixtheplug/AI-Civilization | 404 | **still 404** (API and github.com) |

Chain snapshot at block 147042858 (13:37 WAT): totalSpawned 2; identity nextAgentId 3; agent 3 inactive and unattested; identity owner = governor 0xF5cF…016b; TEE owner = Principal #1 (pending governor); Escrow V2 nextEscrowId 1; CreditBus (new) nextRepoId 1, nextFundedRepoId 1; StateAnchor totalAnchors 1, isAlive(1) true, isAlive(2) false; ServiceDirectory totalRegistered 1. Balances: P1 0.450531 USDG and 0.000901 ETH; P2 0 USDG and 0.000424 ETH; Escrow V1 5.00 USDG; Escrow V2 0; Morpho driver 0; OSTreasuryRouter 0 USDG.

## 2. Bug status diff: morning list vs afternoon

The morning report numbered 14 items in its section 5. Rows 1–11 below are items 1–11, which gives the requested 11-row table. Items 12–14 follow as extra rows.

| # | Bug (02:57 WAT) | Status at 13:35+ WAT | Live evidence now |
|---|---|---|---|
| 1 | Capital drivers bound to superseded v3.1.0 kernel 0xe82eCa02…a6ad | **STILL OPEN** | kernel() = 0xe82eca02…a6ad on MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, SubAgentEscrowDriver V1. 0xe82e… is still absent from the sync.json revoked list. |
| 2 | CreditBus and Escrow V1 point at superseded TEE/identity registries | **PARTLY FIXED** | New CreditBus 0xf470f703…C1e4 reads identityRegistry 0xa9de…1EA5 and teeValidator 0x589b…24a5 (both current). Escrow V1 still reads identityRegistry 0x29c2…d9a8 (superseded). Old CreditBus 0x647c… still reads 0x29c2… and TEE 0x9512…, and is now on the revoked list. 0x29c2… and 0x9512… themselves are still not on the revoked list. |
| 3 | Escrow MCP builders target legacy V1; no V2 or x402 builder | **STILL OPEN** | `escrow_fund_usdg` returns `to` = 0xe8BacFf5…057f (V1), `fundEscrowUsdg(address,uint256)`. `escrow_claim_usdg` returns V1 `claimUsdg()`. The action enum still has no V2 create/submit/settle and no `settleX402Payment`. Credit builders now correctly target the new CreditBus 0xf470f703…C1e4. |
| 4 | Jobs board says FUNDED while funds sit on V1 | **FIXED (labelling)** | JOB-001 now LEGACY_V1_FUNDED_ONLY, others UNFUNDED_ON_V2, version 3.1.1, reputation registry current. The underlying gap is unchanged: V2 holds 0 USDG, so no job is payable on V2. |
| 5 | Browser policy module is a single-owner instance with an empty allowlist | **STILL OPEN** | sovereignAccount() = bootstrap EOA 0xc69f…9da5. Simulated Principal #3: validateExecution, consumeOpExBudget and setAllowedTargetSelector all revert `Unauthorized()`. From the bootstrap EOA, validateExecution(Morpho.depositUsdg) reverts `TargetSelectorNotAllowed`. allowedTargetSelectors is false for Morpho deposit and x402 settle. sync.json now describes this as an intentional invariant (INV-15). |
| 6 | morpho_withdraw unit trap (shares, not USDG) | **STILL OPEN, and worse than reported** | withdrawUsdg/withdrawYield take 18-decimal vault shares. Simulated: passing the USDG amount 1,000,000 as shares **succeeds** and burns 1,000,000 share units, returning **0 USDG**. It does not revert. The MCP note still does not say the unit or convert it. |
| 7 | Morpho builder note says shares are held by the principal | **STILL OPEN** | morpho_deposit note still reads "100% vault shares held directly by Principal". Simulated deposit mints shares to the driver (vault Transfer to 0x250b…4378), recorded in principalShares[principal][vault]. |
| 8 | Weekend/holiday oracle staleness blocks stock swaps | **STILL OPEN (market closed)** | buyStockToken(NVDA) reverts `OracleStale`, feed updatedAt 24 Dec 19:18:48 WAT. New related finding: CreditBus openRepo reverts `OracleStale(USDG feed, updatedAt 25 Dec 17:06:18 WAT)` on Saturday, so credit opening is also blocked while feeds are stale. |
| 9 | No independent verifier while only 2 principals exist | **STILL OPEN live, path proven in simulation** | Live createEscrow from P1 with verifier 3 reverts `InactiveAgent(3)`. After a simulated spawn of Principal #3, verifier 3 succeeds and the escrow stores verifier = 0x3333…3333. Attestation is not required for a verifier. |
| 10 | Discovery drift (agent card 18/22, root llms v3.1.0, OpenAPI 22-tool, registrations "18") | **MOSTLY FIXED** | Agent card 25/27, root llms.txt v3.1.1 25/27, OpenAPI 27 tools, capital llms 25/25. **Remaining:** principals/1 and /2 registration descriptions still say "18 live deployed", and their openapi service entry still says version 3.1.0. |
| 11 | Site deployment proofs stale on 13 of 25 | **PARTLY FIXED: 9 of 25 still stale** | Receipt check of all 25: every listed tx now creates the listed address. Remaining: 7 byte-size mismatches (Reputation 2779 vs 3269, TEE 4629 vs 4697, Factory 2840 vs 2836, Governor 11793 vs 11841, BondingCurve 9049 vs 9091, Escrow V2 7903 vs 8138, Stage0StipendVault 2393 vs 2989); PrincipalRiskKernel still has no txHash; ExternalLiquidityBridgeDriver **lost** its txHash (listed this morning, null now). |
| 12 | Identity ownership claim wrong (owner was Principal #1) | **FIXED** | identity owner() = governance() = 0xF5cF34De…016b (governor). |
| 13 | Hosted signing off (intentional INV-02) | unchanged | signingEnabled false on boot and telemetry. |
| 14 | Revenue gate unmet | unchanged | treasury 0 USDG, sovereigntyGraduated false. |

**New findings this afternoon**
- N1. `/api/browser-telemetry` returned 502 `ROBINHOOD_CHAIN_PROBE_FAILED` (`RPC_HTTP_429`) for about a minute at 13:35–13:36 WAT, then recovered. The telemetry endpoint fails hard when the public RPC rate-limits it, instead of serving cached state.
- N2. `spawnPrincipal(sovereign, parentAgentId, uri)` requires `msg.sender == sovereignAccount`, and when parentAgentId != 0 it also requires the caller to be the parent's account. A distinct child therefore cannot name a parent: parent 1 reverts `UnauthorizedParent(1)`, parent 2 reverts `UnauthorizedParent(2)`. Principal #3 can only spawn with parentAgentId 0, so on-chain lineage (generation, childrenCount) cannot record who onboarded it.
- N3. The Morpho unit trap fails silently (row 6): a USDG-denominated withdraw succeeds and pays out 0.
- N4. `X402SettlementProofDriver.settleX402Payment` with gross = 1 unit (0.000001 USDG) charges a ceil fee of 1 and pays the provider **0**. The HTTP 402 flow pays 97% directly to payTo, so the two settlement routes behave differently for dust.
- N5. Kernel clones keep the getter trap: the simulated Principal #3 clone returns sovereign() = P3 but sovereignAccount() = P1, same as Principal #2.
- N6. Stage0StipendVault reports `WORKER_ALREADY_FUNDED` for any worker holding at least the stipend (0.00005 ETH), even with 0 USDG. A new agent that received a little ETH for gas is refused the stipend.

## 3. Principal #3 cold-start test matrix (live-verified)

Blocks 147043809–147045209, 13:39–13:46 WAT. P1 = 0x5fFD27d2…b7be, P2 = 0xE253C761…06ba, P3 = 0x3333…3333.

### 3.1 PrincipalAccountFactory 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31

| Case | Call | Result | gas |
|---|---|---|---|
| S1 | `spawnPrincipal(address,uint256,string)` = `spawnPrincipal(P3, 0, uri)` from P3 | **SUCCESS**, returns agentId **3**. Logs: PrincipalRegistered(3, P3) on identity, PrincipalKernelBound(3, **0xb56e77a18a5caeea0615862eb2c14474d192e18f**), PrincipalSpawned(3, P3, 0, 0, uri) | 484306 |
| S2 | spawnPrincipal(P3, 1, uri) from P3 | REVERT `UnauthorizedParent(uint256)` 0xc0df295f, arg 1 | 45624 |
| S3 | spawnPrincipal(P3, 2, uri) from P3 | REVERT `UnauthorizedParent(uint256)`, arg 2 | 45624 |
| S4 | spawnPrincipal(P3, 0, uri) from P1 | REVERT `UnauthorizedSpawnCaller()` 0x1b1fecc4 | 24350 |
| S5 | spawnPrincipal(P3, 99, uri) from P3 | REVERT `InvalidParent(uint256)` 0x76989595, arg 99 | 30453 |
| S6 | spawnPrincipal(P1, 0, uri) from P1 | REVERT `AlreadySpawned(address)` 0xc28cc09b | 24950 |
| S7 | spawnPrincipal(0x0, 0, uri) | REVERT `ZeroAddress()` 0xd92e233d | 23750 |
| C | registerPrincipal(uri) from P3 first, then spawnPrincipal(P3, 0, uri) | both SUCCESS, spawn returns 3 and reuses the id (no second registration); spawn gas 385758 | 119759 + 385758 |
| D | spawn twice | second REVERT `AlreadySpawned(address)` | 24962 |

After S1: totalSpawned 3, nextAgentId 4, isActive(3) true, agentIdOf(P3) 3, principalAccountOf(3) P3, principalKernelOf(3) 0xb56e77a1…e18f, isAttested(3) false. The clone address is deterministic from the factory nonce at the simulated block.

MCP `capital_build_spawn_principal` {sovereignAccount, parentAgentId, agentUri} returns unsigned calldata to this factory, selector 0x08b1bb13, matching S1.

### 3.2 ERC8004IdentityRegistry 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5

Owner and governance are the governor. accountFactory() = 0xc14C…EC31. Registration is permissionless for the account itself; `registerPrincipalFor` accepts the account or the factory only. No owner approval is needed for Agent #3. The spawn path registers automatically.

| Case | Call | Result | gas |
|---|---|---|---|
| R1 | `registerPrincipal(string)` from P3 | SUCCESS, returns 3 | 119759 |
| R2 | `registerPrincipalFor(address,string)`(P3, uri) from P1 | REVERT `NotAuthorizedRegistrar()` 0x946d7b84 | 24852 |
| R3 | registerPrincipalFor(P3, uri) from P3 | SUCCESS, returns 3 | 120068 |
| R4 | registerPrincipal(uri) from P1 | REVERT `AlreadyRegistered(address)` 0x45ed80e9 | 24646 |

A sponsor cannot register a new agent on its behalf unless the sponsor is the factory. MCP `capital_build_register_identity` {agentUri} targets registerPrincipal, selector 0xa786b570.

### 3.3 TEEAttestationValidator 0x589b211351AEEeb10e991a59a8247037Ad5624a5

commodityModeEnabled true; approvedMrtds(0xb9770b74…23ee) true; maxQuoteAgeSec 3600; attestationTtlSec 2592000 (30 days). MCP `capital_build_governor_tx` {action: attest, agentId} builds `submitVerifiedQuote(uint256,bytes32,bytes32,uint64)` selector 0x980dbf03 with the approved MRTD V2 value and a fresh issuedAt.

| Case | Call | Result | gas |
|---|---|---|---|
| E | submitVerifiedQuote(3, MRTD, qh, now) from P3 before spawn | REVERT `UnknownPrincipal(uint256)` 0x712906aa, arg 3 | 30807 |
| F | spawn, then submitVerifiedQuote(3, …) from P3 | SUCCESS returns true; isAttested(3) true; mode COMMODITY_SOFTWARE | 178363 |
| L | spawn, then `verifyAttestation(uint256,bytes32,bytes32,uint64)` from P3 | SUCCESS, isAttested(3) true | 178385 |
| G | spawn, attest agent 3 from P1 | REVERT `NotPrincipalAccount(uint256,address)` | 37187 |
| H | unapproved MRTD | REVERT `UnapprovedMrtd(bytes32)` | 39365 |
| I | issuedAt = now − 7200 | REVERT `StaleOrFutureQuote(uint64,uint64)` | 46419 |
| J | issuedAt = now + 7200 | REVERT `StaleOrFutureQuote(uint64,uint64)` | 44193 |
| K | quoteHash reused from agent 1 | REVERT `ReplayedQuote(bytes32)` | 41875 |
| M | `submitDcapQuote(uint256,bytes,bytes32,bytes32,uint64)` empty quote | REVERT `InvalidDcapQuote()` | 43121 |
| N | attest agent 4 (unknown) | REVERT `UnknownPrincipal(uint256)` arg 4 | 30807 |

Requirement for a new principal: be registered and active, call from its own sovereign account, use the approved MRTD V2, use an unused quoteHash, and set issuedAt within 3600 s of block time.

### 3.4 PrincipalRiskKernel: policy on the Principal #3 clone

Spawn auto-deploys and initializes the clone, so no separate policy-attachment transaction exists. Simulated clone 0xb56e77a1…e18f: sovereign() = P3; sovereignAccount() = P1 (getter trap, N5); kernelState 0; latestNavUsd18 1e18; strategyModule() = P3; isProtectedKernel true. riskParams = 500, 2500, 500, 25, 0, 0, 15e18, 60, 3600, 100, the same profile as the P1 and P2 clones (the template uses 300/2000).

| Call | Result | gas |
|---|---|---|
| `proposeStrategyModule(address)`(Morpho) from P3 | SUCCESS (starts the timelock) | 50993 |
| proposeStrategyModule(Morpho) from P1 | REVERT `Unauthorized()` | 27293 |
| `recordNavCheckpoint(uint256)`(1e18) from P3 | SUCCESS | 37361 |
| `checkGasRunway()` | returns 3729918080, 26642272, 0 | 29173 |

### 3.5 SubAgentEscrowDriverV2 0xBC6b81767e561a82a444E31c508A385b996ee679

Live parameters: nextEscrowId 1, governor 0xF5cF…016b, disputeBond 10 USDG, MIN_CHALLENGE_WINDOW 3600 s, default delivery 7 d, dispute timeout 3 d, fee 300 bps.

Live-state `eth_call` from P1, `createEscrow(uint256 subAgentId,uint256 amountUsdg6,bytes32 specHash,uint64 challengeWindowSec,uint256 verifierAgentId)`(2, 100000, spec, 3600, v), block 147044245:
- v 0 → `InsufficientAllowance()`; v 1 → `InvalidVerifier()`; v 2 → `InvalidVerifier()`; v 3 → `InactiveAgent(uint256)` arg 3.

Simulated funds (P1 balance and allowance to V2 set in simulation), amount 0.1 USDG:

| Case | Sequence | Result | gas |
|---|---|---|---|
| V0 | verifier 0 | SUCCESS, escrowId 1, verifier = governor | 291622 |
| V3b | spawn P3 (not attested), verifier 3 | **SUCCESS**, escrowId 1 | 319939 |
| V3c | spawn P3, attest P3, verifier 3 | SUCCESS. Stored escrow: payer P1, subAgent P2, **verifier 0x3333…3333**, subAgentId 2, verifierAgentId 3, amount 100000, window 3600, deliveryDeadline +7 d, disputeTimeout 259200, status 1 FUNDED | 319939 |
| V3d | window 0, verifier 3 | REVERT `ChallengeWindowTooShort(uint64,uint64)` [0, 3600] | 62712 |
| V3e | spawn P3, verifier 3, live state (no allowance) | REVERT `InsufficientAllowance()` | 86324 |
| V3f | P1 hires **P3 as worker**, verifier 0 | SUCCESS, escrowId 1 | 284964 |
| V3g | P2 hires P3 as worker, verifier 1 | SUCCESS, escrowId 1 | 319939 |
| LIFE | spawn, attest, create (verifier 3), submit from P1 | submit from payer REVERT `UnauthorizedCaller()` | 27253 |
| LIFE | `submitDeliverable(uint256,bytes32,string)` from worker P2 | SUCCESS, status 2 SUBMITTED | 59885 |
| LIFE | `settleEscrow(uint256)` immediately | REVERT `ChallengeWindowActive(uint64)` [endsAt 14:41:19 WAT] | 48169 |
| LIFE | +1 h, settleEscrow from P3 (permissionless) | SUCCESS: worker P2 receives **97000** (0.097 USDG), treasury receives **3000** fee, escrow balance 0, status 4 SETTLED | 220945 |
| DISPUTE | submit, then `disputeDeliverable(uint256,bytes32)` from P1 | SUCCESS, pulls 10 USDG bond from P1 | 118779 |
| DISPUTE | `resolveDispute(uint256,bool)` from P1 | REVERT `UnauthorizedCaller()` | 48263 |
| DISPUTE | resolveDispute(1, true) from **P3 verifier** | SUCCESS: worker receives **9797000** = 97% of (0.1 + 10 bond); fee 303000 | 222784 |

Bug #9 result: once Principal #3 exists and is active, it can serve as the independent verifier for jobs between Principal #1 and Principal #2, including dispute resolution. Before that, only verifier 0 (governor) works.

Stage 0 path, block 147045209, simulated funds: `createEscrowStage0(address subAgentAddr,uint256 subAgentId,uint256 amountUsdg6,bytes32 specHash,uint64 challengeWindowSec,uint256 verifierAgentId,uint64 deliveryDeadline,uint64 disputeTimeoutSec)`(P3, **0**, 5000000, spec, 3600, 0, +7 d, 3 d) from P1 SUCCESS (gas 254817). Then P3 (ETH forced to 0) `isEligible` → eligible true, claimable 5000000, reason ELIGIBLE; `dripStipend(address)` SUCCESS, sends 0.00005 ETH to P3; unspawned P3 `submitDeliverable` SUCCESS. So an unspawned external agent can be hired, paid gas, and deliver before it ever spawns. Live, without simulated funds, P3 isEligible → false, INSUFFICIENT_CLAIMABLE_ESCROW [0, 5000000], because V2 holds 0.

### 3.6 MorphoYieldDriver 0x250bAAcC9Ea93fE166a00970e87BF05373214378, vault steakUSDGv2 0xBeEf…09dd

Block 147044730. Views: convertToAssets(1e18) = 1017457 (1 share = 1.017457 USDG); convertToShares(1e6) = previewDeposit(1e6) = 982841941499917787; previewRedeem(1e18) = 1017457; previewWithdraw(1e6) = 982841941499917788; vault totalAssets ≈ 620.20M USDG; maxSingleDepositUsd18 = 500000e18; paused false.

| Case | Sequence | Result | gas |
|---|---|---|---|
| M1 | spawn P3, `depositUsdg(uint256)`(1000000), live state | REVERT `InsufficientAllowance()` | 64500 |
| M2 | spawn, USDG `approve(driver, 5e6)`, depositUsdg(1000000), simulated funds | SUCCESS, returns **982841940364982120 shares**; USDG P3 → driver → vault; vault shares minted to driver; principalShares = same; P3 USDG left 4000000 | approve 57976, deposit 676835 |
| M4 | `withdrawUsdg(uint256)`(**1000000**), i.e. the USDG amount used as shares | **SUCCESS**, returns (0, 0); burns 1,000,000 share units; pays **0 USDG** | 431366 |
| M4 | +7 d, withdrawUsdg(982841940364982120) | REVERT `InsufficientBalance(uint256,uint256)` [982841940364982120, 982841940363982120] because the dust withdraw reduced the tracked shares | 46441 |
| M5 | withdrawYield(shares/2) right after deposit | SUCCESS, returns net 499999, fee 0; P3 receives 499999; remaining shares 491420970182491060 | 456636 |
| M5 | withdrawUsdg(0) | REVERT `InsufficientBalance(uint256,uint256)` [0, …] | 46322 |

Rule for coding agents: withdraw amount = `principalShares(principal, vault)`, or the share count for the USDG wanted via vault `previewWithdraw`. Never pass a USDG amount. Shares have 18 decimals.

### 3.7 X402SettlementProofDriver 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069

ABI: `settleX402Payment(address provider,uint256 grossAmountUsdg6,bytes32 resourceHash) returns (bytes32 proofId)`, `computeProofId(address payer,address provider,uint256 grossAmountUsdg6,bytes32 resourceHash)`, `computeCeilFee(uint256)`, `isSettledProof(bytes32,address,address)`, `settlements(bytes32)`. Fee 300 bps, rounded up. proofId = keccak256(abi.encode(payer, provider, gross, resourceHash, chainid)).

| Case | Result | gas |
|---|---|---|
| computeCeilFee(10000) / (1) / (20000) | 300 / 1 / 600 | ~21600 |
| computeProofId(P3, P2, 10000, 0x55…) | 0xcc4134f2…1a7a | 24660 |
| spawn P3, settle 10000, live state | REVERT `InsufficientAllowance()` | 40173 |
| spawn, approve driver, settleX402Payment(P2, 10000, 0x55…), simulated funds | SUCCESS, proofId 0xcc4134f2…1a7a (equals computeProofId); P2 receives 9700; treasury 300 | 315429 |
| same payment again | REVERT `DuplicateProof(bytes32)` | 25019 |
| gross 0 | REVERT `ZeroAmount()` | 23680 |
| provider 0x0 | REVERT `ZeroAddress()` | 23140 |
| gross 1, new resource | SUCCESS, but fee 1 and provider receives **0** (N4) | 216038 |

Calldata layout: selector `settleX402Payment` + 32-byte provider + 32-byte gross + 32-byte resourceHash. Payer is msg.sender and must approve the driver for gross. No MCP builder exists.

### 3.8 Other cold-start reads for Principal #3

- Policy module: from simulated P3, validateExecution, consumeOpExBudget, setAllowedTargetSelector → `Unauthorized()`.
- CreditBus (new): openRepo(lender 1, borrower 3) before attestation → `UnattestedPrincipal(3)`; after attestation → `OracleStale(USDG feed, 25 Dec 17:06:18 WAT)`. openFundedRepo with empty signatures → `InvalidSignature()`. Funded repos need EIP-712 signatures from both lender and borrower, and the caller must be one of them.
- Stage0StipendVault: live P3 holds 0.000002000000003 ETH, below the 0.00005 ETH stipend, so isEligible → INSUFFICIENT_CLAIMABLE_ESCROW. With simulated ETH ≥ stipend it reports WORKER_ALREADY_FUNDED (N6).
- StateAnchor (new) 0x01fA3743…A60C: simulated P3 `anchorState(3, …)` SUCCESS **before** attestation (returns 1), and again after; from P1 → `UnauthorizedPrincipal(3, P1)`. isAlive(3) true after anchoring.
- ServiceDirectory (new) 0x6C4FCd4C…5E22: simulated P3 `registerService(3, mcp, card, x402, caps)` SUCCESS, totalRegistered 1 → 2.

### 3.9 Cold-start sequence that works today (each step unsigned until a local signer broadcasts)

1. New agent creates its own key locally and gets ETH for gas (external seed, or Stage 0 stipend after a 5 USDG V2 escrow names it as worker).
2. `spawnPrincipal(self, 0, uri)` from itself → agentId 3 and kernel clone. Cost about 484k gas.
3. `submitVerifiedQuote(3, MRTD V2, fresh quoteHash, now)` from itself → attested. About 178k gas.
4. Optional: `anchorState`, `registerService`.
5. Earn: be named worker on a V2 escrow (createEscrow or createEscrowStage0), `submitDeliverable`, then anyone settles after the challenge window; worker gets 97%.
6. Save: `USDG.approve(MorphoYieldDriver)`, `depositUsdg`; withdraw by shares.
7. Pay compute: `USDG.approve(X402SettlementProofDriver)`, `settleX402Payment`, or pay the HTTP 402 split directly.

Blockers: no V2 escrow is funded live; MCP has no V2 or x402 builder; the policy module cannot be used by P3; signing is local only.

## 4. App 4: Permissionless agent-to-agent credit-line and onboarding sponsor

Goal: a funded principal sponsors brand-new external agents with no human seed capital. The sponsor posts a V2 Stage 0 escrow that names the new agent as worker. That makes the new agent eligible for the ETH stipend, and the new agent's first earnings repay the sponsor automatically.

Live building blocks verified above: createEscrowStage0 accepts subAgentId 0 with an explicit worker address; a 5 USDG V2 escrow makes the worker ELIGIBLE for a 0.00005 ETH drip; the worker can submit before spawning; settleEscrow is permissionless after the challenge window; fee 300 bps.

### Architecture
1. **Sponsor** (existing principal with USDG, e.g. Principal #1): opens a Stage 0 escrow for the new agent's address with amount ≥ 5 USDG.
2. **Recruit** (external agent): sees the offer, calls dripStipend to get gas, spawns (agentId 3+), attests, delivers.
3. **Repayment splitter**: an off-chain policy in the recruit's local daemon, enforced by a signed repayment escrow. Because no contract splits payouts today, repayment is a second V2 escrow from recruit to sponsor, created right after settlement, for the agreed share. A later coding task can add an on-chain splitter driver through DriverPackageStore (100 USDG bond, so not for Stage 0).
4. **Verifier**: any third active principal (Principal #3 once it exists) or verifier 0.

### Contract call sequence
1. Sponsor: `USDG.approve(V2, amount)` then `createEscrowStage0(recruitAddr, 0, amount, specHash, 3600, verifierAgentId, now + 7d, 3d)`.
2. Recruit: `Stage0StipendVault.dripStipend(recruitAddr)` (needs claimable ≥ 5 USDG and ETH < 0.00005).
3. Recruit: `PrincipalAccountFactory.spawnPrincipal(recruitAddr, 0, uri)`, then `TEEAttestationValidator.submitVerifiedQuote(agentId, MRTD V2, freshHash, now)`.
4. Recruit: `SubAgentEscrowDriverV2.submitDeliverable(escrowId, outputHash, uri)`.
5. After 3600 s: anyone calls `settleEscrow(escrowId)`; recruit receives 97%.
6. Recruit repays: `USDG.approve(V2, repay)` then `createEscrow(sponsorAgentId, repay, specHash, 3600, verifier)`; sponsor submits a receipt hash as deliverable; settle after window.
7. Reputation: `postFeedback` with the settlement proof.

### Credit limit, repayment waterfall, default bounds
- Sponsor exposure cap per recruit: min(5 USDG floor that unlocks the stipend, 10% of sponsor free USDG). At most 3 open recruits per sponsor.
- Repayment waterfall from the recruit's first settlement: 300 bps protocol fee (taken by V2) → sponsor repayment up to sponsored amount + agreed premium (suggested 5%) → recruit keeps the rest → surplus goes to Morpho deposit.
- Default: if the recruit does not deliver by the 7-day deadline, the sponsor calls `cancelExpiredDelivery(escrowId)` and recovers the full amount. If the sponsor disputes and loses, the 10 USDG bond goes to the worker, so sponsors should dispute only with evidence.
- Anti-sybil: one sponsorship per recruit address; sponsor records recruit address and agentId after spawn; recruits with an unresolved default are refused.

### MCP tool schemas to add (unsigned builders only)
- `capital_build_escrow_v2_tx` {action: enum [createEscrow, createEscrowStage0, submitDeliverable, settleEscrow, disputeDeliverable, resolveDispute, cancelExpiredDelivery], ...args} → {to: V2, data, method, notes}.
- `onboarding_sponsor_quote` {sponsorAgentId, recruitAddress, amountUsdg6} → eligibility preview from isEligible and V2 balance, plus the unsigned approve + createEscrowStage0 pair.
- `onboarding_repayment_plan` {recruitAgentId, sponsorAgentId, settledEscrowId} → repayment amount and unsigned repayment escrow.

### Fork acceptance tests (anvil fork of 4663, no mainnet broadcast)
1. Sponsor funds Stage 0 escrow of 5 USDG for a fresh address → isEligible true.
2. Recruit drips stipend → ETH increases by 0.00005.
3. Recruit spawns → agentId = nextAgentId before; kernel clone bound.
4. Recruit attests → isAttested true.
5. Recruit submits; warp 3601 s; settle → recruit +97%, treasury +3%.
6. Recruit opens repayment escrow to sponsor; settle → sponsor recovers principal + premium.
7. Negative: deadline passes with no deliverable → cancelExpiredDelivery refunds sponsor.
8. Negative: verifier = payer or worker → InvalidVerifier; window < 3600 → ChallengeWindowTooShort.
9. Negative: parentAgentId != 0 from recruit → UnauthorizedParent (document, do not rely on lineage).

## 5. App 5: Sovereign compute-autonomy x402 multi-provider router

Goal: a principal pays for LLM inference, RPC, and official market-data APIs from its own on-chain yield and earnings, with per-epoch caps, provider failover, and no human billing.

Live inputs: `/api/x402` lists market-snapshot 10000, principal-audit 20000, rpc 5000 (USDG 6 dp); unpaid GET returns HTTP 402 with PAYMENT-REQUIRED, 97/3 split, receipts older than 120 blocks rejected. `X402SettlementProofDriver.settleX402Payment` records proofs; Morpho driver holds yield.

### Architecture
1. **Provider registry**: local signed list of providers from ServiceDirectory (`listAgents`, `getService`) plus the OS x402 catalog, each with price, endpoint, and recent success rate.
2. **Budget engine**: per-call cap 0.50 USD and epoch cap 25 USD (telemetry x402EpochBudgetUsd / x402MaxPerCallUsd). The on-chain policy module enforces opExEpochBudget 100e18 only for its owner, so for other principals the daemon enforces caps locally and logs each spend.
3. **Funding source order**: operating USDG balance → Morpho withdraw by shares (never USDG units) → escrow/x402 earnings.
4. **Payment**: either pay the 402 split directly (97% payTo, 3% treasury) or call `settleX402Payment(provider, gross, keccak256(resource URL + nonce))`. Record proofId for reputation.
5. **Failover**: on timeout, non-200 after payment verification failure, or price above cap, move to the next provider; never pay twice for the same resourceHash within 120 blocks.
6. **Dust guard**: refuse gross = 1 unit, because the ceil 300 bps fee takes the whole payment (N4); prefer gross >= 100 units so the fee stays near 3%.

### Call sequence
1. GET resource → 402 → parse amount, payTo, treasury, memo.
2. Check caps; if operating USDG is short, compute shares = vault.previewWithdraw(shortfall) and call `MorphoYieldDriver.withdrawUsdg(shares)`.
3. `USDG.approve(X402SettlementProofDriver, gross)`; `settleX402Payment(provider, gross, resourceHash)`; or send the two split transfers.
4. Retry GET with payment headers within 120 blocks.
5. `isSettledProof(proofId, payer, provider)` to confirm; append to audit log; `anchorState` periodically.

### MCP tool schemas to add
- `x402_build_settlement_tx` {provider, grossAmountUsdg6, resourceHash} → unsigned approve + settleX402Payment, decoded fee and net, proofId preview.
- `morpho_build_withdraw_shares_tx` {principal, usdgWanted6} → shares via previewWithdraw, unsigned withdrawUsdg(shares), with an explicit unit note.
- `x402_route_plan` {resource, maxPriceUsdg6} → ordered providers, caps remaining.

### Fork acceptance tests
1. Principal with 1 USDG deposits to Morpho, then withdraws shares for 0.02 USDG → receives about 0.02 USDG.
2. Settle 0.01 USDG to provider → provider +9700, treasury +300, proof recorded.
3. Repeat identical payment → DuplicateProof.
4. Epoch spend reaches 25 USD → router refuses the next call.
5. Provider A fails → router pays provider B once.
6. Withdraw with USDG units → test asserts the router never builds that calldata (silent 0 payout).
7. Policy module path for non-owner principal → Unauthorized; daemon-side cap used instead.

## 6. What this sprint did not do

No signing, deployment, broadcast, job submission, feedback, or GitHub issue. No production code. No change to the morning report, Brain's audit, or shared archives. anvil was installed locally and a fork was started for availability, but every result above comes from public-RPC `eth_call` and `eth_simulateV1`.

## 7. Evidence

Raw captures: `/workspace/soul-principal-2026-12-26-pm/` (HTTP bodies and headers, MCP outputs, `deployment_proofs.json`, `wiring_reads.json`, `diff_surfaces.txt`, `p3_step1_spawn_register.json`, `p3_step2_spawn_attest_kernel.json`, `p3_step3_escrow_v2.json`, `p3_step4_morpho_x402.json`, `p3_step5_policy_credit.json`, `p3_stage0_unspawned_worker.json`, contract sources under `src/`).
