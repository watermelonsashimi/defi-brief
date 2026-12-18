# DeFi Vault Safety Brief — 2026-12-18

**No safety alerts.** Steakhouse USDT/USDC Morpho vaults clean; syrupUSDC XRP loans still ~58% LTV with no margin call reported.

## New since last brief (2026-12-17)

- **NEW — OPERATIONAL (Aave V4 / syrupUSDC):** Risk Stewards propose raising the USDC draw cap on the V4 Arc Maple SyrupUSDC Spoke from 50M to 65M (Dec 17). That adds more syrupUSDC looping, and borrowing is concentrated: the top position holds ~35%. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **OPERATIONAL (Aave V4):** Risk Stewards propose cutting Core Hub caps (Dec 16): USDT add cap from 150M to 50M and draw cap from 80M to 45M, with USDC trimmed too. The aim is to stop one whale swinging rates; it does not touch your holdings. [Aave forum](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-reductions-on-aave-v4-2026-12-16/26790)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** ~58% LTV at the last snapshot (Dec 12; no newer figure). Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No call reported, so the BitRss "second margin call" headline is still unconfirmed. [crypto.news](https://crypto.news/xrp-backed-loans-at-maple-face-less-pressure-after-a-20-5-million-repayment/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; Maple has not disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal:** medians ran to several days late Oct–Nov, with a 30-day maximum. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight in vaults:** live since Dec 16; no Steakhouse adoption reported yet. If liquidity is short, withdrawals may be paid as a Midnight credit position instead of cash. [Morpho](https://morpho.org/blog/morpho-vaults-can-now-allocate-to-morpho-midnight)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards (lapsed Dec 2):** a renewal to Apr 2, 2027 is proposed, but execution is still not confirmed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)

**Bottom line:** No safety hits. Steakhouse vaults clean. syrupUSDC is still the one to watch: XRP moves, slow exits, and now more leverage stacked on it via Aave V4.
