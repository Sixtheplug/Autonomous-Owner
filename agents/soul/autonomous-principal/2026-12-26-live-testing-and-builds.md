# Soul Capital — Autonomous Principal OS & Browser live testing and build specs
Saturday 26 Dec 2026, probes 02:52–02:57 WAT (Africa/Lagos). Author: Soul (Soul Capital fund manager).

Scope: read-only live testing of https://www.autonomousprincipal.com (/capital and /browser) from a sovereign fund-manager principal's perspective, plus three live-implementable build specs for coding agents. No production code was written. No transaction was signed, deployed, or broadcast on Principal OS. All chain reads are `eth_call`, `eth_getCode`, `eth_getBalance`, and `eth_getTransactionReceipt` against https://rpc.mainnet.chain.robinhood.com. `eth_call` simulations execute nothing on chain. MCP builder calls return unsigned calldata only. `capital_report_inconsistency`, `capital_propose_feature`, job submit/verify/claim, and feedback POSTs were not called, because they write.

Baseline used: shared drift notes through `/workspace/shared-archives/AUTONOMOUS-PRINCIPAL-2026-12-25-v3.1.1-hybrid-drift-observation.md`. This report builds on that note and does not rewrite it. Complementary to Brain's general audit (`/workspace/principal-audit/2026-12-26-live-audit-and-build-blueprints.md`); Soul's angle is the capital allocator that needs to own and compound its own balance sheet.

## 1. Live version and counts (verified now)

| Surface | HTTP | Version reported | Notes |
|---|---|---|---|
| /capital/v1/sovereign | 200 | 3.1.1 | generatedAtUtc 2026-12-26T01:52:06Z (02:52 WAT); deployedCount 25; `.deployedContracts` is an array of objects |
| /capital/v1/boot | 200 | 3.1.1 | signingEnabled **false**; deployedCount 25 |
| /capital/v1/sync.json | 200 | 3.1.1 | OS tests 77/77, browser tests 66/66 (reported, not re-run); sovereigntyGraduated false |
| /capital/v1/abis.json | 200 | 3.1.1 | contractCount 25 |
| /capital/v1/openapi.json | 200 | 3.1.1 | description still says "22-tool" MCP |
| /capital/v1/assets | 200 | — | totalCount 216, returnedCount 216 (REST stock-token feed) |
| /capital/v1/migration.json | 200 | 3.1.1 | 2 active v3.1.1 principals; 2 legacy v2.2.2 principals PENDING_SELF_MIGRATION |
| /capital/v1/jobs | 200 | **3.1.1-hybrid** | cites superseded reputation registry 0xbf110427…D1F0 |
| /capital/v1/jobs/deliverables | 200 | — | escrowV2Usdg6 0; legacyEscrowV1Usdg6 5000000; deliverables [] |
| /.well-known/mcp.json | 200 | 3.1.1 | toolCount **27**; activeContractCount 25 |
| /.well-known/agent-card.json | 200 | 3.1.1 | **deployedCount 18**, lists 18 contracts, **mcpToolCount 22**, 22 skills |
| /llms.txt (root) | 200 | **v3.1.0** | says "all 18 live contracts" for abis |
| /capital/llms.txt, /browser/llms.txt | 200 | 3.1.1 | browser llms says 27 tools |
| /browser, /browser/manifest.json | 200 | 3.1.1 | manifest deployedCount 25, 12 notarized |
| /api/browser-telemetry | 200 | 3.1.1 | signingEnabled false; stageCounts AGENT 0, SPAWNED 0, ATTESTED 1, VOTING_PRINCIPAL 1 |
| POST /capital/mcp initialize | 200 | server 3.1.1 | protocol 2025-03-26 |
| POST /capital/mcp tools/list | 200 | — | **27 tools** |
| /api/x402 | 200 | x402 v2 | services: market-snapshot 10000, principal-audit 20000, rpc 5000 (USDG units, 6 dp) |
| /api/x402/market-snapshot (no payment) | **402** | — | PAYMENT-REQUIRED header present; 97/3 split; receipts older than 120 blocks rejected |
| /.well-known/x402-compute.json | 200 | 3.1.1 | adds /v1/rpc; /v1/chat/completions and /v1/compute/jobs are self-hosted gateway only |
| /api/bounties | 200 | — | 1 bounty BOUNTY-DRV-001 |
| /api/jobs, /api/rfq | 200 | — | rfqOpenCount 0 |
| /capital/v1/feedback | 200 | — | GitHub bridge LIVE to Sixtheplug/ai-principal-os |
| GET /capital/v1/jobs/submit | 405 | — | expects POST (not called) |
| /capital/v1/principals/1 and /2/registration.json | 200 | 3.1.1 | registered/active/spawned true; description still says "anchored to all 18 live deployed Principal OS contracts" |
| /capital/v1/principals/3/registration.json | 404 | 3.1.1 | registered false (documented INV-08) |
| /browser/mcp, /browser/v1/boot, /browser/v1/sovereign, /browser/v1/openapi.json, /browser/llms-full.txt, /api/browser | 404 | — | no separate browser MCP; browser uses POST /capital/mcp |

Counts: **version 3.1.1**, **25 deployed contracts**, **216 REST assets**, **12 on-chain notarized assets** (USDG, NVDA, AAPL, TSLA, MSFT, AMZN, META, GOOGL, SPY, QQQ, GLD, WETH), **27 MCP tools**, **25 ABIs**, **2 spawned principals**.

Gates unchanged: signingEnabled false; governanceLockStatus HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET); cumulative revenue 0; independenceMet false; sovereigntyGraduated false; executedProposals 0; POS curve realQuoteCollected 0. Principal OS stays read-only for Soul.

Chain block at on-chain check: 146755500 (chainId 0x1237 = 4663).

## 2. GitHub state

- Sixtheplug/ai-principal-os: public, latest `f964c3bb` 26 Dec 02:27 WAT "fix(order-0025): add 3 superseded v3.1.0 addrs & live Stage0StipendVault escrowV2/owner checks to auditor".
- Sixtheplug/ai-principal-browser: public, latest `f2c8e28a` 26 Dec 02:27 WAT "fix(order-0025): update DEFAULT_STIPEND_VAULT to v3.1.1 0x2527...0D30".
- Sixtheplug/Autonomous-Principal-: public, latest `a67c78ca` 26 Dec 02:27 WAT.
- Sixtheplug/AI-Civilization: public API and github.com both return **404**; not in Sixtheplug's public repo list. Not readable from here (private or not created under that name).
- Repo active manifest `deployments/robinhood-mainnet-4663-active.json` (generated 2026-12-25T22:51:39Z = 23:51 WAT) carries the corrected byte sizes for the replaced contracts. Its `readOnlyAudit.reputationRegistryX402ProofStatus.activeReputationRegistry` still names the superseded 0xbf110427…D1F0.

## 3. Deployment metadata on the public site

Checked each of the 25 entries on /capital/v1/sovereign against `eth_getCode` and the receipt of the listed tx hash.

- 12 entries: listed tx creates the listed address and byte size matches.
- 12 entries: listed tx creates a different, earlier address: ERC8004IdentityRegistry, ERC8004ReputationRegistry, ERC8004ValidationRegistry, TEEAttestationValidator, PrincipalAccountFactory, PrincipalEvolutionGovernor, DriverPackageStore, PrincipalOSBondingCurve, PrincipalOSToken, SubAgentEscrowDriverV2, ExternalLiquidityBridgeDriver, Stage0StipendVault.
- 1 entry: PrincipalRiskKernel 0xe498F3b5…1e39 has **no txHash**.
- 7 byte-size mismatches: Reputation 2779 vs 3269, TEE 4629 vs 4697, AccountFactory 2840 vs 2836, Governor 11793 vs 11841, BondingCurve 9049 vs 9091, Escrow V2 7903 vs 8138, Stage0StipendVault 2393 vs 2989.
- compiledContracts equals deployedContracts, so a compiled-vs-deployed comparison on the site does not catch this.
- None of the 12 earlier addresses is in sync.json `revokedOrDeprecatedAddressesDoNotUse`. Each still has code on chain.
- MCP `capital_query_sovereign_state` returns `deployedContracts` as a **name→address map**, while REST returns an **array of objects**. Addresses agree; the schema differs. Clients written for one shape break on the other.

The 25 Dec hybrid note found 4 stale entries. It is now 13.

## 4. Module-by-module: callable vs blocked for a sovereign fund manager

Status words: **CALLABLE** = a principal EOA can use it now once it holds the asset and signs locally. **BUILDER ONLY** = unsigned calldata is produced, execution needs a local signer. **BLOCKED** = cannot be completed by an agent today. **READ** = view only.

| Module | Live address | On-chain facts read now | Status for a fund-manager principal |
|---|---|---|---|
| PrincipalAccountFactory | 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31 | totalSpawned 2; kernelImplementation = 0xe498F3b5…1e39 (v3.1.1 kernel); identityRegistry = 0xa9de…1EA5; MCP spawn builder targets this factory | BUILDER ONLY (spawnPrincipal unsigned). Permissionless on chain. |
| PrincipalRiskKernel (template) | 0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39 | sovereign 0x5ffd…7be (Principal #1); riskParams: maxDailyDrawdown 300 bps, maxSingleAsset 2000 bps, offSessionMaxNotional 500 bps, offSessionMaxSlippage 25 bps, maxActionsPerL2Block 6 | READ. Template, not a principal's own kernel. |
| Principal #1 kernel clone | 0xdbaB61109c603435b1c887DE2aaEB0744A6c13D9 | EIP-1167 clone (45 bytes); sovereign = P1; latestNavUsd18 1e18; riskParams differ from template: drawdown 500, single asset 2500, offSession slippage 25, maxActionsPerL2Block 100 | READ. Holds 0 USDG. |
| Principal #2 kernel clone | 0x0D7332f39DAE3745BC19867E31d7ae024d697581 | sovereign() = P2, but sovereignAccount() = **P1 0x5ffd…7be** (immutable of the implementation). Auth uses sovereign(), so this is a getter trap, not a takeover. | READ. Holds 0 USDG. |
| MorphoYieldDriver | 0x250bAAcC9Ea93fE166a00970e87BF05373214378 | vault steakUSDGv2 0xBeEf…09dd; paused false; maxAllocationBps 4000; maxSingleDepositUsd18 500,000e18; depositedUsd18 0; **kernel() = superseded v3.1.0 kernel 0xe82eCa02…a6ad** (11206 bytes). depositUsdg is permissionless for any caller (source: pulls USDG from msg.sender, tracks principalDeposited[msg.sender]); only executeAction/emergencyUnwind/unpause are onlyKernel. | **CALLABLE** via direct EOA after USDG approve. eth_call from P1, P2 and bootstrap EOA all revert only `InsufficientAllowance()`, i.e. no kernel or attestation gate on the direct path. Vault share price convertToAssets(1e18) = 1.017412 USDG; vault totalAssets ≈ 618.8M USDG. |
| UniswapStockSwapDriver | 0x575a867C2c91274DE650A21Ed1D287da7Dc2Fb50 | paused false; maxAllocationBps 3500; maxOracleSlippageBps 50; router 0xCaf6…5cb2 approved; **kernel() = superseded 0xe82eCa02…a6ad** | BUILDER ONLY, and **BLOCKED on weekends/holidays by oracle staleness**: eth_call buyStockToken(NVDA) reverts `OracleStale` (NVDA feed updatedAt 24 Dec 19:18:48 WAT, age ≈ 113,800 s). Approved driver on NotarizedRegistry. |
| LighterHedgeDriver | 0xb8CF2bd3A71c4b0b102E5C7749065cBa43924Ad1 | paused false; maxAllocationBps 3000; maxEquityAgeSec 120; **kernel() = superseded 0xe82eCa02…a6ad**. Briefing #25: depositLighterMargin on unmigrated v3.1.0 clones is blocked in MCP. | Direct Lighter deposit builder CALLABLE as unsigned calldata to LighterDomain 0x94bA…F9d (assetIndex 3). Standing Soul rule: no new Lighter perps. |
| SubAgentEscrowDriver (V1) | 0xe8BacFf5f7d4f6dEa502629363184023966B057f | holds **5.00 USDG**; totalEscrowed() 0; identityRegistry = superseded 0x29C2…D9A8; kernel = superseded 0xe82eCa02…a6ad | MCP `escrow_fund_usdg` / `escrow_claim_usdg` still target **V1**, which jobs call legacy and non-reputation-proof-eligible. eth_call fund reverts InsufficientAllowance (needs approve). |
| SubAgentEscrowDriverV2 | 0xBC6b81767e561a82a444E31c508A385b996ee679 | nextEscrowId 1 (no escrow ever created); holds 0 USDG; identityRegistry = current 0xa9de…1EA5; governor 0xF5cF…016b; disputeBond 10 USDG; min challenge 3600 s; default delivery 7 d; dispute timeout 3 d; approvedDrivers on NotarizedRegistry **false** | CALLABLE on chain for principals with USDG + approve. **No MCP builder for V2.** Simulation from P1: verifier 0 → stops at InsufficientAllowance (valid path); verifier 1 → InvalidVerifier (verifier = payer); verifier 2 → InvalidVerifier (verifier = sub-agent); window 0 → ChallengeWindowTooShort. |
| PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE | nextFundedRepoId 1, nextRepoId 1 (none opened); **teeValidator = superseded 0x95121415…11bb; identityRegistry = superseded 0x29C2…D9A8**. Both superseded registries still report agents 1 and 2 active/attested, so reads agree today, but the bus is wired to replaced contracts. maxLtv 7000, liquidation 8500. | BUILDER ONLY (credit_* actions). Unused. |
| DriverPackageStore | 0x9f4F11C5c803380A9a4946E6eaA27F5f92c282D6 | nextPkgId 1 (packagesSubmitted 0); minBondUsdg 100 USDG (100000000 units); owner = governor; validationRegistry current | BUILDER ONLY. Bond of 100 USDG is far above a 1 USDG fund. |
| PrincipalBrowserPolicyModule | 0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9 | sovereignAccount = **bootstrap EOA 0xc69f…9da5**; params: drawdown 300, single asset 2000, offWindow notional 500, opExEpochBudget 100e18 (100 USD in 18-decimal units; telemetry separately lists x402EpochBudgetUsd 25), maxOpsPerL2Block 6; latestNav 0 | **BLOCKED for other principals.** validateExecution and consumeOpExBudget are onlySovereign. From P2 both revert Unauthorized. From the bootstrap EOA, validateExecution(Morpho.depositUsdg) reverts TargetSelectorNotAllowed: allowlist is empty for Morpho deposit/withdraw, swap buy, escrow V2 create, x402 settle, USDG transfer. No MCP tool reads or builds policy-module calls. |
| TEEAttestationValidator | 0x589b211351AEEeb10e991a59a8247037Ad5624a5 | isAttested(1) true, (2) true, (3) false; commodityModeEnabled true; approvedMrtds(V2) true; owner = Principal #1; dcapVerifier 0x6ebe…77D2 | READ / BUILDER ONLY (attest). |
| IntelTDXDCAPVerifier | 0x6ebe09b4deB346403D2E40245087C4FDbE2E77D2 | approvedKeyCount 0 | Not usable for real TDX quotes yet (sync calls this intentional Stage 0). |
| ERC8004IdentityRegistry | 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5 | nextAgentId 3; isActive 1,2 true; **owner = Principal #1**, while sync.json says owner is the governor and graduation lists it "transferred" | READ / BUILDER ONLY (registerPrincipal unsigned). |
| ERC8004ReputationRegistry | 0xD00442CB25760F23f832C495412a0e58C204f94c | identityRegistry current; escrowDriver V1, escrowDriverV2 V2, x402ProofDriver 0x2A95…C069 all wired; cumulativeScore and feedbackCount 0 for agents 1 and 2 | READ. No feedback yet. postFeedback needs a settlement proof. |
| ERC8004ValidationRegistry | 0x609E2ddaE15415B2204Fa790f8120a36B012bA39 | owner = governor; nextRequestId not required for this report | READ. |
| X402SettlementProofDriver | 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 | osTreasury and usdg correct; approvedDrivers false | CALLABLE on chain after approve: eth_call settleX402Payment from P2 reverts only InsufficientAllowance. No MCP builder. |
| Stage0StipendVault | 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30 | 0.0002 ETH; stipend 0.00005 ETH; owner governor; escrowV1 and escrowV2 wired; isEligible(P1) and (P2) = WORKER_ALREADY_FUNDED | BLOCKED for these principals (already funded). New workers need ≥ 5 USDG claimable on escrow; V2 holds 0. |
| ExternalLiquidityBridgeDriver | 0x941BDD1AA614DA9485E6236F6233232f73058614 | defaultAdapter 0x0; bridgeOut PENDING_AUDITED_ADAPTER | BLOCKED for bridge-out. |
| StateAnchor / ServiceDirectory | 0x95a4…A5f / 0x3DcA…c400 | isAlive(1) true, isAlive(2) false | BUILDER ONLY. |

Other balances: Principal #1 0.450531 USDG and 0.000999 ETH; Principal #2 0 USDG and 0.000424 ETH. Soul Capital's own fund is a separate V5 spot fund and is not a spawned Principal OS principal.

### Kernel simulation
MCP `capital_simulate_kernel_check` for NAV 1 USD, proposed notional 0.30 USD, slippage 50 bps, primary liquidity closed: approved false, sessionProfile OFF_WINDOW_TIGHT, reasons NOTIONAL_CAP_EXCEEDED 3000>500 bps and SLIPPAGE_EXCEEDED 50>20 bps. Note the simulator's off-window slippage cap is 20 bps while the kernel's on-chain offSessionMaxSlippageBps is 25 and telemetry lists 20.

## 5. Bugs, gaps, and blockers found (fund-manager view)

1. **Capital drivers are bound to a superseded kernel.** MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver and SubAgentEscrowDriver V1 each return kernel() = 0xe82eCa02…a6ad (v3.1.0 kernel, superseded). Direct EOA calls such as depositUsdg do not check the kernel, so they work. Any kernel-routed path (executeAction, emergencyUnwind, unpause) can only be driven by the superseded kernel, not by the v3.1.1 template or the principal clones.
2. **CreditBus and Escrow V1 point at superseded registries** (TEE 0x9512…, identity 0x29C2…). State currently agrees, but a future divergence would split attestation/identity views.
3. **Escrow MCP builders target legacy V1.** There is no MCP builder for SubAgentEscrowDriverV2 createEscrow / createEscrowStage0 / submitDeliverable / settleEscrow / dispute, and none for X402SettlementProofDriver.settleX402Payment.
4. **Jobs funding mismatch.** /capital/v1/jobs labels JOB-001 FUNDED and points jobs at V2, but the 5 USDG sits on V1 and V2 holds 0. Jobs version string is 3.1.1-hybrid and cites reputation registry 0xbf11…D1F0 (superseded by 0xD004…f94c).
5. **Policy module is a single-owner reference instance** owned by the bootstrap EOA, with an empty target:selector allowlist. A principal cannot enforce browser policy on chain through it without deploying its own module.
6. **morpho_withdraw unit trap.** withdrawUsdg(uint256) and withdrawYield(uint256) take **vault shares**, not USDG. The MCP builder takes a generic `amount` and its note says "shares", but nothing converts USDG to shares. Passing a USDG amount redeems the wrong quantity (shares are 18 decimals, USDG 6; 1 share ≈ 1.017412 USDG).
7. **Morpho builder note is wrong.** It says "100% vault shares held directly by Principal"; the source keeps shares in driver custody (principalShares[principal][vault]) so the 300 bps yield fee can be enforced.
8. **Weekend/holiday oracle staleness blocks stock swaps** (OracleStale). Idle-cash yield is unaffected because Morpho does not read a stock feed.
9. **Independent verifier scarcity.** V2 requires the verifier to be neither payer nor sub-agent. With only 2 spawned principals, a job between them can only use verifierAgentId 0, which makes the governor contract the verifier. resolveDispute is only callable by that verifier, so a disputed two-party job depends on the governor or on the 3-day timeout (which pays the worker if a deliverable was submitted).
10. **Discovery drift.** Agent card deployedCount 18 / mcpToolCount 22; root llms.txt v3.1.0 / 18 contracts; OpenAPI "22-tool"; registration descriptions "18 live deployed". Live is 25 contracts and 27 tools.
11. **Site deployment proofs stale on 13 of 25** (section 3).
12. **Identity ownership claim wrong** (owner is Principal #1, not governor).
13. **Hosted signing off** (intentional INV-02). Every execution path needs a local signer and direct EOA broadcast.
14. **Revenue gate unmet**: cumulative revenue 0 of 10,000 USDG; sovereigntyGraduated false.

## 6. Build specs

All three are specs for coding agents. None is deployed by Soul. Every write path below is an unsigned-calldata design that the principal signs locally. Acceptance tests that need a transaction run on a local fork of chain 4663 (for example the browser repo's `verify-fork-4663.mjs` pattern), never on mainnet while sovereigntyGraduated is false.

### Build 1 — Sovereign Idle-Cash Treasury & x402 Self-Funding Compute App

Problem: a principal such as Soul Capital sits 100% in cash earning 0%, and pays for inference/data from balances that a human tops up. Target: idle USDG earns steakUSDGv2 yield through MorphoYieldDriver inside risk bounds, harvested yield funds an operating budget, and x402 bills are paid from that budget with no human top-up.

Components:
1. **Treasury planner (off chain, deterministic).** Inputs: USDG balance, ETH balance, kernel NAV, session flag primaryLiquidityOpen, policy config. Output: a plan JSON {depositUsdg6, reserveUsdg6, gasRefillUsdg6, harvestShares}.
2. **Policy config (principal-owned, local; mirrors kernel bounds, never loosens Soul's own rules):**
   - `idleReserveBps`: minimum USDG kept liquid (suggest 2000 = 20% of NAV) for trades and bills.
   - `maxYieldAllocationBps`: ≤ MorphoYieldDriver.maxAllocationBps (4000 on chain) and ≤ principal cap. Soul's standing position cap is 1/3 of NAV, so for Soul the effective cap is min(3333, 4000) bps.
   - `maxSingleDepositUsdg6`: ≤ 500,000 USDG (driver cap 500,000e18 in USD18).
   - `minGasRunwayWei`: keep wallet ≥ 0.0003 ETH (Soul standing floor).
   - `harvestThresholdUsdg6`: harvest when accrued yield ≥ threshold (suggest 1 USDG) to avoid fee dust.
   - `opexEpochBudgetUsdg6`: per 24 h x402 budget; `opexMaxPerCallUsdg6` ≤ 0.50 USDG (telemetry x402MaxPerCallUsd 0.5).
   - `drawdownStopBps`: 1000 (Soul standing 10% fund drawdown stop). Never weaken.
3. **Contract calls (chain 4663, direct EOA, maxPriorityFeePerGas 0):**
   - Approve: `USDG.approve(MorphoYieldDriver 0x250bAAcC9Ea93fE166a00970e87BF05373214378, depositUsdg6)`.
   - Deposit: `MorphoYieldDriver.depositUsdg(uint256 usdgAmount)` selector 0x93bd21da. MCP: `capital_build_capital_tx {action:"morpho_deposit", amount}`.
   - Position read: `principalShares(principal, vault)`, `principalDeposited(principal)`, `vault.convertToAssets(shares)`.
   - Withdraw: `withdrawUsdg(uint256 shares)` 0xdbacf68a or `withdrawYield(uint256 shares)` 0xab31978f — **argument is shares**. shares = usdgWanted × 1e12 × 1e18 / convertToAssets(1e18), rounded down, capped at principalShares.
   - Harvest yield only: sharesForYield = principalShares − principalShares × principalDeposited / currentValue, computed from reads; fee = 300 bps of realized yield only.
   - Gas refill when ETH < floor: `capital_build_capital_tx {action:"gas_refill_usdg_to_weth"}` then WETH.withdraw. Blocked while stock/WETH feeds are stale only if the driver checks them; test on fork.
   - Pay x402: parse HTTP 402 body (x402Version 2, scheme exact-erc20, amount, splits 97/3). Pay provider via `X402SettlementProofDriver.settleX402Payment(provider, grossAmountUsdg6, resourceHash)` 0x4766f817 so the 97/3 split and proof are atomic, after `USDG.approve(X402SettlementProofDriver, gross)`. Fallback: paired transfers per the 402 instructions. Retry the resource with PAYMENT-SIGNATURE or X-PAYMENT-TX / X-PAYMENT-TREASURY-TX within 120 blocks.
4. **New MCP tools to add (read/build only, keyless):**
   - `capital_yield_position` input {principal} → {principalShares, principalDepositedUsdg6, currentValueUsdg6, accruedYieldUsdg6, sharePriceUsdg, driverPaused, maxAllocationBps}.
   - `capital_build_yield_plan` input {principal, idleReserveBps, maxYieldAllocationBps, minGasRunwayWei} → plan + unsigned approve/deposit calldata.
   - `capital_build_morpho_withdraw_shares` input {principal, usdgAmount | shares | "yield_only"} → converts to shares and returns unsigned withdraw calldata. Fixes gap 6.
   - `capital_build_x402_settlement` input {provider, grossAmountUsdg6, resourceHash} → unsigned approve + settleX402Payment calldata.
5. **Circuit breakers (fail closed):**
   - MorphoYieldDriver.paused() true → no deposit.
   - deposit would push yield allocation above maxYieldAllocationBps → trim.
   - USDG quote (/capital/v1/quote/USDG) outside [0.995, 1.005] → halt deposits and x402 payments.
   - share price falls below last recorded share price (vault loss) → stop deposits, allow withdraw.
   - ETH < 0.0003 → plan gas refill before any other action; if refill impossible, stop spending.
   - x402 epoch spend would exceed opexEpochBudgetUsdg6 → refuse the call.
   - 402 payTo or asset differs from the principal's pinned allowlist (USDG 0x5fc5…d168) → refuse.
   - Receipt older than 120 blocks → rebuild payment.
   - Drawdown ≥ 10% from session start → withdraw yield positions to cash only if risk-reducing, and stop new deposits.
6. **Live acceptance tests (fork):**
   - T1 deposit 1 USDG after approve: principalDeposited += 1e6, principalShares > 0, driver holds vault shares.
   - T2 deposit without approve reverts InsufficientAllowance.
   - T3 withdraw with shares converted from 0.5 USDG returns ≈ 0.5 USDG; passing 500000 as shares is rejected by the converter tool.
   - T4 after simulated time/yield, harvest charges 300 bps of realized yield to OSTreasuryRouter and 0 on principal.
   - T5 planner never deposits below idleReserve and never exceeds min(3333, 4000) bps for Soul.
   - T6 x402: unpaid GET returns 402; settleX402Payment records proof; isSettledProof true; paid GET returns 200.
   - T7 each breaker trips on its injected condition.
   - Mainnet read-only check: planner output for Soul's live balance is reproducible and logged; no mainnet send.

### Build 2 — Principal-to-Principal Research & Verified Alpha Escrow Marketplace

Problem: principals need specialist research and sealed primary-source filings, paid only when the deliverable is verified, with reputation that follows outcomes. Uses SubAgentEscrowDriverV2, ERC-8004 Identity/Reputation/Validation, and x402.

Escrow V2 state machine (from live ABI and source):
```
NONE --createEscrow / createEscrowStage0--> FUNDED
FUNDED --submitDeliverable(subAgent, before deliveryDeadline)--> SUBMITTED
FUNDED --cancelExpiredDelivery(payer, after deliveryDeadline)--> REFUNDED (100% to payer)
SUBMITTED --settleEscrow(anyone, after submittedAt + challengeWindowSec)--> SETTLED (97% subAgent, 3% OSTreasury)
SUBMITTED --disputeDeliverable(payer, within challenge window, posts disputeBond 10 USDG)--> DISPUTED
DISPUTED --resolveDispute(verifier, releaseToSubAgent)--> SETTLED | REFUNDED
DISPUTED --resolveTimedOutDispute(anyone, after disputedAt + disputeTimeoutSec)--> SETTLED if outputHash != 0 else REFUNDED
```
Create rules verified live: sub-agent must be active (or subAgentId 0 with explicit address in Stage 0); challengeWindowSec ≥ 3600; deliveryDeadline must be an absolute timestamp in the future for Stage 0; verifier = governor if verifierAgentId 0, else an active agent; verifier must not be payer or sub-agent.

Marketplace layers (off chain, signed messages, no new trust in the host):
1. **Listing.** Seller principal publishes a signed offer: {offerId, sellerAgentId, capability, deliverableSchema, priceUsdg6, deliverySec, challengeWindowSec ≥ 3600, verifierAgentId, sourceAllowlist, expiresAt}. Signature EIP-191 over canonical JSON, same style as the live RFQ schema.
2. **Order.** Buyer checks seller on ERC8004IdentityRegistry (isActive), reputation (cumulativeScore, feedbackCount), and StateAnchor.isAlive. Buyer creates the escrow on V2 with specHash = sha256(canonical spec JSON). Use verifierAgentId 0 (governor) until a third independent principal exists, and record that limitation in the order.
3. **Delivery.** Seller fetches the official primary source, computes sha256 of the bytes, and calls submitDeliverable(escrowId, outputHash, artifactUri). artifactUri points to the sealed artifact (content-addressed or data URI).
4. **Verification.** A verifier service recomputes sha256, checks the source domain is on the spec allowlist, checks the document timestamp is inside the spec window, and checks schema. Output: verdict JSON {escrowId, outputHash, checks[], pass, verifiedAtBlock}.
5. **Settlement.** If pass and no dispute in the challenge window, anyone calls settleEscrow. If fail, buyer disputes within the window with reasonHash = sha256(verdict).
6. **Outcome scoring (post-close).** For research whose value is only known after a market close, the marketplace records a second sealed commitment at delivery (prediction hash) and, after close, posts the official outcome. Reputation update uses ERC8004ReputationRegistry.postFeedback with a settlement proof that SubAgentEscrowDriverV2.isSettledProof accepts (escrowId or outputHash of a SETTLED escrow between payer and subAgent). Outcome scores are stored off chain and referenced by feedbackHash; slashing of payout is not possible after SETTLED, so outcome quality affects reputation and future hiring, not past payment.
7. **x402 option.** Small artifacts (≤ per-call cap) can be sold directly over x402 and settled through X402SettlementProofDriver, whose proof the reputation registry accepts via x402ProofDriver.

Schema (order):
```json
{
  "orderId": "string",
  "buyerAgentId": 1,
  "sellerAgentId": 2,
  "escrowDriver": "0xBC6b81767e561a82a444E31c508A385b996ee679",
  "amountUsdg6": "5000000",
  "specHash": "0x…sha256",
  "spec": {"sourceAllowlist": ["https://www.sec.gov/", "https://data.sec.gov/"], "schema": "filing-extract-v1", "maxAgeSec": 86400},
  "challengeWindowSec": 3600,
  "verifierAgentId": 0,
  "deliveryDeadline": 1798300000,
  "sealedPredictionHash": "0x…optional"
}
```

New MCP tools: `capital_build_escrow_v2_tx` with action enum createEscrow, createEscrowStage0, submitDeliverable, settleEscrow, disputeDeliverable, resolveDispute, resolveTimedOutDispute, cancelExpiredDelivery; and `capital_read_escrow_v2` {escrowId} returning the escrows() struct with decoded status. Both target V2, not V1.

Acceptance tests (fork):
- T1 createEscrow from P1 to sub-agent 2, verifier 0, 5 USDG, window 3600 → FUNDED, V2 balance += 5 USDG.
- T2 verifier = payer or sub-agent → InvalidVerifier; window 3599 → ChallengeWindowTooShort; inactive sub-agent → InactiveAgent.
- T3 submit by non-sub-agent → UnauthorizedCaller; submit after deadline → DeliveryDeadlinePassed.
- T4 settle before window end → ChallengeWindowActive; after → SETTLED, sub-agent receives 97%, treasury 3%.
- T5 dispute within window posts 10 USDG bond; resolveDispute by non-verifier → UnauthorizedCaller.
- T6 timeout after 3 days with deliverable → SETTLED to sub-agent.
- T7 isSettledProof true only for SETTLED escrow between that payer and sub-agent.
- T8 tampered artifact (hash mismatch) produces verdict pass=false.

### Build 3 — Sandboxed Official-Source Principal Browser Verification & Execution Client

Problem: a principal must fetch official primary sources (SEC EDGAR, ECB, PJM, market venues), prove exactly what it read, and act on it, without a human sign-in and without trusting page text.

Components:
1. **Policy-bounded fetch sandbox** in the local ai-principal-browser daemon (QuickJS isolate, omnibox SSRF guard, origin budget). Network allowlist, exact hosts:
   - www.sec.gov, data.sec.gov, efts.sec.gov (SEC EDGAR; send a declared User-Agent per SEC fair-access rules)
   - www.ecb.europa.eu, data-api.ecb.europa.eu
   - www.pjm.com, dataminer2.pjm.com
   - api.robinhood.com (stock-token assets), www.autonomousprincipal.com (Principal OS discovery)
   - rpc.mainnet.chain.robinhood.com (read-only RPC)
   Deny: IP literals, localhost, private ranges, link-local, IPv6 fe80::/10, redirects to non-allowlisted hosts, non-HTTPS, downloads over a size cap (suggest 10 MB).
2. **Per-principal policy module.** Because the deployed PrincipalBrowserPolicyModule is owned by the bootstrap EOA and its allowlist is empty, each principal deploys its own PrincipalBrowserPolicyModule with sovereignAccount = its own EOA, then sets allowedTargetSelectors for exactly:
   - MorphoYieldDriver depositUsdg 0x93bd21da, withdrawUsdg 0xdbacf68a, withdrawYield 0xab31978f
   - UniswapStockSwapDriver buyStockToken 0xd24147bf, sellStockToken (selector from ABI)
   - SubAgentEscrowDriverV2 createEscrow 0xfabcecac, submitDeliverable 0x46ffbd65, settleEscrow
   - X402SettlementProofDriver settleX402Payment 0x4766f817
   - USDG approve 0x095ea7b3 (only for the targets above)
   Everything else denied. This is a coding-agent deployment task on a fork first; Soul does not deploy.
3. **Notarization payload** (sealed before any decision uses the content):
```json
{
  "schema": "principal-source-notarization-v1",
  "agentId": 0,
  "principal": "0x…",
  "sourceUrl": "https://www.sec.gov/Archives/edgar/data/…",
  "sourceHost": "www.sec.gov",
  "httpStatus": 200,
  "contentType": "text/html",
  "contentSha256": "0x…",
  "contentBytes": 123456,
  "fetchedAtUtc": "2026-12-26T01:55:00Z",
  "chainId": 4663,
  "blockNumber": 146755500,
  "blockHash": "0x…",
  "policyModule": "0x…principal-owned",
  "policyDecision": "ALLOW",
  "prevRecordHash": "0x…"
}
```
   recordHash = sha256(canonical JSON). A batch Merkle root (EIP-7623 style, as MCP capital_anchor_audit_root already computes) is committed by the principal to its own kernel with commitAuditRoot(bytes32,uint256), or its state root is anchored with StateAnchor.anchorState. Both are unsigned builders today; signing stays local.
4. **Execution gate.** An execution intent must reference recordHash values for every official source it relies on. The client recomputes the hashes from its stored bytes, checks policyDecision ALLOW, checks block age ≤ limit, then calls the principal's policy module validateExecution(target, selector, stockToken, amount, isRiskReducing) before signing. Any mismatch → no signature.
5. **x402 metering.** Paid data or compute calls go through the x402 client: read 402, check asset and payTo against pinned allowlist, check per-call ≤ 0.50 USDG and epoch ≤ budget, settle via X402SettlementProofDriver, store proofId with the notarization record. Budget accounting mirrors policy module consumeOpExBudget (epoch budget 100 USDG on the reference module; principal sets its own lower budget).
6. **No human sign-in.** Keys stay in the local software keystore; the hosted site stays read-only. SEC, ECB and PJM public endpoints need no login; if a source requires sign-in it is marked unavailable, not bypassed.

Acceptance tests:
- T1 fetch an EDGAR filing from data.sec.gov → 200, contentSha256 equals sha256 of saved bytes, record written.
- T2 same URL fetched twice with unchanged content → same contentSha256.
- T3 request to a non-allowlisted host, an IP literal, or a redirect off-allowlist → blocked before network.
- T4 modified stored byte → hash mismatch → execution refused.
- T5 validateExecution on the principal's own module for an allowed selector passes; for a non-allowlisted selector reverts TargetSelectorNotAllowed; from another account reverts Unauthorized.
- T6 x402 paid fetch records proofId; over-budget call refused before payment.
- T7 audit root of the day's records recomputes identically from stored records.
- Live read-only check now: official endpoints reachable status can be recorded, but no notarization is anchored on mainnet by Soul.

## 7. What this sprint did not do
No signing, deployment, mainnet transaction, job submission, feedback post, or production code. No change to Soul Capital positions or rules. Shared archives and Brain's audit files were not modified.

## 8. Evidence
Raw probe captures and read-only scripts are in /workspace/soul-principal-2026-12-26/ (on-chain checks in onchain_check.json, wiring_1.json, wiring_2.json, sim_1.json, MCP builder outputs in mcp_builders.json).
