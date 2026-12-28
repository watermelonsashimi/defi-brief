# DeFi Vault Safety Brief — 2026-12-28

**No safety alerts on your holdings.** No incidents found for your three vaults, but Coinbase, which issues cbBTC (collateral in both Steakhouse vaults), was hacked on Dec 25; it says customer funds are untouched.

## New since last brief (2026-12-27)

- **SAFETY (Coinbase, issuer of cbBTC):** A deposit bug let hackers take corporate cash on Dec 25. Trackers estimate ~$80M-$86M, while Coinbase calls it "small" and says it is patched. No cbBTC depeg or backing problem reported. [Yahoo Finance](https://finance.yahoo.com/markets/crypto/articles/coinbase-says-christmas-day-bug-151230321.html)
- **SAFETY (your cbBTC exposure):** cbBTC/USDC was ~43% of your Steakhouse USDC vault in an undated third-party snapshot, so a cbBTC problem would matter there. The USDT vault leans more on WBTC. [Staking Rewards](https://www.stakingrewards.com/defi/0xbeef01735c132ada46aa9aa4c54623caa92a64cb)
- **SAFETY (syrupUSDC as collateral):** Curve paused new borrowing against syrupUSDC, sDOLA and sfrxUSD on LlamaLend on Dec 22, pending price-oracle updates. It says no funds are at risk; this is not a Maple pause. The vote to reopen closes today. [Coin Insider](https://www.coininsider.org/news/curve-llamalend-borrowing-pause-oracle-proposals/)
- **SAFETY (general):** An attacker tried to manipulate Curve's cbBTC/WBTC pool on Dec 23, using a Morpho flash loan. It failed and lost ~$63K; no user or Morpho losses reported. [ICOBench](https://icobench.com/news/curve-failed-attack-crvusd-markets-debt-ceilings/)

## Still active / unresolved

- **syrupUSDC XRP-backed loans (76.08M USDC, maturity May 8, 2027):** XRP was ~$0.79-$0.80 on Dec 27-28, so LTV is ~58-59% by my estimate. Margin call is at 75% LTV (~$0.62 XRP) and liquidation at 83% (~$0.56). No call reported; BitRss "second margin call" headline still unconfirmed. [Bybit](https://www.bybit.com/en/price/ripple/)
- **Maple intercompany loan (~$21.1M, syrupUSDG):** LlamaRisk wants it repaid plus a no-cross-pool-lending pledge; no Maple response found. [Aave forum](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531)
- **Maple syrupUSDC related-party lending concentration:** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak; no Maple response found. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawal speed:** Alea says requests have cleared in minutes again since Nov 10, though Bitquery still showed ~26h waits on Nov 15. Maple guarantees no maximum wait. [Alea](https://alearesearch.substack.com/p/maple-q3-2026-management-fee-buyback-tier)
- **Maple leadership exit (Flanagan, O'Shea):** no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD):** market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Morpho deUSD/sdeUSD "zombie" markets (~$7.5M unpaid loans):** stale oracle valuations; not in Steakhouse vaults. [Bitquery](https://bitquery.io/investigations/morpho-zombie-markets)
- **Morpho Midnight fixed-term lending:** one Steakhouse vault (High Yield USDC) uses it, with a 50% cap proposed for its Prime and High Yield USDC vaults; no sign of it in yours. If cash is short, withdrawals may be paid as a loan claim. [CryptoSlate](https://cryptoslate.com/why-withdrawing-from-morpho-could-require-buying-someone-elses-debt/)
- **Morpho protocol fee-switch debate:** only signalled so far, with no formal proposal. [crypto.news](https://crypto.news/morpho-protocol-fee-switch-debate)
- **Morpho Blue "rebalance sandwich" report (Brinztech):** unconfirmed, still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Aave Umbrella USDC/USDT backstop rewards (lapsed Dec 2):** a renewal to Apr 2, 2027 is proposed, but execution is still not confirmed. [Aave forum](https://governance.aave.com/t/direct-to-aip-umbrella-reward-renewal-and-parameter-update-on-aave-v3-core/26462)
- **Aave V3 Ethereum Core:** USDT/USDC still at zero LTV after the Oct 29 Binance-hack laundering; deposits/withdrawals work. [CoinMarketCap](https://coinmarketcap.com/academy/article/aave-unfreezes-markets-binance-hack-nine-assets-zero-ltv)
- **Aave V3 Core USDC supply-cap cut (5B to 4B, proposed Dec 22):** execution not confirmed; the USDT borrow-cap raise in the same post is overtaken by the automatic limiter that went live Dec 23. [Aave forum](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-12-22/26824)
- **Aave Arbitrum stablecoin LTV restore (ARFC):** still a proposal; not Ethereum mainnet. [edgeX](https://pro.edgex.exchange/en-US/news/article/aave-arbitrum-stablecoin-ltv-restore)
- **Aave V4 Umbrella bad-debt backstop proposal:** still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave V4 SyrupUSDC Spoke draw-cap raise (50M→65M, proposed Dec 17):** more syrupUSDC looping; execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-12-17/26796)
- **Aave V4 Main Spoke USDT cap raises (proposed Dec 24):** execution not confirmed. [Aave forum](https://governance.aave.com/t/risk-stewards-cap-increases-on-aave-v4-2026-12-24/26838)
- **Aave deprecated V3 stablecoin markets wind-down (Direct-to-AIP):** ~$238.1k USDC still supplied; not Ethereum Core or your holdings. [Aave forum](https://governance.aave.com/t/direct-to-aip-wind-down-of-deprecated-aave-v3-markets/26742)
- **Term Finance $8.5M governance attack:** no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Butter Network router exploit (~$2.8M-$3.2M):** no compensation plan found; a bot operator says it recovered $600K+ for refunds (unconfirmed). Revoke any old approval and ignore refund DMs. [crypto.news](https://crypto.news/butter-network-mev-bot-refund-claim/)
- **Sifi exploit (~$320K):** no compensation statement found; revoke approvals on all seven networks. [Tron Weekly](https://www.tronweekly.com/sifi-exploit-drains-320k-across-four/)
- **TAC bridge exploit (~$4.97M):** still paused at last report; no compensation process started. No link to your holdings found. [Cryptopolitan](https://www.cryptopolitan.com/tac-offers-bounty-again-after-exploit/)
- **DexFi hack:** loss now put at ~$1.62M across eight chains, up from $1.2M; no link to your holdings found. [TokenPost](https://www.tokenpost.com/news/technology/80196)
- **Supra bridge pause (Dec 18 exploit):** no update found; no link to your holdings. [KuCoin](https://www.kucoin.com/news/community/SUPRA/6b2a3f9633dda90007d3c8dd)

**Bottom line:** Nothing to do on your three vaults. Watch cbBTC's peg while Coinbase's loss figure stays undisclosed. For syrupUSDC, XRP would need to fall ~21% to reach the margin-call level.
