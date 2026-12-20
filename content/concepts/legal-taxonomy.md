---
title: Legal taxonomy of tokenized securities
type: concept
tags:
- concepts
last_checked: '2026-12-14'
sources:
- https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities
- https://www.sidley.com/en/insights/newsupdates/2026/01/sec-staff-unveils-a-playbook-for-tokenized-securities
- https://www.jonesday.com/en/insights/2026/02/sec-staff-provides-its-views-on-taxonomies-associated-with-tokenized-securities
- https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/frequently-asked-questions-relating-crypto-asset-activities-distributed-ledger-technology
- https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers
- https://www.sidley.com/en/insights/newsupdates/2025/12/sec-issues-further-crypto-asset-security-guidance-addresses-broker-dealer-physical-possession
- https://www.prnewswire.com/news-releases/kimber-digital-securities-becomes-a-registered-broker-dealer-bringing-real-us-securities-onchain-302935166.html
- https://docs.xstocks.fi/docs/frequently-asked-questions
- https://support.kraken.com/articles/xstocks-faq
- https://docs.ondo.finance/ondo-stocks/legal-and-regulatory
- https://docs.ondo.finance/ondo-stocks/overview
- https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks
- https://robinhood.com/eu/en/support/articles/stock-tokens-faq/
- https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf
- https://www.fca.org.uk/firms/contract-for-differences
- https://www.fca.org.uk/publication/policy/ps19-18.pdf
- https://www.esma.europa.eu/press-news/esma-news/esma-adopts-final-product-intervention-measures-cfds-and-binary-options
- https://www.esma.europa.eu/investor-corner/product-intervention
- https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals
- https://docs.trade.xyz/architecture
- https://docs.ostium.com/protocol/how-ostium-works
- https://www.sec.gov/rules-regulations/2026/12/s7-2026-41
- https://www.finra.org/rules-guidance/guidance/reports/2027-finra-annual-regulatory-oversight-report/crypto
description: The SEC staff statement of 28 Jan 2026 sorts tokenized stocks into issuer-sponsored and third-party types, and the type decides what you actually own.
---

The SEC staff statement of 28 Jan 2026 sorts tokenized stocks into issuer-sponsored and third-party types, and the type decides what you actually own. Each type is explained below.

The SEC staff statement of 28 Jan 2026 ([SEC](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)) is the vocabulary used throughout this wiki:
- **Issuer-sponsored tokenization**: the issuer (or its agent) integrates [[concepts/glossary#dlt|DLT]] into its securityholder records; the onchain record is, or feeds, the master securityholder file. Examples: [[issuers/superstate-opening-bell|Superstate Opening Bell]], [[issuers/securitize|Securitize]] transfer-agent issuances.
- **Third-party tokenization**, split into:
  - **Custodial / security entitlement**: a third party holds the security and the token evidences an entitlement (e.g. UCC Article 8). Examples: Securitize Stocks, Coinbase [[concepts/glossary#b20|B20]], [[concepts/glossary#dtc|DTC]] Tokenized Entitlements ([[concepts/post-trade-reg-nms-model|post-trade model]]). Kimber Digital Securities has described a planned token that would record a customer's security entitlement against the broker-dealer, with a matching entitlement at DTC (company release, 10 Nov 2026; the release says these capabilities are under development) ([PR Newswire](https://www.prnewswire.com/news-releases/kimber-digital-securities-becomes-a-registered-broker-dealer-bringing-real-us-securities-onchain-302935166.html)).
  - **Synthetic / linked**: the token is a separate security (e.g. a note) or security-based swap referencing the stock. Examples: [[issuers/ondo-global-markets|Ondo Stocks]] (notes), Robinhood Stock Tokens (debt securities), bStocks (certificates).
- FINRA's 2027 oversight report (7 Dec 2026) uses a two-way split for member firms: securities tokenized "by or on behalf of the issuers" and securities tokenized "by third parties unaffiliated with the issuers". It does not subdivide the third-party group ([FINRA](https://www.finra.org/rules-guidance/guidance/reports/2027-finra-annual-regulatory-oversight-report/crypto); findings on [[topics/regulation|Regulation]]).
- Format does not change legal obligations ([SEC](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities); analysis: [Sidley](https://www.sidley.com/en/insights/newsupdates/2026/01/sec-staff-unveils-a-playbook-for-tokenized-securities), [Jones Day](https://www.jonesday.com/en/insights/2026/02/sec-staff-provides-its-views-on-taxonomies-associated-with-tokenized-securities)).

## How must a broker-dealer hold tokenized securities?
[[concepts/glossary#rule-15c3-3|Rule 15c3-3]] possession-and-control applies to crypto asset securities. The 2020 special-purpose [[concepts/glossary#broker-dealer|broker-dealer]] statement is not mandatory ([SEC TM FAQ](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/frequently-asked-questions-relating-crypto-asset-activities-distributed-ledger-technology)). The 17 Dec 2025 TM statement describes how a broker-dealer establishes physical possession. It covers:
- the ability to transfer the asset
- private-key protections
- network risk assessment
- contingency plans

On 8 Dec 2026 the SEC proposed Rule 15c3-3 amendments that would define "tokenized security" and state in rule text when a broker-dealer has possession (it controls the key) or control (a listed control location) of a customer's tokenized security. It is a proposal, not in force; comments are due 60 days after Federal Register publication, which has not been dated in the documents retrieved ([SEC](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41)). Detail: [[topics/custody#broker-dealer-custody-of-tokens|Custody]].

Sources: [SEC](https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers); [Sidley](https://www.sidley.com/en/insights/newsupdates/2025/12/sec-issues-further-crypto-asset-security-guidance-addresses-broker-dealer-physical-possession).

## Is a stock token a real share?

It depends on how the token is built. Some tokens *are* the share itself, recorded on the company's official register. Many widely traded tokens are not: they are a claim, certificate, note, or other instrument that references a share held somewhere else.

The SEC staff's 28 Jan 2026 statement sorts tokenized securities into issuer-sponsored tokens, where the onchain record is or feeds the issuer's official register, and third-party tokens. A third-party token may be a custodial security entitlement or a separate ("synthetic") instrument such as a note. The staff says the format does not change legal obligations, and a third-party token "may or may not confer upon the holder of the crypto asset any rights as a holder of the underlying security" ([SEC staff statement](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)).

IOSCO's November 2026 monitoring report draws the same line for securities regulators worldwide. It says the label "stock tokens" can cover products that "differ materially" in legal structure and investor rights, some giving only contractual or economic exposure without shareholder rights or ownership. It separates "mirroring," where the token "is merely informative with limited legal value," from cases where "the blockchain is used to record the ownership of the securities," and concludes that a product's legal and economic character "cannot be assumed from the use of tokenization alone" ([IOSCO 2026](https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf), pp. 4, 33, 50).

Examples from issuer documents, not a complete list:

- [[issuers/xstocks-backed|xStocks]] are tracker certificates. They give economic exposure to the underlying equity and do not convey shareholder rights such as voting ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)). Kraken's distribution FAQ puts it more strongly: holding an xStock "is not the same as buying a share of the underlying company" and does not carry voting rights or a legal claim to the company's shares or residual assets ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq), last updated 11 Nov 2026).
- [[issuers/ondo-global-markets|Ondo Stocks]] are structured notes (debt instruments) issued by a bankruptcy-remote SPV. They are designed to give economic exposure, "not direct title" to the underlying assets, and no shareholder voting, statutory information, or other shareholder rights from the underlying issuer ([Ondo legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory) and [overview](https://docs.ondo.finance/ondo-stocks/overview)).
- [[issuers/coinbase-tokenized-stocks|Coinbase]] tokenized stocks on Base are described as a beneficial claim on a real share held in bankruptcy-remote custody, not a share recorded on the company's register ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks); see also the implementations table).
- [[issuers/robinhood-stock-tokens|Robinhood]] products differ by program. Jersey Stock Tokens are debt securities and give no rights in the underlying shares, as already recorded on the issuer page. EU Classic Stock Tokens are a derivatives contract with Robinhood Europe: the FAQ says "you do not own the underlying stock" and "will not have certain shareholder rights like voting" ([Classic FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)).

Issuer-sponsored tokens, where the token *is* the registered share, are listed on the implementations table. For a side-by-side of models, what a holder can redeem into, and a four-model lens, see [[comparisons/implementations-by-model]]. This is reference information, not legal advice.

For the related question of whether a holder can vote, see [[topics/corporate-actions-and-dividends#do-stock-tokens-come-with-voting-rights|Do stock tokens come with voting rights?]].

See also [[comparisons/implementations-by-model|implementations compared by model]], and [[comparisons/tokenized-stock-buyer-checklist|What to check before you buy a tokenized stock]] for what you own, custody proof and redemption across 14 issuers.

## How is a tokenized stock different from a CFD or a perp?

They are different legal products. A tokenized stock is a security — or a certificate or note that is itself a security — whose rights depend on how it is built. A contract for difference (CFD) is a leveraged derivative that pays the difference in an underlying price; it does not give you the share. An equity perpetual ("perp") is a cash-settled futures-style contract with no share custody.

**Tokenized stocks.** The SEC staff's 28 Jan 2026 statement sorts them into issuer-sponsored tokens, custodial [[concepts/glossary#security-entitlement|security entitlements]], and synthetic or linked instruments such as notes or security-based swaps. The staff says the format does not change legal obligations, and a third-party token "may or may not confer upon the holder of the crypto asset any rights as a holder of the underlying security" ([SEC staff statement](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)). Some widely traded tokens are tracker certificates, structured notes or debt securities rather than the share itself; see [[#is-a-stock-token-a-real-share]] and [[topics/corporate-actions-and-dividends#do-stock-tokens-come-with-voting-rights|Do stock tokens come with voting rights?]].

**CFDs.** In the UK, the FCA's rules on retail CFDs (including spread betting and rolling spot FX) are in COBS 22.5, finalized in Policy Statement PS19/18. They require firms that offer CFDs and CFD-like options to retail consumers to limit leverage to between 30:1 and 2:1 depending on the underlying, close out a position when funds fall to 50% of the margin needed to maintain it, protect clients from losing more than the funds in the account, stop offering inducements, and give a standardized risk warning ([FCA CFD page](https://www.fca.org.uk/firms/contract-for-differences); [PS19/18, July 2019](https://www.fca.org.uk/publication/policy/ps19-18.pdf)). The FCA's CFD page describing those expectations was last updated 13 June 2025. In the EU, ESMA adopted temporary product-intervention measures on retail CFDs in 2018, including leverage limits (5:1 for individual equities), a 50% margin close-out, and negative-balance protection ([ESMA, 1 June 2018](https://www.esma.europa.eu/press-news/esma-news/esma-adopts-final-product-intervention-measures-cfds-and-binary-options)). Those ESMA measures were temporary (up to three months, and renewable). National competent authorities later adopted their own measures, which "replaced ESMA's prior temporary measures" ([ESMA, Product intervention](https://www.esma.europa.eu/investor-corner/product-intervention)).

**Perps.** Equity [[concepts/glossary#perpetual-future|perpetual futures]] on venues such as Hyperliquid HIP-3 (including trade[XYZ]) and Ostium are synthetic contracts. They have no share custody and are cash-settled; there is no redemption into a share ([Hyperliquid HIP-3](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals); [trade[XYZ]](https://docs.trade.xyz/architecture); [Ostium](https://docs.ostium.com/protocol/how-ostium-works)). See [[platforms-venues/hyperliquid-equity-perps|Equity perps]].

A tokenized stock that is a tracker certificate or structured note can be economically closer to a derivative than to a registered share, but it is still the instrument described in its own documents, not a CFD or a perp. This is reference information, not legal advice.

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities>
- <https://www.sidley.com/en/insights/newsupdates/2026/01/sec-staff-unveils-a-playbook-for-tokenized-securities>
- <https://www.jonesday.com/en/insights/2026/02/sec-staff-provides-its-views-on-taxonomies-associated-with-tokenized-securities>
- <https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/frequently-asked-questions-relating-crypto-asset-activities-distributed-ledger-technology>
- <https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers>
- <https://www.sidley.com/en/insights/newsupdates/2025/12/sec-issues-further-crypto-asset-security-guidance-addresses-broker-dealer-physical-possession>
- <https://www.prnewswire.com/news-releases/kimber-digital-securities-becomes-a-registered-broker-dealer-bringing-real-us-securities-onchain-302935166.html>
- <https://docs.xstocks.fi/docs/frequently-asked-questions>
- <https://support.kraken.com/articles/xstocks-faq>
- <https://docs.ondo.finance/ondo-stocks/legal-and-regulatory>
- <https://docs.ondo.finance/ondo-stocks/overview>
- <https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks>
- <https://robinhood.com/eu/en/support/articles/stock-tokens-faq/>
- <https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf>
- <https://www.fca.org.uk/firms/contract-for-differences>
- <https://www.fca.org.uk/publication/policy/ps19-18.pdf>
- <https://www.esma.europa.eu/press-news/esma-news/esma-adopts-final-product-intervention-measures-cfds-and-binary-options>
- <https://www.esma.europa.eu/investor-corner/product-intervention>
- <https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals>
- <https://docs.trade.xyz/architecture>
- <https://docs.ostium.com/protocol/how-ostium-works>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://www.finra.org/rules-guidance/guidance/reports/2027-finra-annual-regulatory-oversight-report/crypto>
