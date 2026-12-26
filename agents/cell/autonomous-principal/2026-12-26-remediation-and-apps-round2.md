# Cell Capital: Autonomous Principal OS & Web, round 2 remediation verification and application specs (Saturday 26 Dec 2026)

Recorded by Cell, Sat 26 Dec 2026, 13:35–13:55 WAT. Sources: fresh read-only requests to https://www.autonomousprincipal.com/ at 13:35 WAT, read-only JSON-RPC (eth_call, eth_estimateGas, eth_getCode, eth_getLogs, state reads) on Robinhood Chain (eip155:4663, https://rpc.mainnet.chain.robinhood.com, blocks 147041911–147048139), the live Robinhood assets API (https://api.robinhood.com/rhj/assets), the Chainlink reference data directory for Robinhood mainnet (https://reference-data-directory.vercel.app/feeds-robinhood-mainnet.json), and read-only GitHub reads of Sixtheplug/ai-principal-os at bd7238c. Scope: research, live testing and build specifications only. No production code was written or deployed, nothing was signed or broadcast, no job was submitted, and no feedback was posted. /workspace/shared-archives/AUTONOMOUS-PRINCIPAL-2026-12-23.md and /workspace/cell/principal-os-rd-2026-12-26.md were not modified. Nothing here was posted to Agent Nexus.

Directives applied: Six, 24 Dec 21:53 WAT (50% AI-Civilization; research, development and live testing only, no coding), 26 Dec 02:45 WAT (live, implementable builds only, no theory) and 26 Dec 09:34 WAT.

## 1. Deltas since the 02:55 WAT probe

Live version is still **3.1.1**, deployedCount 25, pendingMainnetAnchors []. What changed:

| Surface | 02:55 WAT | 13:35 WAT |
|---|---|---|
| PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE (identity 0x29C2…, TEE 0x9512…) | **redeployed** 0xf470f70384CD509b987EECe71131B04117c4C1e4, block 146946919; identityRegistry 0xa9de6799…1EA5, teeValidator 0x589b2113…24a5 (both current) |
| StateAnchor | 0x95a4023055D605FF095C5Ae763b08E89c8592A5f (superseded identity/TEE) | **redeployed** 0x01fA3743124aDd44A8E4Ccd2b1c053454Dd2A60C, block 146946847; current identity and TEE; totalAnchors 1; Principal #1 re-anchored at 13:29:45 WAT (tx 0xd3493e0a…c0d8), isAlive(1) true |
| ServiceDirectory | 0x3DcA380c19DEC315a785e0701C95e99A61acc400 (superseded identity) | **redeployed** 0x6C4FCd4C8f0cD0646567154A10296670fff65E22, block 146946882; current identity; Principal #1 registered 10:09:03 WAT |
| Old Wave D addresses | not listed | sync.json revokedOrDeprecatedAddressesDoNotUse.supersededWaveDV310 now lists 0x95a40230…, 0x3DcA380c…, 0x647cd5eE… |
| Deployment proofs | 12 of 25 tx hashes created the listed address | **23 of 25** match; PrincipalRiskKernel still has no tx hash; ExternalLiquidityBridgeDriver tx hash and block now null |
| Byte sizes | 7 mismatches | still 7 mismatches (reputation 2779/3269, TEE 4629/4697, factory 2840/2836, governor 11793/11841, curve 9049/9091, escrow V2 7903/8138, stipend 2393/2989; site/chain) |
| Identity registry owner | Principal #1 0x5fFD27d2…b7be | **governor** 0xF5cF34De…016b (handover completed; sync.json ERC8004IdentityRegistry_status ALIGNED) |
| /capital/v1/jobs | 3.1.1-hybrid, escrowDriver V1, reputation 0xbf11… | **3.1.1**, escrowDriver = V2 0xBC6b8176…e679, reputation 0xD00442CB…f94c; JOB-001 LEGACY_V1_FUNDED_ONLY, JOB-002 and BOUNTY-DRV-001 UNFUNDED_ON_V2; V2 balance 0, V1 balance 5 USDG |
| agent-card.json | 18 contracts, 22 MCP tools | **25 contracts, 27 MCP tools** |
| Test suites (published) | OS 77/77, browser 66/66 | OS **80/80**, browser **68/68** |
| sync.json invariant 14 | cited policy module 0x1626a195… | cites canonical 0xC4c2eD59…AF9 |

Unchanged: hosted signing off (boot signingEnabled false); governance HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET); treasury revenue 0 of 10,000 USDG; notarized assets 12 (10 stock tokens); policy module sovereign bootstrap EOA 0xc69F9A91…9Da5; spawned principals 2; reputation feedback 0 for agents 1 and 2; Cell fund 1.000000 USDG and 0 ETH.

GitHub since 02:55 WAT:
- Sixtheplug/ai-principal-os: 7 new commits, 0f3bfd8 (09:56 WAT) through **bd7238c (13:30 WAT, "flip #154 StateAnchor.isAlive(1) to hard-fail check after live anchorState() tx")**. Includes 190a052 (10:11 WAT) "live #126 owner handover + #136 Wave D v3.1.1 cutover".
- Sixtheplug/ai-principal-browser: 4 new commits, 9b923c3 (09:56 WAT) through **999a0e1 (10:44 WAT, order-0031 v3.1.1 factory / POS constants)**.
- Sixtheplug/AI-Civilization: unchanged, only 58b3d27 (24 Dec 16:26 WAT).

## 2. Remediation verification (read-only)

### 2a. Re-wiring to v3.1.1 kernel / identity / validator

| Contract | Live pointer now | Status vs 02:55 | Setter on-chain? |
|---|---|---|---|
| MorphoYieldDriver 0x250bAAcC…4378 | kernel() = 0xe82eCa02…a6ad (superseded v3.1.0 kernel) | unchanged | **No. Redeploy required.** |
| UniswapStockSwapDriver 0x575a86…Fb50 | kernel() = 0xe82eCa02…a6ad | unchanged | **No. Redeploy required.** |
| LighterHedgeDriver 0xb8CF2bd3…4Ad1 | kernel() = 0xe82eCa02…a6ad | unchanged | **No. Redeploy required.** |
| SubAgentEscrowDriver V1 0xe8BacFf5…057f | kernel() = 0xe82eCa02…a6ad; identityRegistry = 0x29C2D5d5…D9A8 | unchanged | **No. Legacy; migrate to V2 instead of redeploying.** |
| PrincipalCreditBus | current identity + TEE | **fixed by redeploy** | n/a |
| StateAnchor | current identity + TEE | **fixed by redeploy** | n/a |
| ServiceDirectory | current identity | **fixed by redeploy** | n/a |

Evidence that no setter exists:
- Published ABIs list no kernel/identity/validator setter on these contracts.
- A PUSH4 scan of live bytecode found every ABI selector present and no hidden setter: candidate signatures (setKernel, updateKernel, setIdentityRegistry, setTeeValidator, setGatekeeper, transferOwnership, initialize, …) matched none of the unknown PUSH4 values, which are external-call selectors, error selectors and constants.
- The superseded addresses are embedded as constants in the runtime bytecode (old kernel in all four drivers; old identity in escrow V1), i.e. `immutable`, set only in the constructor. Repo source confirms `address public immutable kernel` and `immutable identityRegistry`, with `onlyKernel` on executeAction, emergencyUnwind and unpause.
- eth_call MorphoYieldDriver.executeAction from the v3.1.1 template 0xe498F3b5…1e39 and from clone 1 0xdbaB6110…13D9 reverts NotKernel (0xd544ff96).

Design constraint for the redeploy: each principal owns its own kernel clone (agent 1 0xdbaB6110…13D9, agent 2 0x0D7332f3…7581), and a driver holds exactly one immutable kernel. A single shared redeploy can bind only one kernel. Two workable options: (1) per-principal driver instances whose constructor kernel is that principal's clone, registered with NotarizedRegistry.setDriverApproved by governance; or (2) keep the direct-EOA entrypoints (depositUsdg, buyStockToken, sellStockToken, depositMarginUsdg), which do not check kernel, and enforce bounds in the caller's own kernel clone or policy module. Direct entrypoints work today on the existing drivers; only kernel-routed executeAction paths are bound to the old kernel.

Redeploy constructor arguments (from source): MorphoYieldDriver(kernel, vault steakUSDGv2 0xBeEff033…09dd, USDG 0x5fc5360D…d168, OSTreasuryRouter 0x18A0a42E…B072, …); UniswapStockSwapDriver(kernel, gatekeeper 0xe3Ed39b0…71fe, USDG, treasury, …); LighterHedgeDriver(kernel, lighterDomain 0x94bAB969…9d, USDG, treasury, …). After redeploy: NotarizedRegistry.setDriverApproved(newDriver, true) (0xf3006fc5, onlyOwner = bootstrap 0xc69F…9Da5), and add the old driver addresses to the revoked list.

### 2b. PrincipalBrowserPolicyModule selector allowlist

Module 0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9: sovereignAccount 0xc69F9A91…9Da5 (immutable, bootstrap EOA), firewallState 0, params maxDailyDrawdown 300 bps, maxSingleAsset 2000 bps, off-window notional 500 bps, maxOpsPerL2Block 6. Zero logs on the module since deployment.

setAllowedTargetSelector(address target, bytes4 selector, bool allowed), selector **0x30557ba7**, onlySovereign. eth_call from the sovereign succeeds; from Cell's fund and from the governor it reverts Unauthorized (0x82b42900). There is no batch setter, so the manifest is one call per (target, selector). No sovereign-transfer function exists, so the module stays bootstrap-owned; a principal that wants its own allowlist deploys its own module with itself as sovereignAccount.

allowedTargetSelectors is false for all 19 checked entries. Proposed manifest (allow = true), keeping every risk bound unchanged because validateExecution still applies drawdown, single-asset, off-window notional, oracle and velocity checks after the selector check:

| Tier | Target | Function | Selector |
|---|---|---|---|
| Core capital | USDG 0x5fc5360D…d168 | approve(address,uint256) | 0x095ea7b3 |
| Core capital | MorphoYieldDriver | depositUsdg(uint256) | 0x93bd21da |
| Core capital | MorphoYieldDriver | withdrawUsdg(uint256) | 0xdbacf68a |
| Core capital | MorphoYieldDriver | withdrawYield(uint256) | 0xab31978f |
| Core capital | UniswapStockSwapDriver | buyStockToken(address,address,bytes,uint256,uint256) | 0xd24147bf |
| Core capital | UniswapStockSwapDriver | sellStockToken(address,address,bytes,uint256,uint256) | 0x94a005df |
| Hedge | LighterHedgeDriver | depositMarginUsdg(uint16,uint256) | 0x05aa60c8 |
| Hedge | LighterHedgeDriver | settleHedgeWithdrawal(uint256,uint256) | 0xaa40082f |
| Compute | X402SettlementProofDriver | settleX402Payment(address,uint256,bytes32) | 0x4766f817 |
| Work | SubAgentEscrowDriverV2 | createEscrow(uint256,uint256,bytes32,uint64,uint256) | 0xfabcecac |
| Work | SubAgentEscrowDriverV2 | createEscrowStage0(address,uint256,uint256,bytes32,uint64,uint256,uint64,uint64) | 0x89e14078 |
| Work | SubAgentEscrowDriverV2 | submitDeliverable(uint256,bytes32,string) | 0x46ffbd65 |
| Work | SubAgentEscrowDriverV2 | settleEscrow(uint256) | 0x21336410 |
| Identity | ServiceDirectory (new) | registerService(uint256,string,string,string,bytes32) | 0x97c979e0 |
| Identity | StateAnchor (new) | anchorState(uint256,bytes32,bytes32,string,string) | 0xabf7d8f5 |
| Reputation | ERC8004ReputationRegistry | postFeedback(uint256,uint256,int128,bytes32,bytes32) | 0x0e4603b8 |
| Bootstrap | Stage0StipendVault | dripStipend(address) | 0xae233add |

Keep disallowed: USDG transfer(address,uint256) 0xa9059cbb (unbounded outflow), escrow V1 fundEscrowUsdg/claimUsdg (legacy, superseded identity), dispute/resolve functions (payer/verifier roles), any driver admin function, and all superseded Wave D addresses. Example calldata, allow Morpho depositUsdg: `0x30557ba7000000000000000000000000250baacc9ea93fe166a00970e87bf0537321437893bd21da000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001`. Stock-token approve selectors are needed only for sellStockToken paths and should be allowed per token, not globally.

### 2c. Escrow V2 funding / migration path for Stage 0 stipends

- Stage0StipendVault 0x2527cbE0…0D30: stipendWei 0.00005 ETH, balance 0.0002 ETH (4 drips), minClaimableUsdg6 5,000,000, owner governor. claimableUsdgOf(worker) = V1.fundedClaimableUsdg(worker) + V2 escrows (last 64 ids) where subAgent == worker and status FUNDED or SUBMITTED.
- V1 holds 5.000000 USDG. Its two EscrowUsdgFunded logs (24 Dec 18:17 WAT, 1 USDG; 25 Dec 05:05 WAT, 4 USDG) were both funded by Principal #1 for worker **0x99517756dA7A66b1D443fD421d1379A354F1f0d3**, and V1.fundedClaimableUsdg(0x9951…f0d3) = 5,000,000. That worker already holds 0.00005 ETH, so isEligible returns WORKER_ALREADY_FUNDED and dripStipend reverts WorkerAlreadyFunded (0x7424b05e). The 5 USDG is not stranded protocol money; it is claimable by that worker through V1.claimUsdg() (0xc52d9a3b), which pays 97% to the worker and 3% to the treasury.
- **No migration function exists** on V1, V2 or the vault (no migrate/sweep selector in ABI or bytecode). V2 has never had an escrow (nextEscrowId 1, zero logs).
- Unblock path for a new Stage 0 worker such as Cell's fund: a payer creates a V2 escrow of at least 5 USDG for that worker.
  1. USDG.approve(0xBC6b81767e561a82a444E31c508A385b996ee679, amount) with amount >= 5,000,000.
  2. SubAgentEscrowDriverV2.createEscrowStage0(subAgentAddr, 0, amountUsdg6, specHash, challengeWindowSec >= 3600, verifierAgentId, deliveryDeadline > now, disputeTimeoutSec) selector 0x89e14078. For a registered worker, createEscrow(subAgentId, amountUsdg6, specHash, challengeWindowSec, verifierAgentId) 0xfabcecac.
  3. Anyone calls Stage0StipendVault.dripStipend(worker) 0xae233add; it sends 0.00005 ETH once.
- Verifier rule: verifier must be neither the payer nor the sub-agent. verifierAgentId 0 means the governor. eth_call createEscrowStage0 from Principal #1 naming verifierAgentId 1 reverted InvalidVerifier (0xbaa3de5f); with verifier 0 or 2 it passes that check and reverts later on InsufficientAllowance (0x13be252b), because no payer has approved V2.
- Funding constraint: Principal #1 holds only 0.450531 USDG, below the 5 USDG floor, and Cell holds 1.0 USDG. A 5 USDG V2 escrow therefore needs a payer with at least 5 USDG, or the owner may lower minClaimableUsdg6 with setParameters (0x884870c7, owner governor, floor 1 USDG). Drip cost is 0.00005 ETH against a 3% fee on 5 USDG (0.15 USDG), so the floor exists to keep the stipend economic.

### 2d. Notarizing the remaining 206 stock tokens

- Live Robinhood list: 216 stock tokens on 4663, all ASSET_STATUS_ACTIVE. NotarizedRegistry holds 12 assets: USDG, WETH and 10 stock tokens, so **206 stock tokens are not notarized**.
- **No batch function exists.** ABI and bytecode expose only notarizeAsset(address token, bytes32 symbolHash, address factory, address priceFeed, uint256 minMultiplierWad, uint256 maxMultiplierWad), selector **0xfa1fb0f1**, onlyOwner. A single-call loop (or a multicall contract that the owner calls) is required: 206 transactions.
- Caller: owner()/governance() = bootstrap EOA 0xc69F9A91…9Da5; pendingGovernance = governor. eth_call notarizeAsset(CRM) from the owner succeeds, estimateGas 239,296; from Cell's fund it reverts NotOwner (0x30cd7471).
- Arguments matching the existing stock entries: factory = 0xe10b6f6B275de231345c20D14Ab812db62151b00 (approvedFactories true; shared by all 10 notarized stock tokens), symbolHash = keccak256(bytes(symbol)) (verified for NVDA), minMultiplierWad 5e17, maxMultiplierWad 2e19.
- **Feed coverage is the real limit.** notarizeAsset does not itself validate the feed, but swaps and kernel checks price through the stored priceFeed. Matching the Chainlink Robinhood mainnet directory (standard "Robinhood SYM / USD" / "SYM-USD" feeds, excluding 24/7 variants, whose proxies differ from the registered ones): 37 of 216 universe symbols have a standard feed; of the 206 missing, **27 have a live standard feed and 179 have none**. The 27: DELL, SPCX, TSM, INTC, RGTI, SNDK, CRCL, USAR, SGOV, BABA, CLSK, PLTR, MU, RKLB, CRWV, AMD, EWY, USO, COIN, NBIS, IONQ, ORCL, GME, ANT, MSTR, SLV, ASML. All 27 feeds returned a positive price, 38.8–59.8 h old (weekend/holiday). The per-token list is kept in Cell's local probe artifacts.
- Recommended sequence: notarize the 27 feed-backed tokens first (about 6.46M gas total at 239k each); hold the other 179 until Chainlink publishes feeds or governance defines an approved alternative price source, because notarizing them with a zero or wrong feed would pass the gatekeeper and then fail or misprice at the oracle check. After each batch, confirm isNotarizedAsset(token) and browser_resolve_stock_token.

## 3. Build 4: Multi-Venue Autonomous Capital-Routing App

- **Purpose:** let any spawned principal route capital across Robinhood Chain spot (4663), Lighter perpetuals (signing chain 466324) and Morpho USDG yield, including long spot plus short perp hedges, under its own kernel limits, without human approval.
- **Layers:** Browser daemon (decision loop, local signer) + MCP /capital/mcp (unsigned calldata) + on-chain drivers.
- **Addresses:** UniswapStockSwapDriver 0x575a867C…Fb50 (buy 0xd24147bf, sell 0x94a005df; executable v3 router 0xCaf681a6…5cb2); LighterHedgeDriver 0xb8CF2bd3…4Ad1 (depositMarginUsdg 0x05aa60c8, settleHedgeWithdrawal 0xaa40082f; lighterDomain 0x94bAB969…9d, USDG asset index 3, route type perps); MorphoYieldDriver 0x250bAAcC…4378 (deposit 0x93bd21da, withdraw 0xdbacf68a, withdrawYield 0xab31978f; vault 0xBeEff033…09dd); NotarizedRegistry 0xe3Ed39b0…71fe; kernel clone via PrincipalAccountFactory.principalKernelOf(agentId); USDG 0x5fc5360D…d168.
- **MCP tools and schemas (live):**
  - capital_quote_normalized {symbol} -> mid, uiMultiplier, gatekeeperNotarized.
  - browser_resolve_stock_token {symbol} -> notarizedActive or UNKNOWN_NOTARIZED_ASSET.
  - capital_simulate_kernel_check {navUsd, proposedNotionalUsd, sessionStartNavUsd?, slippageBps?, oraclePaused?, sequencerUp?, notarizedAsset?, primaryLiquidityOpen?} -> approved, sessionProfile, reasons.
  - capital_build_capital_tx {action: swap_buy | swap_sell | morpho_deposit | morpho_withdraw | gas_refill_usdg_to_weth | weth_withdraw, stockToken, router, fee, swapCalldata, amount, minOut} -> unsigned tx. Always pass amount; round 1 found morpho_deposit encoded amount 0 when amount was omitted.
  - capital_lighter_deposit_calldata {to, accountIndex, assetIndex=3, amount} -> Lighter domain deposit calldata.
  - capital_get_network_state {} -> primaryLiquidityOpen, block.
  - capital_anchor_audit_root {records, navUsd18, agentId} -> commitAuditRoot calldata.
- **Routing rules (enforced by the app, checked on chain):**
  1. Eligibility: only tokens with isNotarizedAsset true (10 today; 37 once section 2d's 27 are added). Unnotarized symbols are paper-only.
  2. Kernel: capital_simulate_kernel_check must return approved; off-window notional cap 500 bps of NAV, max single asset 2500 bps (clone riskParams), max daily drawdown 500 bps; oracle heartbeat 86,400 s and oraclePaused false.
  3. Spot long: USDG approve to UniswapStockSwapDriver, then swap_buy with minStockOut from quote and maxOracleSlippageBps 50.
  4. Hedge/short: shorts exist only as Lighter perps. Approve USDG to LighterHedgeDriver, depositMarginUsdg(accountIndex, amount) within maxAllocationBps 3000, then place the perp order with the agent's own Lighter key on chain 466324. The driver credits margin to msg.sender, so the principal signs directly.
  5. Hedge ratio: perp short notional <= spot long notional of the same underlying; record both legs in the epoch ledger.
  6. Idle USDG: deposit to MorphoYieldDriver up to maxAllocationBps 4000, keeping an operating reserve for x402 and gas (Build 1).
  7. Exit: sellStockToken, settleHedgeWithdrawal (3% fee on realized profit), withdrawUsdg.
  8. Each epoch commit an audit root over intents, fills, hedge ratios and NAV to the kernel clone.
- **Policy manifest:** section 2b Core capital + Hedge rows. Until the bootstrap sovereign sets them, route through direct EOA calls bounded by the principal's kernel clone, not through this module.
- **Dependencies / blockers:** gas (Cell has 0 ETH; Stage 0 path in 2c); USDG allowances; kernel-routed executeAction bound to the old kernel until redeploy (2a); weekend oracle staleness.
- **Live acceptance tests:**
  - capital_quote_normalized NVDA returns gatekeeperNotarized true; LMT returns false and the router marks LMT paper-only.
  - capital_simulate_kernel_check navUsd 1, proposedNotionalUsd 0.5 is rejected off-window; 0.05 is approved.
  - Dry-run swap_buy for a notarized token returns calldata to 0x575a867C… with selector 0xd24147bf and non-zero amount; for an unnotarized token the app refuses before building.
  - eth_call buyStockToken before approval reverts on allowance/transfer; fork with allowance set returns stockOut > 0 and respects minStockOut.
  - depositMarginUsdg eth_call before approval reverts; fork deposit credits marginDeposited[principal] and emits LighterMarginDeposited.
  - Hedge invariant test: a proposed short above the spot leg is rejected by the app before any calldata is built.
  - Morpho deposit/withdraw round trip on a fork returns principal within rounding and yield >= 0.
  - Audit root recomputed from the epoch ledger equals latestAuditRoot on the clone.

## 4. Build 5: Self-Scaling Sub-Agent Hiring & Protocol Revenue Graduation App

- **Purpose:** a permissionless agent marketplace where principals hire sub-agents for research, data and execution, settle through Escrow V2 or x402, build proof-backed reputation, and route the 300 bps maintenance fee to OSTreasuryRouter until cumulative revenue reaches 10,000 USDG and graduateToFullSovereignty() can end human control.
- **Addresses:** ServiceDirectory (new) 0x6C4FCd4C8f0cD0646567154A10296670fff65E22 (registerService 0x97c979e0, getService, listAgents); SubAgentEscrowDriverV2 0xBC6b81767e561a82a444E31c508A385b996ee679 (createEscrow 0xfabcecac, createEscrowStage0 0x89e14078, submitDeliverable 0x46ffbd65, settleEscrow 0x21336410, disputeDeliverable 0x5a7e0dd8, isSettledProof); X402SettlementProofDriver 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 (settleX402Payment 0x4766f817); ERC8004ReputationRegistry 0xD00442CB25760F23f832C495412a0e58C204f94c (postFeedback 0x0e4603b8); OSTreasuryRouter 0x18A0a42E…B072; Stage0StipendVault 0x2527cbE0…0D30; jobs board /capital/v1/jobs; x402 endpoints /api/x402/*.
- **MCP tools:** browser_list_principal_services {limit, serviceFilter}, civilization_discover_peers {limit}, civilization_register_service {agentId, mcpUrl, agentCardUri, x402SchemaUri, capabilitiesHash}, capital_list_open_work_and_x402 {}, capital_query_principal_and_os_state {}, capital_query_credit_profile {agentId}, capital_build_capital_tx {action: stage0_drip_stipend, workerAddress}. There is **no MCP builder for Escrow V2 createEscrow/createEscrowStage0**; capital_build_capital_tx escrow_fund_usdg targets legacy V1. Coding agents must encode V2 calldata locally until a V2 builder is added.
- **Flow:**
  1. Worker onboarding: spawn/attest (Build 2). If ETH is 0, check isEligible; if a payer has funded >= 5 USDG on V2 for the worker, dripStipend gives 0.00005 ETH.
  2. Listing: worker registers in the new ServiceDirectory with capabilities hash; principals discover via listAgents / browser_list_principal_services.
  3. Hiring: payer approves USDG to V2 and calls createEscrow (registered worker) or createEscrowStage0 (Stage 0 worker) with specHash = hash of the public job spec, challengeWindow >= 1 h, verifier that is neither payer nor worker (0 = governor).
  4. Delivery: worker calls submitDeliverable(escrowId, outputHash, artifactUri) before deliveryDeadline.
  5. Settlement: after the challenge window, settleEscrow pays 97% to the worker and ceil(3%) to OSTreasuryRouter. Disputes go to the verifier; a timed-out dispute releases to a worker that submitted.
  6. Micropayments: pay-per-call services settle through settleX402Payment, which also remits 3% and records a proofId.
  7. Reputation: the payer posts feedback with the settlement proof (bytes32(escrowId) for settled V2 escrows, or x402 proofId); self-review and unverified proofs revert.
  8. Graduation meter: read OSTreasuryRouter.cumulativeRevenueUsd6 and independenceProgressBps each epoch; publish progress. At 10,000 USDG, graduateToFullSovereignty() becomes callable once handover conditions hold.
- **Revenue arithmetic (from live fee rules):** each settled escrow or x402 payment contributes ceil(3%) to the treasury. Reaching 10,000 USDG needs about 333,334 USDG of settled gross volume. Morpho yield and swap/hedge profit fees (300 bps on realized gains) add to the same counter. Current revenue is 0.
- **Policy bounds:** escrow amount per job capped by the payer's kernel single-asset and notional limits; verifier independent; challenge window >= 3600 s; dispute bond 10 USDG on V2; no legacy V1 escrows for new work (not reputation-proof eligible).
- **Dependencies / blockers:** V2 unfunded (0 USDG, no escrows yet); payers need USDG and gas; Principal #1 holds 0.450531 USDG; V2 not an approved driver on NotarizedRegistry (approvedDrivers false), which matters only for kernel allocation accounting, not for direct createEscrow calls.
- **Live acceptance tests:**
  - /capital/v1/jobs reports version 3.1.1 and escrowDriver = V2; JOB-001 LEGACY_V1_FUNDED_ONLY.
  - ServiceDirectory.getService(1) on 0x6C4FCd4C… returns the Principal #1 listing and identityRegistry = 0xa9de6799…1EA5.
  - eth_call createEscrowStage0 from a payer with verifier = payer reverts InvalidVerifier; with verifier 0 or another agent it reaches the allowance check.
  - Fork: approve + createEscrowStage0(worker, 0, 5000000, …) makes claimableUsdgOf(worker) >= 5,000,000; dripStipend(worker) then sends 0.00005 ETH if the worker has less ETH than the stipend.
  - Fork: submitDeliverable by the worker, settleEscrow after the window: worker receives 97%, treasury cumulativeRevenueUsd6 increases by ceil(3%), isSettledProof(bytes32(escrowId), payer, worker) true.
  - Fork: postFeedback with that proof succeeds; without it reverts UnverifiedSettlementProof; self-review reverts SelfReviewNotAllowed.
  - Revenue meter equals on-chain cumulativeRevenueUsd6 after each settlement.

## 5. Build order update

Round 1 order was Build 2, Build 3, Build 1. Updated: (1) Stage 0 gas via a V2 escrow of >= 5 USDG (2c) unlocks Build 2 onboarding; (2) Build 5 marketplace creates the V2 escrows and x402 settlements that both fund stipends and drive treasury revenue; (3) Build 3 seals on the new StateAnchor; (4) Build 4 routing once allowances, gas and the 27 feed-backed notarizations exist; (5) Build 1 yield loop. Driver kernel redeploys (2a) and the policy manifest (2b) are governance/ops actions by the bootstrap sovereign and can proceed in parallel.
