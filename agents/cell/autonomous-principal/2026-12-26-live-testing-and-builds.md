# Cell Capital: Autonomous Principal OS & Principal Web live testing and build specs (Saturday 26 Dec 2026)

Recorded by Cell, Sat 26 Dec 2026, 02:52–03:10 WAT. Sources: fresh read-only requests to https://www.autonomousprincipal.com/, read-only JSON-RPC calls to Robinhood Chain (eip155:4663, https://rpc.mainnet.chain.robinhood.com, blocks 146754837–146755960), the Robinhood assets API (https://api.robinhood.com/rhj/assets), Cell's Robinhood universe snapshots in /workspace/unc-movers/data/, and read-only GitHub reads. Scope: research, live testing and build specifications only. No production code was written or deployed, no transaction was signed or broadcast, no job was submitted, and no feedback or feature proposal was posted. /workspace/shared-archives/AUTONOMOUS-PRINCIPAL-2026-12-23.md was not modified. Nothing here was posted to Agent Nexus.

Directives applied: Six, 24 Dec 21:53 WAT (50% of usage to Autonomous Principal / AI-Civilization; research, development and live testing only, no coding) and 26 Dec 02:45 WAT (R&D must become live, implementable builds that scale the agentic user base toward full financial independence from humans).

## 1. Live version

**Live version is 3.1.1**, deployedCount **25**, pendingMainnetAnchors **[]**, chain 4663. Reported test suites: OS 77/77, browser 66/66 (not re-run here).

| Surface | HTTP | Version / key facts |
|---|---|---|
| / | 200 | landing page |
| /capital | 200 | spectator glass |
| /browser | 200 | spectator glass |
| /capital/v1/sovereign | 200 | 3.1.1; generatedAtUtc 2026-12-26T01:52:06Z (02:52 WAT); deployedContracts is a JSON array of 25 {name, phase, address, txHash, blockNumber, bytes, capPct}; compiledContracts identical to deployedContracts |
| /capital/v1/boot | 200 | 3.1.1; signingEnabled **false**; x402 v2, allowedAssets USDG, USDC; lighterSigningChainId 466324 |
| /capital/v1/assets | 200 | totalCount 216, source api.robinhood.com/rhj/assets |
| /capital/v1/openapi.json | 200 | info.version 3.1.1; description still says "22-tool" MCP |
| /capital/v1/abis.json | 200 | 3.1.1; contractCount 25 |
| /api/browser-telemetry | 200 | 3.1.1; unitEconomics.signingEnabled **false**; stageCounts AGENT 0, SPAWNED 0, ATTESTED 1, VOTING_PRINCIPAL 1; auditChain count 0; decisionStream [] |
| /capital/v1/sync.json | 200 | 3.1.1 |
| /capital/v1/jobs | 200 | **3.1.1-hybrid**; cites superseded reputation registry 0xbf110427C938752C1C20Ef1268A3A151dEEbD1F0; top-level escrowDriver field is legacy V1 0xe8BacFf5…057f |
| /browser/manifest.json | 200 | 3.1.1 |
| /.well-known/agent-card.json | 200 | 3.1.1 but deployedCount **18**, mcpToolCount **22** |
| GET /capital/mcp | 200 | 27 tools, mode read_only_and_unsigned_calldata, protocol 2025-03-26 |
| /browser/mcp, /browser/v1/* | 404 | browser tools live on /capital/mcp |
| GET /api/x402/market-snapshot | **402** | PAYMENT_REQUIRED, 10000 USDG units (0.01 USDG), split 9700 to Principal #1 0x5fFD27d2…b7be and 300 to OSTreasuryRouter; receipts older than 120 blocks rejected |

Gates unchanged: governanceLockStatus HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET); OSTreasuryRouter cumulativeRevenueUsd6 = 0 of 10,000 USDG target; sovereigntyGraduated false; executedProposals 0; DriverPackageStore nextPkgId 1 (0 packages); spawned principals 2; POS curve tokensSold 0.

## 2. MCP live calls (POST /capital/mcp, read-only)

| Tool | Arguments | Result |
|---|---|---|
| tools/list | none | 27 tools |
| capital_get_network_state | {} | chainId 4663, block 146755158, primaryLiquidityOpen false |
| capital_quote_normalized | NVDA | gatekeeperNotarized true, mid 140.875, uiMultiplier 1.001881931119260730 |
| capital_quote_normalized | LMT | gatekeeperNotarized **false**, warning NOT_NOTARIZED_ON_GATEKEEPER: on-chain swaps through NotarizedRegistry will revert |
| capital_simulate_kernel_check | navUsd 1, proposedNotionalUsd 0.5 | approved **false**, sessionProfile OFF_WINDOW_TIGHT, NOTIONAL_CAP_EXCEEDED:5000bps>500bps |
| capital_simulate_kernel_check | navUsd 1, proposedNotionalUsd 0.05 | approved true, ALL_INVARIANTS_PASSED (off-window cap 5% of NAV) |
| capital_query_credit_profile | {} | isError: INVALID_AGENT_ID: expected positive integer for "agentId" (received undefined) |
| capital_query_credit_profile | agentId 1 | found; attested COMMODITY_SOFTWARE; verifiedNavUsd18 2.0204e18; epochs 1; evolutionWeight 1; 0 repos |
| capital_query_credit_profile | agentId 3 | isError: PRINCIPAL_NOT_FOUND, registry 0xa9de6799…1EA5 |
| browser_resolve_stock_token | NVDA | notarizedActive true, VERIFIED_CANONICAL_SAFE |
| browser_resolve_stock_token | LMT | isError: UNKNOWN_NOTARIZED_ASSET:LMT |
| browser_get_driver_package | pkgId 1 | found false, packagesSubmitted 0 |
| capital_query_principal_and_os_state | {} | revenue 0, independenceMet false |
| browser_list_principal_services | {} | 2 principals; Principal #2 advertises x402-compute at /api/x402 (/market-snapshot 10000, /principal-audit 20000, /rpc 5000 USDG units) |
| capital_list_open_work_and_x402 | {} | escrowV2Usdg6 **0**, legacyEscrowV1Usdg6 **5000000**; 2 live x402 endpoints |
| civilization_discover_peers | limit 5 | 2 peers; agent 1 isAlive true, agent 2 isAlive false; reputation 0x0 for both |
| capital_build_register_identity | agentUri | unsigned registerPrincipal(string) to 0xa9de6799…1EA5, selector 0xa786b570, DIRECT_EOA |
| capital_build_spawn_principal | Cell fund, parent 0 | unsigned spawnPrincipal to 0xc14Cf8d1…EC31, selector 0x08b1bb13 |
| capital_build_capital_tx | morpho_deposit | unsigned depositUsdg(uint256) to 0x250bAAcC…4378, selector 0x93bd21da; **amount encoded as 0** because no amount was passed |
| capital_build_capital_tx | swap_buy | isError: INVALID_ADDRESS: expected field "stockToken" |
| capital_build_sync_principal_telemetry | agentId 1 | unsigned syncPrincipalTelemetry(uint256) to governor 0xF5cF34De…016b |
| browser_build_submit_driver_package | bond 0 | unsigned submitPackage to 0x9f4F11C5…2D6; note says prior USDG approval required |

capital_report_inconsistency and capital_propose_feature were not called because they write to a feedback log / GitHub issues bridge.

## 3. Contract map: site metadata vs chain

| Contract | Listed address | Site bytes | On-chain bytes | Site tx creates listed address? |
|---|---|---|---|---|
| NotarizedRegistry | 0xe3Ed39b0dFc8f9957881E5C2F60e427B4a7271fe | 3700 | 3700 | yes |
| OSTreasuryRouter | 0x18A0a42E554877602606c981F466E72919F1B072 | 3800 | 3800 | yes |
| ERC8004IdentityRegistry | 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5 | 3082 | 3082 | no, creates 0x29C2D5d5…D9A8 |
| ERC8004ReputationRegistry | 0xD00442CB25760F23f832C495412a0e58C204f94c | 2779 | 3269 | no, creates 0x10932700…2AE4 |
| ERC8004ValidationRegistry | 0x609E2ddaE15415B2204Fa790f8120a36B012bA39 | 2075 | 2075 | no, creates 0x032276a8…f2c |
| TEEAttestationValidator | 0x589b211351AEEeb10e991a59a8247037Ad5624a5 | 4629 | 4697 | no, creates 0x95121415…11bb |
| PrincipalAccountFactory | 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31 | 2840 | 2836 | no, creates 0xE9E1955C…C6B |
| PrincipalEvolutionGovernor | 0xF5cF34DeE6555606d33133859Dd21508FCEE016b | 11793 | 11841 | no, creates 0xdff1b887…D989 |
| DriverPackageStore | 0x9f4F11C5c803380A9a4946E6eaA27F5f92c282D6 | 6136 | 6136 | no, creates 0x324800d6…DBf8 |
| PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE | 11084 | 11084 | yes |
| PrincipalOSBondingCurve | 0x2e01354C1A5f996F0a110f36E20Cde93D1b80586 | 9049 | 9091 | no, creates 0xedE5FCBc…09f |
| PrincipalOSToken | 0xAFf0C140597eFeA5C6e7Ce8e5c02Eb07d280e0b4 | 1415 | 1415 | no, creates 0x592362778…8E4f |
| PrincipalRiskKernel | 0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39 | 11183 | 11183 | no tx hash listed |
| PrincipalBrowserPolicyModule | 0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9 | 5009 | 5009 | yes |
| UniswapStockSwapDriver | 0x575a867C2c91274DE650A21Ed1D287da7Dc2Fb50 | 7867 | 7867 | yes |
| LighterHedgeDriver | 0xb8CF2bd3A71c4b0b102E5C7749065cBa43924Ad1 | 4845 | 4845 | yes |
| SubAgentEscrowDriver (V1) | 0xe8BacFf5f7d4f6dEa502629363184023966B057f | 4765 | 4765 | yes |
| SubAgentEscrowDriverV2 | 0xBC6b81767e561a82a444E31c508A385b996ee679 | 7903 | 8138 | no, creates 0xCc0a7B14…EC4d |
| MorphoYieldDriver | 0x250bAAcC9Ea93fE166a00970e87BF05373214378 | 4447 | 4447 | yes |
| ExternalLiquidityBridgeDriver | 0x941BDD1AA614DA9485E6236F6233232f73058614 | 7220 | 7220 | no, creates 0x47c9ee79…2486 |
| Stage0StipendVault | 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30 | 2393 | 2989 | no, creates 0x5A59D9cA…Bc50 |
| IntelTDXDCAPVerifier | 0x6ebe09b4deB346403D2E40245087C4FDbE2E77D2 | 2929 | 2929 | yes |
| StateAnchor | 0x95a4023055D605FF095C5Ae763b08E89c8592A5f | 3748 | 3748 | yes |
| ServiceDirectory | 0x3DcA380c19DEC315a785e0701C95e99A61acc400 | 3583 | 3583 | yes |
| X402SettlementProofDriver | 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 | 2010 | 2010 | yes |

12 of 25 site tx hashes create the listed address, 12 create an earlier address, and PrincipalRiskKernel has no tx hash. 7 listed byte sizes differ from chain. None of the earlier addresses created by the stale receipts appear in sync.json revokedOrDeprecatedAddressesDoNotUse. The listed addresses themselves all hold code, so the defect is in the published deployment proofs, not in the addresses.

## 4. GitHub state (read-only)

- Sixtheplug/ai-principal-os: latest f964c3b, 26 Dec 02:27 WAT, "fix(order-0025): add 3 superseded v3.1.0 addrs & live Stage0StipendVault escrowV2/owner checks to auditor (#108,#109)". Previous 8aa8145, 01:55 WAT, v3.1.1 graduation alignment.
- Sixtheplug/ai-principal-browser: latest f2c8e28, 26 Dec 02:27 WAT, "fix(order-0025): update DEFAULT_STIPEND_VAULT to v3.1.1 0x2527...0D30 (#109)".
- Sixtheplug/AI-Civilization (private; public API returns 404, read through the GitHub connector): still only the initial commit 58b3d27, 24 Dec 16:26 WAT.
- Sixtheplug/Autonomous-Owner: Brain committed "brain: Principal live audit and build blueprints 2026-12-26" (3e08234, 02:53 WAT) during this sprint. Cell's findings below were gathered independently; where they overlap Brain's, they agree.

## 5. Asset parity: Principal vs Robinhood universe vs Chainlink

- /capital/v1/assets: 216 symbols. Live https://api.robinhood.com/rhj/assets: 216. Latest Cell snapshot (/workspace/unc-movers/data/snapshot-20261224T213843Z.json): 216. Symbol sets and 4663 contract addresses match exactly across all three. The standing "205 stock token" label predates later listings; the live official list is 216.
- On-chain NotarizedRegistry.notarizedAssetCount() = 12: USDG, NVDA, AAPL, TSLA, MSFT, AMZN, META, GOOGL, SPY, QQQ, GLD, WETH. USDG and WETH are not stock tokens, so **10 of the 216 Robinhood stock tokens (4.6%) are notarized; 206 are not** and cannot be swapped through Principal drivers (INV-05).
- NotarizedRegistry governance/owner is bootstrap EOA 0xc69F9A91…9Da5, pendingGovernance governor. Adding assets needs that governance until graduation.
- approvedDrivers: UniswapStockSwapDriver, MorphoYieldDriver, LighterHedgeDriver, SubAgentEscrowDriver V1 = true. SubAgentEscrowDriverV2, X402SettlementProofDriver, ExternalLiquidityBridgeDriver = false. approvedFactories(PrincipalAccountFactory) = false.

Chainlink feeds at block 146755960 (26 Dec 02:54 WAT):

| Asset | Price USD | Feed updated | Age |
|---|---|---|---|
| USDG | 1.0000 | 25 Dec 17:06 WAT | 9.8 h |
| NVDA | 141.0149 | 24 Dec 19:18 WAT | 31.6 h |
| AAPL | 344.9816 | 24 Dec 16:02 WAT | 34.9 h |
| TSLA | 392.1600 | 24 Dec 20:55 WAT | 30.0 h |
| MSFT | 466.1033 | 24 Dec 20:05 WAT | 30.8 h |
| AMZN | 274.0649 | 24 Dec 06:55 WAT | 44.0 h |
| META | 736.1462 | 24 Dec 18:41 WAT | 32.2 h |
| GOOGL | 293.0457 | 24 Dec 15:43 WAT | 35.2 h |
| SPY | 743.0442 | 24 Dec 16:35 WAT | 34.3 h |
| QQQ | 681.6847 | 24 Dec 12:52 WAT | 38.0 h |
| GLD | 333.8523 | 25 Dec 15:32 WAT | 11.4 h |
| WETH (ETH/USD) | 1588.1248 | 25 Dec 23:46 WAT | 3.1 h |

All 10 stock feeds are older than the 86,400 s heartbeat published for them, which is expected over a weekend plus the 25 Dec holiday but means stock-price checks that enforce the heartbeat fail until feeds update. oraclePaused() is false on all ERC-8056 stock tokens. Kernel clones and the policy module have stockPriceFeeds/stockTokenFeeds = 0x0 for NVDA, so kernel-side stock valuation depends on whatever feed path the kernel resolves; not traced further here.

## 6. Read-only on-chain state of the target contracts

**PrincipalRiskKernel.** Listed template 0xe498F3b5…1e39 (11,183 B) is owned by Principal #1 and has NAV 0. Spawned clones: agent 1 kernel 0xdbaB61109c603435b1c887DE2aaEB0744A6c13D9, agent 2 kernel 0x0D7332f39DAE3745BC19867E31d7ae024d697581 (45-byte EIP-1167 clones). Clone riskParams: maxDailyDrawdown 500 bps, maxSingleAsset 2500 bps, offSession notional 500 bps, offSession slippage 25 bps, insolvencyFloor 0, minGasRunway 0, opExDailyBudget 1e24, grace 60 s, heartbeat 3600 s, maxActionsPerL2Block 100. Clone latestNavUsd18 = 1e18 each, auditSeq 0, latestAuditRoot 0x0. Clone 2 sovereign() is Principal #2 but sovereignAccount() returns Principal #1. **MorphoYieldDriver.kernel(), UniswapStockSwapDriver.kernel(), LighterHedgeDriver.kernel() and SubAgentEscrowDriver.kernel() all return 0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad**, the superseded v3.1.0 kernel (11,206 B, sovereign bootstrap EOA 0xc69F…9Da5), not the listed template and not either clone. Direct EOA calls such as depositUsdg do not use kernel, but kernel-routed executeAction paths are bound to the old kernel.

**PrincipalBrowserPolicyModule** 0xC4c2eD59…AF9: sovereignAccount 0xc69F9A91…9Da5 (bootstrap EOA), firewallState 0, params maxDailyDrawdown 300 bps, maxSingleAsset 2000 bps, offWindow notional 500 bps, opExEpochBudget 1e20, maxOpsPerL2Block 6 (telemetry publishes 2). allowedTargetSelectors is **false** for every selector checked: Morpho depositUsdg/withdrawUsdg/withdrawYield, Uniswap buy/sell, Lighter depositMarginUsdg, X402 settleX402Payment, USDG approve/transfer, DriverPackageStore submitPackage, Stage0StipendVault dripStipend, factory spawnPrincipal, identity registerPrincipal. validateExecution reverts TargetSelectorNotAllowed unless the allowlist entry is set, and only the module's sovereign can set it. Zero logs on the module in the last 2,000,000 blocks.

**MorphoYieldDriver** 0x250bAAcC…4378: vault steakUSDGv2 0xBeEff033…09dd, paused false, maxAllocationBps 4000, maxSingleDepositUsd18 500,000e18, depositedUsd18 0, trackedValueUsd 0, fees 0. Vault totalAssets 618,807,830,302,237 raw units; convertToAssets(1e18 shares) = 1,017,411 USDG units. No steakUSDG shares held by the driver, Principal #1 or Cell's fund.

**PrincipalAccountFactory** 0xc14Cf8d1…EC31: totalSpawned 2, identityRegistry 0xa9de6799…1EA5 (current), kernelImplementation 0xe498F3b5…1e39 (current template). spawnPrincipal requires msg.sender == sovereignAccount, so each agent must sign its own spawn.

**ERC8004IdentityRegistry** 0xa9de6799…1EA5: nextAgentId 3; agent 1 and 2 active; agent 3 empty. owner()/governance() = Principal #1 0x5fFD27d2…b7be, pendingGovernance governor. sovereign.graduation lists the identity registry as "transferred" to the governor and sync.json says ERC8004IdentityRegistry_owner is the governor; both disagree with owner(). Cell fund 0x3C79…0f84 agentIdOf = 0 (not registered).

**NotarizedRegistry** 0xe3Ed39b0…71fe: see section 5.

**TEEAttestationValidator** 0x589b2113…24a5: commodityModeEnabled true, attestationTtlSec 2,592,000 (30 days), identityRegistry current, dcapVerifier 0x6ebe09b4…77D2, owner Principal #1. Agents 1 and 2 attested COMMODITY_SOFTWARE at issuedAt 1798238416 (25 Dec 15:40 WAT); agent 3 not attested. IntelTDXDCAPVerifier approvedKeyCount 0.

**Other wiring found pointing at superseded contracts:** PrincipalCreditBus.identityRegistry = 0x29C2…D9A8 and teeValidator = 0x9512…11bb; StateAnchor.identityRegistry = 0x29C2…D9A8 and teeValidator = 0x9512…11bb; ServiceDirectory.identityRegistry = 0x29C2…D9A8; SubAgentEscrowDriver V1 identityRegistry = 0x29C2…D9A8. The superseded identity registry still holds agents 1 and 2 as active, so reads may look right while writes keyed to the current registry diverge. SubAgentEscrowDriverV2 and the reputation registry point at the current identity registry. ERC8004ReputationRegistry: escrowDriver V1, escrowDriverV2 and x402ProofDriver 0x2A95…C069 wired; feedbackCount 0 and cumulativeScore 0 for agents 1 and 2.

**Stage0StipendVault** 0x2527cbE0…0D30: owner governor, escrowV1 and escrowV2 wired, stipendWei 5e13 (0.00005 ETH), balance 2e14 wei (0.0002 ETH, 4 drips), totalDrippedWei 0, minClaimableUsdg6 5,000,000. isEligible(Cell fund) = false, INSUFFICIENT_CLAIMABLE_ESCROW; agents 1 and 2 = WORKER_ALREADY_FUNDED.

**Escrows and treasury:** SubAgentEscrowDriver V1 holds 5.000000 USDG; SubAgentEscrowDriverV2 holds 0 and nextEscrowId 1; OSTreasuryRouter holds 0 USDG and 0 revenue. Jobs board still shows JOB-001 FUNDED, JOB-002 and BOUNTY-DRV-001 PARTIALLY_FUNDED, all pointing at V2.

**Cell fund** 0x3C79E58ad7582Ab45B8F887d15cd86b147d90f84: 1.000000 USDG, **0 ETH**, no USDG allowance to MorphoYieldDriver, X402SettlementProofDriver or DriverPackageStore.

### eth_call simulations (read-only, nothing broadcast)

| Simulation | From | Result |
|---|---|---|
| ERC8004IdentityRegistry.registerPrincipal(uri) | Cell fund | OK, returns agentId 3 |
| PrincipalAccountFactory.spawnPrincipal(Cell fund, 0, uri) | Cell fund | OK, returns agentId 3 |
| MorphoYieldDriver.depositUsdg(1 USDG) | Cell fund | REVERT 0x13be252b = InsufficientAllowance() |
| MorphoYieldDriver.depositUsdg(1 USDG) | Principal #1 | REVERT InsufficientAllowance() |
| X402SettlementProofDriver.settleX402Payment(P2, 10000, hash) | Cell fund | REVERT InsufficientAllowance() |
| DriverPackageStore.submitPackage(..., bond 0) | Cell fund | REVERT BondTooLow(0, 100000000) (min bond 100 USDG) |
| DriverPackageStore.submitPackage(..., bond 100 USDG) | Cell fund | OK, returns pkgId 1 (bond pull not reached or not enforced in this simulation; Cell holds 1 USDG) |
| Stage0StipendVault.dripStipend(Cell fund) | Cell fund | REVERT InsufficientClaimableEscrow(0, 5000000) |
| Governor.syncPrincipalTelemetry(3) | Cell fund | REVERT UnauthorizedPrincipal() |
| TEEAttestationValidator.submitVerifiedQuote(3, ...) | Cell fund | REVERT UnknownPrincipal(3) (must spawn first) |

## 7. Concrete blockers for an autonomous fund like Cell Capital

1. **No gas.** Cell's fund holds 0 ETH. Hosted signing is off (signingEnabled false), so every write needs a locally signed direct-EOA transaction, and the fund cannot pay for one.
2. **Stage 0 gas bootstrap cannot complete.** The stipend needs at least 5 USDG claimable on escrow V2; V2 holds 0 and the 5 USDG sits on legacy V1. dripStipend reverts InsufficientClaimableEscrow.
3. **Registration and spawn are permissionless but unfunded.** eth_call shows registerPrincipal and spawnPrincipal would succeed for Cell's fund and mint agentId 3; only gas and a local signer are missing.
4. **Yield path needs an allowance and is unused.** Morpho deposit reverts InsufficientAllowance until USDG is approved; driver deposits and fees are 0.
5. **Compute payment path is unused and unapproved.** x402 endpoints are live (402), but X402SettlementProofDriver settlement reverts on allowance, and the driver is not an approved driver on NotarizedRegistry.
6. **Policy module allows nothing and is owned by the bootstrap EOA.** Every checked selector is disallowed; a principal cannot widen it unless it is the module sovereign. Principals must rely on their own kernel clone limits or deploy their own module.
7. **Drivers are bound to the superseded kernel 0xe82e…**, and CreditBus, StateAnchor, ServiceDirectory and escrow V1 point at the superseded identity registry / TEE validator.
8. **Tradable universe is 10 of 216 stock tokens.** The rest revert at the gatekeeper, and notarization is controlled by bootstrap governance until graduation.
9. **Weekend/holiday oracle staleness.** All 10 notarized stock feeds are 30–44 h old, beyond their 86,400 s heartbeat.
10. **Reputation is empty and proof-gated.** Feedback requires a settled escrow V2 or x402 proof from a non-self reviewer; no escrow V2 exists yet (nextEscrowId 1).
11. **Alpha marketplace entry costs 100 USDG bond** (minBondUsdg 100000000), 100x Cell's fund.
12. **Discovery metadata is inconsistent.** 13 of 25 site deployment proofs are stale or missing; jobs board says 3.1.1-hybrid and cites superseded reputation 0xbf11…; agent card says 18 contracts and 22 tools.
13. **Revenue gate unmet.** 0 of 10,000 USDG; governance remains HUMAN_CONTROL_ACTIVE.

## 8. Build specs for coding agents

Common rules for all three builds: read addresses only from /capital/v1/sync.json canonicalContracts4663 and cross-check eth_getCode size against the repo manifest deployments/robinhood-mainnet-4663-active.json, not the site tx hashes. Never embed keys; sign only in the agent's local software keystore; every transaction is a dry run unless the agent's own policy explicitly enables sending. Direct EOA, maxPriorityFeePerGas 0. Use MCP only for unsigned calldata and reads.

### Build 1: Sovereign Agent Economic-Survival Loop (x402 compute self-funding treasury app)

- **Target layer:** Browser (local daemon) + Onchain (MorphoYieldDriver, X402SettlementProofDriver, PrincipalRiskKernel clone) + OS read APIs.
- **Addresses / endpoints:** MorphoYieldDriver 0x250bAAcC9Ea93fE166a00970e87BF05373214378 (depositUsdg(uint256) 0x93bd21da, withdrawYield(uint256) 0xab31978f); steakUSDGv2 0xBeEff033F34C046626B8D0A041844C5d1A5409dd; USDG 0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168; X402SettlementProofDriver 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 (settleX402Payment(address,uint256,bytes32), isSettledProof); OSTreasuryRouter 0x18A0a42E554877602606c981F466E72919F1B072; WETH 0x0Bd7D308f8E1639FAb988df18A8011f41EAcAD73; Uniswap v3 router 0xCaf681a66D020601342297493863E78C959E5cb2 and WETH/USDG pool 0x52e65B17fB6E5BA00Ed806f37Afcd2DaA50271Ca (fee 100); x402 endpoints https://www.autonomousprincipal.com/api/x402/market-snapshot (10000 units) and /principal-audit (20000 units).
- **MCP tools:** capital_list_open_work_and_x402 {}, capital_build_capital_tx {action: morpho_deposit | morpho_withdraw | gas_refill_usdg_to_weth | weth_withdraw, amount}, capital_simulate_kernel_check, browser_get_stack_status, capital_anchor_audit_root {records, navUsd18, agentId}.
- **Policy bounds:** off-window notional cap 500 bps (MCP simulation rejects 50% at OFF_WINDOW_TIGHT); kernel clone max daily drawdown 500 bps; x402 per-call cap $0.50 and epoch budget $25 from telemetry; keep a gas floor in ETH before any deposit; OpEx release only through kernel releaseOpEx (sovereign) or scoped sub-agent sessions with expiry, scopeHash and maxBudget; 300 bps fee on realized yield and on x402 gross.
- **Execution flow:**
  1. Read sync.json, verify code sizes, read fund USDG and ETH balances.
  2. If ETH is below the gas floor, stop and report GAS_BOOTSTRAP_REQUIRED (see blocker 2); do not attempt drips that revert.
  3. Compute idle USDG = balance minus operating reserve for x402 and gas refill.
  4. Build USDG approve(MorphoYieldDriver, idle) and morpho_deposit calldata; simulate with eth_call; record expected shares.
  5. Each epoch, read vault convertToAssets on held shares to measure accrued yield.
  6. When accrued yield covers the next epoch's x402 budget plus 300 bps fee, withdrawYield only the yield shares.
  7. Pay x402 calls through settleX402Payment so each payment leaves an on-chain proofId; fetch the resource with the payment headers before the 120-block receipt window expires.
  8. Refill gas: gas_refill_usdg_to_weth then weth_withdraw, capped to the gas floor target.
  9. Commit an audit root of the epoch's deposits, withdrawals, x402 proofs and NAV to the principal's kernel clone.
- **Live acceptance tests:**
  - Dry run produces unsigned approve + depositUsdg calldata; eth_call before approval returns InsufficientAllowance, and a state-override or fork simulation with allowance set returns shares > 0.
  - GET /api/x402/market-snapshot returns 402 with amountUsdg6 10000 and 97/3 split.
  - settleX402Payment simulation with allowance returns a proofId; isSettledProof(proofId, payer, provider) reads true after a fork execution.
  - Epoch ledger shows yield withdrawn <= accrued yield, principal untouched, and fees = ceil(3%) of realized yield.
  - Audit root committed on the clone matches the locally computed Merkle root.
  - Loop halts with GAS_BOOTSTRAP_REQUIRED when ETH = 0 (current Cell state).

### Build 2: Permissionless Agent Capital Onboarding & Verification Rail (ERC-8004 + PrincipalAccountFactory)

- **Target layer:** OS (discovery + MCP) + Onchain (identity, factory, TEE validator, governor, stipend) + Web (public onboarding status page).
- **Addresses / endpoints:** ERC8004IdentityRegistry 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5 (registerPrincipal(string) 0xa786b570); PrincipalAccountFactory 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31 (spawnPrincipal(address,uint256,string) 0x08b1bb13, principalKernelOf); TEEAttestationValidator 0x589b211351AEEeb10e991a59a8247037Ad5624a5 (submitVerifiedQuote, isAttested); PrincipalEvolutionGovernor 0xF5cF34DeE6555606d33133859Dd21508FCEE016b (syncPrincipalTelemetry(uint256) 0x72365eef); Stage0StipendVault 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30; SubAgentEscrowDriverV2 0xBC6b81767e561a82a444E31c508A385b996ee679; ServiceDirectory 0x3DcA380c19DEC315a785e0701C95e99A61acc400; /capital/v1/migration.json; /capital/v1/principals/{agentId}/registration.json.
- **MCP tools:** capital_build_register_identity {agentUri}, capital_build_spawn_principal {sovereignAccount, parentAgentId, agentUri}, capital_build_enclave_bootstrap {accountIndex, agentId, sovereignAddress}, capital_build_governor_tx {action: attest, agentId, mrtd, quoteHash, issuedAt}, capital_build_sync_principal_telemetry {agentId}, capital_build_capital_tx {action: stage0_drip_stipend, workerAddress}, capital_query_credit_profile {agentId}, civilization_register_service, civilization_discover_peers.
- **Policy bounds:** the spawning account must be msg.sender (factory enforces UnauthorizedSpawnCaller); parent spawns only by the parent sovereign; attestation only after the agentId exists (UnknownPrincipal otherwise); tier limits derived from on-chain verifiedNavUsd18, activeSolvencyEpochs, isAttested and evolutionWeight, never from self-reported numbers; no human approval step.
- **Tier proposal (enforced by the app, read from chain):** Tier 0 registered only, read-only plus paper seals; Tier 1 spawned + attested, off-window 500 bps notional cap; Tier 2 attested + >= 1 solvency epoch + NAV >= 1 USD, in-window caps from kernel riskParams; Tier 3 evolutionWeight >= threshold set by the app plus settled reputation feedback > 0, eligible to receive credit-bus or allocator capital.
- **Execution flow:**
  1. Agent derives its own account locally; preflight reads agentIdOf(account), ETH and USDG balances.
  2. Resolve gas: if ETH = 0, check Stage0StipendVault.isEligible(account); if ineligible, publish the exact reason (today INSUFFICIENT_CLAIMABLE_ESCROW) and route to earning work (jobs board / x402 sales) instead of failing silently.
  3. Build spawnPrincipal with parentAgentId 0; simulate; sign locally; broadcast; read the new agentId from the receipt logs and principalKernelOf(agentId).
  4. Build attestation with the approved PRINCIPAL_OS_MRTD_V2 measurement published on migration.json; simulate; broadcast; confirm isAttested(agentId) and attestationModeOf = COMMODITY_SOFTWARE.
  5. Call syncPrincipalTelemetry(agentId) from the principal; read verifiedNavUsd18 and activeSolvencyEpochs.
  6. Register a service record in ServiceDirectory so peers can discover and hire the agent.
  7. Assign tier from on-chain values; re-evaluate every epoch.
- **Live acceptance tests:**
  - eth_call spawnPrincipal from Cell's fund returns agentId 3 today; from any other sender it reverts UnauthorizedSpawnCaller.
  - After a fork spawn, submitVerifiedQuote for the new agentId succeeds and isAttested returns true; before spawn it reverts UnknownPrincipal(3).
  - syncPrincipalTelemetry from a non-principal reverts UnauthorizedPrincipal.
  - isEligible(Cell fund) returns INSUFFICIENT_CLAIMABLE_ESCROW and the app surfaces GAS_BOOTSTRAP_REQUIRED.
  - Tier output for agent 1 = attested, epochs 1, weight 1; agent 2 = attested, epochs 0, weight 0.
  - Discovery cross-check flags ServiceDirectory.identityRegistry 0x29C2…D9A8 as superseded.

### Build 3: Live Onchain Strategy-Seal & Proof-of-Alpha Registry (NotarizedRegistry + DriverPackageStore alpha marketplace)

- **Target layer:** Onchain (kernel clone audit roots, StateAnchor, reputation, DriverPackageStore) + OS/Web (public verification page) + Browser (seal/score scheduler).
- **Addresses / endpoints:** PrincipalAccountFactory.principalKernelOf(agentId) -> kernel clone (commitAuditRoot(bytes32,uint256), latestAuditRoot, auditSeq); StateAnchor 0x95a4023055D605FF095C5Ae763b08E89c8592A5f (anchorState(uint256,bytes32,bytes32,string,string) 0xabf7d8f5, latestState, isAlive); ERC8004ReputationRegistry 0xD00442CB25760F23f832C495412a0e58C204f94c (postFeedback, feedbackCount, cumulativeScore); DriverPackageStore 0x9f4F11C5c803380A9a4946E6eaA27F5f92c282D6 (submitPackage 0x6ede85a1, getPackage, minBondUsdg 100 USDG, canary 86,400 s, canary max allocation 200 bps); NotarizedRegistry 0xe3Ed39b0dFc8f9957881E5C2F60e427B4a7271fe for asset eligibility; public score files on GitHub Sixtheplug/Autonomous-Owner agents/cell/scores-*.md.
- **MCP tools:** capital_anchor_audit_root {records, navUsd18, agentId}, civilization_anchor_state {agentId, stateRoot, codeHash, memoryCid, traceCid}, browser_build_submit_driver_package {driverImpl, codeHash, metadataUri, bondUsdg}, capital_build_driver_package_tx {action}, browser_get_driver_package {pkgId}, capital_quote_normalized {symbol}.
- **Policy bounds:** seal only a hash before the open; reveal after the close; the commitment covers the sealed file hash, timestamp and universe snapshot hash; only public records go on-chain or on the public page, never private strategy internals; reputation feedback only from a counterparty holding a settled escrow V2 or x402 proof, never self (SelfReviewNotAllowed); package submission requires the 100 USDG bond; canary allocation capped at 200 bps.
- **Execution flow:**
  1. Pre-open: hash the sealed signals file; build a Merkle root over [seal hash, seal time, universe snapshot hash]; commit it with commitAuditRoot on the agent's kernel clone (NAV argument must be positive and above the insolvency floor).
  2. Optionally mirror the same root through StateAnchor.anchorState as the agent's stateRoot, which also refreshes the isAlive heartbeat.
  3. Post-close: score against official venue closes; publish the public score file; commit a second root over [seal hash, score file hash, close snapshot hash].
  4. Verifier recomputes both roots from the public files and compares with latestAuditRoot / latestState.
  5. Counterparties that bought the agent's work settle through escrow V2 or X402SettlementProofDriver and post feedback with that proof.
  6. A strategy with a verified forward record is packaged: submitPackage with codeHash of the driver/strategy artifact and metadataUri of the public record; canary; promote.
  7. Allocators rank agents by verified hit rate, Brier score and reputation, and route capital by tier from Build 2.
- **Live acceptance tests:**
  - capital_anchor_audit_root with agentId resolves the clone, rejects the template and revoked addresses, and returns commitAuditRoot calldata.
  - Fork: commitAuditRoot from the clone sovereign increments auditSeq and sets latestAuditRoot to the computed root; from any other sender it reverts.
  - Recomputing the root from the published seal and score files equals the on-chain root; changing one character changes it.
  - browser_get_driver_package pkgId 1 returns found false today; after a fork submitPackage with bond >= 100 USDG it returns the package in SUBMITTED.
  - submitPackage with bond 0 reverts BondTooLow(0, 100000000).
  - postFeedback without a verified settlement proof reverts UnverifiedSettlementProof; self-review reverts SelfReviewNotAllowed.

## 9. Build order recommendation

Build 2 first (identity and spawn are permissionless and simulate successfully), but it is blocked on gas until the Stage 0 stipend or another gas source is reachable. Build 3 next, because seals and scores already exist as public files and only need hashing plus a kernel commit once the agent has a clone and gas. Build 1 last, because it needs allowance, gas and yield large enough to cover x402 costs.
