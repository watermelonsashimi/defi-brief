# DeFi Vault Safety Brief — 2026-12-07

**Safety watch: syrupUSDC (easing).** Dashboard data now backs the XRP-loan paydown (~$96.6M → ~$76.1M), so margin-call risk is lower. No liquidation or loss reported. Steakhouse USDT/USDC Morpho vaults clean.

## New since last brief (2026-12-06)

- **SAFETY (NEW, syrupUSDC):** The XRP-loan paydown is now backed by Maple dashboard data. The two loans total $76.08M (down from $96.61M) against ~$127.6M of XRP (Dec 6 snapshot); Maple itself has made no statement. [TokenPost](https://www.tokenpost.com/news/investing/69958) · [CryptoRank](https://cryptorank.io/news/feed/25285-will-xrp-recover-maple-loans)
- **OPERATIONAL (NEW, Aave):** About $350M USDC left an Aave USDC market on Dec 6, leaving ~422M USDC withdrawable. Single-source; the market was not named. [TokenPost](https://www.tokenpost.com/news/investing/69865)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (~$76M, maturity May 8, 2027):** XRP cover is ~168%; borrowers get 24h to fix a margin call, and a further XRP drop could re-trigger one. [CryptoSlate](https://cryptoslate.com/maple-locks-280m-in-xrp-collateral-and-upcoming-maturity-dates-threaten-liquidations/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; Maple has not disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal:** multi-day medians late Oct–Nov; up to 30 days max. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Aave Umbrella USDC/USDT backstop rewards expired Dec 2:** renewal still not confirmed executed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [DeFi Saver](https://blog.defisaver.com/defi-saver-newsletter-november/)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho Midnight Adapter:** audit contest closed Dec 3; Registry listing still pending. [CryptoBriefing](https://cryptobriefing.com/morpho-midnight-adapter-audit-competition/)
- **Hydration exploit (~1,421 ETH):** cause undisclosed; no link to holdings. [CoinGabbar](https://www.coingabbar.com/en/hydration-hack-news-eth-outflow-bounty-message-hdx-price)
- **Maverick Protocol suspected ~$180K exploit:** unconfirmed; no link to holdings. [CoinGape](https://coingape.com/maverick-protocol-hit-by-suspected-180k-exploit-on-ethereum-and-bnb-chain/)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave USDT0 liquidity crunch on Monad:** not Ethereum mainnet. [KuCoin](https://www.kucoin.com/news/insight/USDT/6aa9256c7d10fa0007cda2c0)

**Bottom line:** Steakhouse vaults clean. syrupUSDC's XRP-loan risk has eased with the paydown now in dashboard data, but concentration and slow exits remain; keep lead time.
