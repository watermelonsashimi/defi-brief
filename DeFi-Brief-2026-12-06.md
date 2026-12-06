# DeFi Vault Safety Brief — 2026-12-06

**Safety watch: syrupUSDC.** XRP-loan margin risk may have eased after a reported $20.7M borrower repayment (unconfirmed). No liquidation or loss reported. Steakhouse USDT/USDC Morpho vaults clean.

## New since last brief (2026-12-05)

- **SAFETY (NEW, syrupUSDC, unconfirmed):** Reports say a Maple borrower repaid ~$20.7M to avoid liquidation of its XRP collateral, cutting the debt to ~$76M. Margin call would now be ~$0.62 XRP and liquidation ~$0.56, against ~$0.67 now. Maple has not confirmed it, and earlier on-chain data showed no principal repaid. [ad-hoc-news](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/xrp-s-two-fronts-a-20-7-million-repayment-averts-defi-liquidation-while-lending-upgrade-stays/70650465) · [GazeWire](https://gazewire.com/economy/fintech-and-crypto/maple-finance-xrp-loans-near-margin-call-thresholds-after-collateral-drop)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (~$96.6M, maturities moved to May 2027):** no liquidation reported; margin-call notices are not public. [CryptoSlate](https://cryptoslate.com/xrp-is-just-2-2-away-from-triggering-a-margin-call-on-a-41-6-million-maple-finance-loan/)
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

**Bottom line:** Steakhouse vaults clean. If the repayment report holds, syrupUSDC's XRP-loan risk has eased, but the buffer is only ~7% above margin call; keep lead time on exits.
