---
title: Custody
tags:
- topics
last_checked: 2026-12-11
sources:
- https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live
- https://zerion.io/blog/best-tokenized-stock-platforms/
- https://fensory.com/best/tokenized-stocks-platforms
- https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers
- https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities
- https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html
- https://zerohash.com/industries/brokerages
- https://docs.ondo.finance/ondo-stocks/legal-and-regulatory
- https://docs.xstocks.fi/docs/frequently-asked-questions
- https://support.kraken.com/articles/xstocks-faq
- https://robinhood.com/eu/en/support/articles/stock-tokens-faq/
- https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks
- https://www.payward.com/press-release/xstocks-uk-eu-equities
- https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf
- https://www.youtube.com/watch?v=c8VAgn88uqs
- https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/
- https://files.brokercheck.finra.org/firm/firm_288202.pdf
- https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs
- https://www.theblock.co/news/business/2026-11-17-alpaca-says-tokenization-network-tops-10-billion-minting-redemption-volume-442667
- https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm
- https://data.sec.gov/submissions/CIK0000931488.json
- https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf
- https://www.sec.gov/rules-regulations/2026/12/s7-2026-41
- https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- https://www.sec.gov/files/34-107081-fact-sheet.pdf
- https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf
- https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926
description: 'Custody of a tokenized stock covers two questions: who holds the real share behind the token, and who controls the token itself.'
---

Custody of a tokenized stock covers two questions: who holds the real share behind the token, and who controls the token itself. For most backed tokens a custodian or broker-dealer named in the product's documents (such as Alpaca) holds the shares; for issuer-sponsored tokens the company's transfer agent keeps the official register instead.

Who holds the real share, and who holds the keys, differs by model (see [[overview|the overview]]).

## Who holds the shares behind most tokens

For tokens that are claims on real shares, those shares sit with a custodian or broker-dealer named in that product's documents — or, in some cases, the documents only say a regulated custodian and do not name the firm. Alpaca is named below only where a document retrieved for this update says so. Issuer-sponsored tokens do not use this pattern: the transfer agent keeps the company's register.

| Issuer or product | Who holds the backing shares, per the documents | Notes |
|---|---|---|
| [[issuers/coinbase-tokenized-stocks\|Coinbase]] tokenized stocks | Alpaca, in a bankruptcy-remote structure | Already recorded on the issuer page from Coinbase/Base and Alpaca ITN sources. |
| [[issuers/ondo-global-markets\|Ondo Stocks]] | A regulated custodial broker-dealer, not named on the legal page; Ankura Trust Company acts as security agent | The legal page says the notes are backed 1:1 (plus a buffer) by underlying securities "held via a regulated custodial broker-dealer (and cash in transit)" ([Ondo legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). Alpaca Markets appears on Ondo's partner list; that list is not, by itself, a statement that Alpaca is the custodian of the backing shares. |
| [[issuers/xstocks-backed\|xStocks]] | Company statements differ | Kraken's FAQ, last updated 11 Nov 2026, says underlying shares are held by Alpaca Securities LLC, with InCore Bank as a secondary custodian ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)). The official xStocks FAQ still says "regulated custodians" without naming them ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)). Payward's 11 Nov 2026 release says GTN handles global execution and custody of the traditional assets that underpin each token, in the context of a Payward Services partnership ([Payward](https://www.payward.com/press-release/xstocks-uk-eu-equities)). These statements are recorded side by side, not reconciled here. |
| [[issuers/robinhood-stock-tokens\|Robinhood]] | A US-based custody partner or US-licensed institution, not named in the documents cited here | Jersey Stock Tokens: "US-based custody partner (name: unknown)," already on the issuer page. EU Classic Stock Tokens: "The underlying assets are held securely by a US-licensed institution," unnamed ([Classic FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)). |
| [[issuers/backpack\|Backpack Securities]] | RQD Clearing, LLC and Atomic Vault Securities, LLC | Already recorded on the issuer page. |
| [[issuers/dinari\|Dinari]] | Qualified custody, firm not named on the issuer page | Already recorded; this pass did not find a named custodian in newly retrieved issuer docs. |
| [[issuers/securitize\|Securitize]] Stocks | RQD Clearing has been described as having a role in clearing, custody and settlement | That wording is already on the issuer page, attributed to CoinDesk via an RQD repost, not to a Securitize prospectus retrieved here. |
| [[issuers/superstate-opening-bell\|Superstate]] / issuer-sponsored shares | Not a third-party custodian of a wrapper | The token is the entry on the company's transfer-agent register. |

Third-party market-share figures from data vendors were not included: a RWA Foundation or Token Terminal percentage was not verified against a methodology write-up here. Alpaca's own 2 Dec 2026 post claims it provides custody, clearing, settlement and movement of the underlying shares "backing more than 90% of tokenized stocks," and that as of November 2026 its assets under custody of those underlying shares "surpassed $4 billion." Those are Alpaca's figures, not independently verified ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). A 17 Nov 2026 interview reported by The Block used a narrower wording, "tokenized stocks offered outside the U.S." See [[infrastructure/alpaca|Alpaca]].

In a 15 Oct 2026 interview on NYSE Live, Alpaca's co-founder and CEO, Yoshi Yokokawa — not NYSE staff — described the firm as providing traditional-finance clearing and custody of the underlying stocks that are minted into tokens, and cited a clearing-broker license and DTC membership as part of that role. That is Alpaca's own description, from auto-generated captions of the interview, not a substitute for the product documents in the table above ([NYSE Live](https://www.youtube.com/watch?v=c8VAgn88uqs)).

On 2 Dec 2026 Alpaca said FINRA had approved Alpaca Clearing's continuing membership application, so Alpaca can custody, clear and trade digital asset securities, including tokenized stocks, and can hold both the tokenized stock and the underlying share in a single regulated brokerage framework at Alpaca Clearing ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). The BrokerCheck report for Alpaca Securities LLC (CRD 288202; other name Alpaca Clearing) states that "THE FIRM'S CLEARING AND CARRYING ACTIVITIES INCLUDE DIGITAL ASSET SECURITIES," and describes those activities as including self-clearing and correspondent clearing on a fully disclosed and omnibus basis ([BrokerCheck](https://files.brokercheck.finra.org/firm/firm_288202.pdf)). The retrieved PDF's document creation timestamp is 28 Nov 2026; the report does not itself give a CMA approval date. CoinDesk, citing an interview with Yokokawa, notes that the approval does not automatically put the tokens on the same custody and settlement systems used for traditional stocks ([CoinDesk](https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs)). Detail: [[infrastructure/alpaca|Alpaca]].

## Backed (third-party) models
Backed models hold the underlying shares with a [[concepts/glossary#custodian|custodian]] or broker-dealer ([[issuers/ondo-global-markets|Ondo]]: US broker-dealers; Dinari: registered US broker-dealer; Coinbase: bankruptcy-remote structure) ([Zerion](https://zerion.io/blog/best-tokenized-stock-platforms/), secondary; [Fensory](https://fensory.com/best/tokenized-stocks-platforms), secondary). SEC staff note that holders of third-party tokens may face risks, such as the third party's bankruptcy, that holders of the underlying share would not ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)).

## Issuer-sponsored models
These replace custody with a transfer-agent register: the token is the ownership record (see [[issuers/securitize|Securitize]], [[issuers/superstate-opening-bell|Superstate]]).

Where that register, or a component of it, sits on a public chain the transfer agent does not control, recordkeeping controls become a custody issue as well as a regulatory one. Metrika's 3 Nov 2026 comment letter on the SEC transfer agent proposal (File S7-2026-30) is advocacy, not law; it asks the SEC to treat network risk as a material risk under Rule 17ad-12, to treat exclusive control as covering the token's privileged functions and the off-chain address-to-holder mapping, to treat an item as posted when it reaches the agent's documented finality standard, and to reconcile supply across networks against the control book ([Metrika letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf)). The incident figures in that letter are Metrika's monitoring data.

## Register follows the token: a registered sovereign bond (Marshall Islands, Nov 2026)
In this design the tokens can sit in any wallet, but only the transfer agent's own register decides who is the bondholder, and a wallet that has not registered gets no rights.
The Republic of the Marshall Islands registered, under Schedule B of the Securities Act of 1933, up to US\$30,000,000 more of its "tokenized perpetual adjustable-rate secured bonds". The prospectus is dated 20 Nov 2026 and EDGAR lists the registration as effective on 30 Nov 2026 ([prospectus](https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm); [EDGAR submissions record](https://data.sec.gov/submissions/CIK0000931488.json)). The new bonds are a further issue of an existing series, and part of the offering is sold under Regulation S. Registration is not SEC approval of the securities; the prospectus says the SEC has not approved or disapproved them. This is a sovereign bond, not a stock token.

- **The register is off-chain and decides.** The bonds are uncertificated and recorded in book-entry form by the transfer agent "based on the holdings of" the related token. The agent keeps that register "in its own systems and without relying on a blockchain network", and the bonds "may not be held or transferred independently from the Tokens" ([prospectus](https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm)).
- **No allowlist at the token.** Tokens "are not subject to permission-list procedures" and can be held in any wallet on the chain, including wallets that have not completed the issuer's wallet registration. Until a holder completes registration, the prospectus says it will not be registered as a Holder and cannot exercise rights under the indenture, including payments on a redemption, requesting redemption, or voting. Bonds behind tokens in unregistered wallets are recorded as "unclaimed"; amounts due are held in trust only until two years from the due date, and claims are lost after four years (or sooner if the law says so). The Republic and the token agent can freeze or seize tokens in certain circumstances ([prospectus](https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm)). Compare the allowlist-at-the-token design of [[issuers/superstate-opening-bell|Superstate]] funds.
- **Chains and token forms.** As of 19 Nov 2026 two token variations were outstanding, a variable-value "Reference" token and a fixed-value "Non-Automatic Increase" token, and both could be held on Ethereum, Solana, Stellar and Canton. The token agent moves a holder between variations or chains by cancelling one token and issuing another, so one bond interest is represented by only one token at a time.
- **Who does what.** MI Financial Services DAO LLC is both transfer agent and token agent; Surus Trust Company, LLC is trustee, collateral agent and custodian of the collateral accounts. The bonds are secured by collateral of short-dated government securities and cash, and holders can require repurchase at 100% of principal plus accrued interest. The Republic can also redeem all bonds in an "Orderly Winddown Redemption" on at least 183 days' notice, after which holder redemption rights end. Interest is the one-month Treasury rate minus a spread, 2.0% at the prospectus date, paid by adding it to principal.

No holder count, trading volume or outstanding amount beyond the US\$30,000,000 offering size is used here. For the US rules row, see [[topics/rules-by-jurisdiction|Rules by jurisdiction]].

## UK: planned safeguarding rules for tokenised securities (Dec 2026)
UK regulators have dated their plan to write client-asset safeguarding rules for tokenised securities, but the rules do not exist yet.
The 7 Dec 2026 [Tokenisation Roadmap](https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf) from the FCA and Bank of England lists, in its timeline, "proposed CASS rules for tokenised securities" in H1 2027 and "clarity on CASS treatment for tokenised securities" in H2 2027; a second figure shows an "updated, permanent CASS regime for tokenised securities" in 2028 to 2029. CASS is the FCA's client assets sourcebook. The Roadmap says firms today "can custody assets under CASS 6". Separately, the FCA says it "will be consulting on a long-term client asset safeguarding regime" for relevant specified investment cryptoassets, meaning cryptoassets that represent rights in securities or contractually based investments. It names risks such as loss or compromise of private keys, unauthorised transfers, uncertainty over ownership or entitlement, and the treatment of client assets if a firm becomes insolvent. The text gives no consultation date for that regime. The Roadmap covers UK wholesale markets and does not name any stock-token product ([Tokenisation Roadmap](https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf)). See also [[concepts/international|International regimes]].

## DTC tokenized entitlements
Tokens are backed 1:1 by securities held at [[concepts/glossary#dtc|DTC]], and DTC keeps the official books and records ([[infrastructure/dtcc-tokenization-pilot|DTCC Tokenization Service]]; [DTCC tear sheet](https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html)). The service went live on 28 Oct 2026, delivering tokens to participants' wallets of choice ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).

## Broker-dealer custody of tokens
SEC staff will not object to a broker-dealer treating itself as having "physical possession" of a crypto asset security under Rule 15c3-3(b)(1) if conditions are met, chiefly control of the private keys and safeguards against their theft or loss ([SEC staff statement, 17 Dec 2025](https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers)). This is a staff statement, not a rule.

On 8 Dec 2026 the SEC proposed to put this into rule text (Release 34-107081, File S7-2026-41). It is a proposal, not a rule, and nothing in it is in force. Comments are due 60 days after the proposing release is published in the Federal Register; the documents retrieved on 9 Dec 2026 give no publication date, so there is no comment deadline yet ([SEC rule page](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41); [press release 2026-126](https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets)). What it would do, per the SEC's fact sheet and proposing release ([fact sheet](https://www.sec.gov/files/34-107081-fact-sheet.pdf); [proposing release](https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf)):

- **Possession and control (Rule 15c3-3).** A broker-dealer would have "possession" of a customer's fully paid or excess-margin tokenized security when it holds the token for the customer by controlling the keys, without using an outside control location. It would have "control" when the security sits at one of the Rule 15c3-3(c) control locations, which the proposal modernises. The word "physical" would come out of "physical possession" and references to certificates would be removed. A customer could also demand delivery of fully paid tokenized securities to a destination the customer specifies, on full payment of any debt to the broker-dealer, subject to the same limits as for certificated securities.
- **Definition.** A "tokenized security" would be a financial instrument within the definition of "security" that is formatted as or represented by a crypto asset, where the record of ownership is kept in whole or in part on or through one or more crypto networks. The release treats it as a security under the Exchange Act.
- **Non-security crypto assets.** A new Rule 15c3-6 (with 15c3-6a), closely modelled on Rule 15c3-3, would set possession-or-control and reserve requirements for broker-dealers that hold customers' non-security crypto assets. That is a separate category from the tokenized stocks this wiki covers.
- **Capital.** A 2% net-capital haircut for payment stablecoins that meet the GENIUS Act and 100% for those that do not. For tokenized securities the release says the capital rules are technologically neutral: an issuer-sponsored token would generally get the same haircut as the traditional security (15% in its listed-equity example), while a third-party token would be judged case by case on whether it has the same trading market, liquidity, depth and continuity as the underlying security.
- **Records.** Rule 17a-3 would add onchain data fields for tokenized securities and non-security crypto assets: the transaction hash, wallet and smart-contract addresses, the block timestamp and a digital token identifier.

The proposing release runs to 543 pages; this section covers the custody, capital and records parts only and does not summarise its economic analysis or request-for-comment questions. The release does not name Securitize, Dinari, tZERO, Alpaca or Ondo; it mentions a few crypto trading firms only in a footnote and a rulemaking-petition citation.

Next steps (staff plan, not a proposal): on 9 Dec 2026 the SEC's Trading and Markets Director said the Division will develop recommendations for a framework that "distinguishes self-custodial wallet functions from brokerage activity", speaking for himself and not the Commission ([SEC speech](https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926)).

## Vendors
[[infrastructure/alpaca|Alpaca]] is a US broker-dealer whose 2 Dec 2026 post says FINRA approved its continuing membership application to custody, clear and trade digital asset securities, including tokenized stocks ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). [[infrastructure/zerohash|Zerohash]] markets a tokenization engine to brokerages ([Zerohash](https://zerohash.com/industries/brokerages)).

## What this means for holders
- With a [[concepts/glossary#wrapper|wrapper]], your protection depends on the issuer's [[concepts/glossary#custodian|custodian]] and whether the structure is [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]].
- Platform custody and token custody are separate questions: a venue can list a token without holding it (e.g. [[platforms-venues/okxice-tsv|OKXICE]]).
- To compare who holds the backing shares, what you can redeem and what attestation each issuer describes across 14 issuers, see [[comparisons/tokenized-stock-buyer-checklist|What to check before you buy a tokenized stock]].

## What if the issuer, custodian or my wallet has a problem?

It depends on the structure, and the product documents are the source, not this page. This is reference information, not legal advice or a prediction of what would happen in a default.

- **Issuer-sponsored tokens.** The token is the entry on the company's official register. A lost key may be recoverable if the transfer agent can re-verify the holder, as already described for the Fairmint / CNTN example on the [[build/trading-reference-architecture#issuer-sponsored-register-permissions-and-recovery|reference architecture]].
- **Bankruptcy-remote wrappers.** Some third-party products describe a bankruptcy-remote SPV, segregated custody, and a security agent. The official xStocks FAQ describes collateral in segregated accounts under a three-party structure (issuer, custodians, and an independent security agent) and says that if the issuer defaults, the security agent may assume control and distribute proceeds per the prospectus ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)). Ondo describes a bankruptcy-remote SPV, overcollateralization, a first-priority security interest held by a third-party security agent, and daily attestations ([Ondo overview](https://docs.ondo.finance/ondo-stocks/overview) and [legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). Kraken's FAQ says the SPV structure is designed so that if Kraken or Backed goes bankrupt, users can still claim the underlying value of their assets directly with Alpaca ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)). Those are the firms' descriptions.
- **Staff risk note.** SEC staff have said that holders of third-party tokens "may be exposed to risks with respect to the third party, such as bankruptcy, to which a holder of the underlying security would not necessarily be exposed" ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)).
- **Issuer freeze or blocking powers, only where documented.** Coinbase's B20 docs say policies can allowlist or block transfers (a blocked transfer reverts), that specific contract functions can be paused, and that a Coinbase onchain oracle registry can pause a feed so that it holds the last known value; mint and redeem can also be paused offchain during a corporate action without pausing the token onchain ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks)). This page does not attribute a general freeze power to issuers whose documents are not cited for it.
- **Wallet or venue problems.** If you hold the token in a self-custodial wallet, control of the wallet is separate from who holds the backing shares. A venue can list a token without holding it. Recovery after a lost or compromised wallet depends on the product: an issuer-sponsored transfer agent may have a documented recovery path; a freely transferable wrapper may not.

*Reference information only, not investment advice. This page is not a prediction of recovery in a default.*

## Sources
Public originals for the facts on this page.

- <https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live>
- <https://zerion.io/blog/best-tokenized-stock-platforms/>
- <https://fensory.com/best/tokenized-stocks-platforms>
- <https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers>
- <https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities>
- <https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html>
- <https://zerohash.com/industries/brokerages>
- <https://docs.ondo.finance/ondo-stocks/legal-and-regulatory>
- <https://docs.xstocks.fi/docs/frequently-asked-questions>
- <https://support.kraken.com/articles/xstocks-faq>
- <https://robinhood.com/eu/en/support/articles/stock-tokens-faq/>
- <https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks>
- <https://www.payward.com/press-release/xstocks-uk-eu-equities>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf>
- <https://www.youtube.com/watch?v=c8VAgn88uqs>
- <https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/>
- <https://files.brokercheck.finra.org/firm/firm_288202.pdf>
- <https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs>
- <https://www.theblock.co/news/business/2026-11-17-alpaca-says-tokenization-network-tops-10-billion-minting-redemption-volume-442667>
- <https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm>
- <https://data.sec.gov/submissions/CIK0000931488.json>
- <https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets>
- <https://www.sec.gov/files/34-107081-fact-sheet.pdf>
- <https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf>
- <https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926>
