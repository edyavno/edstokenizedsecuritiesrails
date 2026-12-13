---
name: Nasdaq tokenized securities rule
jurisdiction: United States
product_name: SR-NASDAQ-2025-072
structure: Same security, tokenized form; same CUSIP/ticker/rights, same order book
chains: 'Latitude ATS (planned, pending regulatory approval): Canton initially (Nasdaq); rule-based tokenized trading: unknown'
who_can_buy: DTC Pilot eligible participants
num_assets: Russell 1000 constituents + certain ETPs
structure_short: Same security, tokenized form
who_can_buy_short: DTC pilot participants
last_checked: '2026-12-10'
title: Nasdaq tokenized securities rule
tags:
- platforms-venues
type: venue
chain: 'Latitude ATS (planned, pending regulatory approval): Canton initially (Nasdaq); rule-based tokenized trading: unknown'
status: rule approved by SEC 2026-03-18
last_updated: '2026-12-10'
description: Nasdaq has SEC approval to trade tokenized versions of the same stocks it already lists, settled through DTC's pilot, once DTC's service is ready and Nasdaq…
---

> [!info] At a glance
> **Type:** venue  
> **Jurisdiction:** United States  
> **Chain:** Latitude ATS (planned, pending regulatory approval): Canton initially (Nasdaq); rule-based tokenized trading: unknown  
> **Status:** rule approved by SEC 2026-03-18  
> **Last updated:** 2026-12-10  

| Field | Value |
|---|---|
| name | Nasdaq tokenized securities rule |
| jurisdiction | United States |
| product_name | SR-NASDAQ-2025-072 |
| structure | Same security, tokenized form; same CUSIP/ticker/rights, same order book |
| chains | Latitude ATS (planned, pending regulatory approval): Canton initially (Nasdaq); rule-based tokenized trading: unknown |
| who_can_buy | DTC Pilot eligible participants |
| num_assets | Russell 1000 constituents + certain ETPs |

*In plain English: Nasdaq has SEC approval to trade tokenized versions of the same stocks it already lists, settled through DTC's pilot, once DTC's service is ready and Nasdaq has given its members notice. Separately, Nasdaq has announced plans for a new venue, Latitude ATS, for company-sponsored tokenized stocks; it is planned and subject to regulatory approval.*

The SEC approved Nasdaq's rule on 18 March 2026, enabling tokenized trading during [[concepts/glossary#dtc|DTC]]'s tokenization pilot ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). Per the order, the rule takes effect once DTC has the required infrastructure and post-trade settlement services in place, and Nasdaq will alert its members in an Equity Trader Alert at least 30 calendar days before tokenized trading begins ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). DTC's Tokenization Service went live on 28 Oct 2026 ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).

Original notice: [SEC Rel. 34-103989](https://www.sec.gov/files/rules/sro/nasdaq/2025/34-103989.pdf). The approval keeps tokenized shares on the same book with the same priority, [[concepts/glossary#cusip|CUSIP]], symbol and rights, settling through the DTC pilot; see [[concepts/post-trade-reg-nms-model|post-trade / Reg NMS model]].

On 10 Sep 2026 Nasdaq agreed to invest \$100M in Payward, Kraken's parent, to build Nasdaq Equity Tokens (NETs) linked to xStocks; NETs are expected in Q2 2027 ([Nasdaq](https://www.nasdaq.com/press-release/nasdaq-deepens-relationship-payward-advance-tokenized-equities-and-always)).

## Latitude ATS (planned)
*In plain English: on 10 Dec 2026 Nasdaq announced a separate trading venue for company-sponsored tokenized stocks. It is not live, and everything below is planned and subject to regulatory approval.*

On 10 Dec 2026 Nasdaq, Inc. "announced plans to launch a new trading venue for issuer-sponsored tokenized equities", called Latitude ATS: "Latitude will be operated by LeveL Markets, LLC, a subsidiary of Nasdaq, Inc. and part of Nasdaq's Digital Liquidity Networks" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). "Nasdaq expects the venue to launch in Q2 2027, subject to regulatory approval" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)); Nasdaq's Latitude page says "Available starting Q2 2027, pending regulatory approval" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). Latitude is described as an alternative trading system, so it is a different venue from the Nasdaq Stock Market order book that the rule above covers. Roland Chai, Head of Digital Liquidity Networks at Nasdaq, said it "is designed to give issuers greater control over how their shares are represented in a tokenized environment" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).

What Nasdaq says it plans (all planned, subject to regulatory approval):
- **Tokens:** Nasdaq Equity Tokens (NETs). Nasdaq's footnote reads: "Nasdaq Equity Tokens (NETs) are digital versions of U.S. listed securities sponsored by the issuer. Transfers of NETs will represent transfers of the actual underlying securities, with the issuer or its transfer agent maintaining the authoritative securityholder record." ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). The Latitude page adds that NETs "are created onto the Canton network that identify the listed company equity" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)).
- **What trades:** "Tokenized U.S. equity securities and ETFs" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). The release calls Latitude "an open venue for issuer-sponsored tokenized equities, including NETs", preserving "the issuer's role in determining whether and how its shares are tokenized" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).
- **Trading model:** "a unified order book with displayed order types"; the only order type listed is "Displayed Limit Orders"; "Price/time priority, price bands, auto-cancel at session end"; built on "Nasdaq Eqlipse Trading technology" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats); [Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).
- **Hours (Nasdaq's page is inconsistent and this wiki does not resolve it):** the page subtitle says "New, alternative trading system facilitating 23-hour/day trading for issuer-sponsored tokenized securities"; its benefits list "23/7 Liquidity"; its FAQ answers "What are the trading hours?" with "9pm - 8pm ET; 365 days a year" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). The release gives no hours.
- **Who can trade:** "Latitude ATS serves institutional and retail customers through U.S. broker-dealers, market makers, liquidity providers, plus asset managers, hedge funds, and foreign institutions via sponsored access" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). Connection is by "FIX 4.2 Protocol. NY3 via Equinix", with market data "L1 and L2, Top and Depth of Book, Last Sale data (Nasdaq Data Services)" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)).
- **Settlement:** "T+0 with intraday net settlement cycles through BNY and Payward" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). The release says "BNY and Payward are expected to serve as initial settlement counterparties for Latitude" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)); Payward's own release says it "will serve as an initial settlement counterparty" alongside BNY ([Payward](https://www.payward.com/press-release/building-always-on-capital-markets-nasdaq-partnership)). On credit, the page says: "Intraday credit may be requested through settlement agents subject to approval or may be obtained on a bilateral basis" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). The release limits BNY's role: "BNY's anticipated role is limited to custody, settlement, asset servicing and related activities that are not intended to involve broker-dealer functions" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). Neither Nasdaq source names a clearing broker or clearing firm, and this wiki does not name one.
- **Chain and record:** "Initially the Canton network" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)). Nasdaq Eqlipse Digital is to supply "tokenized asset workflows, transfer agent technology and connectivity to the Canton network" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).
- **Proof of concept (test environment):** "Nasdaq, BNY and Payward recently completed a proof of concept in a test environment", conducted on the Canton Network, which "simulated key components of the settlement lifecycle, including cash movement, onchain asset transfers and reconciliation" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). It was a test, not live trading.

Nasdaq's 10 Sep 2026 announcement, summarised above, described NETs as linked to xStocks; the 10 Dec release describes NETs as issuer-sponsored and does not mention xStocks.

## Comment letter on transfer agent rules (5 Nov 2026)
In its letter on the SEC's proposed transfer agent rules (File S7-2026-30), Nasdaq asks the SEC to require interoperability among onchain and offchain master securityholder files, tokenized and non-tokenized settlement rails, and the national clearance and settlement system, and to require fungibility at the recordkeeping layer, consistent with the trading-layer fungibility in its tokenization plans ([Nasdaq letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf)). It also argues issuers should be able to choose the transfer agent that keeps the master file separately from tokenization agents, custodians and venues. This is advocacy, not law; see [[topics/regulation|Regulation]].

## What this means for holders
- A tokenized share on Nasdaq trades on the same order book, with the same [[concepts/glossary#cusip|CUSIP]], symbol and shareholder rights as the regular share ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)).
- Settlement runs through the [[concepts/glossary#dtc|DTC]] tokenization pilot, so the token is an entitlement recorded via DTC ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)).
- Latitude ATS is planned, not live, and subject to regulatory approval, so nothing can be traded on it yet; Nasdaq expects a Q2 2027 launch ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf>
- <https://www.govinfo.gov/content/pkg/FR-2026-03-23/html/2026-05563.htm>
- <https://www.reuters.com/legal/government/nasdaq-receives-sec-nod-trading-tokenized-securities-2026-03-18/>
- <https://www.sec.gov/files/rules/sro/nasdaq/2025/34-103989.pdf>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf>
- <https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live>
- <https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10>
- <https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats>
- <https://www.payward.com/press-release/building-always-on-capital-markets-nasdaq-partnership>

*Last checked 2026-12-10. Headline fields only; `unknown` means not yet verified from a source.*
