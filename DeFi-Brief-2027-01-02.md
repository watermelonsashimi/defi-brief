# DeFi Vault Safety Brief — 2027-01-02

**No safety alerts on your holdings.** No incidents found for your three vaults; outside risks are a ~$12M Relay bridge hack and a fresh crypto sell-off.

## New since last brief (2027-01-01)

- **NEW — SAFETY (market):** Bitcoin fell ~5% to below $47,000 as US-Israeli strikes on Iran resumed, thinning collateral cushions behind all three vaults. No new bad debt on Morpho, Maple or Aave found. [MLQ](https://mlq.ai/news/bitcoin-slides-below-47000-as-us-and-israeli-strikes-on-iran-rattle-markets/)
- **NEW — SAFETY (general, Relay bridge):** Relay lost ~$12M on Jan 1, mostly its solvers' funds; most chains are back, but the cause is undisclosed. No link to your holdings found. [KuCoin](https://www.kucoin.com/news/flash/relay-security-incident-causes-12m-loss-most-services-restored)
- **If you have used Relay:** it says no need to revoke approvals, but Binance Wallet advises revoking them as a precaution. Don't reuse old Relay deposit addresses. [Bifu](https://bifu.co/news/detail/binance-wallet-and-relay-split-over-user-response-to-10-9m-exploit)

## Still active / unresolved

Today's checks focused on your holdings and the largest risks; smaller items are carried over from the last brief.

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP slipped to ~$0.72 on Jan 2, so LTV is ~65% by my estimate, up from ~63%. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No new call found; BitRss "second margin call" headline still unconfirmed. [ETHNews](https://ethnews.com/bitcoin-falls-below-47000-as-u-s-iran-strikes-drag-crypto-lower/)
- **Coinbase hack (issuer of cbBTC, collateral in both Steakhouse vaults):** still no official loss figure; outside estimates run ~$80M-$87.5M. Bybit reportedly froze ~$604K. No cbBTC depeg or backing problem found. [Bitquery](https://bitquery.io/investigations/coinbase-hack), [The Cybersec Guru](https://thecybersecguru.com/news/coinbase-hack-christmas-day-platform-bug/)
- **Curve LlamaLend pause on new syrupUSDC-backed borrowing:** both vote deadlines have passed, but I found no result or reopening. Not a Maple pause. [Coin Insider](https://www.coininsider.org/news/curve-llamalend-borrowing-pause-oracle-proposals/)
- **RISC Zero proof flaw:** unpatched apps remain at risk until they move to verifier 3.2.0; no Morpho, Maple or Aave exposure found. [RISC Zero advisory](https://github.com/risc0/risc0-ethereum/security/advisories/GHSA-q269-jqj2-29mg)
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
- **Steakhouse V1 to V2 move:** your vaults appear to be the older V1 type; check the Steakhouse app for an "Upgrade" tag. Steakhouse says V1 withdrawals still work. [Migration notice](https://x.com/SteakhouseFi/status/2042183980775018947)
- **Aave Monad syrupUSDC supply-cap raise (75M to 95M, proposed Dec 30):** execution not confirmed; not Ethereum. [Aave forum](https://governance.aave.com/t/risk-stewards-supply-cap-changes-on-aave-v3-2026-12-30/26877)

**Bottom line:** Nothing urgent on your three vaults. Watch XRP: it would need to fall ~14% more to reach the syrupUSDC margin-call level (~16% yesterday).
