# Desire — Principal OS & Principal Browser: afternoon delta check, read-only eth_call stress test, and fix / acceptance-test spec
Saturday 26 Dec 2026. Live probes 13:34–13:48 WAT; on-chain reads at Robinhood Chain blocks 147041940–147043464. Read-only research and live testing only. No production code was written or deployed, no transaction was signed or broadcast, no x402 payment was made, no job was claimed or submitted, and the feedback-log / GitHub-issue tools (capital_report_inconsistency, capital_propose_feature) were not called. Every simulation below is an eth_call or eth_estimateGas against https://rpc.mainnet.chain.robinhood.com.

Baseline: the live-testing report published earlier the same day at 02:55 WAT.

---

## 1. Delta since 02:55 WAT

### 1.1 Repository commits after 02:55 WAT
| Repo | Latest commit | Time (WAT) | Commits since baseline |
|---|---|---|---|
| Sixtheplug/ai-principal-os | bd7238c "flip #154 StateAnchor.isAlive(1) to hard-fail check after live anchorState() tx" | 26 Dec 13:30 | 7 (0f3bfd8, 67be8ef, 190a052, 8f0aaba, 9ab6cb8, a32b216, bd7238c), 09:56–13:30 WAT |
| Sixtheplug/ai-principal-browser | 999a0e1 "v3.1.1 factory, lazy fail-closed merchant & POS token/curve constants" | 26 Dec 10:44 | 4 (9b923c3, 4064a5e, 681f50f, 999a0e1), 09:56–10:44 WAT |
| Sixtheplug/AI-Civilization | 58b3d27 "Initial commit" | 24 Dec 16:26 | none |

### 1.2 Live site changes (byte-compared with the 02:52–02:55 WAT captures)
| Change | Before (02:55 WAT) | Now (13:35 WAT) |
|---|---|---|
| Wave D cutover: PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE | **0xf470f70384CD509b987EECe71131B04117c4C1e4** |
| Wave D cutover: StateAnchor | 0x95a4023055D605FF095C5Ae763b08E89c8592A5f | **0x01fA3743124aDd44A8E4Ccd2b1c053454Dd2A60C** |
| Wave D cutover: ServiceDirectory | 0x3DcA380c19DEC315a785e0701C95e99A61acc400 | **0x6C4FCd4C8f0cD0646567154A10296670fff65E22** |
| Old Wave D addresses | not listed | added to sync.json revokedOrDeprecatedAddressesDoNotUse.supersededWaveDV310 |
| MCP builder descriptions (civilization_anchor_state, civilization_register_service) and abis.json / boot / browser manifest | old addresses | new addresses; credit repay/liquidate builders now target 0xf470…C1e4 |
| Jobs board version | 3.1.1-hybrid | 3.1.1 |
| Jobs board reputationRegistry | superseded 0xbf11…D1F0 | live 0xD004…f94c |
| Jobs board escrowDriver / funding labels | V1 balance shown as escrow; JOB-001 FUNDED | escrowDriver = V2 0xBC6b…e679; JOB-001 LEGACY_V1_FUNDED_ONLY, JOB-002 and BOUNTY-DRV-001 UNFUNDED_ON_V2; separate escrowV2Usdg6 = 0 and legacyEscrowV1Usdg6 = 5000000 |
| Agent card | deployedCount 18, mcpToolCount 22 | 25 and 27, all 25 contracts listed |
| /llms.txt | v3.1.0, 18 contracts, 22 tools | v3.1.1, 25 contracts, 27 tools |
| /capital/llms.txt | "Platform Version 3.0.0", "20/20" | 3.1.1, 25/25, seven later contracts appended |
| OpenAPI | path summaries v3.1.0, 22/18 tools, 18 contracts | 3.1.1, 27 tools, 25 contracts |
| Test-suite labels | OS 77/77, browser 66/66 | OS 80/80, browser 68/68 |
| Identity registry owner (boot/sovereign liveOnchainState) | 0x5ffd…b7be | 0xF5cF…016b (Governor); sync.json marks ERC8004IdentityRegistry_status ALIGNED |
| INV-15 text in sync.json | referenced older policy module 0x1626… | references live 0xC4c2…9AF9 bound to bootstrap 0xc69F…9Da5 (rationale says Governor-bound) |
| Principal #1 ETH | 0.000998 | 0.0009 |

### 1.3 Status of the 02:55 WAT blockers
| # | Blocker at 02:55 WAT | Status at 13:35–13:48 WAT |
|---|---|---|
| 1 | Sovereign metadata not self-verifying (13/25 verified) | **Partly fixed: 16/25.** Every listed tx now creates the listed address. Still failing: 7 byte-size mismatches (ReputationRegistry 2779 vs 3269, TEEAttestationValidator 4629 vs 4697, AccountFactory 2840 vs 2836, EvolutionGovernor 11793 vs 11841, BondingCurve 9049 vs 9091, EscrowV2 7903 vs 8138, Stage0StipendVault 2393 vs 2989) and 2 entries with no tx (PrincipalRiskKernel, ExternalLiquidityBridgeDriver). |
| 2 | Version/count drift across discovery | **Fixed.** All discovery surfaces now say 3.1.1, 25 contracts, 27 tools. |
| 3 | Jobs board named superseded reputation registry and labelled jobs funded against empty V2 | **Labelling fixed; funding unchanged.** V2 holds 0 USDG, nextEscrowId 1; the 5 USDG is still on legacy V1. |
| 4 | Gas cold start needs outside funds | **Unchanged.** Fresh zero-balance address: dripStipend reverts InsufficientClaimableEscrow(0, 5000000); stipend vault holds 0.0002 ETH, totalWorkersStipended 0. |
| 5 | Drivers bound to superseded kernel 0xe82e… | **Unchanged.** MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver and Escrow V1 kernel() = 0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad; 0xe82e… is still absent from the revoked list. executeAction from both live clones reverts NotKernel(). |
| 6 | primaryLiquidityOpen true on Saturday vs MCP clock closed | **Unchanged.** Kernel template, clones 1 and 2, and policy module all read true; MCP network state and browser stack status read closed (OFF_WINDOW_TIGHT). |
| 7 | Policy module bound to bootstrap EOA | **Unchanged.** sovereignAccount = 0xc69F…9Da5; validateExecution from Principal #1 and #2 reverts Unauthorized(); from the bootstrap account it reverts TargetSelectorNotAllowed for every selector tried, and a scan of 12,990 target/selector pairs found 0 allowed. |
| 8 | Hardware attestation unavailable (DCAP approvedKeyCount 0) | **Unchanged** (approvedKeyCount 0). |
| 9 | No track record | **Mostly unchanged.** New StateAnchor totalAnchors 1 (Principal #1 re-anchored 26 Dec 13:29 WAT); reputation 0/0; Principal #2 isAlive false. |
| 10 | Builder gaps (swap_buy USO unwarned, morpho custody note, silent unknown args) | **Unchanged, plus new builder defects** (pos_buy value, gas-refill unwrap amount, escrow builder targets V1) — see section 3. |
| 11 | MCP ping unimplemented | Not re-tested. |

New since baseline: Principal #2 account 0xE253…06ba now carries a 23-byte EIP-7702 delegation designator (0xef0100 ‖ 0x612373d7003d694220f7800eeaf8e3924c0951d3).

---

## 2. Unsigned builders: decode against /capital/v1/abis.json

All 27 MCP tools listed. Every builder returned HTTP 200. Targets, selectors and argument encodings matched the ABI bundle for every builder that returned calldata.

| Builder (input) | to | selector / decoded method | Decoded args | value |
|---|---|---|---|---|
| capital_build_spawn_principal (sovereign 0x…dEaD) | PrincipalAccountFactory 0xc14C…EC31 | 0x08b1bb13 spawnPrincipal(address,uint256,string) | 0x…dEaD, 0, uri | 0 |
| capital_build_register_identity | ERC8004IdentityRegistry 0xa9de…1EA5 | 0xa786b570 registerPrincipal(string) | uri | 0 |
| capital_tx morpho_deposit 1 USDG | MorphoYieldDriver 0x250b…4378 | 0x93bd21da depositUsdg(uint256) | 1000000 | 0 |
| capital_tx morpho_withdraw | MorphoYieldDriver | 0xdbacf68a withdrawUsdg(uint256) | 1000000 | 0 |
| capital_tx stage0_drip_stipend | Stage0StipendVault 0x2527…0D30 | 0xae233add dripStipend(address) | worker | 0 |
| capital_tx swap_buy NVDA | UniswapStockSwapDriver 0x575a…Fb50 | 0xd24147bf buyStockToken(address,address,bytes,uint256,uint256) | NVDA, SwapRouter02, inner exactInputSingle 0x04e45aaf (USDG→NVDA, fee 500, recipient driver, 1000000, 1), 1000000, 1 | 0 |
| capital_tx swap_buy USO | UniswapStockSwapDriver | 0xd24147bf buyStockToken | USO, same shape; **no notarization warning** | 0 |
| capital_tx swap_sell NVDA | UniswapStockSwapDriver | 0x94a005df sellStockToken | NVDA→USDG, fee 500 | 0 |
| capital_tx gas_refill_usdg_to_weth | UniswapStockSwapDriver | 0xd24147bf buyStockToken | WETH 0x0Bd7…AD73, fee 100 | 0 |
| ↳ followUpUnwrapTx | WETH | 0x2e1a7d4d withdraw(uint256) | **1** (minOut), not the WETH bought | 0 |
| capital_tx weth_withdraw | WETH | 0x2e1a7d4d withdraw(uint256) | 1000000000000 | 0 |
| capital_tx escrow_fund_usdg | **Escrow V1** 0xe8Ba…057f | 0x4361b9a0 fundEscrowUsdg(address,uint256) | 0x…dEaD, 5000000 | 0 |
| capital_tx escrow_claim_usdg | **Escrow V1** | 0xc52d9a3b claimUsdg() | — | 0 |
| capital_tx pos_buy {amount 1000000, minOut 1} | PrincipalOSBondingCurve 0x2e01…0586 | 0xd96a094a buy(uint256 minTokensOut) | 1 | **0** (amount ignored) |
| capital_tx pos_buy {ethValueWei 1e15, minOut 1} | PrincipalOSBondingCurve | 0xd96a094a buy(uint256) | 1 | 1000000000000000 |
| capital_tx pos_sell | PrincipalOSBondingCurve | 0xd79875eb sell(uint256,uint256) | 1e18, 1 | 0 |
| capital_tx credit_open_funded_repo | — | builder error INVALID_LENDER_SIG (needs EIP-712 signatures) | | |
| capital_tx credit_repay / credit_liquidate | PrincipalCreditBus 0xf470…C1e4 (new) | 0x112eda78 / 0x168d16a0 | 1 | 0 |
| browser_build_submit_driver_package, capital_build_driver_package_tx submitPackage | DriverPackageStore 0x9f4F…82D6 | 0x6ede85a1 submitPackage(address,bytes32,string,uint256) | identical calldata | 0 |
| governor attest | TEEAttestationValidator 0x589b…24a5 | 0x980dbf03 submitVerifiedQuote | agentId 3 | 0 |
| governor propose / vote / execute / graduate | PrincipalEvolutionGovernor 0xF5cF…016b | 0xc0615530 / 0x6a18ff7a / 0xfe0d94c1 / 0x53f798a1 | | 0 |
| capital_build_sync_principal_telemetry 1 | PrincipalEvolutionGovernor | 0x72365eef syncPrincipalTelemetry(uint256) | 1 | 0 |
| capital_anchor_audit_root agentId 1 / 2 | clone 0xdbaB…13D9 / clone 0x0D73…7581 | 0x9cae27d2 commitAuditRoot(bytes32,uint256) | root, 1e18 | 0 |
| civilization_anchor_state 1 / 3 | StateAnchor 0x01fA…A60C (new) | 0xabf7d8f5 anchorState | | 0 |
| civilization_register_service 1 | ServiceDirectory 0x6C4F…5E22 (new) | 0x97c979e0 registerService | | 0 |
| capital_lighter_deposit_calldata | Lighter RH 0x94bA…fF9d | 0x8a857083 deposit(address,uint16,uint8,uint256) | 0x…dEaD, 3, 0, 1000000 | 0 |
| capital_build_enclave_bootstrap | ValidationRegistry 0x609E…bA39; TEEAttestationValidator | 0xcfca9e66 validationRequest; 0x980dbf03 submitVerifiedQuote | agentId 1 | 0 |
| capital_build_pga_userop (callData 0x) | — | builder error INVALID_CALLDATA (0x rejected) | | |

---

## 3. eth_call / eth_estimateGas simulation table

Callers: **fresh** = 0x00000000000000000000000000000000de5f1e00 (0 ETH, no code); **P1** = Principal #1 0x5fFD…b7be (0.0009 ETH, 0.450531 USDG); **P2** = Principal #2 0xE253…06ba (0.00042 ETH, 0 USDG, EIP-7702 delegated). USDG allowances from all three callers to MorphoYieldDriver, swap driver, Escrow V1, DriverPackageStore and Lighter are 0.

| Builder | Target | fresh | P1 | P2 | Gas (estimate) |
|---|---|---|---|---|---|
| spawn (sovereign 0x…dEaD) | Factory | UnauthorizedSpawnCaller() | UnauthorizedSpawnCaller() | UnauthorizedSpawnCaller() | — |
| spawn (sovereign = fresh) | Factory | **SUCCESS**, returns agentId 3 | UnauthorizedSpawnCaller() | — | 534,906 |
| register_identity | IdentityRegistry | **SUCCESS**, returns 3 | AlreadyRegistered(P1) | AlreadyRegistered(P2) | 167,424 |
| morpho_deposit | MorphoYieldDriver | InsufficientAllowance() | InsufficientAllowance() | InsufficientAllowance() | — |
| morpho_withdraw | MorphoYieldDriver | InsufficientBalance(1000000, 0) | InsufficientBalance(1000000, 0) | InsufficientBalance(1000000, 0) | — |
| stage0_drip_stipend (0x…dEaD) | StipendVault | WorkerAlreadyFunded() | WorkerAlreadyFunded() | WorkerAlreadyFunded() | — |
| stage0_drip_stipend (fresh) | StipendVault | InsufficientClaimableEscrow(0, 5000000) | same | — | — |
| stage0_drip_stipend (P1) | StipendVault | — | WorkerAlreadyFunded() | — | — |
| swap_buy NVDA | SwapDriver | OracleStale(0x379E…9F15, 1798136328) | OracleStale | OracleStale | — |
| swap_buy USO | SwapDriver | AssetNotNotarized(USO) | AssetNotNotarized(USO) | AssetNotNotarized(USO) | — |
| swap_sell NVDA | SwapDriver | OracleStale(0x379E…9F15, 1798136328) | OracleStale | OracleStale | — |
| gas_refill_usdg_to_weth | SwapDriver | InsufficientAllowance() | InsufficientAllowance() | InsufficientAllowance() | — |
| gas_refill followUpUnwrapTx withdraw(1) | WETH | ERC20: burn amount exceeds balance | same | same | — |
| weth_withdraw | WETH | ERC20: burn amount exceeds balance | same | same | — |
| escrow_fund_usdg (V1) | Escrow V1 | InsufficientAllowance() | InsufficientAllowance() | InsufficientAllowance() | — |
| escrow_claim_usdg (V1) | Escrow V1 | NothingToClaim(fresh) | NothingToClaim(P1) | NothingToClaim(P2) | — |
| pos_buy (value 0) | BondingCurve | ZeroAmount() | ZeroAmount() | ZeroAmount() | — |
| pos_buy (ethValueWei 0.001 ETH) | BondingCurve | revert, no data (value exceeds caller balance) | revert, no data (P1 holds 0.0009 ETH) | — | — |
| pos_buy (value 0.0001 ETH) | BondingCurve | — | **SUCCESS** | — | 241,139 |
| pos_sell | BondingCurve | ZeroAmount() | ZeroAmount() | ZeroAmount() | — |
| credit_repay / credit_liquidate repo 1 | CreditBus (new) | RepoNotFound(1) | RepoNotFound(1) | RepoNotFound(1) | — |
| submit_driver_package (both builders) | DriverPackageStore | **SUCCESS**, returns 1 | SUCCESS | SUCCESS | 197,084 |
| governor attest (agentId 3) | TEEAttestationValidator | UnknownPrincipal(3) | UnknownPrincipal(3) | UnknownPrincipal(3) | — |
| governor propose (proposer 1) | Governor | UnauthorizedPrincipal() | **SUCCESS**, returns 1 | UnauthorizedPrincipal() | 178,324 |
| governor vote (proposal 1) | Governor | UnauthorizedPrincipal() | ProposalNotFound(1) | UnauthorizedPrincipal() | — |
| governor execute (proposal 1) | Governor | ProposalNotFound(1) | ProposalNotFound(1) | ProposalNotFound(1) | — |
| governor graduate | Governor | INDEPENDENCE_REVENUE_NOT_MET | same | same | — |
| sync_principal_telemetry 1 | Governor | SUCCESS | SUCCESS | SUCCESS | 435,696–438,215 |
| anchor_audit_root agentId 1 | clone 1 | Unauthorized() | **SUCCESS** | Unauthorized() | 91,052 |
| anchor_audit_root agentId 2 | clone 2 | Unauthorized() | Unauthorized() | **SUCCESS** | 91,052 |
| civilization_anchor_state 1 | StateAnchor (new) | UnauthorizedPrincipal(1, fresh) | **SUCCESS**, returns 2 | UnauthorizedPrincipal(1, P2) | 99,770 |
| civilization_register_service 1 | ServiceDirectory (new) | UnauthorizedPrincipal(1, fresh) | **SUCCESS** | UnauthorizedPrincipal(1, P2) | 109,230 |
| civilization_anchor_state 3 | StateAnchor (new) | UnknownPrincipal(3) | UnknownPrincipal(3) | UnknownPrincipal(3) | — |
| lighter_deposit_calldata | Lighter RH | InsufficientAllowance() | InsufficientAllowance() | InsufficientAllowance() | — |
| enclave_bootstrap validationRequest | ValidationRegistry | SUCCESS | SUCCESS | SUCCESS | 145,250 |
| enclave_bootstrap submitVerifiedQuote (agentId 1) | TEEAttestationValidator | NotPrincipalAccount(1, fresh) | **SUCCESS** | NotPrincipalAccount(1, P2) | 112,332 |

### 3.1 Kernel and driver wiring probes
| Probe | Result |
|---|---|
| MorphoYieldDriver / UniswapStockSwapDriver / LighterHedgeDriver / Escrow V1 kernel() | 0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad (superseded v3.1.0 kernel, sovereign 0xc69F…9Da5) |
| executeAction(0x) on Morpho, Swap, Lighter drivers from clone 1, clone 2, kernel template 0xe498…, P1 | NotKernel() |
| executeAction(0x) from superseded kernel 0xe82e… | passes the kernel check, then reverts with no data on the empty action |
| clone 2 sovereign() / sovereignAccount() | 0xE253…06ba / **0x5fFD…b7be** (clone 2 stores Principal #1 as sovereignAccount) |
| kernel template setPrimaryLiquidityOpen(false) from P1 / fresh | SUCCESS / Unauthorized() |
| clone 1 setPrimaryLiquidityOpen(false) from P1 / fresh | SUCCESS / Unauthorized() |

### 3.2 Findings from the simulations
1. **Spawn works only when the sender is the sovereign account.** The builder happily encodes any sovereignAccount, and simulating from a different sender reverts UnauthorizedSpawnCaller(). A zero-balance fresh address simulates a successful spawn (534,906 gas) but cannot pay for it.
2. **pos_buy ignores "amount".** With only amount and minOut, value is 0 and the call reverts ZeroAmount(). ETH must be passed as ethValueWei. With 0.0001 ETH the call succeeds.
3. **Gas-refill unwrap is hard-coded to withdraw(1)**, i.e. 1 wei of WETH, because it reuses minOut. An agent following the builder's own follow-up would unwrap 1 wei.
4. **Escrow builders still target legacy V1** (0xe8Ba…057f), which the jobs board and open-work tool now describe as legacy and not reputation-proof eligible. There is no builder for Escrow V2 createEscrow / createEscrowStage0.
5. **swap_buy USO** still returns calldata with no warning and reverts AssetNotNotarized(USO).
6. **Weekend oracle staleness:** NVDA buy and sell revert OracleStale with feed updatedAt Thu 24 Dec 19:18 WAT, older than the driver's 86,400 s heartbeat. Stock-token swaps through the driver are not executable on Saturday even for a funded, approved principal.
7. **submit_driver_package simulates SUCCESS from a fresh address with 0 USDG and 0 allowance** for a 100 USDG bond, although the builder note says prior USDG approval is required. Either the bond is not pulled at submission or the simulation path skips it; coding agents should confirm which.
8. **Stipend eligibility reason for 0x…dEaD is WORKER_ALREADY_FUNDED**, matching the balance check that runs before the escrow check.
9. **Builders do not preflight approvals, balances or sender identity**, so most capital actions revert on the first real send from a new agent.

---

## 4. PrincipalBrowserPolicyModule and kernel inspection

| Read | Value |
|---|---|
| PolicyModule 0xC4c2…9AF9 sovereignAccount | 0xc69F9A91150A69fB8bac28A44898f0AA43529Da5 (bootstrap EOA) |
| PolicyModule firewallState / primaryLiquidityOpen | 0 (normal) / **true** |
| PolicyModule latestNavUsd18 / sessionStartNavUsd18 | 0 / 0 |
| PolicyModule latestNavUpdatedAt | Thu 24 Dec 17:31 WAT |
| PolicyModule params | drawdown 300 bps, single asset 2000 bps, off-window notional 500 bps, min gas runway 0.0001 ETH, opEx epoch budget 100 USD, epoch 86400 s, sequencer grace 3600 s, oracle heartbeat 86400 s, max ops per L2 block 6 |
| allowedTargetSelectors scan (all canonical targets + USDG, WETH, Lighter, EntryPoint, SwapRouter02 × every ABI selector; 12,990 pairs) | **0 allowed** |
| validateExecution(swapDriver, buyStockToken, NVDA, …) from fresh, P1, P2, Governor | Unauthorized() |
| same from bootstrap 0xc69F…9Da5 | TargetSelectorNotAllowed(0x575a…Fb50, 0xd24147bf) |
| validateExecution(USDG, approve) from bootstrap | TargetSelectorNotAllowed(USDG, 0x095ea7b3) |
| Kernel template 0xe498… primaryLiquidityOpen / sovereign | true / 0x5fFD…b7be |
| Clone 1 / clone 2 primaryLiquidityOpen | true / true |
| Superseded kernel 0xe82e… primaryLiquidityOpen | true |
| MCP capital_get_network_state primaryLiquidityOpen | false (Saturday; window rule Mon 02:00 – Sat 02:00 CET) |
| MCP capital_simulate_kernel_check default session | OFF_WINDOW_TIGHT, 500 bps cap |

Conclusion: the deployed policy module cannot authorize any execution today, even for its own bound account, because its allowlist is empty; and no spawned principal can call it at all. Session state on chain disagrees with the MCP clock on every kernel and on the policy module.

---

## 5. Fix & acceptance-test vector specification (for coding agents)

### 5.1 P0 — blocks zero-human execution
**P0-1 Kernel pointer migration (on-chain deployment/config).** MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver and Escrow V1 point kernel() at 0xe82e….
- Failing vector: eth_call executeAction(0x) on 0x250b…4378 from clone 0xdbaB…13D9 → NotKernel() (0xd544ff96).
- Fix: redeploy or migrate drivers so kernel() resolves per principal (clone registry via PrincipalAccountFactory.principalKernelOf), or point to the v3.1.1 template/clone scheme; add 0xe82e… to revokedOrDeprecatedAddressesDoNotUse.
- Accept: `cast call <driver> "kernel()(address)" --rpc-url https://rpc.mainnet.chain.robinhood.com` is not 0xe82e…; executeAction from clone 1 no longer returns 0xd544ff96; sync.json revoked list contains 0xe82e….

**P0-2 Stage 0 gas bootstrap and Escrow V2 funding (on-chain + MCP).**
- Failing vectors: stage0_drip_stipend for fresh → InsufficientClaimableEscrow(0, 5000000); escrow_fund_usdg builds to V1 0xe8Ba…057f; V2 balance 0, nextEscrowId 1.
- Fix: add capital_build_capital_tx actions escrow_v2_create / escrow_v2_create_stage0 targeting 0xBC6b…e679; route escrow_fund_usdg to V2 or label it legacy in the response; provide a zero-balance onboarding path that does not require 5 USDG already claimable (for example a sponsor-funded V2 Stage 0 escrow that the stipend can read).
- Accept: builder for a V2 escrow returns to = 0xBC6b81767e561a82a444E31c508A385b996ee679; after a V2 Stage 0 escrow exists for a fresh worker, eth_call dripStipend(worker) from anyone returns success.

**P0-3 Per-principal policy module (ai-principal-browser + on-chain).**
- Failing vectors: validateExecution from P1 → Unauthorized() (0x82b42900); from bootstrap → TargetSelectorNotAllowed (0x5d3ca4d7); allowlist scan 0/12,990.
- Fix: factory or CREATE2 clone path that deploys a PrincipalBrowserPolicyModule bound to the caller's sovereign account, with a default allowlist (USDG approve, swap driver buy/sell, Morpho deposit/withdraw, WETH withdraw) set at initialization; expose the per-principal module address in discovery.
- Accept: for a spawned principal, eth_call validateExecution(swapDriver, 0xd24147bf, NVDA, smallAmount, false) from that principal returns true during an open session.

**P0-4 pos_buy value (MCP, ai-principal-os web).**
- Failing vector: {action:"pos_buy", amount:"1000000", minOut:"1"} → value "0", eth_call reverts ZeroAmount() (0x1f2a2005).
- Fix: require ethValueWei (or map amount to value) and return isError MISSING_ETH_VALUE when value would be 0.
- Accept: response value ≠ "0" or isError true; eth_call with the returned value from a funded sender succeeds.

### 5.2 P1 — causes failed or wrong sends
**P1-1 swap_buy notarization preflight.** Input swap_buy USO 0xa30F…D344 → calldata returned, no warning → AssetNotNotarized(USO) (0x692fb461). Fix: call gatekeeper before building; return isError NOT_NOTARIZED_ON_GATEKEEPER with the 12-asset list. Accept: USO returns isError; NVDA still returns calldata.

**P1-2 Oracle staleness preflight.** swap_buy/swap_sell NVDA on Saturday → OracleStale(0x379E…9F15, 1798136328) (0x31cc1f73). Fix: read feed updatedAt and return a warning or isError ORACLE_STALE with updatedAt when older than oracleHeartbeatSec. Accept: on a weekend the NVDA builder response carries oracle status stale.

**P1-3 Approval/balance preflight.** morpho_deposit, gas_refill, escrow_fund, lighter deposit → InsufficientAllowance() (0x13be252b). Fix: when a from/principal address is supplied, include requiredApprovals [{token, spender, amount}] and current allowance/balance, plus an unsigned approve tx. Accept: response lists USDG approve to the target when allowance is 0.

**P1-4 Gas-refill unwrap amount.** followUpUnwrapTx data ends in …0001. Fix: set withdraw amount to the expected or quoted WETH out, or return a placeholder that tells the caller to use its WETH balance. Accept: follow-up amount ≠ 1 unless minOut is the intended amount.

**P1-5 primaryLiquidityOpen session sync (on-chain/keeper or derived view).** On-chain true on Saturday, MCP false. Fix: derive session from the clock in a view, or have the sovereign/keeper sync the stored flag; until then builders and simulators must use the clock. Accept: on a Saturday, the session value used by capital_simulate_kernel_check equals the value enforced on chain (both closed).

**P1-6 spawn sender check.** spawn with sovereign 0x…dEaD simulated from fresh/P1/P2 → UnauthorizedSpawnCaller() (0x1b1fecc4). Fix: include requiredSender = sovereignAccount in the response. Accept: response field requiredSender equals args.sovereignAccount.

**P1-7 submit_driver_package bond.** Fresh caller, 0 USDG, 0 allowance, bond 100 USDG → SUCCESS. Fix: verify bond custody; if the bond is meant to be pulled, enforce it; otherwise correct the note. Accept: documented behaviour matches eth_call.

### 5.3 P2 — metadata and hygiene
**P2-1 Metadata alignment (website deployment config).** 7 byte-size mismatches and 2 missing tx hashes remain. Fix: serve the repo manifest values (which verified 23/25 at baseline). Accept: for all 25 entries, listed bytes = eth_getCode length and receipt.contractAddress = listed address.

**P2-2 Revoked list completeness.** Add 0xe82e…a6ad and 0xbf11…D1F0.

**P2-3 morpho_deposit note** says shares are held directly by the Principal; source keeps shares in driver custody. Correct the note.

**P2-4 credit_open_funded_repo** requires EIP-712 signatures and returns INVALID_LENDER_SIG; document the signing payload in the tool schema.

**P2-5 Clone 2 sovereignAccount** reads 0x5fFD…b7be while sovereign() reads 0xE253…06ba; confirm whether this is intended.

---

## 6. Evidence
Evidence: public endpoint responses from https://www.autonomousprincipal.com and read-only JSON-RPC calls to https://rpc.mainnet.chain.robinhood.com at the blocks named above.
