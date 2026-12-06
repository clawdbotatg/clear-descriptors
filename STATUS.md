# Status

Made by `tools/status.py` from `status.json`. Don't edit by hand.

Stages: **draft** (here only) → **pr** (open on the registry) → **merged** (in the registry; wedgie.dev then takes the registry's copy) · **closed** (PR closed unmerged).

## Ours

| Descriptor | What | Stage | PR | On the wedgie |
|---|---|---|---|---|
| `registry/uniswap/calldata-UniswapV3NonfungiblePositionManager.json` | Uniswap V3 positions: add/remove liquidity, collect, multicall, on Ethereum, Optimism, Polygon, Base, Arbitrum | pr | [#3184](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3184) (on #3175) | ours |
| `registry/safe/calldata-ThisSafe.json` | Safe settings on this Safe: add/remove/swap owner, threshold, modules, guard, fallback handler | draft | — | ours |
| `registry/safe/calldata-MultiSend.json` | Safe MultiSend batches (ERC-8362): each call in the batch | draft | — | ours |
| `registry/safe/calldata-PasskeySignerFactory.json` | Safe passkey signer factory: create a passkey signer | draft | — | ours |
| `registry/candide/calldata-SocialRecovery-7d.json` | Candide recovery, 7-day module: helpers, votes, start, finish, cancel | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | ours |
| `registry/candide/calldata-SocialRecovery-14d.json` | Candide recovery, 14-day module: helpers, votes, start, finish, cancel | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | ours |
| `registry/candide/calldata-SocialRecovery-60d.json` | Candide recovery, 60-day module: helpers, votes, start, finish, cancel | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | ours |
| `registry/uniswap/calldata-SwapRouter02.json` | Uniswap SwapRouter02: swaps, multicall, unwrap/sweep, refund, wrap, on 5 chains | pr | [#3161](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3161) | ours |
| `registry/uniswap/calldata-UniversalRouter-v2.0.json` | Uniswap Universal Router v2.0 (ERC-8362 commands) | draft | — | ours |
| `registry/uniswap/calldata-UniversalRouter-v2.1.json` | Uniswap Universal Router v2.1 (ERC-8362 commands) | draft | — | ours |
| `registry/lifi/calldata-LIFIDiamond-swaps.json` | LI.FI same-chain swaps + swapTokensGeneric, receiver must be this Safe (senderAddress @.from) | draft | — | ours |
| `registry/candide/eip712-SocialRecovery-7d.json` | Candide recovery, 7-day module: a guardian's vote (signed message) | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | no |
| `registry/candide/eip712-SocialRecovery-14d.json` | Candide recovery, 14-day module: a guardian's vote (signed message) | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | no |
| `registry/candide/eip712-SocialRecovery-60d.json` | Candide recovery, 60-day module: a guardian's vote (signed message) | pr | [#3189](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3189) | no |
| `registry/compound/calldata-CometUSDCv3.json` | Compound v3 USDC market: supply, withdraw, on Ethereum and Base | pr | [#3190](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3190) | ours |
| `registry/spark/calldata-sUSDC-1.json` | Spark Savings USDC (ERC-4626) on chain 1 | pr | [#3190](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3190) | ours |
| `registry/spark/calldata-sUSDC-8453.json` | Spark Savings USDC (ERC-4626) on chain 8453 | pr | [#3190](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3190) | ours |
| `registry/safe/calldata-AnySafe.json` | Safe approveHash on any Safe: an owner Safe approves another Safe's tx on chain | draft | — | ours |
| `registry/morpho/calldata-MorphoBlue.json` | Morpho Blue, short: plain intents (Borrow, Put up collateral, Repay, Take back collateral, Lend, Withdraw); the market's tokens, oracle and rate model hidden (the amounts name the tokens); max loan-to-value kept; shares only when used | pr | [#3226](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3226) | ours |
| `registry/weth/calldata-weth.json` | WETH wrap/unwrap on Base and Optimism (0x4200…0006), beside Ethereum's | merged | [#3225](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3225) | registry's |
| `registry/ens/calldata-ETHRegistrar-v2.json` | ENS v2 name registration (commit, register; pays in USDC) | pr | [#3224](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3224) | ours |
| `registry/ens/calldata-ReverseRegistrar.json` | ENS primary name (setName) | pr | [#3224](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3224) | ours |
| `registry/ens/calldata-VerifiableFactory.json` | ENS v2 factory deployProxy (makes a name's resolver) | pr | [#3224](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3224) | ours |
| `registry/ercs/calldata-erc20-transferFrom.json` | ERC-20 transferFrom on any token (send from another account) | pr | [#3219](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3219) | ours |
| `registry/multicall/calldata-Multicall3.json` | Multicall3 aggregate3, aggregate3Value, aggregate, tryAggregate: each call inside | pr | [#3220](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3220) | ours |
| `registry/0x/calldata-AllowanceHolder.json` | 0x AllowanceHolder exec: what a swap may take, and the Settler call inside | pr | [#3221](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3221) | ours |
| `registry/relay/calldata-RelayRouter.json` | Relay router: multicall (swap or bridge) and its four cleanup functions | pr | [#3222](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3222) | ours |
| `registry/relay/calldata-RelayApprovalProxy.json` | Relay approval proxy transferAndMulticall | pr | [#3222](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3222) | ours |
| `registry/0x/calldata-Settler.json` | 0x Settler execute: receive at least, receiver. Today's feature-2 Settler per chain (0x Deployer ownerOf(2)); goes stale when 0x redeploys (wedgie-dev docs/PLAN-REDEPLOYED-CONTRACTS.md) | pr | [#3228](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3228) | ours |
| `registry/llamapay/calldata-LlamaPay-USDC-1.json` | LlamaPay USDC streams on Ethereum (deposit, withdraw, start/pause/cancel/change a stream) | merged | [#3227](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3227) | registry's |
| `registry/compound/calldata-CometWETHv3.json` | Compound v3 WETH market: supply, withdraw, on Ethereum and Base | pr | [#3229](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3229) | ours |
| `registry/metamask/calldata-MetaSwap.json` | MetaMask swap router (9 chains): send, receive at least, route | pr | [#3230](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3230) | ours |
| `registry/metamask/calldata-MetaBridge.json` | MetaMask bridge router (9 chains): send, to chain, route | pr | [#3230](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3230) | ours |
| `registry/uniswap/calldata-Permit2.json` | Permit2 approve: spender, amount (max = Unlimited), until when | merged | [#3231](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3231) | registry's |
| `registry/circle/calldata-TokenMessengerV2.json` | Circle CCTP V2 USDC bridge (6 chains): amount, destination domain, recipient, max fee | merged | [#3234](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3234) | registry's |
| `registry/swft/calldata-SwftSwap.json` | SWFT cross-chain swap: the registry's, notes cut to 32 bytes | draft | — | ours |
| `registry/base/calldata-OptimismPortal2.json` | Base OptimismPortal2 (L1 deposits): the registry's, note cut to 32 bytes | draft | — | ours |
| `registry/cow-protocol/calldata-GPv2Settlement.json` | CoW Protocol settlement: switch an order on or off (setPreSignature), cancel one for good (invalidateOrder), on 7 networks | draft | — | ours |
| `registry/cow-protocol/calldata-ComposableCoW.json` | CoW standing orders in ComposableCoW (TWAP, stop loss): place, remove, on Ethereum and Base | draft | — | ours |
| `registry/safe/calldata-AllowanceModule.json` | Safe's AllowanceModule v0.1.0 (spending limits): give, end, take an allowance, on Ethereum and Base | draft | — | ours |

## Hidden by hand

None.

## Hidden: clear-review F

A function graded F (its screen says something untrue or unreadable) isn't shown: the wedgie says it can't read it. Undo one with `unhide` in status.json.

243 functions in 68 files (2543 chain:address:function entries in show.json).

| Descriptor | F functions | Chains | Audited |
|---|---|---|---|
| `registry/ekubo/calldata-VeToken.json` | 35 | 2 |  |
| `registry/ekubo/calldata-Ve33Positions.json` | 23 | 2 |  |
| `registry/ekubo/calldata-Positions.json` | 22 | 7 |  |
| `registry/ekubo/calldata-Orders.json` | 19 | 7 |  |
| `registry/ekubo/calldata-MEVCaptureRouter.json` | 13 | 18 |  |
| `registry/okx/calldata-OkxDexRouterV1.0.7-multi-commission.json` | 13 | 24 |  |
| `registry/okx/calldata-OkxDexRouterV1.0.8-suffix-compat.json` | 13 | 25 |  |
| `registry/1inch/calldata-AggregationRouterV6.json` | 7 | 13 |  |
| `registry/quickswap/calldata-QuickSwap.json` | 6 | 1 |  |
| `registry/uniswap/calldata-UniswapV3Router02.json` | 6 | 1 |  |
| `registry/1inch/calldata-AggregationRouterV5.json` | 4 | 6 |  |
| `registry/gondi/calldata-MultiSourceLoan-v3_0.json` | 4 | 1 |  |
| `registry/lens/eip712-lens-lenshub.json` | 4 | 1 |  |
| `registry/1inch/calldata-AggregationRouterV4-eth.json` | 2 | 1 | yes |
| `registry/ekubo/calldata-Ve33Periphery.json` | 2 | 2 |  |
| `registry/ethena/calldata-ethena.json` | 2 | 1 | yes |
| `registry/flyingtulip/calldata-PftMarketplace.json` | 2 | 1 |  |
| `registry/gondi/calldata-MultiSourceLoan-v3_1.json` | 2 | 3 |  |
| `registry/lens/eip712-lens-token-handle-registry.json` | 2 | 1 |  |
| `registry/lifi/calldata-LIFIDiamond.json` | 2 | 55 |  |
| `registry/morpho/calldata-VaultBundlesV1.json` | 2 | 46 |  |
| `registry/morpho/calldata-clearstar-CSUSDC-8453.json` | 2 | 1 |  |
| `registry/ondo-finance/calldata-GMTokenManager.json` | 2 | 2 |  |
| `registry/opencover/calldata-Quote.json` | 2 | 5 |  |
| `registry/paraswap/calldata-AugustusSwapper-v6.2.json` | 2 | 10 |  |
| `registry/safe/calldata-Safe-1.3.0.json` | 2 | 8 |  |
| `registry/safe/calldata-Safe-1.5.0.json` | 2 | 68 |  |
| `registry/safe/calldata-SafeL2-1.3.0.json` | 2 | 8 |  |
| `registry/safe/calldata-SafeL2-1.4.1.json` | 2 | 7 |  |
| `registry/safe/calldata-SafeL2-1.5.0.json` | 2 | 65 |  |
| `registry/safe/calldata-SafeMigration-1.4.1.json` | 2 | 7 | yes |
| `registry/safe/calldata-SafeMigration-1.5.0.json` | 2 | 65 | yes |
| `registry/1inch/calldata-AggregationRouterV3.json` | 1 | 3 | yes |
| `registry/1inch/calldata-AggregationRouterV4.json` | 1 | 2 | yes |
| `registry/HyperDiscipline/eip712-CommitIntent.json` | 1 | 1 |  |
| `registry/aave/calldata-lpv2.json` | 1 | 3 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4_1-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4_2-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4_3-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4_4-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-exhibition-v4_5-0.json` | 1 | 1 |  |
| `registry/feral-file/calldata-feralfile-vault-v2-0.json` | 1 | 1 |  |
| `registry/flyingtulip/eip712-LeverageRfqEngine.json` | 1 | 2 |  |
| `registry/gondi/calldata-PurchaseBundler-v3_1.json` | 1 | 1 |  |
| `registry/kyberswap/calldata-MetaAggregationRouterV2.json` | 1 | 18 |  |
| `registry/lido/calldata-wstETH-referral-staker.json` | 1 | 1 | yes |
| `registry/morpho/calldata-MorphoBundlerV3.json` | 1 | 2 |  |
| `registry/morpho/calldata-VaultExitBundlesV1.json` | 1 | 46 |  |
| `registry/opensea/eip712-opensea.json` | 1 | 1 |  |
| `registry/paraswap/eip712-Velora-DeltaV2.json` | 1 | 6 |  |
| `registry/permit/eip712-permit-polygon-bridged-usdc.json` | 1 | 1 |  |
| `registry/permit/eip712-permit-polygon-usdt.json` | 1 | 1 |  |
| `registry/rarible/eip712-rarible-exchange-v2-meta-tx.json` | 1 | 1 |  |
| `registry/rarible/eip712-rarible-exchange-v2.json` | 1 | 2 |  |
| `registry/safe/calldata-BatchExecutor.json` | 1 | 6 |  |
| `registry/safe/calldata-Safe-1.4.1.json` | 1 | 7 |  |
| `registry/safe/eip712-Safe-1.3.0.json` | 1 | 8 |  |
| `registry/safe/eip712-Safe-1.4.1.json` | 1 | 7 |  |
| `registry/safe/eip712-Safe-1.5.0.json` | 1 | 68 |  |
| `registry/safe/eip712-SafeL2-1.3.0.json` | 1 | 8 |  |
| `registry/safe/eip712-SafeL2-1.4.1.json` | 1 | 7 |  |
| `registry/safe/eip712-SafeL2-1.5.0.json` | 1 | 65 |  |
| `registry/smartcredit/eip712-smartcredit.json` | 1 | 1 |  |
| `registry/swissborg/calldata-NttManager.json` | 1 | 1 |  |
| `registry/threshold/calldata-Bridge.json` | 1 | 1 |  |
| `registry/yieldxyz/calldata-yieldxyz-pol-validator.json` | 1 | 1 | yes |
| `registry/yieldxyz/calldata-yieldxyz-usde-vault.json` | 1 | 1 |  |

## The registry

| | Files |
|---|---|
| calldata descriptors | 677 |
| audited (Cyfrin) | 164 |
| graded by clear-review | 738 |
| with an F function | 68 |
