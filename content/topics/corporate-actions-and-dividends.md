---
title: Corporate actions & dividends
tags:
- topics
last_checked: '2026-12-23'
sources:
- https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks
- https://docs.xstocks.fi/docs/dividends-and-stock-splits
- https://support.kraken.com/articles/xstocks-faq
- https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html
- https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm
- https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/
- https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join
- https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed
- https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf
- https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html
- https://www.onchainrights.org/
- https://www.onchainrights.org/docs
- https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf
- https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html
- https://bitquery.io/investigations/securitize-apple-dividend-onchain
- https://x.com/carlosdomingo/status/2123822462194643349
- https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf
- https://docs.xstocks.fi/docs/frequently-asked-questions
- https://docs.ondo.finance/ondo-stocks/legal-and-regulatory
- https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf
- https://robinhood.com/eu/en/support/articles/stock-tokens-faq/
- https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx
- https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities
- https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities
- https://x.com/Securitize/status/2128211688222757138
- https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance
- https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities
- https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html
- https://www.okx.com/help/okx-to-list-unified-tokenized-stocks-xtencent-xjd-and-more-for-spot-trading
description: Dividends, stock splits and votes reach tokenized stock holders in different ways, depending on how the token is built (see the overview).
---

Dividends, stock splits and votes reach tokenized stock holders in different ways, depending on how the token is built (see [[overview|the overview]]). The table compares the models; the sections below give the detail, including the multiplier (rebasing) model and voting.

| Model | Dividends | Splits | Votes |
|---|---|---|---|
| Tracker certificate ([[issuers/xstocks-backed\|xStocks]]) | Reinvested net of withholding via the multiplier; Kraken uses the net dividend (after 30% US withholding) over the prior close, updated around 8 p.m. EST the day before the ex-date ([xStocks docs](https://docs.xstocks.fi/docs/dividends-and-stock-splits); [Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)) | Multiplier scales | None: "do not convey shareholder rights, such as voting rights" ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)) |
| ADGM certificate ([[issuers/coinbase-tokenized-stocks\|Coinbase]] on Base, [[standards/b20\|B20]]) | Converted to shares in the multiplier (1.02 means one token [[concepts/glossary#redeem\|redeems]] for 1.02 shares); ERC-8056 gives advance onchain notice ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks)) | Multiplier | Not stated here |
| ADGM certificate ([[issuers/bstocks\|bStocks]]) | — | — | None: "Holders of Certificates do not have shareholder voting rights or other direct rights against Underlying by virtue of holding Certificates" ([NVIDIA bStocks prospectus, 11 Jun 2026](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf)) |
| Debt security ([[issuers/robinhood-stock-tokens\|Robinhood]]) | Where final terms pass dividends on, net amount reinvested via the multiplier; a 9 November 2026 supplement allows pre-funding with a later downward adjustment, and a multiplier below one to pass through certain fees or costs ([supplement, 9 Nov 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf)) | Multiplier | None: no rights in the underlying ([base prospectus, 25 June 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf)); EU Classic holders "will not have certain shareholder rights like voting" ([Classic FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)) |
| Structured note ([[issuers/ondo-global-markets\|Ondo Stocks]]) | — | — | None ([Ondo legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)) |
| Security entitlement ([[issuers/securitize\|Securitize]] CETs, [[platforms-venues/okxice-tsv\|OKXICE]]) | Securitize's corporate-actions processing, not the multiplier; paid in USDC on Solana (Apple, below) | Display [[concepts/glossary#multiplier\|multipliers]] (ERC-8056 approach on EVM; Scaled UI Amount on [[concepts/glossary#solana\|Solana]]), so LPs needn't rebuild positions ([Securitize](https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed)) | Passed through under product terms: "applicable economic benefits and voting entitlements" ([Securitize, 19 Nov 2026](https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx)); OKX: "with applicable shareholder rights and economic benefits, including dividends, voting rights and corporate actions" ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)) |
| Custodial ([[issuers/dinari\|Dinari]] dShares) | — | — | Via Broadridge proxy; counted in the formal vote ([Broadridge, 5 Nov 2026](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)) |
| Issuer-sponsored / fund (Superstate, Exodus, WisdomTree) | Follow the register; Exodus's tokens carry no economic rights of their own (they attach to the Class A share) ([Exodus offering circular](https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm)); WTGXX accrues daily and pays monthly in cash or [[concepts/glossary#stablecoin\|stablecoin]], or reinvests ([WisdomTree FAQ](https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/)) | Follow the register | The share's own votes, through the issuer's or transfer agent's process ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)) |
| DTC-tokenized | Treasury distributions in fiat to participants' traditional accounts at launch; equity and [[concepts/glossary#etf\|ETF]] corporate actions on the 2027+ roadmap ([DTCC tear sheet](https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html)) | Roadmap | Proxy voting planned for the first half of 2027 with [[infrastructure/broadridge\|Broadridge]] (7 Dec 2026), pending review; same rights and voting experience as traditional securities, per the release ([DTCC](https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance)) |

[[concepts/glossary#wrapper|Wrapped]] tokens usually reinvest dividends and raise a multiplier rather than pay cash. [[infrastructure/vertalo|Vertalo]], a [[concepts/glossary#transfer-agent|transfer agent]] in the [[concepts/issuer-sponsored-token-coalition|Issuer Sponsored Token Coalition]], says [[concepts/glossary#issuer-sponsored-token|issuer-sponsored tokens]] work because the shareholder records and the token agree, and that agreement drives corporate actions ([Bullish](https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join)). IOSCO's 2026 report finds corporate actions on tokenized shares still "rely on traditional operational processes," with plans such as paying cash dividends in stablecoins or tokenized deposits, citing DTC's no-action materials ([IOSCO 2026](https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf), p. 44).

## How do dividends work on tokenized stocks?

How dividends reach holders depends on the token's legal structure. Tracker certificates, ADGM certificates and debt securities (such as [[issuers/xstocks-backed|xStocks]], [[issuers/coinbase-tokenized-stocks|Coinbase]] B20 and [[issuers/robinhood-stock-tokens|Robinhood]]) typically reinvest dividends net of withholding tax by raising a token [[concepts/glossary#multiplier|multiplier]], whereas security entitlements such as [[issuers/securitize|Securitize]] CETs process corporate actions directly and pay dividends in USDC on Solana. Native issuer-sponsored shares and DTC-based tokens follow the underlying share's normal corporate actions.

On OKX, the 21 Dec 2026 listing notice for Unified Tokenized Stocks says that when a company pays a dividend, "the value is reinvested at the issuer level and passed to you as a small increase in your share balance, net of applicable withholding tax", and trading is not paused for dividends. OKX also says that where several providers issue tokenized versions of the same stock, it may consolidate them on one order book "under one set of corporate-action rules" ([OKX](https://www.okx.com/help/okx-to-list-unified-tokenized-stocks-xtencent-xjd-and-more-for-spot-trading)).

## Securitize Apple dividend (16 Nov 2026)
- **Payment:** on Apple's pay date, [[issuers/securitize|Securitize]] paid the \$0.27 cash dividend (per CET, per its payment notice) in USDC on Solana to holders of its Apple token, calling it its first onchain dividend on a tokenized public stock ([Carlos Domingo on X](https://x.com/carlosdomingo/status/2123822462194643349)).
- **What the chain shows (Bitquery, verified 17 Nov 2026):** \$43.14 in four transfers to 20 wallets; about 93% (\$40.03) to the market maker's inventory wallet and \$3.11 across 19 outside wallets. Amounts matched Apple's rate to the cent; some were 15% or 30% short, consistent in Bitquery's reading with US withholding on foreign holders; a buyer on the ex-dividend date got nothing. Record date: 12 Nov 2026 ([Bitquery](https://bitquery.io/investigations/securitize-apple-dividend-onchain)).

## Do stock tokens come with voting rights?

It depends on the legal structure (see the table above and [[concepts/legal-taxonomy|legal taxonomy]]). Tracker certificates and similar instruments typically have none; some security entitlements pass votes through under the product terms; issuer-sponsored tokens are, or feed, the official register, so voting follows the share.
- **Securitize and Tesla (2 Dec 2026):** Securitize said holders were casting votes through Securitize Stocks ahead of Tesla's 3 Dec 2026 annual meeting ([Securitize on X](https://x.com/Securitize/status/2128211688222757138)). A commentator's description of the vote path is on the [[issuers/securitize#tesla-annual-meeting-vote-2-to-3-dec-2026|Securitize page]]; Securitize's own account was not found.
- **Broadridge and Superstate (15 Dec 2026):** issuers that use [[issuers/superstate-opening-bell|Superstate]] as digital transfer agent get [[infrastructure/broadridge|Broadridge]] proxy voting and shareholder communications from issuance, extending the setup used for Galaxy's annual meeting ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities)).
- **Notices are not votes:** the proposed Onchain Rights standard (Coinbase and [[infrastructure/broadridge|Broadridge]], 16 Nov 2026, also submitted as an EIP) delivers shareholder notices and corporate-action documents to wallets; its docs say the specifications "do not establish legal rights, calculate a particular holder's entitlement, determine eligibility, or submit votes and elections" and "doesn't take votes or move money"; "Onchain voting is the next phase." Implementation "will depend on the applicable share structure, intermediaries and legal requirements" ([Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html); [Onchain Rights docs](https://www.onchainrights.org/docs); [Onchain Rights](https://www.onchainrights.org/)). Its schema and EIP status are on [[infrastructure/broadridge|Broadridge]]; see also [[issuers/coinbase-tokenized-stocks|Coinbase tokenized stocks]] and [[concepts/token-primitives|token primitives]].

## Servicing infrastructure (proposals and pilots)
- **Chainlink Labs letter (11 Nov 2026; vendor advocacy, not a requirement):** a TSV should keep verifiable evidence of issuer-notice receipt; reconcile record dates, finality differences and transfers in progress at a cutoff under rules set by whoever holds the authoritative entitlement record; and name in its Notice who keeps that record and who makes issuer communications available ([Chainlink Labs](https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf)). See [[concepts/innovation-exemption|Innovation Exemption]].
- **UBS structured note on Chainlink CRE (19 Nov 2026):** a production pilot running lifecycle servicing for a tokenized structured note on Ethereum (coupon entitlements, barrier proximity, product status); not a stock; settlement in UBS digital money is future automation ([Chainlink / PR Newswire](https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html)).
- **Fairmint and Lombard Systems DvL collateral pilot (17 Dec 2026; planned early-2027 pilot under an MOU, not live):** under an MOU on Canton, pledged issuer-authorized tokenized shares would be locked in place on the official onchain shareholder register maintained by [[infrastructure/fairmint|Fairmint TA]] rather than transferred to a lender or collateral agent, so the borrower keeps full legal ownership on the authoritative register throughout the loan while transfer restrictions apply ([Fairmint release](https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html)).

## What this means for holders
- Wrapped tokens often reflect dividends and splits through a [[concepts/glossary#multiplier|multiplier]] instead of cash; native shares and DTC-based tokens follow the normal share's corporate actions.
- Voting rights depend on the structure: tracker certificates and similar instruments typically have none; some security entitlements pass votes through under the product terms; issuer-sponsored tokens follow the share itself. See [[#do-stock-tokens-come-with-voting-rights|Do stock tokens come with voting rights?]].
- A 16 Nov 2026 proposed standard aims to deliver the same structured shareholder notice to any wallet, broker or custodian that can read it; the standard itself does not create legal rights, calculate a holder's entitlement, or submit votes ([Onchain Rights docs](https://www.onchainrights.org/docs)).
- Where a field says `unknown`, the sources so far do not say how that issuer handles it.

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks>
- <https://docs.xstocks.fi/docs/dividends-and-stock-splits>
- <https://support.kraken.com/articles/xstocks-faq>
- <https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html>
- <https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm>
- <https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/>
- <https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join>
- <https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed>
- <https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf>
- <https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html>
- <https://www.onchainrights.org/>
- <https://www.onchainrights.org/docs>
- <https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf>
- <https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html>
- <https://bitquery.io/investigations/securitize-apple-dividend-onchain>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf>
- <https://docs.xstocks.fi/docs/frequently-asked-questions>
- <https://docs.ondo.finance/ondo-stocks/legal-and-regulatory>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf>
- <https://robinhood.com/eu/en/support/articles/stock-tokens-faq/>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf>
- <https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx>
- <https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities>
- <https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities>
- <https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance>
- <https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities>
- <https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html>
