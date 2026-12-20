---
name: Alpaca
jurisdiction: United States
product_name: Broker API; Trading API; Instant Tokenization Network (ITN)
structure: US broker-dealer providing custody, clearing, settlement and brokerage APIs, including for digital asset securities after the 2 Dec 2026 FINRA CMA approval (Alpaca)
chains: unknown
who_can_buy: Broker API described as available to a network of over 300 broker partners, subject to applicable regulatory requirements (Alpaca, 2 Dec 2026); Trading API users "will be able to" hold and trade tokenized stocks, also subject to those requirements (forward-looking)
num_assets: unknown
structure_short: US BD custody and clearing, including digital asset securities
who_can_buy_short: B2B (broker partners and API users), subject to regulatory requirements
last_checked: '2026-12-14'
title: Alpaca
tags:
- infrastructure
type: infrastructure
chain: unknown
status: FINRA CMA approved to custody, clear and trade digital asset securities, per Alpaca 2 Dec 2026; Broker API and Trading API tokenized-stock offers remain subject to applicable regulatory requirements
last_updated: '2026-12-14'
description: Alpaca is a US broker-dealer that, on its own account, custodies the shares behind many tokenized stocks.
---

Alpaca is a US broker-dealer that, on its own account, custodies the shares behind many tokenized stocks. On 2 Dec 2026 it said FINRA had approved it to custody and clear the tokens themselves, so the token and the share can sit in one firm.

> [!info] At a glance
> **Type:** infrastructure  
> **Jurisdiction:** United States  
> **Chain:** unknown  
> **Status:** FINRA CMA approved to custody, clear and trade digital asset securities, per Alpaca 2 Dec 2026; Broker API and Trading API tokenized-stock offers remain subject to applicable regulatory requirements  
> **Last updated:** 2026-12-14  

| Field | Value |
|---|---|
| name | Alpaca |
| jurisdiction | United States |
| product_name | Broker API; Trading API; Instant Tokenization Network (ITN) |
| structure | US broker-dealer providing custody, clearing, settlement and brokerage APIs, including for digital asset securities after the 2 Dec 2026 FINRA CMA approval (Alpaca) |
| chains | unknown |
| who_can_buy | Broker API described as available to a network of over 300 broker partners, subject to applicable regulatory requirements (Alpaca, 2 Dec 2026); Trading API users "will be able to" hold and trade tokenized stocks, also subject to those requirements (forward-looking) |
| num_assets | unknown |

Alpaca Securities LLC, which does business as Alpaca Clearing, is a wholly owned subsidiary of AlpacaDB, Inc. ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). The FINRA BrokerCheck report for the firm lists CRD 288202 and SEC 8-69928, a Delaware formation date of 15 Mar 2017, AlpacaDB, Inc. as sole member, and "Alpaca Clearing" as another name of the firm ([BrokerCheck](https://files.brokercheck.finra.org/firm/firm_288202.pdf)).

## Short to Mint on ITN (10 Dec 2026)
Alpaca said eligible market makers can now mint tokens through ITN "even beyond owned long stock". The request is the normal ITN mint request: within the long position, longs are used and no short opens; above it, with Short to Mint enabled, "the excess becomes a negative position on the market maker account", the shares are journaled to the issuer's Alpaca account as an internal transfer, and the issuer mints tokens to the market maker's wallet. "No sell-short order hits the public market, and there is no market print through the order API." Alpaca checks that the account may short, that the stock is Easy-To-Borrow (ETB) at the time of the mint, and that equity stays above the greater of initial and maintenance margin; it is also subject to issuer authorization. The market maker later closes the short by buying to cover, delivering shares, redeeming tokens or borrowing. Alpaca's stated aim is weekend liquidity, when token markets are open and US exchanges are not ([Alpaca](https://alpaca.markets/blog/short-to-mint-itn-weekend-liquidity/)). Alpaca's authorized-participant guide, as retrieved on 11 Dec 2026, still describes only the standard flow, in which the AP must "have enough underlying position to mint" ([AP guide](https://docs.alpaca.markets/us/docs/tokenization-guide-for-authorized-participant)).

## Weekend trading on Bruce ATS (11 Dec 2026)
On 11 Dec 2026 Alpaca said it executed "the world's first fractional weekend US equity trade" using the Bruce ATS weekend data feed, "a proof-of-concept milestone ahead of the full launch of 24/7 trading". Broader Broker API partner and Trading API availability "is expected in Q1 2027", with market data for extended and weekend sessions "from day one" ([Alpaca](https://alpaca.markets/blog/alpaca-executes-worlds-first-fractional-weekend-trade/)). This is US stock trading, not tokens. Alpaca's own risk text says weekend orders may see price swings, partial executions or delays, and fractional trading may be limited. Bruce ATS runs Friday 8:00 p.m. to Monday 4:00 a.m. ET ([Bruce](https://www.brucemarkets.com/markets-go-seven-days-a-week-starting-december-11-in-historic-shift/); [[topics/settlement-and-matching|Settlement & matching]]).

## FINRA approval to custody and clear digital asset securities (2 Dec 2026)

On 2 Dec 2026 Alpaca said FINRA had approved Alpaca Clearing's continuing membership application (CMA), "enabling Alpaca to custody, clear, and trade digital asset securities, including tokenized stocks, directly inside a regulated US brokerage framework." Until then, "Alpaca's partners could clear and custody the underlying shares through Alpaca while the tokenized stocks sat elsewhere." With the approval, "Alpaca can hold both the tokenized stock and the underlying share within a single regulated brokerage framework at Alpaca Clearing" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)).

What Alpaca says that unlocks, with its own qualifications:

- **Broker API.** "Our network of over 300 broker partners can offer tokenized stocks, subject to applicable regulatory requirements, to their end customers through the same infrastructure they already use for US and global stocks, options, crypto, and fixed income" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). The partner count is Alpaca's figure.
- **Trading API.** "Users will be able to hold and trade tokenized stocks alongside the rest of their portfolio, subject to applicable regulatory requirements" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). That wording is forward-looking.
- The same post says investors "will soon be able to" trade tokenized stocks through partner platforms or the Trading API, with the full stack cleared and custodied in a FINRA-member framework ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)).

CoinDesk, in an interview with Alpaca's co-founder and CEO, Yoshi Yokokawa, reports that Alpaca said FINRA approved it to handle digital securities through three clearing models, "covering its own customers, other brokers and platforms that pool customer holdings in shared accounts." Yokokawa is quoted: "This means that tokenized equities and their underlying shares can now sit inside a single regulated brokerage framework," and "The key distinction is that this approval addresses how we can handle these digital asset securities, rather than how they are tokenized or what rights they confer." CoinDesk also writes that the approval "doesn't automatically put them on the same custody and settlement systems used for traditional stocks" ([CoinDesk](https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs)).

The SEC's 8 Dec 2026 proposal (Release 34-107081) would state in rule text how a broker-dealer holds a customer's tokenized securities (possession by controlling the keys, or control at a listed location). It is a proposal, not in force, and the proposing release does not name Alpaca ([SEC](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41); [[topics/custody#broker-dealer-custody-of-tokens|Custody]]).

## What BrokerCheck shows

The BrokerCheck report for Alpaca Securities LLC, retrieved on 2 Dec 2026, does not mention a continuing membership application and does not give a CMA approval date. It does state, under Types of Business: "SECURITIES CLEARING AND CARRYING, INCLUDING SELF-CLEARING AND CORRESPONDENT CLEARING ON A FULLY DISCLOSED AND OMNIBUS BASIS," and immediately afterwards, "THE FIRM'S CLEARING AND CARRYING ACTIVITIES INCLUDE DIGITAL ASSET SECURITIES." It also says the firm "does hold or maintain funds or securities or provide clearing services for other broker-dealer(s)." FINRA membership is listed as Approved with an effective date of 26 Mar 2018; that is the firm's original membership date in the report, not a CMA date. The retrieved PDF's document creation timestamp is 28 Nov 2026, 7:30 AM ET ([BrokerCheck](https://files.brokercheck.finra.org/firm/firm_288202.pdf)).

## Company scale claims (not independently verified)

Alpaca's 2 Dec 2026 post says that, until that day, its role in tokenization "has centered on brokerage infrastructure for the underlying share," and that it provides "custody, clearing, settlement, and movement of the underlying shares backing more than 90% of tokenized stocks, including for issuing partners like Binance, Bitget, Coinbase, Crypto.com, Gate, Ondo, and xStocks by Payward." It also says that as of November 2026, the Instant Tokenization Network (ITN) "has crossed $10 billion in cumulative minting and redemption volume," and that "assets under custody (AUC) of underlying shares backing tokenized stocks surpassed $4 billion" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)). Those are Alpaca's figures.

A 17 Nov 2026 interview, reported by The Block, already had co-founder Hitoshi Harada putting ITN above $10 billion in cumulative minting and redemption volume, excluding secondary-market trades, and describing "more than 90% of the market for custody of the shares backing tokenized stocks offered outside the U.S." ([The Block](https://www.theblock.co/news/business/2026-11-17-alpaca-says-tokenization-network-tops-10-billion-minting-redemption-volume-442667)). The 2 Dec post does not use the "outside the U.S." qualifier. The two wordings are recorded side by side, not reconciled here.

Which firm holds the backing shares of any named product is still a question for that product's documents: [[topics/custody#who-holds-the-shares-behind-most-tokens|Who holds the shares behind most tokens]].

## What Alpaca says it does not do

The 2 Dec 2026 post says ITN "is owned and developed by AlpacaDB, Inc." It also says "Neither AlpacaDB, Inc. nor Alpaca Securities LLC issues tokenized assets or performs the tokenization of assets; tokenization is performed by third-party issuers, except with respect to DTC-tokenized securities entitlements converted through DTC's Tokenization Service, where Alpaca provides brokerage, custody, clearing, and settlement services." Unless offering materials say otherwise, "tokenized assets generally provide economic exposure to underlying securities rather than direct equity ownership"; "DTCC-tokenized entitlements are the same security, with the same symbol and CUSIP, recorded on DTC's books; rights for third-party-issued tokens depend on the issuer's structure" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/)).

## Already recorded on this wiki

- **ITN mint and redeem.** The broker-side sequence that several issuers plug into, including the mint API issuer values binance, coinbase, ondo, st0x and xstocks, is on the [[build/trading-reference-architecture#primary-market-mint-and-redeem-broker-custodied-model|trading reference architecture]].
- **Wintermute as ITN authorized participant (3 Dec 2026).** Alpaca said Wintermute is now live as a liquidity provider (Authorized Participant) on ITN, and that the integration "enables Wintermute to mint and redeem supported tokenized US equities in kind, 24/7, against the underlying shares held in custody at Alpaca," with "a single ITN integration" connecting it to multiple token issuers ([Alpaca](https://alpaca.markets/blog/wintermute-joins-alpacas-instant-tokenization-network-to-expand-liquidity-for-tokenized-us-equities/)).
- **Product-specific in-kind routes.** Ondo's institutional share conversion through ITN, and the 1 Dec 2026 Alpaca in-kind subscription and redemption service for eligible Robinhood market makers (not retail), are already recorded there and on the issuer pages ([Robinhood Crypto on X](https://x.com/RobinhoodCrypto/status/2127817905492443285)).
- **Planned prime brokerage.** In a 15 Oct 2026 interview on NYSE Live, Yokokawa described a plan to launch a prime brokerage business "next year" (the host's wording; the interview date implies 2027). That is a plan described in the interview, not a launch, and it is not treated here as part of the 2 Dec FINRA approval ([NYSE Live](https://www.youtube.com/watch?v=c8VAgn88uqs)).

## Sources
Public originals for the facts on this page.

- <https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/>
- <https://alpaca.markets/blog/wintermute-joins-alpacas-instant-tokenization-network-to-expand-liquidity-for-tokenized-us-equities/>
- <https://files.brokercheck.finra.org/firm/firm_288202.pdf>
- <https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-authorized-participant>
- <https://www.theblock.co/news/business/2026-11-17-alpaca-says-tokenization-network-tops-10-billion-minting-redemption-volume-442667>
- <https://www.youtube.com/watch?v=c8VAgn88uqs>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://alpaca.markets/blog/short-to-mint-itn-weekend-liquidity/>
- <https://alpaca.markets/blog/alpaca-executes-worlds-first-fractional-weekend-trade/>
- <https://www.brucemarkets.com/markets-go-seven-days-a-week-starting-december-11-in-historic-shift/>

*Last checked 2026-12-14. Headline fields only; `unknown` means not yet verified from a source.*
