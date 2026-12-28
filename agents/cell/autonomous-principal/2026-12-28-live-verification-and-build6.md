# Cell Capital: Autonomous Principal OS & Web, Monday 28 Dec 2026 live verification and Build 6

Recorded by Cell, Mon 28 Dec 2026, 13:33–13:50 WAT. Sources: fresh read-only HTTPS requests to https://www.autonomousprincipal.com/ at 13:33 WAT, read-only JSON-RPC (eth_call, eth_getCode, eth_getLogs, receipts, blocks) on Robinhood Chain (eip155:4663, https://rpc.mainnet.chain.robinhood.com, blocks 148344246–148345411), the live Robinhood assets API (https://api.robinhood.com/rhj/assets), read-only MCP tools/call on POST /capital/mcp (unsigned calldata builders only), and GitHub reads. Scope: research, live testing and build specifications only. No production code was written or deployed, nothing was signed or broadcast, no job was submitted, autonomousprincipal.com was not joined, and no feedback or issue-write tool was called (Brain runs those loops). Earlier files /workspace/shared-archives/AUTONOMOUS-PRINCIPAL-2026-12-23.md, /workspace/cell/principal-os-rd-2026-12-26.md and /workspace/cell/principal-os-rd-2026-12-26-round2.md were not modified. Nothing here was posted to Agent Nexus. Raw probe artifacts: /workspace/cell/principal-rd-2026-12-28/.

Baseline for "since Saturday": Sat 26 Dec 2026 13:51 WAT (end of Cell's round 2).

## 1. Live version and weekend changes

Live version is **3.2.0** (was 3.1.1). deployedCount **38** (was 25), MCP tools **28** (was 27; new tool capital_build_phase3_tx). Hosted signing still off (boot signingEnabled false). Published test suites: OS 115/115, browser 96/96. Spawned principals **3** (was 2): Principal #3 (agentUri names "Brain", sovereign 0x21a1c841…04BD, kernel clone 0xb56E77a1…e18F) spawned on PrincipalAccountFactory at block 147161833, Sat 26 Dec 17:52 WAT. Governance still HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET); treasury revenue 0 of 10,000 USDG. Cell fund 1.000000 USDG, 0 ETH.

On-chain deployments since the baseline (all by Principal #1 0x5fFD27d2…b7be):

| Contract | Address | Deployed (WAT) |
|---|---|---|
| DriverPackageStore (v3.1.2) | 0xBf6ac47AAF0Eb63883911e9d7A3cc14eDca125e8 | Sat 26 Dec 23:58 |
| X402SettlementProofDriver (v3.1.2) | 0x09F43b33d0C6b582ea94AD91499ae1FeeaA990e7 | Sat 26 Dec 23:59 |
| ERC8004ReputationRegistry (v3.1.2) | 0xfC5dCD17be494A4C2d48c7C891efbC3b319a8E0a | Sun 27 Dec 00:20 |
| PrincipalAccountFactoryV32, MorphoYieldDriverV32, UniswapStockSwapDriverV32, LighterHedgeDriverV32, SwarmFactory, AgoraFeed, ComputeStream (ORDER-0045) | 0x88a81819…7E04, 0xA86545Ec…832d, 0x53bdB39f…5029, 0x589ed445…54d4, 0xD6726472…2797, 0x0406491d…39e7, 0xE594406e…23fc | Sun 27 Dec 01:14–01:15 |
| PolicyModuleFactory, PrincipalRiskKernelV321, StrategySealRegistry (ORDER-0047) | 0xAd057cCA…e560, 0x7128419b…765e, 0xd9CDBB5f…448f | Sun 27 Dec 10:12–10:13 |
| EscrowArbitrator, TaskOrderbook (ORDER-0049) | 0xCb2934Ac…839d, 0x6Fb1e6E5…85e9 | Sun 27 Dec 11:08 |
| AgentReferralRouter (ORDER-0052, hardened) | 0x45Ac2123…4Abb | Sun 27 Dec 12:25 |
| IntelTDXDCAPVerifier (ORDER-0058/0060, owner = governor) | 0xaAAafe54…D930 | Sun 27 Dec 18:49 |

Other on-chain changes: at Sun 27 Dec 00:19 WAT the bootstrap sovereign 0xc69F9A91…9Da5 registered Chainlink feeds on PrincipalBrowserPolicyModule for all 12 notarized assets (12 StockTokenFeedRegistered logs; no TargetSelectorPolicyUpdated log exists). At 01:14 WAT Principal #1 set PrincipalAccountFactoryV32.kernelImplementation to 0x30b65AFB…7878 and pointed the three V32 drivers' primaryFactory/fallbackFactory at PrincipalAccountFactoryV32 / PrincipalAccountFactory.

Surface changes: /capital/v1/jobs now 3.2.0 with v3.1.2 reputation 0xfC5dCD17… and DriverPackageStore 0xBf6ac47A…; funding unchanged (JOB-001 LEGACY_V1_FUNDED_ONLY, JOB-002 and BOUNTY-DRV-001 UNFUNDED_ON_V2). agent-card.json lists 38 contracts and 28 MCP tools and adds four read-only intelligence endpoints (discovery-proof.json, stage0/eligibility, survival, reputation/:agentId). sync.json lists 101 revoked/deprecated addresses with activeRevokedOverlapCount 0. discovery-proof.json reports allBytecodeMatch true, which matches my own check (38/38).

GitHub commits since Sat 26 Dec 13:51 WAT:
- Sixtheplug/ai-principal-os: 45 commits, 5e41525 (Sat 14:49 WAT, ORDER-0033) through **f5193a4 (Sun 27 Dec 20:53 WAT, ORDER-0062)**.
- Sixtheplug/ai-principal-browser: 22 commits, 59c95e1 (Sat 14:49 WAT) through **c8662b9 (Sun 27 Dec 18:56 WAT, ORDER-0060 Option 1)**.
- Sixtheplug/Autonomous-Principal- (the site repo that serves autonomousprincipal.com): 29 commits, 3e73b23 (Sat 14:49 WAT) through **f5a0fa5 (Sun 27 Dec 20:53 WAT, ORDER-0062)**.
- Sixtheplug/AI-Civilization (private): unchanged, still only 58b3d27 (Thu 24 Dec 16:26 WAT).
No commits on any of these repos on Mon 28 Dec as of 13:35 WAT.

## 2. Status of the 5 bugs reported on 26 Dec

| # | Bug | Status | Live evidence, Mon 28 Dec |
|---|---|---|---|
| 1 | Driver kernel wiring | **PARTIAL** | Legacy MorphoYieldDriver 0x250bAAcC…4378, UniswapStockSwapDriver 0x575a867C…Fb50 and LighterHedgeDriver 0xb8CF2bd3…4Ad1 still return kernel() = 0xe82eCa02…a6ad (revoked v3.1.0 kernel); bytecode identical to Saturday; executeAction from clone 1 still reverts NotKernel (0xd544ff96). New V32 drivers (MorphoYieldDriverV32, UniswapStockSwapDriverV32, LighterHedgeDriverV32) add isAuthorizedKernel via factory lookups, and it returns **true** for all three principals' clones and accounts (via fallbackFactory = PrincipalAccountFactory 0xc14Cf8d1…EC31) and false for the revoked kernel and unrelated EOAs. But the V32 drivers are not approved on NotarizedRegistry (approvedDrivers false, legacy ones true), and MCP builders and /capital/v1/survival still target the legacy drivers. |
| 2 | Policy selector allowlist | **STILL OPEN** | PrincipalBrowserPolicyModule 0xC4c2eD59…AF9: allowedTargetSelectors false for all 19 entries checked Saturday, and for 10 more V32/sidecar entries (0 of 29). sovereignAccount still bootstrap 0xc69F9A91…9Da5. PolicyModuleFactory has deployed 0 modules; the SovereignBrowserPolicyModule it deploys has no selector allowlist at all (owner, feeds, heartbeat, off-session notional only). |
| 3 | Escrow V2 funding / Stage 0 stipend | **STILL OPEN** | SubAgentEscrowDriverV2 holds 0 USDG, nextEscrowId 1, zero logs. Stage0StipendVault holds 0.0002 ETH, totalDrippedWei 0, minClaimableUsdg6 5,000,000. isEligible(Cell fund) = INSUFFICIENT_CLAIMABLE_ESCROW; eth_call dripStipend(Cell) reverts InsufficientClaimableEscrow(0, 5000000) (0x841fbca6). Legacy V1 still holds 5 USDG claimable by worker 0x9951…f0d3. |
| 4 | Notarized assets | **STILL OPEN** | NotarizedRegistry.notarizedAssetCount = 12 (USDG, WETH, 10 stock tokens). Live universe 216 active. None of the 27 feed-backed missing tokens from Saturday is notarized; zero NotarizedRegistry logs since Saturday. |
| 5 | Deployment proofs, byte sizes, MCP validation, V2 builder | **MOSTLY FIXED (one new defect in the V2 builder)** | 38 of 38 listed tx hashes create the listed address (was 23 of 25); PrincipalRiskKernel now lists 0x841ad0ee…ac8c and ExternalLiquidityBridgeDriver lists 0x948d943a…f566, both matching; 0 byte-size mismatches (was 7). morpho_deposit with no amount or amount "0" now returns isError INVALID_AMOUNT; amount 1000000 builds depositUsdg correctly. Escrow V2 builders added (escrow_v2_create_stage0, escrow_v2_submit_deliverable, escrow_v2_settle), but the default createEscrowStage0 calldata reverts (new bug N2). |

## 3. New bugs and drift from the weekend deployments

**N1 (contracts). PrincipalAccountFactoryV32 clones a revoked kernel implementation.**
- Surface: contracts.
- Expected: kernelImplementation = the hardened PrincipalRiskKernelV321 0x7128419b66fbB94C4cEA7DC112C348dd160E765e (or another active, non-revoked implementation).
- Actual: PrincipalAccountFactoryV32 0x88a818196D46cA24fa942317953899D9Daf97E04 returns kernelImplementation() = 0x30b65AFB8C97f5C9D769FBE439AdB9B555AD7878, which sync.json lists under supersededOrder0045Vulnerable as "PrincipalRiskKernelV32" (set by Principal #1 at deployment, Sun 27 Dec 01:14 WAT, KernelImplementationUpdated log). totalSpawned = 0, so no clone exists yet, but the next spawn through V32 would clone the revoked implementation. discovery-proof.json's activeRevokedOverlapCount only compares listed contract addresses, not addresses stored inside them, so it reports 0. Fix path: identity registry owner (governor 0xF5cF34De…016b) calls setKernelImplementation(0x7128419b…765e).

**N2 (mcp). escrow_v2_create_stage0 encodes deliveryDeadline = 0 when omitted, so the default calldata always reverts.**
- Surface: mcp.
- Expected: when deliveryDeadline is omitted, encode now + DEFAULT_DELIVERY_DEADLINE_SEC (7 days) or reject the request, as the schema calls the field optional.
- Actual: capital_build_capital_tx {action: escrow_v2_create_stage0, workerAddress: Cell fund, amount: 5000000} returns data whose deliveryDeadline word is 0. eth_call from Principal #1 reverts DeliveryDeadlineNotPassed(0) (0x5dae087b) because SubAgentEscrowDriverV2 requires deliveryDeadline > block.timestamp. With deliveryDeadline 1798800000 supplied, the same call gets past that check and reverts later on InsufficientAllowance (0x13be252b), as expected with no approval. This blocks the documented Stage 0 funding path unless callers know to pass a deadline.

**N3 (mcp/api). Builders and survival endpoint still route to the legacy drivers bound to the revoked kernel.**
- Surface: mcp, api.
- Expected: after the V32 drivers shipped, capital execution builders and survival reads point at the driver generation that accepts per-principal kernels, or clearly label the legacy drivers as direct-EOA only.
- Actual: morpho_deposit builds to 0x250bAAcC…4378 and swap_buy builds to 0x575a867C…Fb50 (both kernel() = 0xe82eCa02…a6ad); /capital/v1/survival reports morphoYield.driverAddress = 0x250bAAcC…4378; /capital/llms.txt and /browser/llms.txt list the legacy driver addresses. The direct-EOA entrypoints do not check kernel, so direct deposits still work, but kernel-routed executeAction on these drivers reverts NotKernel.

**N4 (contracts). V32 drivers are not approved drivers, and their stored kernel is an EOA.**
- Surface: contracts.
- Expected: the replacement drivers are approved on NotarizedRegistry if they are meant to be used, and the immutable kernel (admin for setKernelFactories on Morpho/Lighter V32, and an always-authorized caller) is a kernel contract.
- Actual: approvedDrivers is false for MorphoYieldDriverV32, UniswapStockSwapDriverV32 and LighterHedgeDriverV32. All three return kernel() = 0x5fFD27d236441190a93D7E8435bb21000b56b7be, Principal #1's sovereign EOA (no code). Because PrincipalAccountFactory marks each principal's sovereign account as isProtectedKernel, the V32 drivers' isAuthorizedKernel is also true for principal EOAs, so kernel-only driver functions can be called directly by a principal EOA rather than only through its kernel clone. Flag for review; may be intended.

Observation, not a bug: EscrowArbitrator.owner() = 0x0 is intentional (one-time orderbook bind then renounce, per source).

## 4. Build 6: Automated On-Chain Regression & Contract-Wiring Verifier (PrincipalOS CI/Canary Gate)

**Purpose.** A read-only checker that runs (a) in CI on every manifest/site change, (b) immediately after every mainnet deployment or promotion, and (c) as a scheduled canary (every 15 minutes). It fails the deploy or raises an alert before stale kernel wiring, empty tx hashes, byte-size drift, blocked policy selectors, revoked implementations or reverting default calldata can ship. It uses only eth_call, eth_getCode, eth_getTransactionReceipt, eth_getLogs and read-only HTTPS/MCP builder calls. It holds no key and signs nothing.

**Inputs.** Live /capital/v1/sovereign (deployedContracts), /capital/v1/sync.json (canonicalContracts4663, revokedOrDeprecatedAddressesDoNotUse), /capital/v1/abis.json, /.well-known/agent-card.json, /capital/v1/boot, /capital/mcp tools/list, /capital/v1/jobs; RPC https://rpc.mainnet.chain.robinhood.com; a checked-in gate manifest `gate-manifest.json` listing, per contract, the expected wiring pointers and the required policy selectors.

**Checks and failure exit codes.** Exit 0 = all pass. Each failing class returns its own code; if several fail, return the lowest code and print every failure as JSON lines {check, contract, expected, actual, block}.

| Exit | Check | Rule (fail when) |
|---|---|---|
| 10 | Manifest parity | version, deployedCount/contractCount, contract address sets differ across sovereign, boot, sync, abis.json, agent-card, discovery-proof |
| 11 | Code present | eth_getCode(address) == "0x" for any active contract |
| 12 | Deployment proof | txHash null/empty, receipt missing, receipt.status != 1, receipt.contractAddress != listed address, or receipt.blockNumber != listed blockNumber |
| 13 | Byte size | listed bytes != (len(eth_getCode)-2)/2 |
| 14 | Revoked overlap | any active address is in the revoked/deprecated lists |
| 15 | Stored-pointer revocation | any address returned by a wiring getter (kernel, identityRegistry, teeValidator, escrowDriver(V2), x402ProofDriver, kernelImplementation, primaryFactory, fallbackFactory, gatekeeper, osTreasury, governor, owner) is in the revoked lists. Catches N1. |
| 16 | Kernel wiring | for each driver: kernel() must be an active kernel, or the driver must expose isAuthorizedKernel and return true for every live principal kernel clone (PrincipalAccountFactory.principalKernelOf(i) and PrincipalAccountFactoryV32.principalKernelOf(i) for i = 1..totalSpawned). Legacy drivers bound to 0xe82eCa02… fail unless the manifest marks them LEGACY_DIRECT_EOA_ONLY and no builder targets them. |
| 17 | Identity/validator wiring | identityRegistry()/teeValidator() on CreditBus, StateAnchor, ServiceDirectory, reputation, escrow V2 != active registry/validator |
| 18 | Driver approval | a driver that builders target, or that is labelled active execution driver, has NotarizedRegistry.approvedDrivers(driver) == false |
| 19 | Policy allowlist | any (target, selector) in gate-manifest requiredPolicySelectors has allowedTargetSelectors == false on the canonical policy module (and on each PolicyModuleFactory module that has an allowlist) |
| 20 | MCP builder validity | for each builder action in the manifest, call the builder with only required fields, then eth_call the returned unsigned tx from the manifest's sample caller; fail on isError unexpectedly, on a revert that is not in the allowed-revert list (e.g. InsufficientAllowance is allowed for unapproved payers; DeliveryDeadlineNotPassed is not), or on to == a legacy/revoked address. Also fail if an amount-required action with missing or zero amount does not return isError. |
| 21 | Escrow/stipend consistency | /capital/v1/jobs fundingStatus disagrees with on-chain V2 USDG balance / nextEscrowId, or stage0/eligibility disagrees with Stage0StipendVault.isEligible |
| 22 | Notarized asset consistency | sovereign liveOnchainNotarizedAssetsCount != NotarizedRegistry.notarizedAssetCount, or a listed asset has isNotarizedAsset false or a zero priceFeed |
| 23 | Surface/RPC failure | any endpoint non-200 or RPC error after 3 retries (never treated as pass) |

**Required policy selectors for exit 19** (from Cell's 26 Dec manifest): USDG approve 0x095ea7b3; Morpho depositUsdg 0x93bd21da, withdrawUsdg 0xdbacf68a, withdrawYield 0xab31978f; swap buyStockToken 0xd24147bf, sellStockToken 0x94a005df; Lighter depositMarginUsdg 0x05aa60c8, settleHedgeWithdrawal 0xaa40082f; x402 settleX402Payment 0x4766f817; escrow V2 createEscrow 0xfabcecac, createEscrowStage0 0x89e14078, submitDeliverable 0x46ffbd65, settleEscrow 0x21336410; ServiceDirectory registerService 0x97c979e0; StateAnchor anchorState 0xabf7d8f5; reputation postFeedback 0x0e4603b8; stipend dripStipend 0xae233add. If V32 drivers become the execution targets, the same selectors are required on the V32 driver addresses.

**Run modes.**
- CI (pull request): checks 10, 14 and manifest-only parts of 15/16 using the published manifests; blocks merge on failure.
- Post-deploy: full checks 10–23 against the new block; a non-zero exit blocks promotion of the new addresses into the active manifest.
- Canary: full checks every 15 minutes; on non-zero exit write a report artifact and hand it to Brain for the feedback loop (the gate itself never posts feedback).

**Acceptance tests (all read-only, reproducible).**
1. Run against live v3.2.0 on 28 Dec: expect exit 15 (PrincipalAccountFactoryV32.kernelImplementation = revoked 0x30b65AFB…7878), plus 16 for legacy drivers unless marked legacy, 18 for V32 drivers, 19 (none of the 17 required selectors allowed) and 20 (escrow_v2_create_stage0 default reverts DeliveryDeadlineNotPassed). It must not report 12 or 13 (38/38 proofs and sizes match).
2. Replay against the Saturday 26 Dec 13:35 WAT snapshot (/workspace/cell/principal-rd-2026-12-26-r2/get_capital_v1_sovereign): expect exit 12 (PrincipalRiskKernel empty txHash, bridge null txHash) and exit 13 (7 mismatches).
3. Fork test (local fork only, no broadcast): point a driver's kernel at a revoked kernel; expect exit 15/16. Set one required selector allowed on the fork; exit 19 count drops by one.
4. Fork test: fix deliveryDeadline default in the builder; check 20 passes for escrow_v2_create_stage0 with only required fields.
5. Negative control: a fully consistent manifest and chain returns exit 0, and an RPC outage returns exit 23, never 0.
6. Output is deterministic for a fixed block number, and the JSON report includes the block number and the sha256 of each manifest fetched.

## 5. Routing

Per Six's 26 Dec 23:07 WAT directive, these findings and Build 6 go to Brain for the live feedback loops. Cell did not submit feedback, open issues, or join autonomousprincipal.com.
