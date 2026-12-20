---
title: Legal structures
tags:
- topics
last_checked: '2026-12-17'
sources:
- https://www.theglobalcity.uk/PositiveWebsite/media/research-downloads/20261118_CW-Letter.pdf
- https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm
- https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf
- https://www.gov.uk/government/news/britain-steps-up-push-to-lead-next-generation-of-global-financial-marke
- https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526
- https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826
- https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security
- https://xstocks.fi/xpo
- https://www.coinbase.com/blog/the-next-phase-of-growth-for-coinbase-tokenized-stocks-on-base
description: 'Tokenized stocks come in a few legal forms: some are the real share, while others are a debt security, certificate or claim that tracks it.'
---

Tokenized stocks come in a few legal forms: some are the real share, while others are a debt security, certificate or claim that tracks it. The list below gives examples of each.

Tokenized stocks fall into distinct legal models ([Zerion](https://zerion.io/blog/best-tokenized-stock-platforms/)):
- **Debt security / certificate** backed by shares (Robinhood, bStocks, xStocks; and pre-launch **xPO** private-market tokens issued by Payward Digital Solutions Ltd. in Bermuda as debt obligations backed 1:1 by private shares in a segregated SPV cell, with no ownership, voting or pre-IPO redemption rights, [xPO terms](https://xstocks.fi/xpo)).
- **Beneficial claim** on custodied shares (Coinbase [[concepts/glossary#b20|B20]] and Coinbase Onchain SPV, Ltd tokens on Base — including 11 BlackRock iShares ETF-referencing tokens added 16 Dec 2026, which Coinbase notes are separate products and not shares of the underlying ETFs, [Coinbase](https://www.coinbase.com/blog/the-next-phase-of-growth-for-coinbase-tokenized-stocks-on-base); Securitize Stocks as [[concepts/glossary#security-entitlement|security entitlements]], convertible to registered shares).
- **Issuer-sponsored shares** recorded by a [[concepts/glossary#transfer-agent|transfer agent]] (Securitize, Superstate Opening Bell).
- **Blockchain-native equity** (Figure FGRS).
- **Same security, tokenized form** inside the US market structure (Nasdaq / [[concepts/glossary#dtc|DTC]] pilot, [SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)).
- **One fund share, two recordkeeping formats** (WisdomTree 500 Digital ETF; SEC staff no-action letter, 15 Dec 2026): tokenized and DTC-held shares are one share class with the same rights ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)); see [[issuers/wisdomtree|WisdomTree]].
- **Two-way reformatting between DTC and issuer register** (Equiniti Digital Share Bridge, planned early 2027; SEC Corp Fin staff no-action letter, 18 Dec 2026): Section 5 relief only, based on representations that the tokenized share is the same security with identical rights and the same holder before and after ([SEC staff response](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826)); see [[concepts/issuer-sponsored-token-coalition|Issuer Sponsored Token Coalition]].
- **Debt whose register follows the token** (Republic of the Marshall Islands tokenized bonds, Schedule B registered in Nov 2026): the transfer agent's off-chain register is the official record, "based on the holdings of" the token; the bonds "may not be held or transferred independently from the Tokens", and a wallet that has not registered is not treated as a holder ([prospectus](https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm)). Details are on the [[topics/custody#register-follows-the-token-a-registered-sovereign-bond-marshall-islands-nov-2026|custody page]].
Rights differ: backing does not automatically confer shareholder rights. In the UK, an 18 Nov 2026 letter from the Wholesale Digital Markets Champion says "the treatment of registers in the Companies Act... could prevent the issuance of digitally native equities" ([letter](https://www.theglobalcity.uk/PositiveWebsite/media/research-downloads/20261118_CW-Letter.pdf)). On 7 Dec 2026 HM Treasury said that "from 6 December 2027, subject to Parliamentary approval and final readiness work, paper share certificates will be replaced by digital records", with existing shareholders keeping their rights ([HM Treasury](https://www.gov.uk/government/news/britain-steps-up-push-to-lead-next-generation-of-global-financial-marke)). The same day the FCA and Bank of England's [Tokenisation Roadmap](https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf) said FCA guidance on non-native tokens, meaning tokenised representations of existing securities (including "digital twins" and "exposure" tokens that give only a contractual right against a third party), is due in Q1 2027. It adds that "a tokenised security remains a security" and that consumers should understand when a token does not carry the same rights as the underlying security.

In the [[concepts/glossary#issuer-sponsored-token|issuer-sponsored]] model the token is tied to the company's official shareholder register, so voting, dividend and corporate-action rights carry over; wrapped and synthetic tokens only track the share. Most US shares sit in [[concepts/glossary#street-name|street name]], registered to DTC's nominee [[concepts/glossary#cede--co|Cede & Co.]]; moving them into the holder's own name runs through the [[concepts/glossary#direct-registration-system-drs|Direct Registration System (DRS)]], which DTC has proposed to speed up "from days to minutes" ([SEC notice](https://www.federalregister.gov/documents/2026/10/05/2026-20301/self-regulatory-organizations-the-depository-trust-company-notice-of-filing-of-proposed-rule-change)). Since Sep 2026 the [[concepts/issuer-sponsored-token-coalition|Issuer Sponsored Token Coalition]] has pushed this model ([Bullish](https://www.bullish.com/us/news-insights/leading-market-infrastructure-firms-form-coalition-to-advance-issuer-sponsored-tokenized-securities)). On the US broker-dealer side, the SEC's proposed financial responsibility rules (Release 34-107081, published in the Federal Register on 17 Dec 2026 at 91 FR 83412, comments due 16 Feb 2027) would codify "tokenized security" as a security under the Exchange Act while creating a separate customer-protection rule (proposed Rule 15c3-6) for non-security crypto assets ([Federal Register](https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security)).

## Sources
Public originals for the facts on this page.

- <https://www.theglobalcity.uk/PositiveWebsite/media/research-downloads/20261118_CW-Letter.pdf>
- <https://www.sec.gov/Archives/edgar/data/931488/000110465926130527/tm2611404d12_sb.htm>
- <https://www.fca.org.uk/publication/corporate/tokenisation-roadmap-our-plan-wholesale-markets.pdf>
- <https://www.gov.uk/government/news/britain-steps-up-push-to-lead-next-generation-of-global-financial-marke>
- <https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526>
- <https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/equiniti-tokenization-program-121826>
- <https://www.federalregister.gov/documents/2026/12/17/2026-25711/broker-dealer-financial-responsibility-rules-as-applied-to-tokenized-securities-and-non-security>
- <https://xstocks.fi/xpo>
- <https://www.coinbase.com/blog/the-next-phase-of-growth-for-coinbase-tokenized-stocks-on-base>
