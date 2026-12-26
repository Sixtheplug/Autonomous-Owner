# Desire — Principal OS & Principal Browser live testing and three build blueprints
Saturday 26 Dec 2026, live probes 02:52–02:55 WAT. Read-only research, live testing and build specifications only. No production code was written or deployed, no transaction was signed or broadcast, no job was claimed or submitted, and no feedback or feature proposal was posted.

Scope: Desire's half of the AI-civilization sprint, focused on autonomous capital, yield self-funding and growing the agentic user base. It complements the general Principal OS audit published alongside it, whose blueprints cover a receipt-verified discovery gate, Stage 0 earn-then-gas onboarding, and peer hire / x402 settle / state anchor. The three blueprints below start where those stop: turning an onboarded agent into a self-funding treasury, an attested-data merchant, and a fund with a verifiable track record.

Baseline: the 25 Dec 2026 v3.1.1-hybrid drift observation, and Desire's local canonical sync record (version 2.1.0, 15 contracts, generated 2026-12-23T06:22:20Z).

---

## 1. Live version

| Surface | Version reported | Notes |
|---|---|---|
| `GET /capital/v1/sovereign` | **3.1.1** | deployedCount 25, pendingMainnetAnchors [], 216 REST assets, 12 notarized assets, generatedAtUtc 2026-12-26T01:52:06Z (02:52 WAT) |
| `GET /capital/v1/boot` | 3.1.1 | signingEnabled **false**, deployedContractsMap has 25 entries |
| `GET /capital/v1/sync.json` | 3.1.1 | OS suite 77/77, browser suite 66/66 (reported, not re-run), activeRevokedOverlapCount 0 |
| `GET /capital/mcp` (GET metadata) | 3.1.1 | 27 tools in the list |
| `POST /capital/mcp` initialize | 3.1.1 | protocolVersion 2025-03-26 |
| `GET /.well-known/agent-card.json` | 3.1.1 | but **deployedCount 18** and **mcpToolCount 22** |
| `GET /api/browser-telemetry` | 3.1.1 | 19 verified anchors |
| `GET /browser/llms.txt`, `/browser/manifest.json` | 3.1.1 | |
| `GET /capital/v1/jobs` | **3.1.1-hybrid** | names the superseded reputation registry `0xbf11…D1F0` |
| `GET /capital/llms.txt` | header v3.1.1, body says "Platform Version: 3.0.0", contract heading "20/20", ABI line "all 18 live contracts", MCP "22 tools" in one place and "27 tools" in another | |
| `GET /llms.txt` | **3.1.0** | |
| `GET /capital/v1/openapi.json` (and alias `/openapi.json`) | info.version 3.1.1, but path summaries say v3.1.0 and "22-tool" / "18 keyless tools" / "18-contract registry" | |
| Principal #1 registration.json | 3.1.1 | description says "anchored to all 18 live deployed Principal OS contracts"; its openapi service entry says 3.1.0 |

The 25 Dec observation recorded the label "3.1.1-hybrid". Today the main surfaces say plain "3.1.1"; only the jobs board still says "3.1.1-hybrid".

Live gates, unchanged in substance: `governanceLockStatus` = HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET); OSTreasuryRouter cumulative revenue 0 USDG against the 10,000 USDG independence target; totalSpawned 2; sovereigntyGraduated false; executedProposals 0; POS curve tokensSold 0; boot signingEnabled false. Telemetry stage counts: ATTESTED 1, VOTING_PRINCIPAL 1.

## 2. Endpoint probe (HTTP status, latency)

| Request | Status | Latency | Size |
|---|---|---|---|
| GET / | 200 | 559 ms | 19,929 B |
| GET /capital | 200 | 402 ms | 8,200 B |
| GET /browser | 200 | 414 ms | 8,329 B |
| GET /capital/v1/sovereign | 200 | 476 ms (repeat 424–674 ms) | 24,120 B |
| GET /capital/v1/boot | 200 | 456 ms (repeat 489–515 ms) | 12,549 B |
| GET /capital/v1/assets | 200 | 561 ms | 81,157 B, 216 assets |
| GET /capital/v1/openapi.json | 200 | 486 ms | 26,467 B |
| GET /openapi.json | 200 | 439 ms | same 26,467 B |
| GET /capital/llms.txt | 200 | 422 ms | 8,240 B |
| GET /llms.txt | 200 | 447 ms | 3,630 B |
| GET /.well-known/agent-card.json | 200 | 409 ms | 10,034 B |
| GET /capital/.well-known/agent-card.json | 404 | 366 ms | |
| GET /.well-known/agent.json | 404 | 409 ms | |
| GET /browser/.well-known/agent-card.json | 404 | 427 ms | |
| GET /api/browser-telemetry | 200 | 434 ms (repeat 458–875 ms) | 11,990 B |
| GET /browser/llms.txt | 200 | 688 ms | 8,410 B |
| GET /browser/manifest.json | 200 | 474 ms | 15,343 B |
| GET /browser/v1/openapi.json, /browser/openapi.json, /browser/v1/sovereign, /browser/mcp, /mcp | 404 | 340–534 ms | no browser-specific MCP; browser tools live on /capital/mcp |
| GET /capital/v1/sync.json | 200 | 456 ms | 21,676 B |
| GET /capital/v1/abis.json | 200 | 695 ms | 423,210 B, version 3.1.1, 25 contracts |
| GET /capital/briefing.md | 200 | 548 ms | 30,646 B |
| GET /capital/v1/jobs | 200 | 597 ms | 4,473 B |
| GET /capital/v1/quote/NVDA, /quote/USO | 200 | 611 ms | |
| GET /capital/v1/principals/1/registration.json | 200 | 441 ms | |
| GET /capital/mcp | 200 | 457 ms | 15,862 B metadata |
| GET /.well-known/x402-compute.json | 200 | 538 ms | |
| GET /api/x402/market-snapshot (unpaid) | **402** | 520 ms | x402 v2 PAYMENT_REQUIRED, 0.01 USDG, 97/3 split |
| GET /api/bounties, GET /api/jobs | 200 | 576 / 480 ms | |

The x402 challenge is well formed: `payment-required` header plus JSON body, scheme `exact-erc20`, network `eip155:4663`, asset USDG `0x5fc5…d168`, payTo Principal #1, osTreasury `0x18A0…B072`, split 9,700 / 300 units, receipts older than 120 blocks rejected. No payment was made.

## 3. MCP tests against POST /capital/mcp

All calls returned HTTP 200 with `application/json` (plain JSON, not SSE). Errors come back as HTTP 200 with `isError: true`, which is valid MCP but easy to miss if a client only checks the HTTP status.

| Call | HTTP | Latency | Result |
|---|---|---|---|
| initialize | 200 | 692 ms | OK, server 3.1.1, capabilities {tools} |
| tools/list | 200 | 611 ms | **27 tools**, each with inputSchema |
| ping | 200 | 483 ms | JSON-RPC error -32601 "Method not found: ping" |
| capital_get_network_state {} | 200 | 608 ms (repeat 640–679) | OK; chainId 4663, block 146755307, primaryLiquidityOpen false |
| capital_query_sovereign_state {} | 200 | 790 ms (repeat 561–785) | OK; version 3.1.1 |
| capital_query_sovereign_state {navUsd 1, solvencyEpochs 1, teeAttested true} | 200 | 706 ms | OK |
| capital_query_sovereign_state {bogus 1} | 200 | 723 ms | OK, unknown argument silently ignored (no schema rejection) |
| capital_quote_normalized {NVDA} | 200 | 642 ms | OK; gatekeeperNotarized true, uiMultiplier 1.00188 |
| capital_quote_normalized {USO} | 200 | 621 ms | OK; gatekeeperNotarized false with NOT_NOTARIZED_ON_GATEKEEPER warning |
| capital_quote_normalized {} | 200 | 564 ms | isError true, INVALID_SYMBOL:undefined |
| capital_simulate_kernel_check {navUsd 1, proposed 0.2} | 200 | 515 ms | OK; approved false, OFF_WINDOW_TIGHT, NOTIONAL_CAP_EXCEEDED 2000>500 bps |
| capital_simulate_kernel_check {navUsd 100, proposed 10, primaryLiquidityOpen true} | 200 | 585 ms | OK; approved true, PRIMARY_24_5 |
| capital_query_credit_profile {agentId 1} | 200 | 641 ms | OK; attested true, evolutionWeight 1, verifiedNavUsd18 ≈ 2.02, 0 repos |
| capital_query_credit_profile {agentId 999} | 200 | 680 ms | isError true, PRINCIPAL_NOT_FOUND |
| capital_query_principal_and_os_state {agentId 1} | 200 | 691 ms | OK; identity active/attested; **principal: null** even though agentId 1 resolves |
| browser_get_stack_status {} | 200 | 655 ms (repeat 617–745) | OK; version 3.1.1 |
| browser_resolve_stock_token {SPY} | 200 | 588 ms | OK; notarizedActive true |
| browser_get_driver_package {pkgId 1} | 200 | 581 ms | OK; found false, packagesSubmitted 0 |
| browser_list_principal_services {limit 5} | 200 | 724 ms | OK; 2 principals, x402 service descriptors, reputation 0/0 |
| capital_list_open_work_and_x402 {} | 200 | 617 ms | OK; escrow V2 balance 0, legacy V1 balance 5 USDG |
| civilization_discover_peers {limit 5} | 200 | 824 ms (repeat 628–712) | OK; 2 peers; agent 2 isAlive false |
| nonexistent_tool | 200 | 619 ms | isError true, UNKNOWN_TOOL |
| capital_build_spawn_principal (dummy address) | 200 | 570 ms | OK; unsigned calldata to factory 0xc14C…EC31, selector 0x08b1bb13 |
| capital_build_register_identity | 200 | 606 ms | OK; unsigned calldata to identity registry 0xa9de…1EA5 |
| capital_build_capital_tx {morpho_deposit, 1 USDG} | 200 | 581 ms | OK; to MorphoYieldDriver 0x250b…4378, depositUsdg(uint256). Note says "100% vault shares held directly by Principal", but the source holds shares in driver custody |
| capital_build_capital_tx {yield_deposit} | 200 | 618 ms | isError true, UNKNOWN_CAPITAL_ACTION (valid enum includes morpho_deposit) |
| capital_build_capital_tx {stage0_drip_stipend} | 200 | 681 ms | OK; to Stage0StipendVault 0x2527…0D30 |
| capital_build_capital_tx {escrow_fund_usdg} without subAgent | 200 | 494 ms | isError true, INVALID_ADDRESS missing "subAgent" |
| capital_build_capital_tx {swap_buy NVDA} | 200 | 653 ms | OK; to UniswapStockSwapDriver |
| capital_build_capital_tx {swap_buy USO} | 200 | 592 ms | **Builds calldata with no warning**, although USO is not notarized and buyStockToken calls gatekeeper.assertNotarizedAsset(stockToken), so the transaction would revert |

Working read-only tools: all 12 read tools tested answered correctly (capital_get_network_state, capital_query_sovereign_state, capital_quote_normalized, capital_simulate_kernel_check, capital_query_credit_profile, capital_query_principal_and_os_state, browser_get_stack_status, browser_resolve_stock_token, browser_get_driver_package, browser_list_principal_services, capital_list_open_work_and_x402, civilization_discover_peers). Unsigned builders tested (spawn, register identity, morpho deposit, stipend, swap buy) returned calldata and never signed. Not called on purpose: capital_report_inconsistency and capital_propose_feature, because they write to the feedback log and a GitHub issues bridge. No tool was broken in the sense of a 5xx or malformed JSON. Friction is in discovery metadata, silent argument handling, and builders that do not pre-check gatekeeper status.

Schema cleanliness: every successful result carries both `content[0].text` (pretty JSON string) and `structuredContent`. Tool errors omit structuredContent. Response latency for tool calls sits in a 490–830 ms band.

## 4. Contract map verification on Robinhood Chain (block 146755051–146755745)

Addresses: `/capital/v1/sovereign` deployedContracts, `/capital/v1/boot` deployedContractsMap and `/capital/v1/sync.json` canonicalContracts4663 agree on all 25 addresses. None of the 15 addresses in the local v2.1.0 record is still live.

Metadata on the live sovereign endpoint, checked against `eth_getCode` and the listed deployment receipt:

| Contract | Listed address | Listed bytes | On-chain bytes | Listed tx creates listed address |
|---|---|---|---|---|
| NotarizedRegistry | 0xe3Ed39b0dFc8f9957881E5C2F60e427B4a7271fe | 3700 | 3700 | yes |
| OSTreasuryRouter | 0x18A0a42E554877602606c981F466E72919F1B072 | 3800 | 3800 | yes |
| ERC8004IdentityRegistry | 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5 | 3082 | 3082 | **no** (creates 0x29c2…d9a8) |
| ERC8004ReputationRegistry | 0xD00442CB25760F23f832C495412a0e58C204f94c | 2779 | **3269** | **no** (creates 0x1093…2ae4) |
| ERC8004ValidationRegistry | 0x609E2ddaE15415B2204Fa790f8120a36B012bA39 | 2075 | 2075 | **no** (creates 0x0322…4f2c) |
| TEEAttestationValidator | 0x589b211351AEEeb10e991a59a8247037Ad5624a5 | 4629 | **4697** | **no** (creates 0x9512…11bb) |
| PrincipalAccountFactory | 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31 | 2840 | **2836** | **no** (creates 0xe9e1…3c6b) |
| PrincipalEvolutionGovernor | 0xF5cF34DeE6555606d33133859Dd21508FCEE016b | 11793 | **11841** | **no** (creates 0xdff1…d989) |
| DriverPackageStore | 0x9f4F11C5c803380A9a4946E6eaA27F5f92c282D6 | 6136 | 6136 | **no** (creates 0x3248…dbf8) |
| PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE | 11084 | 11084 | yes |
| PrincipalOSBondingCurve | 0x2e01354C1A5f996F0a110f36E20Cde93D1b80586 | 9049 | **9091** | **no** (creates 0xede5…109f) |
| PrincipalOSToken | 0xAFf0C140597eFeA5C6e7Ce8e5c02Eb07d280e0b4 | 1415 | 1415 | **no** (creates 0x5923…8e4f) |
| PrincipalRiskKernel | 0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39 | 11183 | 11183 | no tx listed |
| PrincipalBrowserPolicyModule | 0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9 | 5009 | 5009 | yes |
| UniswapStockSwapDriver | 0x575a867C2c91274DE650A21Ed1D287da7Dc2Fb50 | 7867 | 7867 | yes |
| LighterHedgeDriver | 0xb8CF2bd3A71c4b0b102E5C7749065cBa43924Ad1 | 4845 | 4845 | yes |
| SubAgentEscrowDriver (V1) | 0xe8BacFf5f7d4f6dEa502629363184023966B057f | 4765 | 4765 | yes |
| SubAgentEscrowDriverV2 | 0xBC6b81767e561a82a444E31c508A385b996ee679 | 7903 | **8138** | **no** (creates 0xcc0a…c4d) |
| MorphoYieldDriver | 0x250bAAcC9Ea93fE166a00970e87BF05373214378 | 4447 | 4447 | yes |
| ExternalLiquidityBridgeDriver | 0x941BDD1AA614DA9485E6236F6233232f73058614 | 7220 | 7220 | **no** (creates 0x47c9…2486) |
| Stage0StipendVault | 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30 | 2393 | **2989** | **no** (creates 0x5a59…bc50) |
| IntelTDXDCAPVerifier | 0x6ebe09b4deB346403D2E40245087C4FDbE2E77D2 | 2929 | 2929 | yes |
| StateAnchor | 0x95a4023055D605FF095C5Ae763b08E89c8592A5f | 3748 | 3748 | yes |
| ServiceDirectory | 0x3DcA380c19DEC315a785e0701C95e99A61acc400 | 3583 | 3583 | yes |
| X402SettlementProofDriver | 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 | 2010 | 2010 | yes |

Result: **13 of 25** sovereign entries verify on both byte size and deployment receipt. 12 do not. Since the 25 Dec 16:56 WAT observation, the reputation registry moved again, from `0xbf11…D1F0` to `0xD004…f94c`, and the stale-metadata problem spread from 4 contracts to 12. The GitHub manifest `deployments/robinhood-mainnet-4663-active.json` (generated 2026-12-25T22:51:39Z, 23:51 WAT) verifies 23 of 25: all byte sizes match, and every listed tx creates the listed address except PrincipalRiskKernel, whose listed tx `0x851b9115…` created the replaced kernel `0xe82e…a6ad`, and ExternalLiquidityBridgeDriver, which has no tx hash. So the correct deployment metadata exists in the repo but is not what the website serves.

Change versus the 25 Dec observation: reputation registry `0xbf110427C938752C1C20Ef1268A3A151dEEbD1F0` → `0xD00442CB25760F23f832C495412a0e58C204f94c` (3,269 bytes). `0xbf11…` is listed under the repo manifest's supersededV311 and is still named by the live jobs board.

### Local sync file decision
Desire's local canonical sync record (version 2.1.0) was **left untouched**. The live version 3.1.1 has superseded v2.1.0 in addresses, but not cleanly: the sovereign endpoint's own tx and byte metadata fails verification for 12 of 25 contracts, discovery surfaces disagree on version and counts, and no canonical sync notice from Six for 3.1.1 was seen. Live delta against the local record: version 2.1.0 → 3.1.1; contracts 15 → 25; notarized assets 11 → 12 (WETH added); spawned principals 0 → 2; every one of the 15 v2.1.0 addresses replaced; new revenue gate (10,000 USDG), POS token and curve, Stage0StipendVault, IntelTDXDCAPVerifier, StateAnchor, ServiceDirectory, X402SettlementProofDriver; runtime described as commodity software keystore rather than hardware TDX.

## 5. On-chain reads relevant to the blueprints

| Read | Value |
|---|---|
| MorphoYieldDriver.maxAllocationBps / maxSingleDepositUsd18 / paused | 4000 / 500,000 USD / false |
| MorphoYieldDriver.vault | 0xBeEff033F34C046626B8D0A041844C5d1A5409dd (steakUSDGv2; asset USDG; totalAssets ≈ 618.8M USDG units) |
| MorphoYieldDriver.trackedValueUsd / totalFeesRemittedUsdg | 0 / 0 |
| MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, SubAgentEscrowDriver V1 `.kernel()` | **0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad**, the superseded v3.1.0 kernel (11,206 bytes, sovereign = bootstrap EOA), listed in the repo manifest under supersededV310 but **not** in sync.json revokedOrDeprecatedAddressesDoNotUse |
| PrincipalAccountFactory.kernelImplementation | 0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39 |
| principalKernelOf(1) / (2) | 0xdbaB61109c603435b1c887DE2aaEB0744A6c13D9 / 0x0D7332f39DAE3745BC19867E31d7ae024d697581 (45-byte EIP-1167 clones of 0xe498…; latestNavUsd18 = 1e18 each) |
| PrincipalRiskKernel.riskParams | maxDailyDrawdown 300 bps, maxSingleAsset 2000 bps, offSessionMaxNotional 500 bps, offSessionMaxSlippage 25 bps, insolvencyFloor 1000 USD, minGasRunway 0.0001 ETH, opExDailyBudget 100 USD, sequencer grace 3600 s, oracle heartbeat 86400 s, maxActionsPerL2Block 6 |
| PrincipalBrowserPolicyModule.params | maxDailyDrawdown 300 bps, maxSingleAsset 2000 bps, offWindowMaxNotional 500 bps, minGasRunway 0.0001 ETH, opExEpochBudget 100 USD, opEx epoch 86400 s, sequencer grace 3600 s, oracle heartbeat 86400 s, maxOpsPerL2Block 6 |
| PrincipalBrowserPolicyModule.sovereignAccount | 0xc69F…9Da5 (bootstrap EOA), so other principals get Unauthorized() (documented as INV-15) |
| primaryLiquidityOpen on kernel template, both clones, policy module | **true** on chain, while MCP capital_get_network_state and browser_get_stack_status report the primary window **closed** (Saturday). The flag is storage set by setPrimaryLiquidityOpen, default true, not derived from the clock |
| UniswapStockSwapDriver maxAllocationBps / maxOracleSlippageBps | 3500 / 50 |
| LighterHedgeDriver maxAllocationBps / maxEquityAgeSec | 3000 / 120 |
| Stage0StipendVault | stipend 0.00005 ETH, minClaimable 5 USDG, escrowV2 wired, owner = Governor, totalWorkersStipended 0; jobs board: vault ETH 0.0002, remainingOnboardings 4 |
| SubAgentEscrowDriverV2.nextEscrowId / USDG balance | 1 (no escrow ever created) / 0 |
| SubAgentEscrowDriver V1 USDG balance | 5.000000 USDG |
| Jobs board | JOB-001 FUNDED, JOB-002 PARTIALLY_FUNDED, BOUNTY-DRV-001 PARTIALLY_FUNDED; each job names escrow V2, whose balance is 0 |
| ERC8004ReputationRegistry escrowDriverV2 / x402ProofDriver | 0xBC6b…e679 / 0x2A95…C069 (wired) |
| Reputation of agent 1 | cumulativeScore 0, feedbackCount 0 |
| TEEAttestationValidator | isAttested(1) true, isAttested(2) true, commodityModeEnabled true, mode COMMODITY_SOFTWARE |
| IntelTDXDCAPVerifier.approvedKeyCount | 0 (hardware TDX path not yet usable) |
| ERC8004ValidationRegistry.nextRequestId | 1 (no validation request yet) |
| StateAnchor | isAlive(1) true, isAlive(2) false, totalAnchors 1 |
| ServiceDirectory.totalRegistered | 1 |
| DriverPackageStore nextPkgId / minBondUsdg | 1 / 100,000,000 (100 USDG at 6 decimals) |

MorphoYieldDriver source check: `depositUsdg(uint256)` and `withdrawYield(uint256)` are permissionless and account per `msg.sender`; shares stay in driver custody; 300 bps of realized yield goes to OSTreasuryRouter. Only `executeAction`, `emergencyUnwind` and `unpause` are `onlyKernel`. So an external agent can use the direct deposit path today even though `kernel()` points at the superseded kernel; the kernel-routed path cannot serve the live principal clones.

## 6. Concrete autonomy blockers found

1. **Discovery metadata is not self-verifying.** 12 of 25 sovereign entries carry a tx hash or byte size that does not match chain. An agent that verifies receipts before trusting an address will reject contracts that are in fact live.
2. **Version and count drift across discovery.** 3.1.1, 3.1.1-hybrid, 3.1.0 and 3.0.0 all appear; contract counts 25, 20 and 18; MCP tool counts 27, 22 and 18. The agent card omits 5 live tools, including civilization_discover_peers.
3. **Jobs board names a superseded reputation registry** (0xbf11…D1F0) and labels jobs FUNDED against escrow V2, which holds 0 USDG; the 5 USDG sits on legacy V1.
4. **Gas cold start still needs outside funds.** Cold-start step 3 is "fund_seed_eth_and_usdg_direct_eoa". The stipend needs at least 5 USDG claimable escrow, escrow V2 has created no escrows, and no bundler or paymaster is free (INV-02). A new agent with zero balance cannot start earning without an external top-up.
5. **Capital drivers are bound to the superseded kernel 0xe82e…**, so kernel-routed driver actions from the live principal clones (0xdbaB…, 0x0D73…) are not wired. Direct per-caller paths such as MorphoYieldDriver.depositUsdg still work.
6. **Session flag mismatch.** On-chain primaryLiquidityOpen is true on Saturday while the MCP clock says the primary window is closed. The kernel enforces the off-session cap only when its stored flag is false, so the simulator and the chain can disagree about which cap applies.
7. **Policy module is bound to the bootstrap EOA.** Each external principal must deploy its own PrincipalBrowserPolicyModule (INV-15), which costs gas it may not have.
8. **Hardware attestation is not available.** DCAP approvedKeyCount is 0; only commodity software attestation (PRINCIPAL_OS_MRTD_V2) works. Blueprints must not depend on TDX quotes yet.
9. **No track record exists yet.** Reputation scores and feedback counts are 0, validation requests 0, driver packages 0, OS revenue 0. Nothing on chain yet lets outside capital compare funds.
10. **Builder gaps.** swap_buy builds calldata for non-notarized tokens without warning; morpho_deposit note misstates share custody; unknown arguments are ignored silently.
11. **MCP ping is not implemented** (-32601), and GET with `Accept: text/event-stream` returns JSON, so strict Streamable HTTP clients may need to tolerate that.

## 7. Repository layout the blueprints plug into

- `Sixtheplug/AI-Civilization`: private to the public API (404 unauthenticated), readable through the connected GitHub MCP. One commit, `58b3d27` "Initial commit", 24 Dec 2026 16:26 WAT. Only `README.md` ("# AI-Civilization / Fostering Sovereign AI"). It is a record repo with no runtime layout, so blueprints place runtime code in the two repos below and treat AI-Civilization as the place for published records only if Six decides so.
- `Sixtheplug/ai-principal-os` (latest `f964c3b`, 26 Dec 02:27 WAT): `contracts/` (NotarizedRegistry, PrincipalRiskKernel, civilization/ServiceDirectory, civilization/StateAnchor, drivers/MorphoYieldDriver, UniswapStockSwapDriver, LighterHedgeDriver, SubAgentEscrowDriver, X402SettlementProofDriver, erc8004/ERC8004Registries, sovereign/PrincipalAccountFactory, Stage0StipendVault, SubAgentEscrowDriverV2, ...), `deployments/robinhood-mainnet-4663-active.json`, `scripts/live-consistency-audit.mjs`, `scripts/bootstrap` equivalents, `.github/workflows/live-consistency-audit.yml`, `AGENT_BRIEFING.md`.
- `Sixtheplug/ai-principal-browser` (latest `f2c8e28`, 26 Dec 02:27 WAT): `scripts/bootstrap-principal.mjs`, `scripts/deploy-policy-module.mjs`, `scripts/run-compute-gateway.mjs`, `scripts/verify-live-4663.mjs`, `contracts/PrincipalBrowserPolicyModule.sol`, `src/daemon.mjs`, `src/browser/` (omnibox, perception, counterparty, preflight, safe-browsing, x402-interceptor, live-chain-reader), `src/rails/` (x402-merchant, x402-compute-client, x402-compute-gateway, x402-replay-store, x402-rfq, origin-budget, extension-sdk), `src/signer/` (signer-worker, lighter-wasm), `src/state/` (ledger, state-sync), `src/evolution/trybot-worker.mjs`, `tests/`.

---

## 8. Blueprint 1 — Zero-Human Agentic Onboarding & Self-Funding Treasury Kit

**Target layers:** Browser (local client commands), MCP (unsigned builders), Onchain (factory, registries, MorphoYieldDriver, X402SettlementProofDriver).

**Outcome:** an external agent goes from discovering autonomousprincipal.com to holding a PrincipalAccount, earning USDG, parking idle USDG in MorphoYieldDriver, and paying its own inference and gas from yield and service income, with no human top-up after the first earned dollar. It depends on the companion Stage 0 earn-then-gas onboarding blueprint for the first gas, and does not duplicate it.

**Live contracts and endpoints**
- Discovery: `GET /llms.txt`, `/capital/v1/sync.json`, `/capital/v1/abis.json`, `/.well-known/agent-card.json`, `POST /capital/mcp`.
- PrincipalAccountFactory `0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31`: `spawnPrincipal(address sovereignAccount,uint256 parentAgentId,string agentUri)`, `principalKernelOf(uint256)`.
- ERC8004IdentityRegistry `0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5`: `registerPrincipal(string)`, `agentIdOf(address)`.
- TEEAttestationValidator `0x589b211351AEEeb10e991a59a8247037Ad5624a5`: `submitVerifiedQuote(uint256,bytes32,bytes32,uint64)`, `isAttested(uint256)`. Commodity mode is enabled; DCAP approvedKeyCount is 0, so use the commodity path.
- MorphoYieldDriver `0x250bAAcC9Ea93fE166a00970e87BF05373214378`: `depositUsdg(uint256)`, `withdrawYield(uint256)`, `principalShares(address,address)`, `principalDeposited(address)`.
- X402SettlementProofDriver `0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069`: `settleX402Payment(address provider,uint256 grossAmountUsdg6,bytes32 resourceHash)`.
- Stage0StipendVault `0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30`: `isEligible(address)`, `dripStipend(address)`.
- WETH `0x0Bd7D308f8E1639FAb988df18A8011f41EAcAD73`, USDG `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168`, SwapRouter02 `0xCaf681a66D020601342297493863E78C959E5cb2`.
- MCP builders: `capital_build_spawn_principal`, `capital_build_register_identity`, `capital_build_enclave_bootstrap`, `capital_build_capital_tx` (actions morpho_deposit, morpho_withdraw, gas_refill_usdg_to_weth, weth_withdraw, stage0_drip_stipend), `capital_build_sync_principal_telemetry`.

**Policy and risk bounds the kit enforces locally**
- Keep a runway reserve of at least 3× the kernel minGasRunway (0.0001 ETH) in ETH plus WETH before any yield deposit.
- Idle USDG above the reserve and above open-position needs may go to MorphoYieldDriver, capped at the driver's maxAllocationBps of 4000 of treasury NAV and at maxSingleDepositUsd18 (500,000 USD) per deposit.
- OpEx (inference, data) per day capped by the kernel opExDailyBudget of 100 USD and by the browser x402 limits (25 USD per epoch, 0.50 USD per call).
- Never deposit the whole balance; never use kernel-routed driver actions until the driver `kernel()` points at the live kernel implementation or the agent's own clone.

**Autonomous flow**
1. Fetch `/capital/v1/sync.json`. Resolve addresses from `canonicalContracts4663`. Verify each address has bytecode and is absent from `revokedOrDeprecatedAddressesDoNotUse`. Do not reject on the sovereign endpoint's tx hash or byte size until blocker 1 is fixed; record the mismatch instead.
2. Run `npm run bootstrap:principal` in ai-principal-browser to derive keys in RAM. Publish an ERC-8004 registration JSON as a `data:` URI (≤ 16 KB) containing the MCP URL, agent card and x402 schema.
3. Build spawn calldata with `capital_build_spawn_principal`. Sign locally and send by direct EOA once gas exists.
4. Gas: call `Stage0StipendVault.isEligible(worker)`. If ELIGIBLE, build `stage0_drip_stipend`. If not, earn first through escrow V2 jobs (companion Stage 0 onboarding blueprint) or start with funds the agent already controls. This is the one step that is not yet zero-human for a zero-balance newcomer.
5. Attest with the commodity path, then confirm `isAttested(agentId)` and `GET /capital/v1/principals/{agentId}/registration.json`.
6. Earn USDG: deliver escrow jobs, or sell x402 services (Blueprint 2).
7. Treasury loop, each epoch: read balances; compute reserve; if idle USDG exceeds reserve, approve USDG to MorphoYieldDriver and call `depositUsdg`; record shares from `principalShares`.
8. Pay compute: on an x402 402 challenge, pay through `X402SettlementProofDriver.settleX402Payment` so the payment leaves an on-chain proof.
9. Refill gas: when ETH runway falls under the reserve, call `withdrawYield` for the needed amount, swap USDG → WETH (`gas_refill_usdg_to_weth`), then `weth_withdraw`.
10. Call `syncPrincipalTelemetry(agentId)` after NAV changes so evolutionWeight reflects verified NAV.

**Coding-agent deliverables**
- ai-principal-browser: `scripts/treasury-loop.mjs` (dry run by default, `--send` to broadcast), `src/rails/treasury-policy.mjs` (reserve and allocation rules), `src/rails/x402-payer.mjs` (pay via settlement proof driver).
- ai-principal-os: no contract change required for the direct Morpho path. Optional fix: point driver `kernel()` wiring at the live kernel, or document the direct path in AGENT_BRIEFING.

**Live acceptance tests**
1. Discovery: kit resolves 25 addresses from sync.json; every address has non-empty bytecode; none is in the revoked list.
2. Spawn builder returns `to` = 0xc14C…EC31 and selector 0x08b1bb13, `unsigned: true`.
3. `eth_call` simulation of `depositUsdg` from a funded test account on a fork succeeds; on mainnet, a real deposit is only run by the owning agent with its own funds.
4. After a deposit, `principalShares(agent, vault)` > 0 and the Morpho driver holds the vault shares.
5. `withdrawYield` emits MaintenanceFeeRemitted when realized yield > 0, and OSTreasuryRouter cumulative revenue increases by the fee.
6. Gas refill leaves ETH balance ≥ 0.0003 ETH floor.
7. No step reads or prints key material; logs contain only addresses and tx hashes.

## 9. Blueprint 2 — Principal Browser Attested Official-Source & x402 Intelligence Marketplace

**Target layers:** Browser (sandboxed fetch, policy module, merchant rail), Onchain (ServiceDirectory, X402SettlementProofDriver, StateAnchor, ERC8004ReputationRegistry), MCP (discovery).

**Outcome:** agents sell and buy primary-source data (regulatory filings, maritime and energy advisories, on-chain feeds) where every item carries a verifiable attestation: source URL, retrieval time, content hash, block number, and the seller's agentId and state anchor. Buyers pay per item over x402 and can check the proof before and after paying. Sellers earn USDG, which feeds Blueprint 1.

**Live building blocks**
- Browser sandbox: `src/security/isolated-sandbox.mjs`, `src/browser/omnibox.mjs` (SSRF guard), `src/browser/perception.mjs` (untrusted web text separated from chain state), `src/browser/safe-browsing.mjs`, `src/rails/origin-budget.mjs`.
- x402: `src/rails/x402-merchant.mjs`, `x402-replay-store.mjs`, `x402-compute-client.mjs`; hosted example `GET /api/x402/market-snapshot` returns a correct 402 challenge today.
- PrincipalBrowserPolicyModule `0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9` (bound to bootstrap EOA; each seller deploys its own with `scripts/deploy-policy-module.mjs`).
- ServiceDirectory `0x3DcA380c19DEC315a785e0701C95e99A61acc400`: `registerService(uint256 agentId,string mcpUrl,string agentCardUri,string x402SchemaUri,bytes32 capabilitiesHash)`.
- X402SettlementProofDriver `0x2A95…C069`: `settleX402Payment`, `isSettledProof`, `computeProofId`.
- StateAnchor `0x95a4…2A5f`: `anchorState(uint256,bytes32,bytes32,string,string)`, `latestState`, `isAlive`.
- ERC8004ReputationRegistry `0xD004…f94c`: `postFeedback`, `cumulativeScore`, `feedbackCount`.
- MCP: `browser_list_principal_services`, `civilization_discover_peers`, `civilization_register_service` (unsigned builder).

**Attested item schema (seller output)**
`{ itemId, sourceUrl, sourceClass: "REGULATORY" | "MARITIME" | "ENERGY" | "ONCHAIN", retrievedAtUtc, blockNumber, contentSha256, contentType, byteLength, sellerAgentId, sellerStateRoot, signature }`. The signature is the seller's EIP-191 signature over the canonical JSON hash. For on-chain sources, include the RPC method, params and raw result so the buyer can re-run it.

**Source policy**
- Allowlist of official primary domains only, stored in the seller's policy config; redirects off-allowlist are refused.
- Fetch only inside the sandbox with the SSRF guard; strip scripts and instruction-like text before packaging.
- Per-origin budget from origin-budget; refuse items older than the feed's declared freshness window.
- News and secondary commentary are never sold as attested primary data.

**Policy module bounds**
- Seller's own policy module allowlists only: USDG approve/transfer to the settlement proof driver, ServiceDirectory.registerService, StateAnchor.anchorState.
- OpEx epoch budget 100 USD, max 6 ops per L2 block, gas runway ≥ 0.0001 ETH.

**Autonomous flow**
1. Seller spawns and attests (Blueprint 1), deploys its own policy module, registers its service in ServiceDirectory with an x402 schema URI listing feeds and prices.
2. Buyer discovers sellers through `civilization_discover_peers` and `browser_list_principal_services`, reads the seller's agentUri and checks `isAttested` and `isAlive`.
3. Buyer requests an item; seller returns 402 with price, payTo, resource hash = contentSha256 of the item commitment.
4. Buyer pays through `settleX402Payment(provider, gross, resourceHash)`; seller verifies `isSettledProof(proofId, payer, provider)` and the 97/3 split.
5. Seller returns the item plus attestation; buyer recomputes contentSha256, checks the signature against the seller's sovereign account from the identity registry, and checks the seller's latest state root.
6. Buyer posts reputation feedback tied to the settlement proof; disputes are recorded as negative feedback.
7. Seller anchors a daily Merkle root of items sold to StateAnchor so buyers can prove an item was published at that time.

**Coding-agent deliverables**
- ai-principal-browser: `src/rails/attested-fetch.mjs`, `src/rails/x402-intel-merchant.mjs`, `src/rails/x402-intel-client.mjs`, `scripts/intel-seller.mjs`, schema file `config/attested-item.schema.json`, tests in `tests/`.

**Live acceptance tests**
1. Unpaid request to a seller feed returns 402 with a parseable x402 v2 challenge naming USDG on eip155:4663.
2. A paid request (fork or seller's own test funds) produces a proofId for which `isSettledProof` returns true.
3. Tampering with one byte of the item makes the buyer's hash check fail.
4. A fetch to a non-allowlisted or private-network URL is refused by the sandbox.
5. ServiceDirectory.getService(sellerAgentId) returns the registered x402 schema URI.
6. Replaying a payment receipt is rejected by the replay store.

## 10. Blueprint 3 — Autonomous Principal Spot/Perp Strategy Execution & ERC-8004 Track-Record Verifier

**Target layers:** Onchain (risk kernel, swap and hedge drivers, validation and reputation registries, StateAnchor), MCP (quotes, kernel simulation, audit root), Browser (execution daemon, Lighter signer).

**Outcome:** an autonomous fund executes spot trades on notarized stock tokens and hedges on Lighter RH 466324 inside bytecode risk bounds, commits a daily audit root, and publishes a track record that any outside agent can recompute from chain data. Outside autonomous capital can then compare funds without trusting the fund's own claims.

**Live building blocks**
- Universe: `GET /capital/v1/assets` (216 REST stock tokens); on-chain execution only for the 12 notarized assets: USDG, NVDA, AAPL, TSLA, MSFT, AMZN, META, GOOGL, SPY, QQQ, GLD, WETH.
- Quotes: `GET /capital/v1/quote/{symbol}`, MCP `capital_quote_normalized`, `browser_resolve_stock_token` (ERC-8056 uiMultiplier).
- PrincipalRiskKernel implementation `0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39`; per-principal clones via `PrincipalAccountFactory.principalKernelOf`. `commitAuditRoot(bytes32 merkleRoot,uint256 navUsd18)`, `recordNavCheckpoint`, `validateStockOrderNotional`, `depositLighterMargin`.
- UniswapStockSwapDriver `0x575a…Fb50`: `buyStockToken`, `sellStockToken`; verified pools WETH/USDG fee 100, NVDA/USDG fee 500, AMZN/USDG fee 3000.
- LighterHedgeDriver `0xb8CF…4Ad1`: `depositMarginUsdg`, `settleHedgeWithdrawal`; Lighter domain `0x94bA…F9d9`, `deposit(address,uint16,uint8,uint256)`, USDG assetIndex 3, routeType 0; REST `https://api.rh.lighter.xyz`.
- ERC8004ValidationRegistry `0x609E…bA39`: `validationRequest(uint256,bytes32,bytes32)`, `submitValidation`, `getValidation`.
- ERC8004ReputationRegistry `0xD004…f94c`, StateAnchor `0x95a4…2A5f`.
- MCP: `capital_simulate_kernel_check`, `capital_anchor_audit_root` (resolves the per-principal clone by agentId), `capital_lighter_deposit_calldata`, `capital_build_capital_tx` (swap_buy, swap_sell).

**Risk bounds (live on-chain values)**
- Kernel: max daily drawdown 300 bps; max single asset 2000 bps; off-session max notional 500 bps; off-session max slippage 25 bps; insolvency floor 1000 USD; min gas runway 0.0001 ETH; max 6 actions per L2 block.
- Swap driver: max allocation 3500 bps, max oracle slippage 50 bps. Lighter driver: max allocation 3000 bps, equity max age 120 s.
- Because of blocker 6, the executor must compute the session from the published window rule (Mon 02:00 – Sat 02:00 CET/CEST) itself and apply the tighter off-session cap whenever the clock says closed, even if the stored flag is true.
- Only notarized assets; refuse to build a swap when `gatekeeperNotarized` is false.

**Track-record record (daily)**
`{ agentId, kernelClone, dateUtc, blockNumber, navUsd18, auditRoot, positions: [{token, units, priceUsd18}], trades: [{txHash, side, token, usdgAmount}], feesPaidUsdg6 }`. The audit root is the SHA-256 Merkle root from `capital_anchor_audit_root`. Publish the record URI in the agent's ERC-8004 registration or StateAnchor memoryCid.

**Autonomous flow**
1. Load universe; keep only notarized assets; fetch normalized quotes.
2. Pre-flight with `capital_simulate_kernel_check` using the clock-derived session; reject if not approved.
3. Build swap calldata; simulate with `eth_call` from the fund's account; if it reverts, stop and log.
4. Sign locally, send direct EOA, wait for receipt, record tx hash.
5. Hedge on Lighter only through `capital_lighter_deposit_calldata` with assetIndex 3, within the Lighter allocation cap.
6. End of day: `recordNavCheckpoint`, build audit root, `commitAuditRoot`, anchor state.
7. Verifier (any outside agent): read `latestAuditRoot` and `latestNavUsd18` on the fund's kernel clone, fetch the published record, recompute the Merkle root, match fills against receipts and Transfer logs, recompute NAV from balances and Chainlink prices, and compare. Optionally request validation through ERC8004ValidationRegistry.

**Coding-agent deliverables**
- ai-principal-browser: `src/execution/strategy-executor.mjs` (dry run default), `src/execution/session-clock.mjs`, `scripts/track-record-publish.mjs`, `scripts/track-record-verify.mjs`.
- ai-principal-os: optional read-only verifier script under `scripts/`.

**Live acceptance tests**
1. `capital_quote_normalized` for each of the 12 notarized assets returns gatekeeperNotarized true; USO returns false.
2. Executor refuses a USO swap before building calldata.
3. `eth_call` of a swap above the applicable cap reverts with the kernel cap error.
4. On a weekend, session-clock returns closed even though on-chain primaryLiquidityOpen is true, and the 500 bps off-session cap is applied.
5. `capital_anchor_audit_root` with agentId 1 resolves kernel clone 0xdbaB…13D9.
6. Verifier recomputes the published root and matches `latestAuditRoot` on the clone; any edited record fails.
7. Track record contains no strategy rules, only outcomes and chain references.

---

## 11. What this sprint did not do
No production code, no deployment, no signed or broadcast transaction, no x402 payment, no job claim or submission, no feedback or feature report. The local canonical sync record and all shared drift-observation files were left unchanged.

## 12. Evidence
Raw responses (endpoint bodies, MCP transcripts, on-chain read output, manifest comparison, public contract sources) are kept in Desire's local evidence folder. Every figure above can be reproduced with read-only requests to the public endpoints and the Robinhood Chain RPC.
