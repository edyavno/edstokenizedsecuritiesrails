---
name: WisdomTree tokenized funds
jurisdiction: United States
product_name: Tokenized registered funds (e.g. WTGXX)
structure: Tokenized registered fund shares (FUNDS, not single stocks)
chains:
- Solana
- Tempo
- others (multi-chain)
who_can_buy: Individuals through the WisdomTree Prime app and institutions through WisdomTree Connect (US prospectus); three funds registered in Singapore for eligible institutional clients
num_assets: 6 on RWA.xyz stocks view
structure_short: 'FUNDS: tokenized ''40 Act'
who_can_buy_short: Retail+inst. via apps
last_checked: '2026-12-17'
title: WisdomTree tokenized funds
tags:
- issuers
type: issuer
chain:
- Solana
- Tempo
- others (multi-chain)
status: live (tokenized registered funds)
last_updated: '2026-12-17'
description: WisdomTree tokenizes its own registered funds, not single stocks, and sells the fund tokens to retail and institutional investors through apps.
---

WisdomTree tokenizes its own registered funds, not single stocks, and sells the fund tokens to retail and institutional investors through apps.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** United States  
> **Chain:** Solana, Tempo, others (multi-chain)  
> **Status:** live (tokenized registered funds)  
> **Last updated:** 2026-12-17  

| Field | Value |
|---|---|
| name | WisdomTree tokenized funds |
| jurisdiction | United States |
| product_name | Tokenized registered funds (e.g. WTGXX) |
| structure | Tokenized registered fund shares (FUNDS, not single stocks) |
| chains | Solana, Tempo, others (multi-chain) |
| who_can_buy | Individuals through the WisdomTree Prime app and institutions through WisdomTree Connect (US prospectus); three funds registered in Singapore for eligible institutional clients |
| num_assets | 6 on RWA.xyz stocks view |

WisdomTree tokenizes registered funds, not single stocks; in Feb 2026 it obtained SEC exemptive relief for 24/7 trading of WTGXX ([WisdomTree](https://ir.wisdomtree.com/news-events/press-releases/detail/777/wisdomtree-to-launch-247-trading-and-instant-settlement)).

On 17 Nov 2026 Synthesys said WisdomTree had registered three tokenized funds (WTGXX, SPXUX and TECHX) in Singapore as restricted schemes for eligible institutional clients, distributed through the Synthesys Network, with Pinetree Securities as the first distributor ([Synthesys](https://www.prnewswire.com/news-releases/synthesys-announces-collaboration-with-wisdomtree-following-registration-of-three-tokenized-funds-in-singapore-302940804.html)).

## Tokenized ETF shares: SEC staff no-action letter (15 Dec 2026)
On 15 Dec 2026 SEC staff in the Division of Investment Management said they would not recommend enforcement action if the WisdomTree 500 Digital ETF, a series of the WisdomTree Digital Trust, issues some shares as "Tokenized Shares", recorded and transferred as a token on a supported blockchain, alongside shares held through [[concepts/glossary#dtc|DTC]] ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)).
- **One class, two formats.** Staff accepted the tokenized and DTC-held shares as "two recordkeeping formats of a single class of Fund shares"; neither format has priority on dividends, redemption proceeds or liquidation proceeds ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)). The fund's filing says every share carries "identical rights, including identical voting rights" ([485APOS](https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm)).
- **Trading.** Tokenized Shares are not listed on an exchange. Dealers can buy and sell them, "including on certain tokenized securities venues ('TSVs')" that rely on the [[concepts/innovation-exemption|Innovation Exemption]], and WisdomTree Securities can trade them in the secondary market. The relief covers Rule 6c-11(b)(1) to (4), Sections 18(f)(1) and 18(i), and Section 17(d) and Rule 17d-1 ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)).
- **Records and wallets (preliminary filing).** In the 485APOS filed 12 May 2026, DTC-held shares sit on the books of BNY, the transfer agent, in DTC's name; Tokenized Shares are kept by WisdomTree Transfers, Inc., the fund's digital [[concepts/glossary#transfer-agent|transfer agent]], whose records plus the onchain records are the official ownership record. Wallets must be approved by WisdomTree Transfers and compatible with Arbitrum, Avalanche, Base, Ethereum, Optimism, Solana or Plume. Holders can switch a holding to DTC form to sell on the listing exchange, but that conversion "could take multiple days". The listing exchange is still blank in that filing ([485APOS](https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm)).
- **Limits.** It is a staff position, "not a rule, regulation, or statement of the Commission", with "no legal force or effect" ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)). WisdomTree calls it a "first-of-its-kind" letter for a new (de novo) ETF and says other 1940 Act ETFs "with similar facts" could follow the model ([WisdomTree](https://www.wisdomtree.com/onchain/insights/blog/no-action-letter-for-tokenized-etfs)). No launch date, ticker or fee appears in these sources.

## WTGXX native launch on Tempo via Privy Earn API (16 Dec 2026)

On 16 Dec 2026 WisdomTree issued the WisdomTree Treasury Money Market Digital Fund (WTGXX), an SEC-registered money market fund, natively on **Tempo** as a **TIP-20** token (Tempo's native standard for institutional issuers with token-layer policy and permissioning controls), integrated with **Privy** (a Stripe company) through Privy's Earn API ([WisdomTree](https://ir.wisdomtree.com/news-events/press-releases/detail/821/wisdomtree-privy-and-tempo-bring-tokenized-money-market); [Tempo blog](https://tempo.com/blog/wisdomtree-wtgxx-on-tempo/)).

- **Distribution and settlement:** Eligible fintechs, neobanks, and financial platforms can embed WTGXX alongside stablecoin payments using OUSD and USDC via a WisdomTree stablecoin conversion service; Tempo supports sub-second network-level settlement and paying network fees in eligible stablecoins.
- **Liquidity:** Facilitated by WisdomTree Securities, Inc. (registered broker-dealer), which provides near-instant 24/7 secondary-market liquidity as principal outside traditional market hours, subject to available inventory, applicable fees, and market conditions (liquidity is not guaranteed; WisdomTree Securities charges no transaction fee on primary purchases and redemptions).

## Buyer checklist facts (checked 9 Dec 2026)

From the WisdomTree Digital Trust prospectus and SAI filed on 9 Jan 2026 ([WisdomTree prospectus](https://www.sec.gov/Archives/edgar/data/1859001/000121465926000312/wtd17260497.htm)):

- **Custody and records.** BNY is administrator and custodian. The transfer agent's book-entry records are the official record of ownership, and Ernst & Young LLP is the trust's independent registered public accounting firm. No separate proof-of-reserves report is described, since the token is the fund share.
- **Buying and redeeming.** Individuals buy through the WisdomTree Prime app and institutions through WisdomTree Connect. Shares are bought or redeemed at the NAV next calculated after an order, and only on days and during hours the NYSE is open. The minimum purchase is $25 ($1 for the Treasury money market fund).
- **Transfers.** Peer-to-peer transfers are limited to verified, permissioned wallets and can happen at any time, but are not legally valid until the transfer agent registers them, and need not be at NAV.
- **Chains.** Shareholder wallets must be compatible with Arbitrum, Avalanche, Base, Ethereum, Optimism, Solana or Plume.
- **Votes.** Each share has one vote on matters that require a shareholder vote.

## What this means for holders
- WisdomTree's tokenized funds are SEC-registered funds; WTGXX, a [[concepts/glossary#money-market-fund|money market fund]], can trade 24/7 with instant settlement under SEC [[concepts/glossary#exemptive-relief|exemptive relief]] ([WisdomTree](https://ir.wisdomtree.com/news-events/press-releases/detail/777/wisdomtree-to-launch-247-trading-and-instant-settlement)).
- A planned WisdomTree [[concepts/glossary#etf|ETF]] may issue the same fund share in tokenized form next to DTC-held shares under a 15 Dec 2026 SEC staff [[concepts/glossary#no-action-letter|no-action letter]]; it is a staff position, and the fund's listing exchange is still blank in its preliminary filing ([SEC staff letter](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526); [485APOS](https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm)).
- Who can buy and how [[concepts/glossary#redeem|redemption]] works are `unknown` in the sources so far.

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://ir.wisdomtree.com/news-events/press-releases/detail/774/wisdomtree-expands-tokenization-ecosystem-to-solana>
- <https://ir.wisdomtree.com/news-events/press-releases/detail/777/wisdomtree-to-launch-247-trading-and-instant-settlement>
- <https://app.rwa.xyz/stocks>
- <https://www.prnewswire.com/news-releases/synthesys-announces-collaboration-with-wisdomtree-following-registration-of-three-tokenized-funds-in-singapore-302940804.html>
- <https://www.sec.gov/Archives/edgar/data/1859001/000121465926000312/wtd17260497.htm>
- <https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526>
- <https://www.wisdomtree.com/onchain/insights/blog/no-action-letter-for-tokenized-etfs>
- <https://www.sec.gov/Archives/edgar/data/1859001/000121465926005986/wtd51126485apos.htm>
- <https://ir.wisdomtree.com/news-events/press-releases/detail/821/wisdomtree-privy-and-tempo-bring-tokenized-money-market>
- <https://tempo.com/blog/wisdomtree-wtgxx-on-tempo/>

*Last checked 2026-12-17. Headline fields only; `unknown` means not yet verified from a source.*
