# DeFi Vault Safety Brief — 2026-12-15

**No safety alerts.** Steakhouse USDT/USDC Morpho vaults clean; syrupUSDC XRP loans still ~58% LTV with no margin call reported.

## New since last brief (2026-12-14)

- **OPERATIONAL (Aave):** A Direct-to-AIP forum post (~Dec 12) proposes winding down deprecated Aave V3 stablecoin markets. About $238.1k of USDC is still supplied there, of which ~$97.9k is withdrawable now. It does not touch Ethereum Core or your holdings, and I could not open the post directly to check it. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC on Dec 9, maturity May 8, 2027):** ~58% LTV (XRP ~$0.77 on Dec 11) against a 75% margin call (~$0.62 XRP) and 83% liquidation (~$0.56); no call reported, so the BitRss "second margin call" headline stays unconfirmed. [crypto.news](https://crypto.news/xrp-backed-loans-at-maple-face-less-pressure-after-a-20-5-million-repayment/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; Maple has not disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal:** multi-day medians late Oct–Nov; up to 30 days max. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight Adapter:** audit contest closed Dec 3; Registry listing still pending. [CryptoBriefing](https://cryptobriefing.com/morpho-midnight-adapter-audit-competition/)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards expired Dec 2:** renewal still not confirmed executed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)

**Bottom line:** Quiet day. Steakhouse vaults clean; syrupUSDC remains the one to watch for XRP moves and slow exits, so keep lead time.
