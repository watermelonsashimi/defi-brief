# DeFi Vault Safety Brief — 2026-12-04

**No safety alerts on holdings.** Steakhouse USDT/USDC Morpho vaults clean; new risk-review flag on a Maple intercompany loan that could touch syrupUSDC (no loss).

## New since last brief (2026-12-03)

- **SAFETY (Maple, ~Nov 27–Dec 1):** LlamaRisk will back syrupUSDG on Aave Arbitrum only if Maple repays a ~$21.1M intercompany loan (~7.3% of syrupUSDG backing); flags possible spillover to syrupUSDC via shared structure and estimates only ~44% of loan book redeemable in a day. [Aave forum](https://governance.aave.com/t/maple-syrupusdg-on-aave-v4-global-dollar-hub/25327)
- **GENERAL (NEW):** Hydration (Polkadot) exploited for ~1,421 ETH (~$2.2M) Dec 3; protocol paused, cause undisclosed — no Morpho/Maple/Aave link. [KuCoin](https://kucoin.com/news/flash/defi-protocol-hydration-hit-by-exploit-2-23m-stolen)
- **OPERATIONAL (NEW, Morpho):** Midnight Adapter (lets Vaults V2 allocate to fixed-rate Midnight) finished its $400K audit contest Dec 3; Registry listing still pending fixes/governance — no Steakhouse vault change announced. [CryptoBriefing](https://cryptobriefing.com/morpho-midnight-adapter-audit-competition/)

## Still active / unresolved

- **Maple syrupUSDC related-party lending concentration** — Bitquery: Maple-run wallets borrowed ~70% of Syrup loans at peak; Maple has not disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC withdrawals slower than normal** — multi-day medians late Oct–Nov; up to 30 days max. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC outflows** — collateral ratio ~155%; no loss or default. [CryptoSlate](https://cryptoslate.com/bitquery-counted-400-fewer-btc-in-maples-disclosed-wallets-than-maple-reported/)
- **Maple leadership exit (Flanagan, O'Shea)** — no disruption reported. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Aave Umbrella USDC/USDT backstop rewards expired Dec 2** — renewal (to Apr 2, 2027) still not confirmed executed. [CryptoSlate](https://cryptoslate.com/?p=586793)
- **Aave V3 Ethereum Core: USDT/USDC still at zero LTV after Oct 29 Binance-hack laundering** — deposits/withdrawals work. [DeFi Saver](https://blog.defisaver.com/defi-saver-newsletter-november/)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD)** — market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Unconfirmed Morpho Blue "rebalance sandwich" report (Brinztech)** — still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Term Finance $8.5M governance attack** — no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Aave V4 Umbrella bad-debt backstop proposal** — still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave USDT0 liquidity crunch on Monad** — not Ethereum mainnet. [KuCoin](https://www.kucoin.com/news/insight/USDT/6aa9256c7d10fa0007cda2c0)

**Bottom line:** Steakhouse vaults clean; syrupUSDC picks up another transparency flag (intercompany loan) on top of concentration and slow exits — keep lead time and watch for Maple's response.
