# DeFi Vault Safety Brief — 2026-12-05

**No safety alerts on holdings, but a Maple collateral risk is building.** Steakhouse USDT/USDC Morpho vaults clean; XRP-backed Maple USDC loans are near margin-call levels (no default).

## New since last brief (2026-12-04)

- **SAFETY (NEW, Maple):** XRP-backed Maple USDC loans of $41.6M and $55M are ~2.2% and ~3.9% from the 75% LTV margin-call level, down from ~15% buffer on Nov 26. No principal repaid, maturities pushed to May 2027. Pool not confirmed, so this could touch syrupUSDC. [KuCoin](https://www.kucoin.com/news/flash/xrp-2-2-away-from-triggering-margin-call-on-41-6m-maple-finance-loan)
- **OPERATIONAL (Morpho):** Tether made USDT live on Morpho Midnight fixed-rate lending (Dec 3); no Steakhouse vault change announced. [crypto.news](https://crypto.news/tether-usdt-morpho-midnight-fixed-rate-lending)
- **GENERAL (NEW, unconfirmed):** TenArmor flagged a suspected ~$180K Maverick Protocol exploit on Ethereum/BNB on Dec 4; no Morpho/Maple/Aave link. [CoinGape](https://coingape.com/maverick-protocol-hit-by-suspected-180k-exploit-on-ethereum-and-bnb-chain/)

## Still active / unresolved

- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a written no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; Maple has not disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal:** multi-day medians late Oct–Nov; up to 30 days max. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC outflows:** collateral ratio ~155%; no loss or default. [CryptoSlate](https://cryptoslate.com/bitquery-counted-400-fewer-btc-in-maples-disclosed-wallets-than-maple-reported/)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Aave Umbrella USDC/USDT backstop rewards expired Dec 2:** renewal to Apr 2, 2027 is still listed as proposed, not executed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [DeFi Saver](https://blog.defisaver.com/defi-saver-newsletter-november/)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho Midnight Adapter:** audit contest closed Dec 3; Registry listing still pending. [CryptoBriefing](https://cryptobriefing.com/morpho-midnight-adapter-audit-competition/)
- **Hydration exploit (~1,421 ETH):** cause undisclosed, bounty offered; no link to holdings. [CoinGabbar](https://www.coingabbar.com/en/hydration-hack-news-eth-outflow-bounty-message-hdx-price)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave USDT0 liquidity crunch on Monad:** not Ethereum mainnet. [KuCoin](https://www.kucoin.com/news/insight/USDT/6aa9256c7d10fa0007cda2c0)

**Bottom line:** Steakhouse vaults are clean. Watch Maple: another XRP dip could trigger margin calls on ~$97M of USDC loans that may sit in syrupUSDC, on top of the concentration and slow-exit risks already flagged, so keep exit lead time.
