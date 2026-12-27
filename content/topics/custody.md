---
title: Custody
tags:
- topics
last_checked: '2026-12-25'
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
- https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm
- https://data.sec.gov/submissions/CIK0000931488.json
- https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf
- https://www.sec.gov/rules-regulations/2026/12/s7-2026-41
- https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- https://www.sec.gov/files/34-107081-fact-sheet.pdf
- https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf
- https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926
- https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html
- https://www.nantx.com/
- https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm
- https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security
- https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/
- https://investors.bullish.com/news-releases/news-release-details/bullish-receives-required-regulatory-approvals-equiniti-deal
- https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826
- https://developers.circle.com/stablecoins/canton-registry
- https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html
- https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade
- https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/
- https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm
- https://xstocks.fi/xpo/risk-disclosure
- https://particula.io/blog/project-harmonia-publishes-first-independent-risk-assessments-of-11-tokenised-funds-on-solana
- https://docs.digitalasset.com/registry/features/force-transfer
description: 'Custody of a tokenized stock covers two questions: who holds the real share behind the token, and who controls the token itself.'
---

Custody of a tokenized stock covers two questions: who holds the real share behind the token, and who controls the token itself. For most backed tokens a custodian or broker-dealer named in the product's documents (such as Alpaca) holds the shares; for issuer-sponsored tokens the company's transfer agent keeps the official register instead (see [[overview|the overview]]).

## Who holds the shares behind most tokens

For tokens that are claims on real shares, those shares sit with a custodian or broker-dealer named in that product's documents, or the documents only say a regulated custodian. Alpaca is named below only where a document retrieved for this update says so. Issuer-sponsored tokens use a different pattern: the transfer agent keeps the company's register.

| Issuer or product | Who holds the backing shares, per the documents | Notes |
|---|---|---|
| [[issuers/coinbase-tokenized-stocks\|Coinbase]] tokenized stocks | Alpaca, in a bankruptcy-remote structure | From Coinbase/Base and Alpaca ITN sources, on the issuer page |
| [[issuers/ondo-global-markets\|Ondo Stocks]] | A regulated custodial broker-dealer, not named; Ankura Trust Company is security agent | Legal page: backed 1:1 (plus a buffer) by securities "held via a regulated custodial broker-dealer (and cash in transit)" ([Ondo legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). Alpaca Markets is on Ondo's partner list, which is not a statement that Alpaca holds the backing shares |
| [[issuers/xstocks-backed\|xStocks]] | Company statements differ | Kraken's FAQ (updated 11 Nov 2026): Alpaca Securities LLC, with InCore Bank as secondary custodian ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)); the official FAQ says "regulated custodians" unnamed ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)); Payward's 11 Nov 2026 release says GTN handles global execution and custody of the underlying ([Payward](https://www.payward.com/press-release/xstocks-uk-eu-equities)). Recorded side by side, not reconciled |
| [[issuers/robinhood-stock-tokens\|Robinhood]] | A US custody partner or US-licensed institution, unnamed | Jersey tokens: "US-based custody partner (name: unknown)"; EU Classic: "held securely by a US-licensed institution" ([Classic FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)) |
| [[issuers/backpack\|Backpack Securities]] | RQD Clearing, LLC and Atomic Vault Securities, LLC | On the issuer page |
| [[issuers/dinari\|Dinari]] | Qualified custody, firm not named | No named custodian found in newly retrieved docs |
| [[issuers/securitize\|Securitize]] Stocks | RQD Clearing described as having a clearing, custody and settlement role | Attributed to CoinDesk via an RQD repost, not a Securitize prospectus |
| [[issuers/superstate-opening-bell\|Superstate]] / issuer-sponsored | No third-party custodian of a wrapper | The token is the entry on the transfer-agent register |

- **Alpaca's own claims (2 Dec 2026):** it provides custody, clearing, settlement and movement of the underlying shares "backing more than 90% of tokenized stocks," with assets under custody of those shares "surpassed $4 billion" as of November 2026; not independently verified ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). A 17 Nov 2026 interview in The Block used a narrower wording, "tokenized stocks offered outside the U.S." Third-party market-share percentages (RWA Foundation, Token Terminal) were not verified and are not used.
- **FINRA approval (2 Dec 2026):** Alpaca Clearing can custody, clear and trade digital asset securities and hold the token and the underlying share in one regulated framework. BrokerCheck for Alpaca Securities LLC (CRD 288202) states "THE FIRM'S CLEARING AND CARRYING ACTIVITIES INCLUDE DIGITAL ASSET SECURITIES" (self-clearing and correspondent clearing, fully disclosed and omnibus; PDF created 28 Nov 2026, no CMA approval date) ([BrokerCheck](https://files.brokercheck.finra.org/firm/firm_288202.pdf)). CoinDesk, citing Yokokawa, notes the approval does not automatically put tokens on the systems used for traditional stocks ([CoinDesk](https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs)).
- **15 Oct 2026, NYSE Live:** Alpaca's CEO Yoshi Yokokawa (not NYSE staff) described clearing and custody of the underlying stocks, citing a clearing-broker license and DTC membership; Alpaca's own description from auto-generated captions, not a substitute for the product documents above ([NYSE Live](https://www.youtube.com/watch?v=c8VAgn88uqs)). Detail: [[infrastructure/alpaca|Alpaca]].

## Backed (third-party) models
Backed models hold the underlying shares with a [[concepts/glossary#custodian|custodian]] or broker-dealer ([[issuers/ondo-global-markets|Ondo]]: US broker-dealers; Dinari: registered US broker-dealer; Coinbase: bankruptcy-remote structure) ([Zerion](https://zerion.io/blog/best-tokenized-stock-platforms/), secondary; [Fensory](https://fensory.com/best/tokenized-stocks-platforms), secondary). SEC staff note holders of third-party tokens may face risks, such as the third party's bankruptcy, that holders of the underlying share would not ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)).

## Issuer-sponsored models
These replace custody with a transfer-agent register: the token is the ownership record (see [[issuers/securitize|Securitize]], [[issuers/superstate-opening-bell|Superstate]]). Where that register sits on a public chain the transfer agent does not control, recordkeeping controls become a custody issue too. Metrika's 3 Nov 2026 comment letter on the SEC transfer agent proposal (File S7-2026-30; advocacy, not law) asks the SEC to treat network risk as material under Rule 17ad-12, count the token's privileged functions and the off-chain address-to-holder mapping as exclusive control, treat an item as posted at the agent's documented finality standard, and reconcile supply across networks against the control book ([Metrika letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf)). Its incident figures are Metrika's monitoring data. On Canton, Fairmint's CIP-0133 (approved 8 Dec 2026) is planned to let holders share a wallet-viewable proof of ownership while the official register stays the record ([[infrastructure/fairmint|Fairmint]]; [Fairmint release](https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html)).

Two US designs announced on 15 Dec 2026, neither live, add variants. NantX would have a holder's broker withdraw shares from DTC into [[concepts/glossary#direct-registration-system-drs|direct registration]], with BlockAgent, a digital co-transfer agent, recording them on the issuer's register in the holder's name before they trade ([NantX](https://www.nantx.com/)). A planned WisdomTree ETF would keep one share class in two formats: DTC-held shares on the books of BNY in DTC's name, and Tokenized Shares kept by WisdomTree Transfers, Inc., whose records plus the onchain records are the official record ([485APOS](https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm); [[issuers/wisdomtree|WisdomTree]]).

A third planned design (18 Dec 2026, not yet live) is Equiniti's **Digital Share Bridge**, which received SEC Corp Fin staff Section 5 no-action relief: instead of moving shares out of DTC via DRS, Equiniti holds an omnibus custody account at a DTC-participant custodian with an issuer treasury sub-account (capped at 20% of DTC-held shares) while delivering tokenized shares on the issuer's register; Bullish received all required regulatory approvals on 17 Dec 2026 for its \$4.2 billion Equiniti acquisition, expected to close 6 Jan 2027 ([SEC staff response](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826); [Bullish](https://investors.bullish.com/news-releases/news-release-details/bullish-receives-required-regulatory-approvals-equiniti-deal); [[concepts/issuer-sponsored-token-coalition#equiniti-digital-share-bridge-and-sec-staff-no-action-relief-18-dec-2026|details]]).

## Register follows the token: a registered sovereign bond (Marshall Islands, Nov 2026)
Tokens can sit in any wallet, but only the transfer agent's own register decides who is the bondholder; a wallet that has not registered gets no rights. The Republic of the Marshall Islands registered, under Schedule B of the Securities Act of 1933, up to US\$30,000,000 more of its "tokenized perpetual adjustable-rate secured bonds" (prospectus dated 20 Nov 2026; EDGAR shows effective 30 Nov 2026) ([prospectus](https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm); [EDGAR submissions record](https://data.sec.gov/submissions/CIK0000931488.json)). A further issue of an existing series, partly sold under Regulation S; registration is not SEC approval. A sovereign bond, not a stock token.
- **Register:** off-chain and decisive. Bonds are uncertificated book-entry "based on the holdings of" the token, kept "in its own systems and without relying on a blockchain network"; they "may not be held or transferred independently from the Tokens."
- **No allowlist at the token:** tokens "are not subject to permission-list procedures" and can sit in any wallet. Until registration, a holder cannot exercise indenture rights (redemption payments, requesting redemption, voting). Bonds behind unregistered wallets are "unclaimed": amounts due are held in trust two years from the due date, claims lost after four (or sooner by law). The Republic and the token agent can freeze or seize tokens in certain circumstances. Compare the allowlist-at-the-token design of [[issuers/superstate-opening-bell|Superstate]].
- **Chains and token forms (19 Nov 2026):** a variable-value "Reference" token and a fixed-value "Non-Automatic Increase" token, both on Ethereum, Solana, Stellar and Canton; the token agent cancels one token and issues another to move a holder, so one bond interest is represented by one token at a time.
- **Parties and terms:** MI Financial Services DAO LLC is transfer agent and token agent; Surus Trust Company, LLC is trustee, collateral agent and custodian. Collateral is short-dated government securities and cash; holders can require repurchase at 100% of principal plus accrued interest; the Republic can redeem all bonds in an "Orderly Winddown Redemption" on at least 183 days' notice. Interest is the one-month Treasury rate minus a spread (2.0% at the prospectus date), paid by adding it to principal.

No holder count, trading volume or outstanding amount beyond the US\$30,000,000 offering is used. See [[topics/rules-by-jurisdiction|Rules by jurisdiction]].

## UK: planned safeguarding rules for tokenised securities (Dec 2026)
UK regulators have dated their plan for client-asset safeguarding rules for tokenised securities, but the rules do not exist yet. The 7 Dec 2026 [Tokenisation Roadmap](https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf) (FCA and Bank of England) covers UK wholesale markets and names no stock-token product. CASS is the FCA's client assets sourcebook.
- **H1 2027:** "proposed CASS rules for tokenised securities."
- **H2 2027:** "clarity on CASS treatment for tokenised securities."
- **2028 to 2029:** an "updated, permanent CASS regime for tokenised securities" (second figure).
- **Today:** firms "can custody assets under CASS 6."
- **Separately:** the FCA "will be consulting on a long-term client asset safeguarding regime" for relevant specified investment cryptoassets (those representing rights in securities or contractually based investments), citing loss or compromise of private keys, unauthorised transfers, uncertain ownership or entitlement, and treatment of client assets on insolvency. No consultation date is given.

See also [[concepts/international|International regimes]].

## DTC tokenized entitlements
Tokens are backed 1:1 by securities held at [[concepts/glossary#dtc|DTC]], which keeps the official books and records ([[infrastructure/dtcc-tokenization-pilot|DTCC Tokenization Service]]; [DTCC tear sheet](https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html)). Live 28 Oct 2026, delivering tokens to participants' wallets of choice ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).

## Broker-dealer custody of tokens
SEC staff will not object to a broker-dealer treating itself as having "physical possession" of a crypto asset security under Rule 15c3-3(b)(1) if conditions are met, chiefly control of the private keys and safeguards against theft or loss ([SEC staff statement, 17 Dec 2025](https://www.sec.gov/newsroom/speeches-statements/trading-markets-121725-statement-custody-crypto-asset-securities-broker-dealers)). A staff statement, not a rule.

On 8 Dec 2026 the SEC proposed to put this into rule text (Release 34-107081, File S7-2026-41). A proposal, nothing in force: documents retrieved on 9 Dec 2026 gave no Federal Register date, and the proposal was published in the Federal Register on 17 Dec 2026 (91 FR 83412, Doc. 2026-25711), opening the 60-day comment period through **16 Feb 2027** ([Federal Register](https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security); [SEC rule page](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41); [press release 2026-126](https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets)). Per the SEC's fact sheet and proposing release ([fact sheet](https://www.sec.gov/files/34-107081-fact-sheet.pdf); [proposing release](https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf)):

| Topic | What the proposal would do |
|---|---|
| Possession and control (Rule 15c3-3) | "Possession" of a customer's fully paid or excess-margin tokenized security when the broker-dealer holds the token by controlling the keys, with no outside control location; "control" when it sits at a Rule 15c3-3(c) control location (modernised). "Physical" and certificate references come out. A customer could demand delivery of fully paid tokenized securities to a destination it specifies, on full payment of any debt, with the same limits as certificated securities |
| Definition | A "tokenized security" is a financial instrument within the definition of "security" formatted as or represented by a crypto asset, with the ownership record kept in whole or part on or through one or more crypto networks; treated as a security under the Exchange Act |
| Non-security crypto assets | New Rule 15c3-6 (with 15c3-6a), modelled on Rule 15c3-3, for broker-dealers holding customers' non-security crypto assets; a separate category from tokenized stocks |
| Capital | 2% net-capital haircut for payment stablecoins that meet the GENIUS Act, 100% for those that do not. Technology-neutral for tokenized securities: an issuer-sponsored token generally gets the same haircut as the traditional security (15% in the listed-equity example); a third-party token is judged case by case on trading market, liquidity, depth and continuity |
| Records | Rule 17a-3 adds onchain fields: transaction hash, wallet and smart-contract addresses, block timestamp and digital token identifier |

The proposing release runs to 543 pages; this covers custody, capital and records only, not its economic analysis or request-for-comment questions. It does not name Securitize, Dinari, tZERO, Alpaca or Ondo. **Next steps (staff plan):** on 9 Dec 2026 the SEC's Trading and Markets Director, speaking for himself, said the Division will develop recommendations for a framework that "distinguishes self-custodial wallet functions from brokerage activity" ([SEC speech](https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926)).

## Vendors
- **AWS and Chainlink Runtime Environment (CRE) (17 Dec 2026 reference design):** An AWS Web3 Blog architecture contrasts off-chain custodian/CSD reserve attestations (validated across independent reporters before posting onchain, noting assurance still depends on the accuracy of the underlying sources) with direct on-chain collateral checks before minting, transfer or redemption ([AWS Web3 Blog](https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/)). See [[infrastructure/chainlink-equity-feeds|Chainlink]].
- **Circle native USDC on Canton (CIP-0112, 18 Dec 2026):** Wallets hold USDC as UTXO-style holding contracts, while Circle's transfer factory, instrument state and blocklist stay private to Circle's admin party and are fetched per transfer as disclosed contracts from Circle's offchain HTTP registry (`https://canton.circle.com`), creating a direct registry liveness dependency for moving funds ([Circle docs](https://developers.circle.com/stablecoins/canton-registry)).
- **Fairmint and Lombard Systems DvL collateral lock (17 Dec 2026; planned early-2027 pilot under an MOU, not live):** Locks pledged issuer-authorized tokenized shares in place on the official onchain shareholder register maintained by [[infrastructure/fairmint|Fairmint TA]] rather than transferring custody to a lender or collateral agent ([Fairmint release](https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html)).
- **Canton MainNet ML-DSA-65 post-quantum signing (19 Dec 2026):** Production opt-in NIST ML-DSA-65 signing keys for validators, wallets and parties (staged migration; full-stack post-quantum signing and encryption targeted by July 2027), requiring custody and hardware provider coordination for larger signatures at peak volume ([Canton release](https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade); [Canton Foundation roadmap](https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/)).
- **VanEck VLTXX / VAULT (22 Dec 2026):** Superstate Services LLC, the digital co-transfer agent, controls the blockchain-integrated recordkeeping; on-chain records, the off-chain register linking wallets to shareholder identity and any book-entry shares form the official record, reconciled at least daily, and the reconciled records control if there is a discrepancy ([SEC summary prospectus](https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm)).
- **xPO private-company tokens (risk disclosures, 22 Dec 2026):** the underlying private-company shares are held by Payward Assets Bermuda (SAC) Ltd. as custodian in a ring-fenced segregated cell for each issuance and are legally owned by the SAC for the benefit of PDSL, not tokenholders; the cell is meant to be out of reach of PDSL's other creditors ([xPO risk disclosures](https://xstocks.fi/xpo/risk-disclosure)).
- **Particula / Project Harmonia ratings (21 Dec 2026):** the redemption-risk assessments of 11 Solana tokenized funds also weigh the parties responsible for issuing, administering and safeguarding the fund and the resilience of its on-chain operations ([Particula](https://particula.io/blog/project-harmonia-publishes-first-independent-risk-assessments-of-11-tokenised-funds-on-solana)).

- **DA Registry force transfer (Digital Asset docs):** Registrars can enable force transfer when creating an instrument, and cannot change that setting later. Force transfer is disabled for instruments created before the feature was available. When it is enabled, the registrar can force transfer holdings from any holder to itself, without the holder's approval, for example to comply with a court order. Every force transfer is recorded on the ledger and appears in the holder's transaction history ([DA Registry docs](https://docs.digitalasset.com/registry/features/force-transfer)).

[[infrastructure/alpaca|Alpaca]] is a US broker-dealer with the FINRA approval above. [[infrastructure/zerohash|Zerohash]] markets a tokenization engine to brokerages ([Zerohash](https://zerohash.com/industries/brokerages)).

## What this means for holders
- With a [[concepts/glossary#wrapper|wrapper]], your protection depends on the issuer's [[concepts/glossary#custodian|custodian]] and whether the structure is [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]].
- Platform custody and token custody are separate questions: a venue can list a token without holding it (e.g. [[platforms-venues/okxice-tsv|OKXICE]]).
- To compare backing shares, redemption and attestations across 14 issuers, see [[comparisons/tokenized-stock-buyer-checklist|What to check before you buy a tokenized stock]].

## What if the issuer, custodian or my wallet has a problem?

It depends on the structure, and the product documents are the source, not this page. Reference information, not legal advice or a prediction of what would happen in a default.

| Scenario | Issuer-sponsored token | Bankruptcy-remote wrapper (xStocks, Ondo, Kraken/Backed) | Freely transferable wrapper or self-custody |
|---|---|---|---|
| Issuer fails | The token is the entry on the company's register; the register continues | Collateral in segregated accounts under a three-party structure (issuer, custodians, independent security agent); on default the security agent may assume control and distribute proceeds per the prospectus ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)). Ondo: bankruptcy-remote SPV, overcollateralization, a first-priority security interest held by a third-party security agent, daily attestations ([Ondo overview](https://docs.ondo.finance/ondo-stocks/overview); [legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). Kraken's FAQ: if Kraken or Backed goes bankrupt, users can still claim the underlying value directly with Alpaca ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)). These are the firms' descriptions | SEC staff: holders of third-party tokens "may be exposed to risks with respect to the third party, such as bankruptcy, to which a holder of the underlying security would not necessarily be exposed" ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)) |
| Custodian fails | No third-party custodian of a wrapper | Depends on the custodian and security-agent terms above | Depends on the product's documents |
| Lost or compromised wallet | May be recoverable if the transfer agent can re-verify the holder (Fairmint / CNTN, on the [[build/trading-reference-architecture#issuer-sponsored-register-permissions-and-recovery|reference architecture]]) | Depends on the product | May not be recoverable; control of the wallet is separate from who holds the backing shares |
| Issuer freeze or pause | Transfer agent controls | Only where documented: Coinbase's B20 docs say policies can allowlist or block transfers (a blocked transfer reverts), contract functions can be paused, and an oracle registry can pause a feed at its last value; mint and redeem can pause offchain during a corporate action without pausing the token ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks)) | This page attributes no general freeze power to issuers whose documents are not cited |
| Venue problem | — | A venue can list a token without holding it | Same |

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
- <https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm>
- <https://data.sec.gov/submissions/CIK0000931488.json>
- <https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets>
- <https://www.sec.gov/files/34-107081-fact-sheet.pdf>
- <https://www.sec.gov/files/rules/proposed/2026/34-107081.pdf>
- <https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926>
- <https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html>
- <https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm>
- <https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security>
- <https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/>
- <https://investors.bullish.com/news-releases/news-release-details/bullish-receives-required-regulatory-approvals-equiniti-deal>
- <https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826>
- <https://developers.circle.com/stablecoins/canton-registry>
- <https://www.globenewswire.com/news-release/2026/12/17/3424012/0/en/fairmint-an-sec-registered-transfer-agent-operating-onchain-partners-with-lombard-systems-to-unlock-shares-as-collateral-on-canton.html>
- <https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade>
- <https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/>
- <https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm>
- <https://xstocks.fi/xpo/risk-disclosure>
- <https://particula.io/blog/project-harmonia-publishes-first-independent-risk-assessments-of-11-tokenised-funds-on-solana>
- <https://docs.digitalasset.com/registry/features/force-transfer>
