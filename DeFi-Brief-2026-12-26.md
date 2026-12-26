# DeFi Vault Safety Brief — 2026-12-26

**No safety alerts on your holdings.** No incidents found for the Steakhouse USDT/USDC vaults or syrupUSDC; a second swap service in two days was drained through old wallet approvals.

## New since last brief (2026-12-25)

- **NEW — SAFETY (check your wallet):** Swap aggregator Sifi was exploited for ~$235K through unlimited token approvals on Ethereum, Polygon and Optimism. Your vaults are not involved, but revoke any Sifi approval you have. [CryptoTimes](https://www.cryptotimes.io/2026/12/25/sifi-exploit-drains-235k-via-unlimited-token-approvals-on-polygon-optimism-ethereum/)
- **SAFETY (general):** Third-party Dogecoin bridge DOGE.GAY lost ~$4.9M to fake wrapped DOGE and is shut down; no link to your holdings found. [crypto.news](https://crypto.news/dogecoin-warns-users-after-4-9-million-third-party-bridge-hack/)
- **OPERATIONAL (Aave V3 Core):** An automatic borrow-cap limiter went live Dec 23 to slow hacker borrowing. It cut the USDC cap from ~2.65B to ~2.35B and USDT from 2.2B to ~1.99B; supply caps are unchanged. [Cryptopolitan](https://www.cryptopolitan.com/aave-borrow-limiter-511m-usdc-usdt-caps/)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP rose to ~$0.81 on Dec 25, so LTV is ~57% by my estimate. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No call reported; BitRss "second margin call" headline still unconfirmed. [CryptoTicker](https://cryptoticker.io/en/ripple-escrow-january-1-2027-xrp-price)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; no Maple response found. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawal speed:** Alea says requests have cleared in minutes again since Nov 10, though Bitquery still showed ~26h waits on Nov 15. Maple guarantees no maximum wait. [Alea](https://alearesearch.substack.com/p/maple-q3-2026-management-fee-buyback-tier)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight fixed-term lending:** one Steakhouse vault (High Yield USDC) uses it, with a 50% cap proposed for its Prime and High Yield vaults; no sign of it in yours. If cash is short, withdrawals may be paid as a loan claim. [CryptoSlate](https://cryptoslate.com/why-withdrawing-from-morpho-could-require-buying-someone-elses-debt/)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards (lapsed Dec 2):** a renewal to Apr 2, 2027 is proposed, but execution is still not confirmed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave V3 Core USDC supply-cap cut (5B to 4B, proposed Dec 22):** execution not confirmed; the USDT borrow-cap raise in the same post is overtaken by the new limiter (above). [Aave forum](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-12-22/26824)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave V4 SyrupUSDC Spoke draw-cap raise (50M→65M, proposed Dec 17):** more syrupUSDC looping; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **Aave V4 Main Spoke USDT cap raises (proposed Dec 24):** execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-increases-on-aave-v4-2026-12-24/26838)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Butter Network router exploit (~$2.8M-$3.2M):** no compensation plan yet; OKX has pulled its routes. Revoke any old approval. [CryptoTimes](https://www.cryptotimes.io/2026/12/25/okx-pulls-butter-network-routes-blames-bridge-bug-for-wallet-drain/)
- **DexFi hack:** loss now put at ~$1.62M across eight chains, up from $1.2M; no link to your holdings found. [TokenPost](https://www.tokenpost.com/news/technology/80196)
- **Supra bridge pause (Dec 18 exploit):** no update found; no link to your holdings. [KuCoin](https://www.kucoin.com/news/community/SUPRA/6b2a3f9633dda90007d3c8dd)

**Bottom line:** Nothing to do on your three vaults. Revoke any old Sifi or Butter Network approvals. For syrupUSDC, XRP would need to fall ~23% to reach the margin-call level.
