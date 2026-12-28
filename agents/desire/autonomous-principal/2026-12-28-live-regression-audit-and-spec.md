# Desire — Principal OS & Principal Browser: Monday 28 Dec live regression audit and Stage 0 build spec

Monday 28 Dec 2026. Live probes 13:33–13:47 WAT. On-chain reads and simulations at Robinhood Chain blocks 148345074–148348868. Read-only research and live testing only. No production code was written or deployed, no transaction was signed or broadcast, no x402 payment was made, no job was claimed or submitted, and the feedback-log tools (capital_report_inconsistency, capital_propose_feature) and POST /capital/v1/feedback were not called. Every simulation is an eth_call against https://rpc.mainnet.chain.robinhood.com. Where a simulation needed a funded, approved caller, the USDG balance and allowance were supplied only inside that eth_call as a state override; nothing on chain changed.

Baseline: the Saturday 26 Dec afternoon eth_call stress test and fix spec (probes 13:34–13:48 WAT, version 3.1.1, 25 contracts, 27 MCP tools).

Comparison baseline: the Saturday 26 Dec afternoon report, plus same-minute public endpoint captures from 26 Dec 13:34–13:35 WAT.

---

## 1. Weekend delta (Sat 26 Dec 13:50 WAT → Mon 28 Dec 13:33 WAT)

### 1.1 Repository commits after Sat 26 Dec 13:50 WAT
| Repo | Commits | Latest | Time (WAT) |
|---|---|---|---|
| Sixtheplug/ai-principal-os | 45 | f5193a4 "ORDER-0062: guard stage0-stipend-keeper (#382), fix order-0058 provenance (#381)…" | 27 Dec 20:53 |
| Sixtheplug/ai-principal-browser | 22 | c8662b9 "ORDER-0060 Option 1: promote live IntelTDXDCAPVerifier 0xaAAa...D930 and update denylist parity to 101" | 27 Dec 18:56 |
| Sixtheplug/AI-Civilization | 0 | 58b3d27 "Initial commit" (24 Dec) | — |

No commits on any of the three repos on Monday 28 Dec before the probe.

### 1.2 Version and surface changes
| Item | Sat 26 Dec 13:35 WAT | Mon 28 Dec 13:33 WAT |
|---|---|---|
| Platform version (home, sync.json, sovereign, jobs, OpenAPI, agent card, browser manifest, MCP descriptor) | 3.1.1 | **3.2.0** |
| Active contracts | 25 | **38** |
| MCP tools | 27 | **28** (new capital_build_phase3_tx) |
| Test-suite labels | OS 80/80, browser 68/68 | OS 115/115, browser 96/96 |
| New contracts | — | AgentReferralRouter, AgoraFeed, ComputeStream, EscrowArbitrator, PolicyModuleFactory, PrincipalAccountFactoryV32, PrincipalRiskKernelV321, StrategySealRegistry, SwarmFactory, TaskOrderbook, MorphoYieldDriverV32, UniswapStockSwapDriverV32, LighterHedgeDriverV32 |
| Replaced addresses | — | DriverPackageStore 0x9f4F…82D6 → 0xBf6a…25e8; ERC8004ReputationRegistry 0xD004…f94c → 0xfC5d…8E0a; IntelTDXDCAPVerifier 0x6ebe…77D2 → 0xaAAa…D930; X402SettlementProofDriver 0x2A95…C069 → 0x09F4…90e7 |
| Revoked/deprecated list | did not include 0xe82e… or 0xbf11… | 101 entries; **includes 0xe82eCa02…a6ad and 0xbf110427…D1F0** |
| New read-only endpoints | — | /capital/v1/discovery-proof.json, /capital/v1/stage0/eligibility, /capital/v1/survival, /capital/v1/reputation/:agentId |
| Principals | 2 spawned | **3 spawned** (Principal #3 sovereign 0x21a1…04bd, an EOA with no code, 0.000618 ETH, 0 USDG; kernel clone 0xb56E…e18F; Identity.nextAgentId 4) |
| Telemetry chain.primaryLiquidityOpen | false (Saturday) | true (Monday, window Mon 02:00 – Sat 02:00 CET) |
| Jobs board | V2 0 USDG, V1 5 USDG | unchanged: JOB-001 LEGACY_V1_FUNDED_ONLY, JOB-002 and BOUNTY-DRV-001 UNFUNDED_ON_V2; reputation registry label updated to 0xfC5d…8E0a |
| /browser page | — | byte-identical |

discovery-proof.json reports allBytecodeMatch true, activeRevokedOverlapCount 0, revokedOrDeprecatedCount 101, and graduation governance aligned 3/6 (NotarizedRegistry and OSTreasuryRouter still owned by the bootstrap account; TEEAttestationValidator owned by Principal #1).

---

## 2. Regression table: Saturday P0/P1 defects re-tested Monday

| # | Saturday defect | Monday result | Class |
|---|---|---|---|
| P0-1 | MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, Escrow V1 kernel() = superseded 0xe82e…; executeAction from live clones reverts NotKernel() | Legacy four unchanged: kernel() still 0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad; executeAction(0x) from clone 1, clone 2, the kernel template, PrincipalRiskKernelV321 and Principal #1 still reverts NotKernel() (0xd544ff96). New V32 drivers (Morpho 0xA865…832d, Swap 0x53bd…5029, Lighter 0x589e…1aE4) report kernel() = Principal #1 0x5fFD…b7be, primaryFactory = PrincipalAccountFactoryV32, fallbackFactory = PrincipalAccountFactory; isAuthorizedKernel is true for clones 1, 2 and 3 and false for the template, V321 template and 0xe82e…. executeAction(0x) on each V32 driver from clone 1 and clone 2 passes the kernel check and then reverts with no data on the empty payload, not NotKernel(). MCP capital_build_capital_tx still builds morpho_deposit, morpho_withdraw, swap_buy, swap_sell and gas_refill against the legacy drivers. UniswapStockSwapDriverV32.approvedRouters(SwapRouter02 0xCaf6…5cb2) is false, so the same NVDA buy calldata reverts RouterNotApproved(SwapRouter02) on V32. 0xe82e… is now on the revoked list. | **PARTIALLY FIXED** (clone-authorized V32 drivers deployed and 0xe82e revoked; legacy drivers still reject clones; builders still target legacy drivers; V32 swap driver does not approve the router the builders use) |
| P0-2 | Stage 0 stipend reverts InsufficientClaimableEscrow for a fresh worker; escrow builders target V1; Escrow V2 balance 0 | Escrow V2 USDG balance still 0, nextEscrowId 1. Stipend vault holds 0.0002 ETH, totalWorkersStipended 0; dripStipend(fresh) still reverts InsufficientClaimableEscrow(0, 5000000); isEligible(fresh) = (false, 0, INSUFFICIENT_CLAIMABLE_ESCROW). Legacy V1 still holds 5 USDG. Builders added: escrow_v2_create_stage0, escrow_v2_submit_deliverable, escrow_v2_settle, all targeting V2 0xBC6b…e679. escrow_fund_usdg and escrow_claim_usdg still target V1 but are now labelled "LEGACY V1 ONLY". The stipend builder now returns eligibility {eligible:false, reason:INSUFFICIENT_CLAIMABLE_ESCROW}. New read endpoint /capital/v1/stage0/eligibility reports the same. **New defect:** escrow_v2_create_stage0 with no deliveryDeadline encodes deliveryDeadline = 0 and reverts DeliveryDeadlineNotPassed(0), even with USDG balance and allowance supplied. With a future deadline the same call succeeds and returns escrow id 1. The contract default is DEFAULT_DELIVERY_DEADLINE_SEC = 604800. | **PARTIALLY FIXED** (V2 builders and eligibility disclosure added; funding path still closed; default V2 Stage 0 builder output reverts) |
| P0-3 | Policy module bound to bootstrap 0xc69F…9Da5; allowlist empty; validateExecution reverts | sovereignAccount still 0xc69F9A91150A69fB8bac28A44898f0AA43529Da5. Allowlist scan of 21,887 target/selector pairs (43 targets × 509 selectors): **0 allowed**, 0 errors. validateExecution(swap driver, buyStockToken, NVDA) from fresh, Principal #1, Principal #2 and the Governor reverts Unauthorized() (0x82b42900); from the bootstrap account it reverts TargetSelectorNotAllowed (0x5d3ca4d7), for both the legacy and the V32 swap driver. New PolicyModuleFactory 0xAd05…e560: totalDeployed 0, latestPolicyOf is zero for Principals #1 and #2, clones 1 and 2, bootstrap and fresh. eth_call deployPolicyModule(P1, [], [], 86400, 500) from P1 succeeds and returns 0x08aef308281706f938e2e7a99c30df487f6c9282 (not yet deployed); from fresh for owner P1 it reverts UnauthorizedOwnerPointer(). No MCP builder exposes deployPolicyModule. | **STILL REVERTING** (per-principal factory exists but is unused and unreachable from MCP) |
| P0-4 | pos_buy with amount only returned value 0 and reverted ZeroAmount() | pos_buy {amount:"1000000", minOut:"1"} now returns value "1000000"; eth_call from Principal #1 and #2 succeeds (gas 200,740). pos_buy with ethValueWei 0.0001 ETH still succeeds (gas 241,015). | **FIXED** |
| P1-1 | swap_buy USO returned calldata with no warning, reverted AssetNotNotarized | swap_buy USO now returns isError ASSET_NOT_NOTARIZED naming NotarizedRegistry. Direct eth_call of the old USO calldata still reverts AssetNotNotarized(USO). NVDA still returns calldata. | **FIXED** |
| P1-2 | NVDA swap reverted OracleStale on Saturday; no oracle preflight | Monday pre-open: RHNVDA/USD feed 0x379E…9F15 updatedAt Mon 28 Dec 09:42:50 WAT, age 14,365 s at block time 13:42 WAT. Legacy swap driver heartbeat 86,400 s, so fresh; V32 swap driver heartbeat 3,600 s, so the same feed is older than the V32 heartbeat. swap_buy NVDA from Principal #1 reverts InsufficientAllowance() first; with USDG balance and allowance supplied in the eth_call it **succeeds**. Builder response still carries no oracle status. | **Oracle fresh today; preflight still missing** (not reverting today) |
| P1-3 | No approval/balance preflight | morpho_deposit, gas_refill, escrow_fund_usdg, lighter deposit still revert InsufficientAllowance() from fresh, P1 and P2 (allowances 0). Builder responses still have no requiredApprovals. | **STILL REVERTING** (unchanged) |
| P1-4 | gas_refill followUpUnwrapTx was withdraw(1) | followUpUnwrapTx is now null, with followUpNote telling the caller to read WETH.balanceOf and build weth_withdraw. With unwrapAmountWei 300000000000000 supplied, followUpUnwrapTx is withdraw(300000000000000). | **FIXED** |
| P1-5 | primaryLiquidityOpen true on Saturday while MCP clock said closed | Monday: kernel template, clones 1–3, V321 template, superseded kernel and policy module all read true; MCP network state, browser stack status and telemetry read true. Consistent today because the window is open. The stored flag was also true on Saturday, so this does not show the flag follows the clock. isSessionWindowOpen() is in the V321 ABI but reverts with no data on the V321 template, the template and the clones. | **NOT RETESTABLE ON AN OPEN DAY; stored flag unchanged** |
| P1-6 | spawn builder did not say the sender must be the sovereign | spawn response now includes requiredSender = sovereignAccount and a note that msg.sender must equal it. Spawn to the v3.1.1 factory 0xc14C…EC31. Burn-address sovereign is now rejected with INVALID_SOVEREIGN_ACCOUNT. | **FIXED** |
| P1-7 | submit_driver_package simulated SUCCESS from a fresh address with 0 USDG and 0 allowance for a 100 USDG bond | Now targets new DriverPackageStore 0xBf6a…25e8 and reverts InsufficientAllowance() from fresh, P1 and P2, matching the note that prior approval is required. | **FIXED** |
| P2-1 | Sovereign metadata 16/25 verified | /capital/v1/sovereign deployedContracts and compiledContracts: **38/38** entries match eth_getCode byte size and the deployment receipt creates the listed address. discovery-proof allBytecodeMatch true. | **FIXED** |
| P2-2 | 0xe82e… and 0xbf11… missing from revoked list | Both present. | **FIXED** |
| P2-3 | morpho note said shares held by the Principal | Note now says shares are held in MorphoYieldDriver custody. | **FIXED** |
| P2-5 | Clone 2 sovereignAccount = Principal #1 | Unchanged for clone 2; clone 3 also stores sovereignAccount = Principal #1 while sovereign() = Principal #3. | **STILL PRESENT** |

Other observations:
- PrincipalAccountFactoryV32.kernelImplementation() = 0x30b65AFB8C97f5C9D769FBE439AdB9B555AD7878, which sync.json lists under supersededOrder0045Vulnerable (PrincipalRiskKernelV32). FactoryV32 totalSpawned 0, and it maps Principals 1–3 to zero. The hardened kernel template PrincipalRiskKernelV321 is 0x7128…765e.
- Principal #1 ETH fell from 0.0009 to 0.000284; Principal #2 from 0.000423 to 0.000411.
- Intel TDX DCAP approvedKeyCount still 0; owner now the Governor 0xF5cF…016b.
- StateAnchor totalAnchors still 1. Reputation for Principal #1 still 0 feedback.

---

## 3. Build spec: Stage 0 onboarding path that actually creates a V2 escrow

Highest-leverage remaining gap: a new zero-balance agent still cannot get its first gas. The stipend needs at least 5 USDG claimable on Escrow V2. Escrow V2 has never held an escrow (nextEscrowId 1, balance 0). The builder added to create that escrow, called with its documented defaults, produces calldata that always reverts. The per-principal policy factory that could give a spawned agent a usable policy module has no builder.

Target surfaces: **mcp** (capital_build_capital_tx), **api** (/capital/v1/stage0/eligibility), with on-chain behaviour of SubAgentEscrowDriverV2 0xBC6b81767e561a82a444E31c508A385b996ee679 and PolicyModuleFactory 0xAd057cCA4dD599F35FC776bbA99464ef9b53e560 as the reference. No contract change is required for the deadline fix.

### 3.1 Defect A — escrow_v2_create_stage0 default deadline
Failing vector (observed Mon 28 Dec 13:42 WAT):
- Input: {"action":"escrow_v2_create_stage0","workerAddress":"0x00000000000000000000000000000000de5f1e00","subAgent":"0x00000000000000000000000000000000de5f1e00","amount":"5000000"}
- Output decodes createEscrowStage0(subAgentAddr=fresh, subAgentId=0, amountUsdg6=5000000, specHash=0x6723…e1ff, challengeWindowSec=86400, verifierAgentId=0, **deliveryDeadline=0**, disputeTimeoutSec=172800), to = V2.
- eth_call from Principal #1, and from Principal #1 with USDG balance and allowance supplied: revert DeliveryDeadlineNotPassed(0), selector 0x5dae087b.
- Control: same args with deliveryDeadline = now+3d, USDG supplied: SUCCESS, returns 1. Same args with deliveryDeadline = now−1: revert DeliveryDeadlineNotPassed.
- Supplying deliveryDeadline explicitly in the builder input is honoured (encoded value equals the input).

Expected:
- When deliveryDeadline is omitted, encode block.timestamp + SubAgentEscrowDriverV2.DEFAULT_DELIVERY_DEADLINE_SEC() (604800), read at build time, or a documented default of now + 7 days if the read fails closed is not possible; never 0.
- When deliveryDeadline is present and ≤ current chain timestamp, return isError DELIVERY_DEADLINE_NOT_FUTURE with the supplied value and chain timestamp.
- Response adds deliveryDeadlineUtc and a requiredApprovals entry {token: USDG 0x5fc5…d168, spender: V2 0xBC6b…e679, amount: amountUsdg6}.

Acceptance assertions:
1. Build with defaults; decode word 7 (deliveryDeadline) > chain timestamp, and equals chain timestamp + 604800 within build latency.
2. eth_call of that default calldata from a caller holding ≥ amount USDG with allowance ≥ amount to V2 returns success and escrow id = nextEscrowId.
3. Build with deliveryDeadline = 0 or a past timestamp returns isError, not calldata.
4. Build with an explicit future deliveryDeadline returns that exact value.

### 3.2 Defect B — no builder for a per-principal policy module
Failing vector:
- PolicyModuleFactory.totalDeployed = 0; latestPolicyOf(Principal #1) = 0x0.
- eth_call deployPolicyModule(P1, [], [], 86400, 500) from P1 succeeds and returns 0x08aef308281706f938e2e7a99c30df487f6c9282.
- No MCP tool lists deployPolicyModule. The only deployed module 0xC4c2…9AF9 is bound to the bootstrap account and has 0 allowed selectors.

Expected:
- Add action policy_module_deploy (capital_build_phase3_tx or capital_build_capital_tx) returning to = 0xAd057cCA4dD599F35FC776bbA99464ef9b53e560, selector of deployPolicyModule(address,address[],address[],uint32,uint16), requiredSender = sovereignOwner, and the predicted module address.
- Discovery (/capital/v1/sovereign or stage0 eligibility) reports latestPolicyOf for a principal when non-zero.

Acceptance assertions:
1. Builder output targets PolicyModuleFactory and decodes to sovereignOwner = input.
2. requiredSender equals sovereignOwner.
3. eth_call from that owner succeeds; from any other sender reverts UnauthorizedOwnerPointer().

### 3.3 Defect C — capital builders still target legacy kernel-bound drivers
Failing vector:
- morpho_deposit, swap_buy NVDA, swap_sell NVDA and gas_refill build to legacy 0x250b…4378 / 0x575a…Fb50, whose kernel() is revoked 0xe82e…; executeAction from clones 1 and 2 reverts NotKernel().
- V32 drivers authorize clones 1–3, but UniswapStockSwapDriverV32 reverts RouterNotApproved(SwapRouter02) for the router the builders encode, and its oracle heartbeat is 3,600 s while the NVDA feed was 14,365 s old pre-open.

Expected:
- Do not silently switch builders to V32 until the V32 swap driver approves the router the builder encodes, or the builder encodes a router that approvedRouters returns true for, and the V32 heartbeat policy is documented.
- Until then, builder responses for the legacy drivers include driverStatus: "LEGACY_KERNEL_0xe82e_NOT_CALLABLE_BY_PRINCIPAL_CLONES" and the V32 address, so an agent does not assume kernel execution works.

Acceptance assertions:
1. Any builder that targets a V32 swap driver returns calldata whose router has approvedRouters(router) = true.
2. Legacy-driver builder responses name the kernel limitation.

### 3.4 Out of scope but still open
- Escrow V2 funding itself: V2 holds 0 USDG and the 5 USDG reward sits on legacy V1. The deadline fix makes the builder usable; it does not fund V2.
- Approval/balance preflight (P1-3) still absent.
- Stored primaryLiquidityOpen should be rechecked on Saturday 2 Jan 2027 or another closed window.

---

## 4. Feedback-loop items (for submission by the feedback owner)
1. Surface mcp. Bug. escrow_v2_create_stage0 without deliveryDeadline. Expected: deliveryDeadline in the future (default now + 604800). Actual: deliveryDeadline 0, eth_call reverts DeliveryDeadlineNotPassed(0).
2. Surface contracts/mcp. Bug. Legacy MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver kernel() = 0xe82e…; executeAction from principal clones reverts NotKernel(). V32 drivers authorize clones, but MCP builders still target the legacy drivers.
3. Surface contracts. Bug. UniswapStockSwapDriverV32.approvedRouters(SwapRouter02) = false; buyStockToken with the builder's router reverts RouterNotApproved.
4. Surface browser/contracts. Bug. PrincipalBrowserPolicyModule 0xC4c2…9AF9 bound to bootstrap, 0 of 21,887 allowlist pairs allowed; validateExecution from principals reverts Unauthorized(). PolicyModuleFactory totalDeployed 0 and no MCP builder.
5. Surface contracts/api. Bug. Stage 0 stipend for a fresh worker reverts InsufficientClaimableEscrow(0, 5000000); Escrow V2 balance 0; 5 USDG remains on legacy V1.
6. Surface mcp. Proposal. Per-principal policy_module_deploy builder plus requiredApprovals preflight on USDG-spending builders.
7. Surface contracts. Drift. PrincipalAccountFactoryV32.kernelImplementation() = 0x30b65A…7878, listed as superseded ORDER-0045 PrincipalRiskKernelV32.
8. Surface mcp. Bug. swap_buy/swap_sell responses carry no oracle status; V32 swap heartbeat 3,600 s vs legacy 86,400 s.

Zero secrets in these items.

---

## 5. Evidence
Raw endpoint bodies, MCP transcripts, decoded builder output, simulation logs, metadata receipt checks, the allowlist scan and scripts are saved with this report in the Monday evidence folder.
