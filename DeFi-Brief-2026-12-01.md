# DeFi Vault Safety Brief — 2026-12-01

**No safety alerts on holdings.** Steakhouse USDT/USDC Morpho vaults clean; one previously unreported transparency concern on Maple syrupUSDC (no loss).

## New since last brief (2026-11-30)

- **SAFETY (missed earlier, ~Nov 18–24):** Bitquery says Maple-run wallets borrowed ~70% of Syrup loans at peak (related-party concentration) and estimates $4–18M potential 12-month loss to holders; Maple has not publicly disputed it. [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **SAFETY (resolved):** Bitquery's flagged 400 BTC gap in syrupUSDC collateral wallets was traced to 400 cbBTC in an undisclosed wallet Maple then added; collateral ~152–155%. [The Defiant](https://thedefiant.io/news/defi/bitquery-finds-400-btc-gap-in-maple-s-listed-wallets)

## Still active / unresolved

- **Maple syrupUSDC withdrawals slower than normal** — median wait ~26h (Nov 15) vs minutes pre-Oct; no guaranteed max (up to 30 days). [Bitquery](https://bitquery.io/investigations/maple-finance-syrupusdc-loans)
- **Maple syrupUSDC outflows** — deposits ~$728M on Nov 23, collateral ratio 155.3%; no loss or default. [CryptoSlate](https://cryptoslate.com/bitquery-counted-400-fewer-btc-in-maples-disclosed-wallets-than-maple-reported/)
- **Maple leadership exit (Flanagan, O'Shea)** — no disruption reported; Flanagan assisting through end-2026. [Cointelegraph](https://cointelegraph.com/news/maple-finance-strategy-rift-co-founder-coo-exit)
- **Aave V3 Ethereum Core: USDT/USDC still at zero LTV after Oct 29 Binance-hack laundering** — deposits/withdrawals work. [DeFi Saver](https://blog.defisaver.com/defi-saver-newsletter-november/)
- **Morpho AlphaUSDC Delta V2 $18M loss (msY/MSUSD)** — market still frozen; Steakhouse vaults unaffected. [CryptoBriefing](https://cryptobriefing.com/morpho-blue-vault-msy-collapse-loss/)
- **Unconfirmed Morpho Blue "rebalance sandwich" report (Brinztech)** — still single-source. [Brinztech](https://www.brinztech.com/breach-alerts/brinztech-alert-forensic-analysis-reveals-complex-exploit-mechanism-targeting-morpho-blue-vaults)
- **Term Finance $8.5M governance attack** — no full postmortem; not Steakhouse/Maple. [crypto.news](https://crypto.news/term-labs-recovers-fixed-rate-positions-after-8-5m-governance-attack/)
- **Aave V4 Umbrella bad-debt backstop proposal** — still in governance. [CryptoSlate](https://cryptoslate.com/aave-v4-proposal-would-put-dao-funds-first-in-line-to-absorb-lending-losses/)
- **Aave USDT0 liquidity crunch on Monad** — not Ethereum mainnet. [KuCoin](https://www.kucoin.com/news/insight/USDT/6aa9256c7d10fa0007cda2c0)

**Bottom line:** Steakhouse vaults clean; syrupUSDC is overcollateralized but carries related-party lending concentration and slow exits — keep lead time and size accordingly.
