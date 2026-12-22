# DeFi Vault Safety Brief — 2026-12-22

**No safety alerts on your holdings.** No incidents found for the Steakhouse USDT/USDC vaults or syrupUSDC, but a wave of hacks hit smaller DeFi protocols over the weekend.

## New since last brief (2026-12-21)

- **SAFETY (general):** 12 crypto projects were reportedly hacked over the weekend for nearly $20M (another tally says ~$13M); no Morpho, Maple or Steakhouse exposure found. [Protos](https://protos.com/weekend-wipeout-12-crypto-projects-hacked-for-nearly-20m/)
- **SAFETY (general):** DexFi lost over $1.2M (confirmed Dec 20) after two signing accounts were compromised; it says its Aave position is unaffected. [CryptoTimes](https://www.cryptotimes.io/2026/12/21/dexfi-hack-over-1-2m-reportedly-drained-aave-position-unaffected/)
- **NEW — OPERATIONAL (Aave V4):** Risk Stewards propose raising Core Hub USDT caps (Dec 21): Main Spoke add cap 200M to 320M, Ethena Spoke draw cap 185M to 300M. USDT there is 93% utilized with ~13.9M left to draw, and one USDe position borrows at a thin 1.06 health factor. [Aave forum](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-increases-on-aave-v4-2026-12-21/26819)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP was ~$0.76 on Dec 21, so LTV is ~61% by my estimate. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No call reported; BitRss "second margin call" headline still unconfirmed. [CoinDesk](https://www.coindesk.com/price/xrp)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; no Maple response found. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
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
- **Aave V4 SyrupUSDC Spoke draw-cap raise (50M→65M, proposed Dec 17):** more syrupUSDC looping; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **Aave V4 Core Hub USDT/USDC cap cuts (proposed Dec 16):** whale-concentration fix; not your holdings. [Aave forum](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-reductions-on-aave-v4-2026-12-16/26790)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)

**Bottom line:** Nothing to act on. Steakhouse vaults clean. syrupUSDC is still the one to watch: XRP would need to fall ~18% to reach the margin-call level, and exits have been slow.
