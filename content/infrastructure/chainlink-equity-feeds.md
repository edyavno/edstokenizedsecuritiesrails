---
name: Chainlink tokenized equity feeds
jurisdiction: unknown
product_name: Tokenized Equity Feeds; Data Streams
structure: Oracle
chains: unknown
who_can_buy: n/a
num_assets: unknown
structure_short: Oracle / price feeds
who_can_buy_short: n/a
last_checked: '2026-12-23'
title: Chainlink tokenized equity feeds
tags:
- infrastructure
type: infrastructure
chain: unknown
status: live
last_updated: '2026-12-23'
description: Chainlink tokenized equity feeds supply stock prices to blockchains so apps can value tokenized stocks, including outside market hours.
---

Chainlink tokenized equity feeds supply stock prices to blockchains so apps can value tokenized stocks, including outside market hours.

> [!info] At a glance
> **Type:** infrastructure  
> **Jurisdiction:** unknown  
> **Chain:** unknown  
> **Status:** live  
> **Last updated:** 2026-12-23  

| Field | Value |
|---|---|
| name | Chainlink tokenized equity feeds |
| jurisdiction | unknown |
| product_name | Tokenized Equity Feeds; Data Streams |
| structure | Oracle |
| chains | unknown |
| who_can_buy | n/a |
| num_assets | unknown |

Feeds combine the underlying 24/5 equity price with the issuer's [[concepts/glossary#multiplier|multiplier]] and respect issuer-controlled oracle pauses; issuer-specific pages exist for Coinbase [[concepts/glossary#b20|B20]] and Robinhood ([Chainlink](https://docs.chain.link/data-feeds/tokenized-equity-feeds)).

Data Streams price regular, extended and overnight sessions with market-status flags and staleness checks ([Chainlink](https://docs.chain.link/data-streams/rwa-streams/24-5-us-equities-user-guide)). [[platforms-venues/aave|Aave]] says the Equities Hub on Base uses Chainlink 24/5 tokenized-equity feeds that publish from Sunday 20:00 ET to Friday 20:00 ET and hold the last price over weekends and U.S. holidays ([Aave](https://aave.com/blog/coinbase-tokenized-stocks)). Aave Labs' SPCXc technical assessment recorded weekend publication gaps of 49.14 hours and a longest gap of 52.47 hours in the prior month, and said work toward 24/7 availability was in progress ([SPCXc assessment](https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943)). The 21 Sep 2026 update to the V4 Base deployment ARFC described 24/7 feeds as expected later ([ARFC, Deploy Aave V4 on Base](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427)). Chainlink now documents 24/7 Smoothed Tokenized Equity Feeds for a select set of assets: on weekends and US market holidays, instead of holding the last Friday price, they keep updating from an off-hours price derived from perpetual futures markets; other tokenized equities remain on 24/5 feeds ([Chainlink](https://docs.chain.link/data-feeds/tokenized-equity-feeds/24-7)). Chainlink's Base feed directory lists three of them, Coinbase GOOGL (24/7), Coinbase NVDA (24/7) and Coinbase TSLA (24/7) ([Chainlink feed directory](https://docs.chain.link/data-feeds/price-feeds/addresses)). LlamaRisk's 2 Dec 2026 mid-term update said GOOGL, NVDA and TSLA "already run on Chainlink's 24/7 feeds" and the other stock markets stay on 24/5 ([LlamaRisk](https://governance.aave.com/t/llamarisk-mid-term-update-epoch-4/26630)). On 23 Dec 2026, though, Aave's public V4 API showed the GOOGLc, NVDAc and TSLAc reserves on Base priced by the separate feeds named "Coinbase GOOGL", "Coinbase NVDA" and "Coinbase TSLA", and on Base those three feeds had no updates between Friday 18 Dec 2026 20:00 ET and Sunday 20 Dec 2026 20:00 ET, while the three 24/7 feeds did update over that weekend ([Aave V4 API](https://api.v4.aave.com/graphql)). For splits: pause the feed, stage the new multiplier, unpause; the issuer coordinates timing and Chainlink provides no corporate-action calendar ([Chainlink](https://docs.chain.link/data-streams/tokenized-asset-streams/handling-stock-splits)).

On 15 Dec 2026 Chainlink said three NYSE real-time feeds are live onchain through Chainlink DataLink, its data publishing service, for 70+ public and private blockchains: NYSE Best Quote & Trades (BQT), NYSE Arca Trades and NYSE Arca Best Bid & Offer (BBO). NYSE says its licensing and entitlement controls stay in place; the named uses are pricing tokenized stocks and ETFs, valuing tokenized shares posted as collateral, and managing risk. The release calls NYSE Arca "the leading exchange in overnight trading" ([Chainlink](https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html)).

In an 11 Nov 2026 comment letter on the [[concepts/innovation-exemption|Innovation Exemption]], Chainlink Labs proposed FAQs and nonbinding principles on comparable TSV trade reports, corporate-action reconciliation across systems, and how TSVs should assess external data used for pricing and controls. Chainlink is a vendor of these services; the letter is advocacy, not a product specification ([Chainlink Labs](https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf)).

Separately, on 19 Nov 2026 Chainlink said UBS used the Chainlink Runtime Environment (CRE) in a production pilot to automate lifecycle servicing for a tokenized structured note on Ethereum, including real-time visibility of coupon entitlements, barrier proximity and product status. This is a structured note, not a stock-token price feed. Settlement using UBS digital money is described as future automation, not a live feature ([Chainlink / PR Newswire](https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html)).

On 17 Dec 2026, an AWS Web3 Blog technical architecture showed how AWS managed services and the Chainlink Runtime Environment (CRE) can enforce verifiable pre-action controls — checking live market prices, collateral/reserve backing, and governing rules — before smart-contract issuance, transfer, or redemption. The post contrasts off-chain custodian/CSD attestations (validated across independent reporters, while noting assurance still depends on the accuracy of the underlying sources) with direct on-chain collateral checks, illustrated with a testnet synthetic token (`sSPY`) backed by on-chain USDC rather than SPY shares ([AWS Web3 Blog](https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/)).

## Sources
Public originals for the facts on this page.

- <https://docs.chain.link/data-feeds/tokenized-equity-feeds>
- <https://docs.chain.link/data-streams/rwa-streams/24-5-us-equities-user-guide>
- <https://docs.chain.link/data-streams/tokenized-asset-streams/handling-stock-splits>
- <https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf>
- <https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html>
- <https://aave.com/blog/coinbase-tokenized-stocks>
- <https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427>
- <https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943>
- <https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html>
- <https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/>
- <https://docs.chain.link/data-feeds/tokenized-equity-feeds/24-7>
- <https://governance.aave.com/t/llamarisk-mid-term-update-epoch-4/26630>

*Last checked 2026-12-23. Headline fields only; `unknown` means not yet verified from a source.*
