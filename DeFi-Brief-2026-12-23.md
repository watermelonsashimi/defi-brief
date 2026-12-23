# DeFi Vault Safety Brief — 2026-12-23

**No safety alerts on your holdings.** One change to watch: Steakhouse has started fixed-term lending in a sister vault, which can slow withdrawals there.

## New since last brief (2026-12-22)

- **NEW — OPERATIONAL (Steakhouse):** Its first Morpho Midnight fixed-term loan is live: $2M until Jan 29, from the High Yield USDC vault on Ethereum, not your vaults. [Steakhouse](https://kitchen.steakhouse.financial/p/defi-markets-update-2026-12-22)
- **NEW — OPERATIONAL (Steakhouse):** It proposed Midnight limits for its Prime and High Yield vaults: max 50% of assets, with loans up to 95 days (Prime) or 180 days (High Yield). Your two vaults are not named in the coverage. [CryptoSlate](https://cryptoslate.com/why-withdrawing-from-morpho-could-require-buying-someone-elses-debt/)
- **NEW — OPERATIONAL (Aave V3 Core):** Risk Stewards propose raising the USDT borrow cap 2.1B to 2.2B (92% used) and cutting the USDC supply cap 5B to 4B (55% used). [Aave forum](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-12-22/26824)
- **SAFETY (general):** Supra paused its bridge and automation after a Dec 18 exploit; no link to your holdings found. [KuCoin](https://www.kucoin.com/news/community/SUPRA/6b2a3f9633dda90007d3c8dd)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP was ~$0.75 on Dec 22, so LTV is ~62% by my estimate. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No call reported; BitRss "second margin call" headline still unconfirmed. [LiteFinance](https://www.litefinance.org/blog/analysts-opinions/ripple-price-prediction-forecast/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; no Maple response found. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal:** medians ran to several days late Oct–Nov, with a 30-day maximum. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight in vaults:** now used by one Steakhouse vault (see above); if liquidity is short, withdrawals may be paid as a Midnight credit position instead of cash. [Morpho](https://morpho.org/blog/morpho-vaults-can-now-allocate-to-morpho-midnight)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards (lapsed Dec 2):** a renewal to Apr 2, 2027 is proposed, but execution is still not confirmed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave V4 SyrupUSDC Spoke draw-cap raise (50M→65M, proposed Dec 17):** more syrupUSDC looping; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **Aave V4 Core Hub USDT/USDC cap cuts (proposed Dec 16):** whale-concentration fix; not your holdings. [Aave forum](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-reductions-on-aave-v4-2026-12-16/26790)
- **Aave V4 Core Hub USDT cap raises (proposed Dec 21):** USDT there was 93% utilized; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-increases-on-aave-v4-2026-12-21/26819)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **DexFi hack:** loss now put at ~$1.62M across eight chains, up from $1.2M; no link to your holdings found. [TokenPost](https://www.tokenpost.com/news/technology/80196)

**Bottom line:** Nothing to act on. Watch whether Steakhouse extends fixed-term lending to your vaults. For syrupUSDC, XRP would need to fall ~17% to reach the margin-call level.
