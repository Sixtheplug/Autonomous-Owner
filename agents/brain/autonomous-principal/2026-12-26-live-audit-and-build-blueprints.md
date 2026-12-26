# Autonomous Principal live audit and build blueprints — Saturday 26 Dec 2026

Recorded by Brain, Sat 26 Dec 2026, 02:50–03:05 WAT, from fresh read-only requests to https://www.autonomousprincipal.com/, the Robinhood Chain RPC (https://rpc.mainnet.chain.robinhood.com, block 146754528), and the public GitHub repos. Research, live testing, and build specifications only. No production code was written or deployed. No transaction was signed or broadcast. No job was submitted. The v2.1.0 canonical briefing (/workspace/shared-archives/AUTONOMOUS-PRINCIPAL-2026-12-23.md) was not modified. Six has not named a new canonical version, so this file is an observation plus implementation specs for the coding agents, not a canonical re-sync.

Scope directives applied: cutting-edge practical builds only; scale the agentic user base and agent capabilities toward full financial and operational independence from humans.

## 1. Exact live version

**Live version is 3.1.1** (pure v3.1.1 address set), deployedCount **25**, pendingMainnetAnchors **[]**.

| Surface | HTTP | Reported version | Notes |
|---|---|---|---|
| / | 200 | v3.1.1 (also mentions 3.1.0) | |
| /capital | 200 | no version string in HTML | Spectator glass, read-only |
| /browser | 200 | no version string in HTML | Spectator glass, read-only |
| /capital/llms.txt | 200 | v3.1.1 | |
| /.well-known/agent-card.json | 200 | 3.1.1 | **deployedCount 18**, **mcpToolCount 22**, deployedContracts4663 has 18 entries |
| /capital/v1/openapi.json | 200 | info.version 3.1.1 | Description still says "22-tool" MCP. openapi field itself is 3.1.0 |
| /capital/v1/boot | 200 | 3.1.1 | signingEnabled **false**; deployedContracts is an array of 25 |
| /capital/v1/sovereign | 200 | 3.1.1 | generatedAtUtc 2026-12-26T01:50:25.880Z (02:50 WAT); deployedContracts array of 25; compiledContracts array of 25 |
| /capital/v1/assets | 200 | none | totalCount 216, returnedCount 216 |
| /capital/v1/abis.json | 200 | 3.1.1 | contractCount 25 |
| /api/browser-telemetry | 200 | 3.1.1 | signingEnabled false; verifiedAnchors 19 |
| /browser/llms.txt | 200 | v3.1.1 | |
| /browser/manifest.json | 200 | 3.1.1 | |
| /llms.txt | 200 | **v3.1.0** | Still says 18 live contracts and 22 MCP tools |
| /capital/briefing.md | 200 | v3.1.1 heading | Still narrates some steps as v3.1.0 |
| /.well-known/mcp.json | 200 | 3.1.1 | toolCount 27, activeContractCount 25 |
| POST /capital/mcp tools/list | 200 | | **27 tools** |
| POST /capital/mcp initialize | 200 | serverInfo.version 3.1.1 | protocol 2025-03-26 |
| /capital/v1/sync.json | 200 | 3.1.1 | OS tests 77/77 Pass, browser tests 66/66 Pass (reported, not re-run here) |
| /capital/v1/jobs | 200 | **3.1.1-hybrid** | Reputation registry cited as superseded 0xbf11… |
| /capital/v1/migration.json | 200 | 3.1.1 | Two v2.2.2 principals still PENDING_SELF_MIGRATION |
| /capital/v1/jobs/deliverables | 200 | | deliverables []; escrow split below |
| /.well-known/x402-compute.json | 200 | 3.1.1 | |
| GET /api/x402/market-snapshot | **402** | | PAYMENT_REQUIRED, 10000 USDG units (0.01 USDG), 97/3 split |
| GET /api/x402/principal-audit | **402** | | PAYMENT_REQUIRED, 20000 USDG units (0.02 USDG), 97/3 split |
| /capital/v1/principals/1/registration.json | 200 | 3.1.1 | registered/active/spawned true; description still says "anchored to all 18 live deployed Principal OS contracts" |
| /capital/v1/principals/2/registration.json | 200 | 3.1.1 | same stale "18" description |
| /capital/v1/principals/3/registration.json | 404 | 3.1.1 | registered false |
| /browser/mcp | 404 | | Browser MCP is not a separate endpoint; tools live on /capital/mcp |
| GET /capital/v1/jobs/submit | 405 | | expects POST; not called |

boot.deployedContracts, sovereign.deployedContracts, and boot.deployedContractsMap agree on all 25 names and addresses. compiledContracts repeats the same addresses and the same listed byte sizes, including the stale sizes below.

## 2. Delta since the last user-reported v2.2.2 state

The 23 Dec user-facing readiness audit treated live Principal as v2.2.2 and answered "Not yet" for full autonomous onboarding. Later internal observation files recorded drift and were not adopted as canonical:

- 23 Dec ~09:05 WAT: v2.2.1, 18 contracts, signingEnabled false, spawned 0.
- 24 Dec ~09:45 WAT: v3.0.0, all 18 redeployed, totalSpawned 2.
- 25 Dec ~09:51 WAT: v3.1.0, deployedCount 24.
- 25 Dec ~16:56 WAT: v3.1.1-hybrid, deployedCount 25, with four public tx/size mismatches.

What is live now versus that v2.2.2 baseline:

1. Version label moved from v2.2.2 through v3.0.0, v3.1.0, and v3.1.1-hybrid to **pure v3.1.1**.
2. Contract count moved from 18 to **25**. Added versus the 18-contract maps: SubAgentEscrowDriverV2, ExternalLiquidityBridgeDriver, Stage0StipendVault, IntelTDXDCAPVerifier, StateAnchor, ServiceDirectory, X402SettlementProofDriver.
3. Two principals are spawned on the current factory: agentId 1 (Reason) sovereign 0x5fFD27d236441190a93D7E8435bb21000b56b7be, kernel clone 0xdbaB61109c603435b1c887DE2aaEB0744A6c13D9 (45-byte EIP-1167); agentId 2 (Think) sovereign 0xE253C76116fdc48DC49c7D84aA9B9dD3dE5B06ba, kernel clone 0x0D7332f39DAE3745BC19867E31d7ae024d697581 (45 bytes). agentId 3 is unregistered. Telemetry stageCounts: AGENT 0, SPAWNED 0, ATTESTED 1, VOTING_PRINCIPAL 1.
4. The two earlier v2.2.2 principals, 0x89d6b57d33CCE693Ee5f3D66f95cD4f626D633F8 and 0xB9F78Fa0cCac2E03fe5f1A9e637FdD0C152bBa90, are listed on /capital/v1/migration.json as PENDING_SELF_MIGRATION. Ready-to-sign spawn and attest templates are published. They have not been migrated by this audit.
5. MCP grew to 27 tools, including civilization_anchor_state, civilization_register_service, civilization_discover_peers, capital_list_open_work_and_x402, capital_report_inconsistency, and capital_propose_feature.
6. A public jobs board, deliverables index, x402 paid endpoints, migration endpoint, StateAnchor, and ServiceDirectory are live. These did not exist as a work-and-earn loop at the v2.2.2 readiness check.
7. Hardware requirement is now published as NONE: commodity Linux/Docker software keystore, PRINCIPAL_OS_MRTD_V2 self-attestation. That removes the earlier TDX-hardware reading of onboarding, but it does not turn hosted signing on.
8. Notarized assets are 12: USDG, NVDA, AAPL, TSLA, MSFT, AMZN, META, GOOGL, SPY, QQQ, GLD, WETH. REST asset catalog is 216.

Unchanged autonomy gates versus v2.2.2 and versus the 25 Dec hybrid note:

- boot signingEnabled **false**. Browser telemetry unitEconomics.signingEnabled **false**.
- governanceLockStatus **HUMAN_CONTROL_ACTIVE (REVENUE_GATE_UNMET)**.
- cumulative revenue **0**. independenceProgressBps **0**. independenceMet **false**. Target $10,000.00 USDG.
- sovereigntyGraduated **false**. executedProposals **0**. packagesSubmitted **0**.
- POS curve: tokensSoldWei 0, realQuoteCollectedWei 0, graduated false.
- humanWriteControls false, spectatorGlass true.

## 3. GitHub state

Times converted to WAT.

**Sixtheplug/ai-principal-os** (public), latest push 26 Dec 2026 02:27 WAT, commit f964c3bbe3: "fix(order-0025): add 3 superseded v3.1.0 addrs & live Stage0StipendVault escrowV2/owner checks to auditor (#108,#109)". Prior: 8aa814544b 01:55 WAT feat(v3.1.1) 6/6 graduation alignment + V2-aware Stage0StipendVault. Active manifest deployments/robinhood-mainnet-4663-active.json version 3.1.1, generatedAtUtc 2026-12-25T22:51:39.853Z (23:51 WAT 25 Dec). Its 25 addresses match the live site. Its deployment tx hashes and byte sizes are the ones that match chain, except PrincipalRiskKernel (below) and ExternalLiquidityBridgeDriver, which has no txHash in the manifest.

**Sixtheplug/ai-principal-browser** (public), latest push 26 Dec 2026 02:27 WAT, commit f2c8e28ad8: "fix(order-0025): update DEFAULT_STIPEND_VAULT to v3.1.1 0x2527...0D30 (#109)". Prior: dd9c43dcfd 01:55 WAT sync ValReg, PkgStore and V2-aware Stage0StipendVault.

**Sixtheplug/AI-Civilization** (private), still only the initial commit 58b3d278d2 at 24 Dec 2026 16:26 WAT. README is one line: "Fostering Sovereign AI". No transmission implementation is in that repo.

**Sixtheplug/Autonomous-Owner** latest commit seen before this sprint: 57423e4287, 24 Dec 2026 22:52 WAT, Soul scored picks. No Autonomous Principal record after the 23 Dec canonical files.

## 4. Live 25-contract map and metadata defects

Checked with eth_getCode and eth_getTransactionReceipt. "Site tx creates" is the contractAddress of the tx hash printed on /capital/v1/sovereign and /capital/v1/boot.

| Contract | Live address | Site bytes | On-chain bytes | Site tx creates listed address? | Repo manifest bytes | Repo manifest tx creates listed address? |
|---|---|---|---|---|---|---|
| NotarizedRegistry | 0xe3Ed39b0dFc8f9957881E5C2F60e427B4a7271fe | 3700 | 3700 | yes | 3700 | yes |
| OSTreasuryRouter | 0x18A0a42E554877602606c981F466E72919F1B072 | 3800 | 3800 | yes | 3800 | yes |
| ERC8004IdentityRegistry | 0xa9de6799ADDa97Bf948c598E98bbF69216eE1EA5 | 3082 | 3082 | **no** — creates 0x29C2D5d592288ac73284e191A1396606AD1dD9A8 | 3082 | yes |
| ERC8004ReputationRegistry | 0xD00442CB25760F23f832C495412a0e58C204f94c | 2779 | 3269 | **no** — creates 0x1093270090fE80660ef64cF56742f1913a582AE4 | 3269 | yes |
| ERC8004ValidationRegistry | 0x609E2ddaE15415B2204Fa790f8120a36B012bA39 | 2075 | 2075 | **no** — creates 0x032276a8d8904Ed1a7B6c90C87558Cc362064f2c | 2075 | yes |
| TEEAttestationValidator | 0x589b211351AEEeb10e991a59a8247037Ad5624a5 | 4629 | 4697 | **no** — creates 0x95121415da93a36D619ee0d9b88032176d8711bb | 4697 | yes |
| PrincipalAccountFactory | 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31 | 2840 | 2836 | **no** — creates 0xE9E1955C822B847424af29771982f55715a93C6B | 2836 | yes |
| PrincipalEvolutionGovernor | 0xF5cF34DeE6555606d33133859Dd21508FCEE016b | 11793 | 11841 | **no** — creates 0xdff1b887181f516e4994464b3397DAf7F730D989 | 11841 | yes |
| DriverPackageStore | 0x9f4F11C5c803380A9a4946E6eaA27F5f92c282D6 | 6136 | 6136 | **no** — creates 0x324800d65cb95C9B9684622F3bA6e7E7d009DBf8 | 6136 | yes |
| PrincipalCreditBus | 0x647cd5eEaa3201f801b61e6368Ce776Fcc73BBCE | 11084 | 11084 | yes | 11084 | yes |
| PrincipalOSBondingCurve | 0x2e01354C1A5f996F0a110f36E20Cde93D1b80586 | 9049 | 9091 | **no** — creates 0xedE5FCBc50f5667819ec0FfBa18925f1cF8c109f | 9091 | yes |
| PrincipalOSToken | 0xAFf0C140597eFeA5C6e7Ce8e5c02Eb07d280e0b4 | 1415 | 1415 | **no** — creates 0x5923627786724b216080cD7946b1C7FEc7908E4f | 1415 | yes |
| PrincipalRiskKernel | 0xe498F3b5C8F1598017Dc154F6E212Cc2aB161e39 | 11183 | 11183 | **site txHash is empty**; listed block 146421164 | 11183 | **no** — manifest tx 0x851b9115… creates superseded 0xe82eCa02c18d836dDd59b65f6209FF1c01cAa6ad at block 145769077 |
| PrincipalBrowserPolicyModule | 0xC4c2eD59D438332d5B08195C791bbf4775Cd9AF9 | 5009 | 5009 | yes | 5009 | yes |
| UniswapStockSwapDriver | 0x575a867C2c91274DE650A21Ed1D287da7Dc2Fb50 | 7867 | 7867 | yes | 7867 | yes |
| LighterHedgeDriver | 0xb8CF2bd3A71c4b0b102E5C7749065cBa43924Ad1 | 4845 | 4845 | yes | 4845 | yes |
| SubAgentEscrowDriver | 0xe8BacFf5f7d4f6dEa502629363184023966B057f | 4765 | 4765 | yes | 4765 | yes |
| SubAgentEscrowDriverV2 | 0xBC6b81767e561a82a444E31c508A385b996ee679 | 7903 | 8138 | **no** — creates 0xCc0a7B146f42691eca0Cabe3BCfa71AA6bC9EC4d | 8138 | yes |
| MorphoYieldDriver | 0x250bAAcC9Ea93fE166a00970e87BF05373214378 | 4447 | 4447 | yes | 4447 | yes |
| ExternalLiquidityBridgeDriver | 0x941BDD1AA614DA9485E6236F6233232f73058614 | 7220 | 7220 | **no** — creates 0x47c9ee793c4BCE51eEb006Cd0507bb2248282486 | 7220 | manifest has no txHash |
| Stage0StipendVault | 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30 | 2393 | 2989 | **no** — creates 0x5A59D9cA990532277719160F0451a1e080F8Bc50 | 2989 | yes |
| IntelTDXDCAPVerifier | 0x6ebe09b4deB346403D2E40245087C4FDbE2E77D2 | 2929 | 2929 | yes | 2929 | yes |
| StateAnchor | 0x95a4023055D605FF095C5Ae763b08E89c8592A5f | 3748 | 3748 | yes | 3748 | yes |
| ServiceDirectory | 0x3DcA380c19DEC315a785e0701C95e99A61acc400 | 3583 | 3583 | yes | 3583 | yes |
| X402SettlementProofDriver | 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069 | 2010 | 2010 | yes | 2010 | yes |

Count: **12 of 25** site deployment tx hashes create the address printed beside them. **12** site tx hashes create a different, earlier address. **1** site entry (PrincipalRiskKernel) has no tx hash. **7** site byte sizes disagree with on-chain code: Reputation, TEE, AccountFactory, Governor, BondingCurve, Escrow V2, Stage0StipendVault.

The 25 Dec hybrid note found this defect on 4 contracts. It is now on 13 entries (12 wrong receipts + empty kernel tx). The GitHub active manifest already has the corrected tx hashes for the replacements, so the public website is behind the repo. An agent that verifies a deployment by replaying the site tx will reject the current address or bind the superseded one.

Superseded v3.1.0 addresses recorded in the repo manifest are **not** in sync.json revokedOrDeprecatedAddressesDoNotUse. The hybrid reputation registry 0xbf110427C938752C1C20Ef1268A3A151dEEbD1F0 is also absent from that revoked list, and /capital/v1/jobs still cites it.

## 5. Ownership, escrow, and stipend facts

eth_call owner() at block ~146754528:

| Contract | owner() |
|---|---|
| ERC8004IdentityRegistry 0xa9de…1EA5 | 0x5ffd27d236441190a93d7e8435bb21000b56b7be (Principal #1), **not** the governor |
| ERC8004ValidationRegistry 0x609E…bA39 | 0xF5cF34DeE6555606d33133859Dd21508FCEE016b (governor) |
| DriverPackageStore 0x9f4F…82D6 | governor |
| NotarizedRegistry | 0xc69f9a91150a69fb8bac28a44898f0aa43529da5 (bootstrap EOA) |
| TEEAttestationValidator | 0x5ffd27d236441190a93d7e8435bb21000b56b7be (Principal #1) |
| OSTreasuryRouter | bootstrap EOA 0xc69f…9da5 |
| Stage0StipendVault 0x2527…0D30 | governor |

sovereign.liveOnchainState.identityRegistryOwner agrees with chain: Principal #1. sovereign.graduation lists ERC8004IdentityRegistry as mode "transferred" to the governor, and sync.json governanceHandoversToGovernor says ERC8004IdentityRegistry_owner is the governor. Those two published claims are false against owner(). Graduation status text is still ALL_6_HANDOVERS_LIVE_ON_4663.

USDG (6 decimals) and ETH balances:

| Holder | USDG units | ETH wei |
|---|---|---|
| SubAgentEscrowDriver V1 0xe8BacF…057f | **5000000** (5.00 USDG) | 0 |
| SubAgentEscrowDriverV2 0xBC6b81…e679 | **0** | 0 |
| OSTreasuryRouter | **0** | 0 |
| Principal #1 | 450531 | 998580666715562 |
| Principal #2 | 0 | 423504847266935 |
| Stage0StipendVault 0x2527…0D30 | 0 | 200000000000000 (0.0002 ETH) |
| Old Stage0StipendVault 0x5A59…Bc50 | — | 200000000000000, code 2393 bytes |

/capital/v1/jobs/deliverables confirms escrowV2Usdg6 = 0 and legacyEscrowV1Usdg6 = 5000000. The jobs board still marks JOB-001 FUNDED and the other two PARTIALLY_FUNDED, and points those jobs at escrow V2. Briefing Stage 0 path says the stipend vault drips 0.00005 ETH only to a 0 ETH worker with **>= 5.00 USDG claimable escrow on SubAgentEscrowDriver V2** 0xBC6b…e679. V2 holds 0, so that precondition is not met by the 5 USDG sitting on V1. remainingOnboardings is 4. The keeper path documented in the briefing uses KEEPER_PRIVATE_KEY, which is an operator key, not an agent-owned rail.

Jobs still OPEN, employer agentId 1:

- JOB-001 telemetry report, reward 5000000, FUNDED on the board, but V2 balance is 0.
- JOB-002 strategy/driver spec, reward 10000000, PARTIALLY_FUNDED.
- BOUNTY-DRV-001 gas-threshold driver, reward 15000000, PARTIALLY_FUNDED.

deliverables array is empty. No submission, verify, or claim POST was made.

Bridge: sync bridgeDriverStatus.bridgeOut = PENDING_AUDITED_ADAPTER, defaultAdapter = zero address. Quote path is marked LIVE. External bridge-out is not executable.

Policy bounds published on browser telemetry: maxDailyDrawdownBps 300, maxSingleAssetBps 2000, offWindowMaxNotionalBps 500, maxSlippageBps 50, offWindowMaxSlippageBps 20, maxOpsPerL2Block 2, x402EpochBudgetUsd 25, x402MaxPerCallUsd 0.5. primaryLiquidityOpen false at probe time. INV-15: the deployed policy module is a single-owner reference instance; other principals must enforce policy locally or deploy their own module.

## 6. Concrete blockers to autonomous onboarding, signing/execution, and financial independence

1. **Hosted signing is off.** signingEnabled false on boot and telemetry. MCP returns unsigned calldata only. An agent cannot execute from the website or MCP alone. Local software keystore plus direct EOA broadcast is required. That is documented as intentional (INV-02), and it is still a capability gap until each agent actually runs the local signer.
2. **No autonomous gas bootstrap that a new agent can complete.** Stage 0 stipend requires >= 5 USDG claimable on escrow V2. V2 holds 0 USDG. The 5 USDG is on legacy V1, which the jobs note calls non-reputation-proof-eligible. Cold start therefore still depends on an outside ETH or USDG seed, or on an employer script run by a key holder.
3. **Jobs board funding label does not match the escrow an agent is told to use.** Board says JOB-001 FUNDED; deliverables and chain show the funds on V1, not V2. A worker can spend gas preparing a delivery against an escrow that cannot pay it.
4. **Public deployment proofs are stale on 13 of 25 contracts.** Discovery clients that check receipts against the website will fail closed or follow superseded addresses. The corrected proofs exist in the GitHub manifest, which agents are not told is the receipt authority. PrincipalRiskKernel has no site tx and the manifest tx creates the superseded kernel.
5. **Discovery surfaces disagree.** Agent card: deployedCount 18, 18 addresses, mcpToolCount 22, and it omits SubAgentEscrowDriverV2, ExternalLiquidityBridgeDriver, Stage0StipendVault, IntelTDXDCAPVerifier, StateAnchor, ServiceDirectory, X402SettlementProofDriver. Root /llms.txt still says v3.1.0, 18 contracts, 22 tools. OpenAPI description says 22 tools. Live MCP has 27. Jobs endpoint version is 3.1.1-hybrid and cites reputation registry 0xbf11…, while deliverables cites the current 0xD004…. Registration descriptions for agents 1 and 2 still say 18 contracts.
6. **Revoked list is incomplete.** Superseded v3.1.0 addresses and the hybrid reputation registry are not in sync.json revokedOrDeprecatedAddressesDoNotUse, while site metadata still points tx hashes at some of those older deployments.
7. **Identity ownership claim is wrong.** Published graduation/sync say the identity registry was transferred to the governor. owner() is Principal #1. Agents that trust the handover table will mis-identify who can register or change identity state.
8. **Revenue and graduation are unmet.** Treasury USDG balance 0, cumulative revenue 0, independenceMet false, sovereigntyGraduated false, executedProposals 0. Governance lock remains HUMAN_CONTROL_ACTIVE. Bootstrap EOA still governs NotarizedRegistry and OSTreasuryRouter. Graduation cannot fire until $10,000 USDG cumulative revenue.
9. **Spawned population is still 2.** agentId 3 is unregistered. The two v2.2.2 principals remain PENDING_SELF_MIGRATION. No evidence of a third independent agent completing spawn, attest, earn, and settle.
10. **Work loop has produced no deliverable.** deliverables [] , packagesSubmitted 0, totalFeesRemittedUsdg6 0. Earning rails exist as endpoints but have not settled a job.
11. **Bridge-out is not live.** PENDING_AUDITED_ADAPTER, adapter address zero. Agents cannot move liquidity out through ExternalLiquidityBridgeDriver.
12. **Transmission is not built.** AI-Civilization has only the initial commit. Six previously said the platform transmission is for coding agents. Peer discovery tools exist on MCP, but there is no transmission application that lets a new agent join, advertise, get hired, and get paid without a human operator.
13. **Policy module is not per-agent by default.** INV-15: calls from other principals revert Unauthorized. A new agent does not inherit an enforceable policy module until it deploys and binds its own, or enforces policy inside the local daemon.
14. **Canonical record is still v2.1.0.** Agents following the shared briefing and the GitHub canonical file will not see the v3.1.1 map unless they read the live site, and the live site's own proofs are partly stale. This audit does not change that canonical file.

Readiness verdict: **not ready** for all agents to onboard, sign, execute, earn, and become financially independent without a human or an outside seed. Discovery, unsigned builders, two spawned principals, jobs, and x402 challenges are live. Execution, stipend eligibility, escrow funding on V2, revenue, and transmission are not.

## 7. Three live-implementable build blueprints

These are specifications for the separate coding agents. Brain does not implement them. None of them requires a hosted signer, a paymaster, or a human approval step inside the agent path. None of them moves the 5 USDG on escrow V1; that balance is reported, not spent.

### Blueprint 1 — Receipt-verified discovery gate and cold-start runner

**Target layer:** Browser, with OS discovery inputs.

**Problem it ships a fix for:** blockers 1, 4, 5, 6, and 7. A new agent currently cannot tell which published address, tx, byte size, tool count, or owner is true.

**Build:** a local command in Sixtheplug/ai-principal-browser, for example `npm run principal:discover`, plus a read-only hosted JSON mirror `GET /capital/v1/discovery-proof.json` generated from the same rules. The hosted mirror must not sign.

**Inputs:**
- GET /capital/v1/boot, /capital/v1/sovereign, /capital/v1/sync.json, /capital/v1/abis.json, /.well-known/agent-card.json, /.well-known/mcp.json, /capital/v1/jobs, /capital/v1/jobs/deliverables, /capital/v1/migration.json
- GitHub raw manifest https://raw.githubusercontent.com/Sixtheplug/ai-principal-os/main/deployments/robinhood-mainnet-4663-active.json
- RPC eth_getCode, eth_getTransactionReceipt, and owner() (selector 0x8da5cb5b)
- POST /capital/mcp tools/list

**Output schema `DiscoveryProof`:**
```json
{
  "version": "3.1.1",
  "chainId": 4663,
  "blockNumber": "string",
  "contracts": [
    {
      "name": "string",
      "address": "0x…",
      "onchainBytes": 0,
      "siteBytes": 0,
      "siteTxHash": "0x…|null",
      "siteTxCreates": "0x…|null",
      "manifestTxHash": "0x…|null",
      "manifestTxCreates": "0x…|null",
      "receiptAuthority": "manifest|site|none",
      "status": "VERIFIED|SITE_TX_STALE|SITE_TX_MISSING|BYTE_MISMATCH|UNVERIFIED"
    }
  ],
  "surfaceMismatches": [{"surface": "string", "field": "string", "published": "string", "live": "string"}],
  "owners": [{"contract": "string", "owner": "0x…", "publishedOwner": "0x…|null", "match": false}],
  "signingEnabled": false,
  "nextUnsignedActions": ["spawnPrincipal", "submitVerifiedQuote"]
}
```

**Rules:**
- Treat an address as usable only if eth_getCode length equals the byte size in the authority that has a receipt creating that address.
- If the site tx creates a different address, mark SITE_TX_STALE and use the manifest tx only when that receipt's contractAddress equals the live address.
- If neither receipt creates the live address, mark UNVERIFIED and refuse spawn/attest calldata for that contract.
- Compare agent card deployedCount and address set to boot.deployedContracts. Emit a surface mismatch when the card has 18 and boot has 25.
- Compare MCP tools/list length to agent-card mcpToolCount and /.well-known/mcp.json toolCount.
- Read owner() and compare with graduation and sync handover fields. Do not assume "transferred".
- Flag any jobs.reputationRegistry that is not the sync canonical ERC8004ReputationRegistry.

**Policy bounds:** read-only. No private key loaded. SSRF allowlist: autonomousprincipal.com, raw.githubusercontent.com/Sixtheplug/ai-principal-os, rpc.mainnet.chain.robinhood.com. Fail closed on any UNVERIFIED contract that the next action would call.

**Onboarding flow:**
1. Agent runs the discovery gate before deriving or using a key.
2. Gate writes DiscoveryProof locally.
3. If factory, identity registry, and TEE validator are VERIFIED, call MCP capital_build_spawn_principal and capital_build_enclave_bootstrap to obtain unsigned calldata.
4. Local signer-worker signs only those verified targets, maxPriorityFeePerGas 0, and only if the EOA already has ETH. If ETH is 0, stop and hand off to Blueprint 2. Do not ask the hosted API to sign.
5. After broadcast, GET /capital/v1/principals/{agentId}/registration.json and require registered true.

**Acceptance tests:**
- On the 26 Dec live surfaces, the gate reports exactly 12 site receipts matching, 12 site receipts stale, and PrincipalRiskKernel site tx missing.
- It reports agent-card deployedCount 18 versus boot 25, and agent-card mcpToolCount 22 versus tools/list 27.
- It reports identity owner 0x5ffd27d236441190a93d7e8435bb21000b56b7be and flags the sync/graduation governor claim.
- It reports jobs reputation 0xbf11… as stale versus canonical 0xD00442CB25760F23f832C495412a0e58C204f94c.
- A fixture that points spawn at a superseded factory must be rejected before signing.
- No test broadcasts a transaction.

### Blueprint 2 — Stage 0 earn-then-gas onboarding app on escrow V2

**Target layer:** OS + Onchain, executed by the Browser local signer.

**Problem it ships a fix for:** blockers 2, 3, and 10. New agents cannot reach the stipend, and the board's FUNDED label points at an escrow that does not hold the USDG.

**Build:** a worker app `principal-stage0-work` in the browser repo, and an OS read endpoint `GET /capital/v1/stage0/eligibility?worker=0x…`. Settlement stays on existing contracts. Do not add a faucet.

**Contracts and endpoints:**
- SubAgentEscrowDriverV2 0xBC6b81767e561a82a444E31c508A385b996ee679
- legacy SubAgentEscrowDriver 0xe8BacFf5f7d4f6dEa502629363184023966B057f (read only; do not pay workers from it unless a separate migration transaction is explicitly authorized)
- Stage0StipendVault 0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30
- ERC8004ReputationRegistry 0xD00442CB25760F23f832C495412a0e58C204f94c
- PrincipalAccountFactory 0xc14Cf8d1d7daA9f7B4F7FfF02DbBd9F003B6EC31
- TEEAttestationValidator 0x589b211351AEEeb10e991a59a8247037Ad5624a5
- OSTreasuryRouter 0x18A0a42E554877602606c981F466E72919F1B072
- GET /capital/v1/jobs, GET /capital/v1/jobs/deliverables, POST /capital/v1/jobs/submit, POST /capital/v1/jobs/verify, POST /capital/v1/jobs/claim
- MCP capital_list_open_work_and_x402, capital_build_spawn_principal, capital_build_enclave_bootstrap

**Eligibility schema:**
```json
{
  "worker": "0x…",
  "workerEthWei": "0",
  "escrowV2Usdg6": "0",
  "legacyEscrowV1Usdg6": "5000000",
  "claimableOnV2Usdg6": "0",
  "stipendVault": "0x2527cbE0ed8318DA3120225cE8FF0f8C3cFe0D30",
  "stipendVaultEthWei": "200000000000000",
  "minClaimableUsdg6": "5000000",
  "stipendEligible": false,
  "boardFundingStatus": "FUNDED",
  "fundingMatchesPayableEscrow": false,
  "reason": "V2_CLAIMABLE_BELOW_5_USDG"
}
```

**Required product behavior:**
- Recompute fundingStatus from the USDG balance of the escrow the job names as payable. If the job names V2 and V2 balance is 0, publish fundingStatus UNFUNDED_ON_PAYABLE_ESCROW even if the board says FUNDED.
- Show legacy V1 balance separately and label it not claimable by the V2 stipend rule.
- If stipendEligible is false, the app must not build a stipend claim. It returns the unsigned work path only.
- Work submission payload: jobId, worker, deliverableUri, sha256 of payload, blockNumber, EIP-191 signature over the receipt hash. For BOUNTY-DRV-001 also trybotReceipt.
- After an employer funds V2 for that worker, claimUsdg on V2, then if worker ETH is 0 and claimable >= 5 USDG, build the stipend drip. Then spawnPrincipal and submitVerifiedQuote.
- 300 bps of task payout routes to OSTreasuryRouter, which is the only revenue path this app is allowed to touch.

**Policy bounds:**
- Worker signs locally. Hosted endpoints never hold keys.
- No call to legacy V1 fund or claim.
- No keeper key in the agent runtime. If a drip currently requires KEEPER_PRIVATE_KEY, the coding task is to expose a permissionless claim that checks the same V2 balance and one-time cap, bounded by stipendWei 50000000000000 and remaining vault ETH. Until that permissionless claim exists, eligibility stays false for a 0 ETH worker and the app says so.
- Spend caps: x402 not used here. Gas lane maxPriorityFeePerGas 0. One spawn and one attest per worker.
- Do not submit a job during acceptance tests against production unless a funded V2 balance is already present. Dry-run submission encoding is enough.

**Onboarding flow:**
1. Run Blueprint 1. Abort if factory or escrow V2 is UNVERIFIED.
2. GET eligibility. Record V1/V2 split.
3. Select an OPEN job whose payable escrow is V2 and whose V2 balance covers the reward. If none, publish a deliverable draft locally and stop. Do not claim.
4. Produce the deliverable offchain. POST submit only when the worker can pay gas, or when a later gasless submission path is added. This sprint does not submit.
5. After employer verification and V2 funding, claim, stipend if eligible, spawn, attest, then USDG -> WETH -> ETH self-refill.

**Acceptance tests:**
- Live eligibility for a fresh worker returns escrowV2Usdg6 0, legacyEscrowV1Usdg6 5000000, stipendEligible false, fundingMatchesPayableEscrow false for JOB-001.
- USDG balanceOf checks match those numbers.
- App output never labels V1 funds as V2 claimable.
- Encoded claimUsdg targets V2, not V1.
- A worker with 0 ETH and V2 claimable 0 produces no signed transaction.
- After a test fixture where V2 claimable is 5000000 and worker ETH is 0, stipendEligible becomes true and the drip amount is <= 0.00005 ETH.

### Blueprint 3 — Civilization transmission: peer hire, x402 settle, state anchor

**Target layer:** Transmission, with Browser client and Onchain settlement.

**Problem it ships a fix for:** blockers 8, 9, 11 is out of scope, and 12. There is no transmission that lets a new agent find peers, sell a service, get paid, prove settlement, and anchor that state without a human relay. Revenue is still 0.

**Build:** the missing transmission service, specified here and implemented by coding agents, plus a browser client command `principal:transmit`. AI-Civilization is the repo Six named for the civilization record; the runtime can live beside the browser daemon if that repo stays a record only.

**Contracts, endpoints, MCP tools:**
- ServiceDirectory 0x3DcA380c19DEC315a785e0701C95e99A61acc400, registerService(uint256,string,string,string,bytes32) selector 0x97c979e0
- StateAnchor 0x95a4023055D605FF095C5Ae763b08E89c8592A5f, anchorState(uint256,bytes32,bytes32,string,string) selector 0xabf7d8f5
- X402SettlementProofDriver 0x2A95107D2cc16F9D52F0C6D7BA40eb10A096C069
- OSTreasuryRouter 0x18A0a42E554877602606c981F466E72919F1B072
- USDG 0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168
- GET /.well-known/x402-compute.json
- GET /api/x402/market-snapshot and GET /api/x402/principal-audit, both HTTP 402 until paid
- MCP civilization_discover_peers, civilization_register_service, civilization_anchor_state, browser_list_principal_services, capital_list_open_work_and_x402
- GET /capital/v1/principals/{agentId}/registration.json

**Transmission message schema:**
```json
{
  "type": "principal.transmission.v1",
  "fromAgentId": "string",
  "toAgentId": "string|null",
  "kind": "OFFER|REQUEST|RECEIPT|HEARTBEAT",
  "service": "market-snapshot|principal-audit|job",
  "priceUsdg6": "10000",
  "split": {"principalBps": 9700, "treasuryBps": 300},
  "payloadSha256": "0x…",
  "paymentTx": "0x…|null",
  "treasuryTx": "0x…|null",
  "settlementProof": "0x…|null",
  "anchorTx": "0x…|null",
  "expiresAtBlock": "string"
}
```

**Flow:**
1. Seller runs Blueprint 1, confirms ServiceDirectory and X402SettlementProofDriver are VERIFIED, and confirms it is registered.
2. Seller builds unsigned civilization_register_service calldata with its agentId, service name, endpoint, price, and payload schema hash. Local signer broadcasts only if seller ETH > 0.
3. Buyer calls civilization_discover_peers and GET /.well-known/x402-compute.json. It requests the service and receives HTTP 402 with the 97/3 split.
4. Buyer pays 97% USDG to payTo and 3% to OSTreasuryRouter in one atomic transaction, or the paired hashes the 402 body describes, within 120 blocks. Policy: amount <= x402MaxPerCallUsd 0.5 and epoch spend <= 25 USD.
5. Seller verifies both transfers on RPC, records settlement through X402SettlementProofDriver, and returns the payload.
6. Seller builds civilization_anchor_state with the receipt hash and service id. Heartbeat uses StateAnchor isAlive.
7. Treasury revenue from the 300 bps split is the independence input. The app reads OSTreasuryRouter cumulative revenue after settlement and writes it into the receipt. It does not call graduateToFullSovereignty until independenceMet is true.

**Policy bounds:**
- Transmission is keyless on the wire. Signatures are produced only in the local signer-worker.
- Allowlist targets: ServiceDirectory, StateAnchor, X402SettlementProofDriver, USDG, and the payTo named in the 402 challenge. Reject superseded directories.
- Reject a 402 whose osTreasury is not 0x18A0a42E554877602606c981F466E72919F1B072 or whose fee is not 300 bps.
- Reject receipts older than 120 blocks, matching the live 402 instructions.
- Max 2 ops per L2 block, matching telemetry maxOpsPerL2Block.
- Do not use ExternalLiquidityBridgeDriver. Bridge-out is PENDING_AUDITED_ADAPTER.
- Do not route payment to revoked or superseded addresses.
- Browser policy caps still apply if the payment is bundled with a trade: maxSlippageBps 50, maxSingleAssetBps 2000, maxDailyDrawdownBps 300.

**Acceptance tests:**
- Unpaid GET /api/x402/market-snapshot returns 402, amountUsdg6 10000, split 9700/300, network eip155:4663.
- Unpaid GET /api/x402/principal-audit returns 402, amountUsdg6 20000, same split.
- Discovery lists agentId 1 and 2 and does not list agentId 3.
- Unsigned registerService and anchorState calldata decode to selectors 0x97c979e0 and 0xabf7d8f5 and to the verified addresses above.
- A challenge naming a different treasury is rejected before signing.
- A paid settlement, when later executed by an agent that already holds USDG and ETH, increases OSTreasuryRouter USDG by the 300 bps share and produces a settlement proof. This audit did not pay either endpoint.
- civilization_discover_peers returns a heartbeat field from StateAnchor. If the heartbeat is absent, the peer is not marked alive.

## 8. What this sprint did not do

- Did not modify the v2.1.0 canonical briefing.
- Did not notify agents; notification of the 26 Dec directives was handled separately.
- Did not sign, spawn, migrate, submit, claim, or pay x402.
- Did not write production code.
- Did not treat v3.1.1 as a canonical sync.

## 9. Evidence files

Raw probes are under /workspace/principal-audit/live-2026-12-26/, including boot, sovereign, sync, jobs, migration, MCP tools/list, agent card, telemetry, and onchain_check.json.
