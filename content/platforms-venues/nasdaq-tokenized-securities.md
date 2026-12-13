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
description: Nasdaq's tokenized securities rule, approved by the SEC on 18 Mar 2026, lets Nasdaq trade tokenized forms of the stocks it lists through DTC's pilot.
---

Nasdaq's tokenized securities rule, approved by the SEC on 18 Mar 2026, lets Nasdaq trade tokenized forms of the stocks it lists through DTC's pilot. It takes effect once DTC's service is ready and Nasdaq has given its members notice. Separately, Nasdaq has announced Latitude ATS, a venue for company-sponsored tokenized stocks that is planned and subject to regulatory approval.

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

The SEC approved the rule on 18 March 2026, enabling tokenized trading during [[concepts/glossary#dtc|DTC]]'s tokenization pilot ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf); [Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-03-23/html/2026-05563.htm); [Reuters](https://www.reuters.com/legal/government/nasdaq-receives-sec-nod-trading-tokenized-securities-2026-03-18/)). Per the order, it takes effect once DTC has the required infrastructure and post-trade settlement services in place, and Nasdaq will alert members in an Equity Trader Alert at least 30 calendar days before tokenized trading begins. DTC's Tokenization Service went live on 28 Oct 2026 ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).

Original notice: [SEC Rel. 34-103989](https://www.sec.gov/files/rules/sro/nasdaq/2025/34-103989.pdf). The approval keeps tokenized shares on the same book with the same priority, [[concepts/glossary#cusip|CUSIP]], symbol and rights, settling through the DTC pilot; see [[concepts/post-trade-reg-nms-model|post-trade / Reg NMS model]].

On 10 Sep 2026 Nasdaq agreed to invest \$100M in Payward, Kraken's parent, to build Nasdaq Equity Tokens (NETs) linked to xStocks; NETs are expected in Q2 2027 ([Nasdaq](https://www.nasdaq.com/press-release/nasdaq-deepens-relationship-payward-advance-tokenized-equities-and-always)). The 10 Dec release below describes NETs as issuer-sponsored and does not mention xStocks.

## Latitude ATS (planned)
On 10 Dec 2026 Nasdaq, Inc. "announced plans to launch a new trading venue for issuer-sponsored tokenized equities", called Latitude ATS ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). It is not live; everything below is planned and subject to regulatory approval. As an alternative trading system it is a different venue from the Nasdaq Stock Market book the rule covers. Roland Chai, Head of Digital Liquidity Networks, said it "is designed to give issuers greater control over how their shares are represented in a tokenized environment."

| Item | What Nasdaq says |
|---|---|
| Operator | "Latitude will be operated by LeveL Markets, LLC, a subsidiary of Nasdaq, Inc. and part of Nasdaq's Digital Liquidity Networks" |
| Status | "Nasdaq expects the venue to launch in Q2 2027, subject to regulatory approval"; the [Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats) says "Available starting Q2 2027, pending regulatory approval" |
| Tokens | NETs: "digital versions of U.S. listed securities sponsored by the issuer. Transfers of NETs will represent transfers of the actual underlying securities, with the issuer or its transfer agent maintaining the authoritative securityholder record." The page adds they "are created onto the Canton network that identify the listed company equity" |
| What trades | "Tokenized U.S. equity securities and ETFs"; the release calls it "an open venue for issuer-sponsored tokenized equities, including NETs", preserving "the issuer's role in determining whether and how its shares are tokenized" |
| Trading model | "a unified order book with displayed order types"; only "Displayed Limit Orders"; "Price/time priority, price bands, auto-cancel at session end"; built on "Nasdaq Eqlipse Trading technology" |
| Hours | Nasdaq's page is inconsistent and this wiki does not resolve it: subtitle "23-hour/day trading"; benefits "23/7 Liquidity"; FAQ "9pm - 8pm ET; 365 days a year". The release gives no hours |
| Who can trade | "institutional and retail customers through U.S. broker-dealers, market makers, liquidity providers, plus asset managers, hedge funds, and foreign institutions via sponsored access"; "FIX 4.2 Protocol. NY3 via Equinix"; market data "L1 and L2, Top and Depth of Book, Last Sale data (Nasdaq Data Services)" |
| Settlement | "T+0 with intraday net settlement cycles through BNY and Payward"; the release says they "are expected to serve as initial settlement counterparties", and [Payward](https://www.payward.com/press-release/building-always-on-capital-markets-nasdaq-partnership) says it "will serve as an initial settlement counterparty" alongside BNY. Credit: "Intraday credit may be requested through settlement agents subject to approval or may be obtained on a bilateral basis". BNY's role "is limited to custody, settlement, asset servicing and related activities that are not intended to involve broker-dealer functions". Neither source names a clearing firm, and this wiki does not name one |
| Chain and record | "Initially the Canton network"; Nasdaq Eqlipse Digital to supply "tokenized asset workflows, transfer agent technology and connectivity to the Canton network" |
| Proof of concept | "Nasdaq, BNY and Payward recently completed a proof of concept in a test environment" on Canton, which "simulated key components of the settlement lifecycle, including cash movement, onchain asset transfers and reconciliation". A test, not live trading |

Sources for the table: [Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10); [Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats).

## Comment letter on transfer agent rules (5 Nov 2026)
In its letter on the SEC's proposed transfer agent rules (File S7-2026-30), Nasdaq asks the SEC to require interoperability among onchain and offchain master securityholder files, tokenized and non-tokenized settlement rails, and the national clearance and settlement system, and fungibility at the recordkeeping layer, consistent with the trading-layer fungibility in its plans ([Nasdaq letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf)). It also argues issuers should choose the transfer agent that keeps the master file separately from tokenization agents, custodians and venues. Advocacy, not law; see [[topics/regulation|Regulation]].

## What this means for holders
- A tokenized share on Nasdaq trades on the same order book, with the same [[concepts/glossary#cusip|CUSIP]], symbol and shareholder rights as the regular share, settling through the [[concepts/glossary#dtc|DTC]] tokenization pilot, so the token is an entitlement recorded via DTC ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)).
- Latitude ATS is planned, not live, and subject to regulatory approval; Nasdaq expects a Q2 2027 launch ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)).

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
