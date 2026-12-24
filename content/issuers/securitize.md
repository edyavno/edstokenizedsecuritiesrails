---
name: Securitize (issuer-sponsored shares)
jurisdiction: unknown
product_name: Securitize Stocks; issuer-sponsored tokenized shares
structure: 'Securitize Stocks: UCC Article 8 security entitlements, 1:1 backed, via Securitize''s broker-dealer; also issuer-sponsored shares'
chains:
- Algorand (Exodus)
- Ethereum (per Zerion, secondary)
- Solana (per Zerion, secondary)
- Avalanche (per Zerion, secondary)
- XLayer (OKXICE TSV tokenizer role)
who_can_buy: Eligible investors in the United States, the European Union and other permitted jurisdictions (Securitize, 2 Nov 2026)
num_assets: More than 50 U.S. equities (Securitize, 19 Nov 2026); 25 on 2 Nov 2026
structure_short: Security entitlements + issuer shares
who_can_buy_short: Issuer-specific
last_checked: '2026-12-23'
title: Securitize (issuer-sponsored shares)
tags:
- issuers
type: issuer
chain:
- Algorand (Exodus)
- Ethereum (per Zerion, secondary)
- Solana (per Zerion, secondary)
- Avalanche (per Zerion, secondary)
- XLayer (OKXICE TSV tokenizer role)
status: live (Securitize Stocks launched 2026-10-08)
last_updated: '2026-12-23'
description: Securitize is a tokenization company and transfer agent that puts company shares and funds onchain.
---

Securitize is a tokenization company and transfer agent that puts company shares and funds onchain. Its Securitize Stocks, launched on 8 Oct 2026 on Solana, are 1:1-backed tokenized US stocks held as security entitlements through Securitize's broker-dealer, convertible to direct registration where available.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** unknown  
> **Chain:** Algorand (Exodus), Ethereum (per Zerion, secondary), Solana (per Zerion, secondary), Avalanche (per Zerion, secondary), XLayer (OKXICE TSV tokenizer role)  
> **Status:** live (Securitize Stocks launched 2026-10-08)  
> **Last updated:** 2026-12-23  

| Field | Value |
|---|---|
| name | Securitize (issuer-sponsored shares) |
| jurisdiction | unknown |
| product_name | Securitize Stocks; issuer-sponsored tokenized shares |
| structure | Securitize Stocks: UCC Article 8 security entitlements, 1:1 backed, via Securitize's broker-dealer; also issuer-sponsored shares |
| chains | Algorand (Exodus), Ethereum (per Zerion, secondary), Solana (per Zerion, secondary), Avalanche (per Zerion, secondary), XLayer (OKXICE TSV tokenizer role) |
| who_can_buy | Eligible investors in the United States, the European Union and other permitted jurisdictions (Securitize, 2 Nov 2026) |
| num_assets | More than 50 U.S. equities (Securitize, 19 Nov 2026); 25 on 2 Nov 2026 |

- **Example:** Exodus Class A common stock tokens on Algorand, with Securitize as [[concepts/glossary#transfer-agent|transfer agent]] ([PR Newswire](https://www.prnewswire.com/news-releases/exodus-issues-security-token-on-algorand-expanding-access-to-the-growing-digital-security-ecosystem-301304582.html)); trading began on Securitize Markets in March 2022 ([Securitize](https://securitize.io/press-releases/exodus-begins-trading-on-securitize-markets)).
- **17 Nov 2026, River One:** Securitize completed its acquisition of River One (River Credit Labs Inc.), a New York asset-backed warehouse lender founded in 2025 that aims to connect stablecoin capital with traditional lending; Securitize's first acquisition since becoming public in July 2026; River One's Harbor framework could bring structured credit products onchain ([Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-Completes-Acquisition-of-River-One-Expanding-Into-6-Trillion-Asset-Backed-Finance-Market/default.aspx)).

## What are Securitize Stocks?
Securitize Stocks, launched on 8 Oct 2026, are UCC Article 8 security entitlements to US stocks, 1:1 backed, held through Securitize's [[concepts/glossary#broker-dealer|broker-dealer]] on [[concepts/glossary#solana|Solana]], settled in USDC.

| Fact | Detail |
|---|---|
| Structure | A convertible [[concepts/glossary#entitlement-token|entitlement token]] (CET); convertible to direct registration where available (the issuer must elect to permit it) |
| Launch | 8 Oct 2026; Jump makes markets on the PropAMM; an NYSE venue was planned in the launch release ([PR Newswire](https://www.prnewswire.com/news-releases/securitize-launches-global-onchain-trading-of-us-stocks-with-security-entitlements-302902107.html); [RQD](https://rqdclearing.com/securitize-launches-global-onchain-trading-of-u-s-stocks-with-security-entitlements/)) |
| Who | Eligible investors in the US, EU and other permitted jurisdictions; backing shares will not be lent out; lending and collateral use on markets like Aave planned |
| Offering | 12 companies at launch per CoinDesk ([CoinDesk](https://www.coindesk.com/business/2026/10/08/securitize-brings-apple-nvidia-and-tesla-to-solana-with-nyse-trading-in-the-works), news): AAPL, MSFT, NVDA, GOOG, TSLA, META, AMZN, NFLX, CRCL, SPCX, MSTR, PLTR |
| 2 Nov 2026 second wave | 13 more, total 25: Arista Networks (ANET), Flex Ltd. (FLEX), Exxon Mobil (XOM), GameStop (GME), Johnson & Johnson (JNJ), Lockheed Martin (LMT), Lumentum (LITE), Merck & Co. (MRK), Salesforce (CRM), Seagate Technology (STX), Texas Instruments (TXN), The Walt Disney Company (DIS), Uber Technologies (UBER) ([Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-Expands-Onchain-U-S--Stock-Offering-to-25-Equities/default.aspx)) |
| 19 Nov 2026 | Anthropic (ANT), Amgen and Fox added; more than 50 US equities (below) |
| Custody | Q3 2026 10-Q: Securitize Markets received FINRA approval to custody tokenized securities after SEC staff's December 2025 custody statement ([10-Q](https://www.sec.gov/Archives/edgar/data/2094496/000162828026073910/secz-20260930.htm)) |

- **Aave:** official Aave sources reviewed on 23 Nov 2026 do not list Securitize stock entitlement tokens as collateral. Separately, on 24 Nov 2026 Securitize said HINC, a Neuberger Berman high-yield fund token it administers (not a Securitize Stocks token), "is live on @aave Horizon" as collateral to borrow USDC, GHO and RLUSD ([Securitize on X](https://x.com/Securitize/status/2125228557848723756); [HINC ARFC](https://governance.aave.com/t/arfc-onboard-hinc-neuberger-securitize-high-income-tokenized-fund-to-aave-horizon/25500)).
- **SEC proposal (8 Dec 2026, Release 34-107081):** would put in rule text how a broker-dealer holds a customer's tokenized securities (possession by controlling the keys, or control at a listed location). A proposal, not in force; it does not name Securitize or Securitize Markets ([SEC](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41); [[topics/custody#broker-dealer-custody-of-tokens|Custody]]).
- **16 Nov 2026, Apple dividend:** paid in USDC on Solana to holders of its Apple token; figures on [[topics/corporate-actions-and-dividends#securitize-apple-dividend-16-nov-2026|Corporate actions]] ([Bitquery](https://bitquery.io/investigations/securitize-apple-dividend-onchain); [Carlos Domingo on X](https://x.com/carlosdomingo/status/2123822462194643349)).
- **23 Nov 2026, OKXICE:** OKX said [[platforms-venues/okxice-tsv|OKXICE TSV]] opened at noon ET with Securitize providing the tokenization infrastructure; each token is a security entitlement backed one-to-one, with dividends, voting and corporate actions ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)). The 20 Nov 2026 TSV notice names Securitize Markets, LLC as tokenizer for the six launch stocks (COIN, SECZ, MSTR, BTGO, HOOD, CRCL), each paired with USDC ([OKXICE notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)); a tokenizer role distinct from Securitize Stocks on Solana.

## Anthropic (ANT) on Securitize Stocks (19 Nov 2026)
On Anthropic's first day of trading Securitize said ANT was available through Securitize Stocks on Solana, with Amgen and Fox, bringing the offering to more than 50 US equities ([Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx)). See [[comparisons/implementations-by-model|Implementations by model]].
- **What they are:** "security entitlements, not shares registered directly in the holder's name, backed 1:1 by corresponding underlying securities held through Securitize Markets' brokerage infrastructure," offered through Securitize Markets, LLC, a FINRA/SIPC member broker-dealer, to "eligible investors in the United States, European Union (EU) and other permitted jurisdictions."
- **Rights:** "applicable economic benefits and voting entitlements passed through under the product terms"; holders "are not registered shareholders of Anthropic, and Anthropic has not sponsored, authorized or endorsed Securitize Stocks."
- **Trading:** Jump Trading supports liquidity; settlement in USDC; trading "is initially available beyond traditional market hours, with plans to move toward 24/7 availability."

## Tesla annual meeting vote (2 to 3 Dec 2026)
On 2 Dec 2026 Securitize said holders of Securitize Stocks were "casting their votes now" on Tesla's board and executive pay ahead of the 3 Dec annual meeting: "holding tokenized Tesla stock doesn't mean giving up your voice in the company" ([Securitize on X](https://x.com/Securitize/status/2128211688222757138)). The first live pass-through vote on a security-entitlement token recorded here. For voting across token types see the [[topics/corporate-actions-and-dividends#do-stock-tokens-come-with-voting-rights|voting FAQ]].
- **Vote path (commentator @steinRWA, same day; not a Securitize document):** Tesla's shares sit at DTC (Cede & Co.), then at RQD Clearing, then with Securitize Markets as the holder's broker. Holders get an email, vote in Securitize's portal and can change the vote until the deadline. Securitize totals the instructions and passes them to RQD Clearing and then to VOTR, which tabulates them before the company announces the result. The shares are never lent out, so no duplicate ballots ([steinRWA on X](https://x.com/steinRWA/status/2128245744767246572)).
- **Not given:** how many holders or shares voted, or the result.

## TSV APIs and CET infrastructure (13 Nov 2026)
A 13 Nov 2026 Securitize article describes infrastructure and APIs TSV operators can integrate under the [[concepts/innovation-exemption|Innovation Exemption]] ([Securitize](https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed)); developer docs: [developers.securitize.io](https://developers.securitize.io) (retrieved 13 Nov 2026). In it, CET means a custodial entitlement token, a [[concepts/glossary#security-entitlement|security entitlement]] to a real share held through a broker-dealer, and "at Securitize" a convertible [[concepts/glossary#entitlement-token|entitlement token]] that can later convert into an issuer-sponsored token with the same onchain identity (already in the 8 Oct launch release).

| API | What it does | Status per the docs |
|---|---|---|
| SecId API (SecID in the article) | Investor onboarding, screening, eligibility, wallet permissioning, hosted onboarding option; Securitize can rely on a platform's existing identity verification under an agreement and still screens every investor against sanctions and PEP lists ([docs](https://developers.securitize.io/secid-api/overview)) | Not labelled Beta |
| CET Underlying API | Authorized market makers buy and sell the underlying over an authenticated WebSocket; Securitize mints or burns matching CETs. Minting and burning happen through Securitize, outside the TSV, which matters because the exemption restricts primary issuance on the venue ([docs](https://developers.securitize.io/cet-underlying-api/overview)) | Not labelled Beta |
| Corporate Actions API | Events on corporate actions, dates, terms, changes and trading restrictions such as halts; signed webhooks, replay, sandbox of scripted scenarios ([docs](https://developers.securitize.io/corporate-actions-api/overview)) | **Beta**: in development; paths, fields, enumerations and event names can change before 1.0.0 |
| Stocks API | Trading tokenized US-listed stocks, issuer-sponsored tokens and CETs for investors onboarded through SecId; production access needs a Securitize Compliance UI audit of live screens, including disclosures and market data (NBBO included) ([docs](https://developers.securitize.io/stocks-api/overview)) | **Beta**: endpoints opening to partners through the partner gateway; paths, fields and errors can change |

- **Splits and dividends:** on supported EVM deployments, display [[concepts/glossary#multiplier|multipliers]] based on the ERC-8056 approach; on [[concepts/glossary#solana|Solana]], Scaled UI Amount, so liquidity providers needn't withdraw and recreate positions. Dividends and other entitlements go through Securitize's corporate-actions processing, not the multiplier.
- **Who uses it:** the mechanism behind the [[platforms-venues/okxice-tsv|OKXICE TSV]] launch (OKX tokenizer role: [OKX, 11 Nov 2026](https://www.okx.com/en-us/learn/okxice-tsv-launch)) and, per Securitize, [[platforms-venues/formation-securities|Formation's TSV]], "enabling both stocks and ETFs to trade through the same CET infrastructure." That is Securitize's wording; Formation's 9 Nov 2026 notice names only three launch stocks (FWDI, GLXY and EXOD) and no ETFs ([Formation notice](https://www.formationsecurities.com/notice.pdf)).
- **Timing:** the exemption requires public notice at least 30 calendar days before operations, and the SEC expects the venue to be operationally ready when it is published; the notice period is not the build window. Services are subject to regulatory requirements, agreements, eligibility criteria and technical availability; TSV operators stay responsible for the exemption's conditions.
- **12 Nov 2026 comment letter (File 4-927):** supports testing AMM-based TSVs and says Securitize doesn't itself need the relief, as it already trades tokenized securities onchain under existing rules. Asks the SEC to require permissioning in the token itself, not only a pool allowlist (freeze, burn and reissue as fallback); to explicitly permit PropAMMs; to define "permissionless" with objective criteria; and to let issuers waive the 30-day wait by affirmative consent ([Securitize letter](https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf)). Advocacy, not a change to the order; see [[concepts/innovation-exemption|Innovation Exemption]].

## Buyer checklist facts (checked 9 Dec 2026, updated 12 Dec 2026)
- **Pricing and eligibility.** Stocks API docs (beta): Securitize Markets, broker-dealer of record, "decides who may trade, prices each order, executes it and reports it," screens every investor against sanctions and PEP lists; a signed price lasts about 20 seconds ([Securitize Stocks API](https://developers.securitize.io/stocks-api/overview)).
- **Proof of reserves.** None found in the press releases, the 10-Q or the Stocks API docs (9 Dec 2026). Form CRS (updated 20 Oct 2026): the shares behind CETs "are held in an omnibus account at BNY Mellon in the name of Securitize Markets, LLC for the benefit of its customers and are reconciled one-for-one against outstanding tokens"; the firm's own reconciliation, not a third-party attestation ([Securitize Markets Form CRS](https://files.brokercheck.finra.org/crs_283256.pdf)).
- **Conversion terms.** A CET "may be converted into direct registration of the Reference Security in your name if, and only if, the issuer of the Reference Security elects to permit conversion. You have no right to require conversion, the issuer may never make that election, and the timing and terms of any conversion will be determined by the issuer." No minimum account size, but "certain products or transactions may have minimum quantity or dollar value requirements or incur minimum fees" (same Form CRS).

## What this means for holders
- Securitize Stocks are UCC Article 8 security entitlements backed 1:1, held through Securitize's broker-dealer, on Solana, settled in USDC ([PR Newswire](https://www.prnewswire.com/news-releases/securitize-launches-global-onchain-trading-of-us-stocks-with-security-entitlements-302902107.html)).
- Where available, you can convert to direct registration (hold the share on the company's register); eligible investors in the US, EU and other permitted jurisdictions; the backing shares are not lent out.

## Abu Dhabi: Finstreet stake and Hanwha MoU (Dec 2026)
- **10 Dec 2026, Finstreet:** a minority equity investment in Finstreet Limited, an Abu Dhabi group whose FSRA-regulated ADGM subsidiaries run a multilateral trading facility, a central securities depository and a digital settlement facility. Securitize is to be Finstreet's preferred tokenization partner, and Finstreet its preferred partner for trading venue, custody, settlement and distribution in the covered territories; each product needs separate commercial arrangements and approvals ([Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-and-Finstreet-Announce-Strategic-Partnership-to-Expand-Access-to-Tokenized-Capital-Markets/default.aspx)).
- **Abu Dhabi Finance Week:** a three-way memorandum of understanding with Finstreet and Hanwha Investment & Securities to explore distributing tokenized investment products across the Middle East and Asia; Hanwha selects products, Finstreet's regulated subsidiaries handle primary distribution, trading and custody ([Securitize on X](https://x.com/Securitize/status/2130824930174636263)).
- Both are plans: no product, chain, date or value announced.

## BlackRock OnChain Shares dealer application (filed 10 Dec 2026)
Securitize Markets is a co-applicant in BlackRock's 10 Dec 2026 application for SEC relief that would let a dealer trade OnChain Shares of BlackRock government money market funds from its own inventory at \$1.00 per share, continuously, instead of at the next NAV; Securitize Transfer Agent is the transfer agent for one of the two funds (BRSRV). Filed, not granted. Details on [[comparisons/buidl-precedent|BUIDL (adjacent fund precedent)]] ([SEC filing](https://www.sec.gov/Archives/edgar/data/97098/000119312526493369/d143094d40app.htm)). Separately, Securitize said BUIDL went live on ADI Chain on 10 Dec 2026, its 10th network ([Securitize on X](https://x.com/Securitize/status/2131063412528415147)).

## NYSE digital transfer agent
On 24 Mar 2026 NYSE named Securitize the first digital transfer agent eligible to mint blockchain-native securities for corporate or ETF issuers on its planned tokenized securities platform, with Securitize Markets expected to join as a broker-dealer ([ICE](https://ir.theice.com/press/news-details/2026/New-York-Stock-Exchange-and-Securitize-Agree-to-Memorandum-of-Understanding-to-Support-Tokenized-Securities/default.aspx)). By 2 Nov 2026 NYSE had five more transfer agent partners ([[platforms-venues/nyse-ice-tokenized-platform#transfer-agent-partners|NYSE / ICE]]).

*Reference information only, not investment advice.*

## DTC direct-registration comment letter (25 Oct 2026)
Securitize's issuer-sponsored tokens (ISTs) record the investor, not [[concepts/glossary#cede--co|Cede & Co.]], as the registered holder on the issuer's books. Turning a brokerage position into an IST means the shares must first leave [[concepts/glossary#dtc|DTC]] through the [[concepts/glossary#direct-registration-system-drs|Direct Registration System (DRS)]], which can take several days ([Securitize letter](https://www.sec.gov/comments/SR-DTC-2026-012/srdtc2026012-1108719-3924407.pdf)). Securitize supports DTC's proposal to cut DRS processing "from days to minutes" ([SEC notice](https://www.federalregister.gov/documents/2026/10/05/2026-20301/self-regulatory-organizations-the-depository-trust-company-notice-of-filing-of-proposed-rule-change)) but asked for more:
- One instruction that burns a DTC-tokenized position and starts the DRS withdrawal, with a real-time completion message to the transfer agent ("Instant Burn-and-Notify").
- Published DRS processing targets and operating hours, reporting of actual times by stage, and the same modernization for [[concepts/glossary#dwac|DWAC]].
- A timing expectation for brokers to submit customer withdrawal requests, or letting the transfer agent start one on the investor's documented authorization.
- An equally fast path back to [[concepts/glossary#street-name|street name]].
- The tokenization link live by the commercial launch of DTCC's tokenization service, or a published timeline or follow-on filing within three months.

See [[infrastructure/dtcc-tokenization-pilot|DTCC / DTC tokenization pilot]]. Context: Brett Redfearn's [LinkedIn post](https://www.linkedin.com/pulse/time-dtc-modernization-now-brett-w-redfearn-a3tse) (28 Oct 2026, opinion).

## Project Harmonia redemption-risk ratings (21 Dec 2026)
Project Harmonia (Allfunds Blockchain and the Solana Foundation) published Particula's independent risk assessments of 11 tokenized funds live on Solana. Three Securitize-tokenized funds are in the table: BlackRock's BUIDL and VanEck's VBILL rated AAA, and STAC (AAA CLO strategy) rated AA+. The ratings focus on whether holders can redeem in full and on time and are not issuer credit ratings; they reflect information as of 30 Nov 2026 ([Particula](https://particula.io/blog/project-harmonia-publishes-first-independent-risk-assessments-of-11-tokenised-funds-on-solana)).

## Sources
Public originals for the facts on this page.

- <https://ir.theice.com/press/news-details/2026/New-York-Stock-Exchange-and-Securitize-Agree-to-Memorandum-of-Understanding-to-Support-Tokenized-Securities/default.aspx>
- <https://www.federalregister.gov/documents/2026/10/05/2026-20301/self-regulatory-organizations-the-depository-trust-company-notice-of-filing-of-proposed-rule-change>
- <https://www.sec.gov/comments/SR-DTC-2026-012/srdtc2026012-1108719-3924407.pdf>
- <https://www.prnewswire.com/news-releases/exodus-issues-security-token-on-algorand-expanding-access-to-the-growing-digital-security-ecosystem-301304582.html>
- <https://securitize.io/press-releases/exodus-begins-trading-on-securitize-markets>
- <https://www.prnewswire.com/news-releases/securitize-launches-global-onchain-trading-of-us-stocks-with-security-entitlements-302902107.html>
- <https://rqdclearing.com/securitize-launches-global-onchain-trading-of-u-s-stocks-with-security-entitlements/>
- <https://www.coindesk.com/business/2026/10/08/securitize-brings-apple-nvidia-and-tesla-to-solana-with-nyse-trading-in-the-works>
- <https://investors.securitize.io/news/news-details/2026/Securitize-Expands-Onchain-U-S--Stock-Offering-to-25-Equities/default.aspx>
- <https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed>
- <https://developers.securitize.io>
- <https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf>
- <https://www.sec.gov/Archives/edgar/data/2094496/000162828026073910/secz-20260930.htm>
- <https://investors.securitize.io/news/news-details/2026/Securitize-Completes-Acquisition-of-River-One-Expanding-Into-6-Trillion-Asset-Backed-Finance-Market/default.aspx>
- <https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx>
- <https://bitquery.io/investigations/securitize-apple-dividend-onchain>
- <https://governance.aave.com/t/arfc-onboard-hinc-neuberger-securitize-high-income-tokenized-fund-to-aave-horizon/25500>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://developers.securitize.io/stocks-api/overview>
- <https://investors.securitize.io/news/news-details/2026/Securitize-and-Finstreet-Announce-Strategic-Partnership-to-Expand-Access-to-Tokenized-Capital-Markets/default.aspx>
- <https://www.sec.gov/Archives/edgar/data/97098/000119312526493369/d143094d40app.htm>
- <https://files.brokercheck.finra.org/crs_283256.pdf>
- <https://particula.io/blog/project-harmonia-publishes-first-independent-risk-assessments-of-11-tokenised-funds-on-solana>

*Last checked 2026-12-23. Headline fields only; `unknown` means not yet verified from a source.*
