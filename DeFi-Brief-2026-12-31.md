# DeFi Vault Safety Brief — 2026-12-31

**No safety alerts on your holdings.** No incidents found for your three vaults; the main new event is a ~$36M-$39M Bittensor hack, with no link to them found.

## New since last brief (2026-12-30)

- **NEW — SAFETY (general, Bittensor):** The chain halted on Dec 30 after ~230,000 TAO was stolen; its co-founder blames a flaw in RISC Zero proof software. Avoid wrapped TAO, which fell ~77%. No Morpho, Maple or Aave losses found. [CoinDesk](https://www.coindesk.com/tech/2026/12/30/bittensor-founder-pledges-to-repay-users-after-reported-usd36-million-tao-hack)
- **NEW — SAFETY (Aave, positive):** Aave cleared its ~52,964 WETH (~$84M) Ethereum bad debt from April's Kelp hack on Dec 30. [CryptoTimes](https://www.cryptotimes.io/2026/12/30/aave-clears-83-7m-in-bad-debt-on-ethereum-from-kelp-dao-hack/)
- **OPERATIONAL (Steakhouse):** Almost 90% of its Morpho deposits are now in newer V2 vaults (Dec 29). Yours appear to be the older V1 type: check the Steakhouse app for an "Upgrade" tag. Steakhouse says V1 withdrawals still work. [Steakhouse](https://kitchen.steakhouse.financial/p/defi-markets-update-2026-12-29), [migration notice](https://x.com/SteakhouseFi/status/2042183980775018947)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP slipped to ~$0.74, so LTV is ~63% by my estimate, up from ~62%. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No new call found; BitRss "second margin call" headline still unconfirmed. [Nasdaq](https://nasdaq.com/articles/crypto-market-today-dec-30-bitcoin-holds-above-48000-fed-signals-more-pain-ahead)
- **Coinbase hack (issuer of cbBTC, collateral in both Steakhouse vaults):** still no official loss figure; Bitquery now traces up to ~$87.5M, and no public freeze of the Christmas funds. No cbBTC depeg or backing problem found. [Bitquery](https://bitquery.io/investigations/coinbase-hack)
- **Curve LlamaLend pause on new syrupUSDC-backed borrowing:** no vote result found, and turnout reports conflict; the borrowing cap was still zero on Dec 26. Not a Maple pause. [Coin Insider](https://www.coininsider.org/news/curve-llamalend-borrowing-pause-oracle-proposals/)
- **Market stress:** Bitcoin held around $48,300-$48,600 on Dec 30; no new bad debt found on Morpho or Aave. [Nasdaq](https://nasdaq.com/articles/crypto-market-today-dec-30-bitcoin-holds-above-48000-fed-signals-more-pain-ahead)
- **Curve soft-pause of ~100 older pools:** votes reportedly close Jan 3; no link to your holdings found. [BitcoinKE](https://bitcoinke.io/2026/12/curve-dao-votes-to-soft-pause-100-pools/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; no Maple response found. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawal speed:** Alea says requests have cleared in minutes again since Nov 10, though Bitquery still showed ~26h waits on Nov 15. Maple guarantees no maximum wait. [Alea](https://alearesearch.substack.com/p/maple-q3-2026-management-fee-buyback-tier)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight fixed-term lending:** Steakhouse confirms its High Yield USDC vault on Ethereum began using it in December; no sign of it in yours. If cash is short, withdrawals there may be paid as a loan claim. [Steakhouse](https://kitchen.steakhouse.financial/p/defi-markets-update-2026-12-29)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards (lapsed Dec 2):** a renewal to Apr 2, 2027 is proposed, but execution is still not confirmed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave Arbitrum Kelp shortfall:** ~29,835 WETH of bad debt remains, tied up in a New York court case; not Ethereum or your holdings. [CryptoNews](https://cryptonews.net/news/defi/33966413/)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave V3 Core USDC supply-cap cut (5B to 4B, proposed Dec 22):** execution not confirmed; the USDT borrow-cap raise in the same post is overtaken by the automatic limiter that went live Dec 23. [Aave forum](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-12-22/26824)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave V4 SyrupUSDC Spoke draw-cap raise (50M→65M, proposed Dec 17):** more syrupUSDC looping; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **Aave V4 Main Spoke USDT cap raises (proposed Dec 24):** execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-increases-on-aave-v4-2026-12-24/26838)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Butter Network router exploit:** outside investigators now put the loss at $4.05M-$4.32M, up from ~$3.2M. Compensation terms not found; revoke any old approval and ignore refund DMs. [FinanceFeeds](https://financefeeds.com/christmas-crypto-hacks-hit-13-projects/)
- **Sifi exploit (~$320K):** no compensation statement found; revoke approvals on all seven networks. [Tron Weekly](https://www.tronweekly.com/sifi-exploit-drains-320k-across-four/)
- **TAC bridge exploit (~$4.97M):** still paused at last report; no compensation process started. No link to your holdings found. [Cryptopolitan](https://www.cryptopolitan.com/tac-offers-bounty-again-after-exploit/)
- **DexFi hack:** loss now put at ~$1.62M across eight chains, up from $1.2M; no link to your holdings found. [TokenPost](https://www.tokenpost.com/news/technology/80196)
- **Supra bridge pause (Dec 18 exploit):** no update found; no link to your holdings. [KuCoin](https://www.kucoin.com/news/community/SUPRA/6b2a3f9633dda90007d3c8dd)

**Bottom line:** Nothing urgent on your three vaults. Check whether your Steakhouse positions are V1 and whether you want to move to V2. XRP would need to fall ~16% more to reach the syrupUSDC margin-call level (~17% yesterday).
