---
title: Tokenized Securities Venues (TSVs)
seo_title: 'TSV (Tokenized Securities Venue): what it is and who has filed'
type: concept
description: A Tokenized Securities Venue (TSV) trades tokenized stocks onchain and is exempt from the SEC definition of exchange, 17 Sep 2026 to 17 Sep 2031.
tags:
- concepts
last_checked: '2026-12-13'
sources:
- https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption
- https://business.cch.com/srd/34-106402091726.pdf
- https://www.federalregister.gov/documents/2026/09/22/2026-19388/order-granting-temporary-conditional-exemptive-relief-pursuant-to-section-36a1-of-the-securities
- https://www.skadden.com/insights/publications/2026/09/sec-innovation-exemption-establishes
- https://www.nasdaq.com/docs/listings/faq-sec-innovation-exemption
- https://www.tokenizedstockvenue.com/notice.html
- https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.12.10.pdf
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://www.formationsecurities.com/notice.pdf
- https://www.fairmint.com/tokenized-securities-venue/notice/
- https://www.perpetuals.com/perpetuals-moves-to-offer-tokenized-u-s-stocks-under-sec-innovation-exemption.html
---

A **Tokenized Securities Venue (TSV)** is an onchain venue for trading tokenized stocks that the SEC has exempted from the definition of "exchange", from 17 Sep 2026 to 17 Sep 2031. The exemption comes from the SEC's temporary, conditional order Rel. 34-106402, known as the [[concepts/innovation-exemption|Innovation Exemption]], which covers permissioned automated market maker ([[concepts/glossary#amm-automated-market-maker|AMM]]) liquidity pools ([SEC order, section V](https://business.cch.com/srd/34-106402091726.pdf)). The order was published in the Federal Register on 22 Sep 2026 (91 FR 60168, [Federal Register](https://www.federalregister.gov/documents/2026/09/22/2026-19388/order-granting-temporary-conditional-exemptive-relief-pursuant-to-section-36a1-of-the-securities)). A TSV is exempt, not approved: the SEC staff does not pass upon the merits or accuracy of any TSV notice ([SEC](https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption)).

## What does a TSV have to do?
The main conditions, in brief ([SEC order](https://business.cch.com/srd/34-106402091726.pdf)):
- **30-day public notice.** At least 30 calendar days before operating, a TSV publishes a notice on its website and tells the SEC within one business day.
- **Issuer notice and objection (third-party tokens).** The TSV must notify the issuer of the underlying stock. Trading cannot start until 30 calendar days after the issuer receives the notice, and a timely objection means the TSV cannot make that stock available.
- **Caps.** Tier 1 cannot exceed 75 symbols and 0.25 percent of prior-month average daily share volume; Tier 2 cannot exceed 250 symbols and 2.5 percent ([SEC order](https://business.cch.com/srd/34-106402091726.pdf); [Skadden](https://www.skadden.com/insights/publications/2026/09/sec-innovation-exemption-establishes)).
- **Five-business-day updates.** The TSV revises its notice within five business days when it starts or stops making a stock available, pauses or resumes trading because of the volume caps, or receives a timely issuer objection.

The other conditions, including same rights as the underlying stock, public auditable smart contracts and synchronized halts, are covered on [[concepts/innovation-exemption|Innovation Exemption and the onchain-venue (TSV) model]].

## Is a TSV the same as TSV LLC?
No. "TSV" is the SEC's name for the category. [[platforms-venues/tsv-llc|TSV LLC]], a Puerto Rico company that runs a venue on Canton, is one company that filed a TSV notice, and its name matches the abbreviation. [[platforms-venues/okxice-tsv|OKXICE TSV]], [[platforms-venues/formation-securities|Formation Securities]] and [[infrastructure/fairmint#fairmint-tsv-notice-filed-23-nov-2026|Fairmint TSV]] are separate TSVs run by separate companies.

## Which firms have filed a TSV notice?
The SEC lists five persons that have submitted written notice of intent to operate as a TSV (page last reviewed or updated 25 Nov 2026). Inclusion on the list does not mean the person meets the TSV definition or has established that it meets the conditions of the exemption ([SEC](https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption)). Status below is from each venue's own latest notice or announcement that this wiki has read, as of 13 Dec 2026.

| Filer | Notice submitted to the SEC | Status | Issuer objections reported |
|---|---|---|---|
| [[platforms-venues/tsv-llc\|TSV LLC]] | 23 Sep 2026 | **Live since 4 Nov 2026.** Its notice v1.4 says it "has commenced making tokenized NMS stock of Canton Strategic Holdings, Inc. (Nasdaq: CNTN) available for trading" ([TSV LLC notice](https://www.tokenizedstockvenue.com/notice.html)). | None received, per its notice ([TSV LLC notice](https://www.tokenizedstockvenue.com/notice.html)). The one stock is issuer-sponsored. |
| [[platforms-venues/okxice-tsv\|OKXICE TSV]] | 4 Oct 2026 | **Live since 23 Nov 2026**, noon ET, per OKX ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)). | **68** issuers as of its 10 Dec 2026 notice, Alphabet counted once ([OKXICE notice, 10 Dec](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.12.10.pdf)). See [[platforms-venues/okxice-tsv#which-issuers-have-objected-to-okxice-trading-their-stock|OKXICE objections]]. |
| Kephas Corporation d/b/a Perpetuals.com | 14 Oct 2026 | **Planned.** Perpetuals.com announced on 14 Oct 2026 that it intends to offer tokenized US stocks under the exemption ([Perpetuals](https://www.perpetuals.com/perpetuals-moves-to-offer-tokenized-u-s-stocks-under-sec-innovation-exemption.html)). No source this wiki has read shows trading has started. | Not reported. |
| [[platforms-venues/formation-securities\|Formation Securities LLC]] | 9 Nov 2026 | **Not live as of its notice.** The 9 Nov 2026 notice describes a planned Solana venue and says trading had not commenced ([Formation notice](https://www.formationsecurities.com/notice.pdf)). | Not reported. |
| [[infrastructure/fairmint#fairmint-tsv-notice-filed-23-nov-2026\|Fairmint TSV LLC]] | 23 Nov 2026 | **Not live.** Its v1.0 notice says it has not commenced operations and that trading will not begin until at least 30 calendar days after the notice was published ([Fairmint TSV notice](https://www.fairmint.com/tokenized-securities-venue/notice/)). | Not reported. |

## Which TSVs are live?
Two, as of 13 Dec 2026: TSV LLC, trading one issuer-sponsored stock (CNTN) since 4 Nov 2026, and OKXICE TSV, trading since 23 Nov 2026. The other three have filed notices but, per the sources in the table, have not started trading.

## Is a TSV an exchange?
Not in the legal sense. The order exempts TSVs "from the definition of 'exchange' in section 3(a)(1) of the Securities Exchange Act of 1934" ([SEC order](https://business.cch.com/srd/34-106402091726.pdf)), so a TSV does not register as a national securities exchange. Each TSV's own notice says it is not registered with the SEC in any capacity for these activities, that the SEC has not passed upon the merits or accuracy of the notice, and that the venue is not subject to Regulation NMS (for example [OKXICE notice, 10 Dec 2026](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.12.10.pdf); [TSV LLC notice](https://www.tokenizedstockvenue.com/notice.html)).

## Can companies block tokenized versions of their stock?
For a third-party token, yes, at that venue only: the issuer has 30 calendar days from receiving the TSV's notice to object, the objection goes directly to that venue, and there is no blanket opt-out across TSVs ([Nasdaq issuer FAQ](https://www.nasdaq.com/docs/listings/faq-sec-innovation-exemption), last updated 29 Sep 2026). The window does not apply to an issuer-sponsored token, which the issuer's own transfer agent tokenizes with the issuer's authorization. Detail and the OKXICE objector history are in [[concepts/innovation-exemption#issuer-objection|Issuer objection]].

## What this means for holders
- A TSV is an exempt venue, not a registered exchange, and its notice is not reviewed or approved by the SEC.
- A stock tokenized for a TSV can be a third-party token, which the company may have objected to, or an issuer-sponsored token, which is recorded on the company's own register.
- Check the venue's current notice before trading: the notice, not the SEC list, is where a TSV discloses whether it is trading, which stocks it offers and its fees and risks.

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption>
- <https://business.cch.com/srd/34-106402091726.pdf>
- <https://www.federalregister.gov/documents/2026/09/22/2026-19388/order-granting-temporary-conditional-exemptive-relief-pursuant-to-section-36a1-of-the-securities>
- <https://www.skadden.com/insights/publications/2026/09/sec-innovation-exemption-establishes>
- <https://www.nasdaq.com/docs/listings/faq-sec-innovation-exemption>
- <https://www.tokenizedstockvenue.com/notice.html>
- <https://www.formationsecurities.com/notice.pdf>
- <https://www.fairmint.com/tokenized-securities-venue/notice/>
- <https://www.perpetuals.com/perpetuals-moves-to-offer-tokenized-u-s-stocks-under-sec-innovation-exemption.html>
