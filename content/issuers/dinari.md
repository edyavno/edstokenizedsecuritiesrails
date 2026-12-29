---
name: Dinari dShares
jurisdiction: United States (+85 jurisdictions per Fensory)
product_name: dShares
structure: Tokens backed by custodied securities; jurisdiction-specific rights
chains:
- Ethereum
- Arbitrum One
- Avalanche C-Chain
- Base
- HyperEVM
- HyperCore
- Plume
who_can_buy: Eligible US investors (since 2026-08-04); international per Fensory (secondary)
num_assets: 724 at US launch
structure_short: Custodial tokenized shares
who_can_buy_short: US eligible + intl
last_checked: '2026-12-25'
title: Dinari dShares
tags:
- issuers
type: issuer
chain:
- Ethereum
- Arbitrum One
- Avalanche C-Chain
- Base
- HyperEVM
- HyperCore
- Plume
status: live (US launch 2026-08-04)
last_updated: '2026-12-25'
description: Dinari dShares are custodial tokenized US stocks offered to eligible US investors since 4 Aug 2026.
---

Dinari dShares are custodial tokenized US stocks offered to eligible US investors since 4 Aug 2026. Dinari launched 724 dShares, including the full S&P 500, and Dinari Inc. is the transfer agent.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** United States (+85 jurisdictions per Fensory)  
> **Chain:** Ethereum, Arbitrum One, Avalanche C-Chain, Base, HyperEVM, HyperCore, Plume  
> **Status:** live (US launch 2026-08-04)  
> **Last updated:** 2026-12-25  

| Field | Value |
|---|---|
| name | Dinari dShares |
| jurisdiction | United States (+85 jurisdictions per Fensory) |
| product_name | dShares |
| structure | Tokens backed by custodied securities; jurisdiction-specific rights |
| chains | Ethereum, Arbitrum One, Avalanche C-Chain, Base, HyperEVM, HyperCore, Plume |
| who_can_buy | Eligible US investors (since 2026-08-04); international per Fensory (secondary) |
| num_assets | 724 at US launch |

On 4 Aug 2026 Dinari launched 724 dShares, including the full S&P 500, to eligible US investors ([Dinari](https://dinari.com/blog/dinari-launches-724-tokenized-stocks-available-to-u-s-investors-and-businesses)). Dinari Inc. is the [[concepts/glossary#transfer-agent|transfer agent]]; Dinari Securities LLC is the [[concepts/glossary#broker-dealer|broker-dealer]] ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/08/04/3338495/0/en/dinari-inc-opens-platform-licenses-to-u-s-financial-institutions.html)).

In its input to the SEC Crypto Task Force, Dinari describes tokens as secondary, non-transferable records mirroring authoritative off-chain brokerage books ([SEC](https://www.sec.gov/files/ctf-written-input-dinari-inc-040226.pdf)). US clearing is through Alpaca Securities LLC ([Dinari](https://docs.dinari.com/docs/us)). See [What is a dShare](https://docs.dinari.com/docs/what-is-dshare).

## Which chains are dShares on?
Dinari's docs list supported chains as Ethereum, Arbitrum One, Avalanche C-Chain, Base, HyperEVM, HyperCore and Plume ([Dinari docs](https://docs.dinari.com/docs/blockchain)). In Aug 2025 Dinari launched the Dinari Financial Network, a Layer 1 on Avalanche that acts as an omni-chain order book and coordination layer for its partners' liquidity and settlement, governed by a consortium with Gemini, BitGo and VanEck as initial validators ([Dinari](https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche)). See [[build/trading-reference-architecture#how-do-tokenized-stock-venues-match-and-settle-trades|How venues match and settle]].

## Can dShare holders vote?
Broadridge and Dinari announced that eligible dShare holders can vote the underlying shares through Broadridge's proxy infrastructure; votes form part of the formal shareholder vote and are counted with traditional shareholders, and holders receive company disclosures ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)). Wallet login to prove entitlements and vote directly is a future step, not live. See [[infrastructure/broadridge|Broadridge]].

## Anthropic IPO (legal model)
Dinari said on 6 Nov 2026 that ANT will go live as a dShare the day it starts trading, for eligible investors in the US and 90+ countries ([Dinari on X](https://x.com/DinariGlobal/status/2118853664232374570)). Its IPO FAQ calls ANT dShares "Dinari's tokenized representation of Anthropic stock", "backed by the underlying security", says only whole-share limit orders are accepted before the opening trade, and says "Direct IPO purchase is not available through Dinari": participation is through the secondary market once the stock trades ([Dinari FAQ](https://docs.dinari.com/docs/anthropic-ipo-faqs)).

In the US a dShare is "a secondary ledger for real ownership in the underlying securities" held through Dinari Securities, and issued tokens are currently non-transferable (docs last updated 22 Jun 2026; [Dinari docs](https://docs.dinari.com/docs/us)); it is not an issuer-sponsored Anthropic share. Dinari's 17 Nov 2026 blog says its model preserves dividends, corporate actions and "voting rights" ([Dinari blog](https://dinari.com/blog/anthropic-is-coming-to-dshares)); that is Dinari's own claim, and no ANT-specific legal document was found to confirm it.

The SEC's 8 Dec 2026 proposal (Release 34-107081) would state in rule text how a broker-dealer holds a customer's tokenized securities (possession by controlling the keys, or control at a listed location). It is a proposal, not in force, and the proposing release does not name Dinari or Dinari Securities ([SEC](https://www.sec.gov/rules-regulations/2026/12/s7-2026-41); [[topics/custody#broker-dealer-custody-of-tokens|Custody]]).

## Buyer checklist facts (checked 9 Dec 2026, updated 12 Dec 2026)

- **Broker-dealer.** Dinari Securities, LLC is registered with the SEC as a broker-dealer and is a member of FINRA and SIPC, per its Form CRS ([Dinari Securities Form CRS](https://files.brokercheck.finra.org/crs_329672.pdf)); BrokerCheck lists CRD 329672 and SEC 8-71215 ([BrokerCheck](https://files.brokercheck.finra.org/firm/firm_329672.pdf)).
- **Custody.** "Custody lives at Alpaca Securities LLC, a FINRA-member broker-dealer (CRD# 288202 / SEC# 8-69928)" ([Dinari dShares](https://dinari.com/dshares)).
- **Proof of reserves.** Dinari says "Reserve audits are performed by an independent Big 4 accounting firm to confirm 1:1 backing" ([Dinari dShares](https://dinari.com/dshares)). The firm is not named and the frequency is not stated; this is Dinari's own claim. Its reserve breakdown sits inside the Dinari app and was not read. The developer FAQ repeats that an independent Big Four firm audits the reserves, again without a frequency ([Dinari FAQs](https://docs.dinari.com/docs/faqs)).
- **Fees.** Dinari Securities "charges a commission on each transaction that varies based on the notional value of the transaction" ([Dinari disclosures](https://dinari.com/us/disclosures)). Minimums for ordinary orders are not stated; Dinari's partner fee page lists a \$25,000 minimum only for partner OTC orders ([Dinari partner fees](https://docs.dinari.com/docs/fees)).
- **Hours.** Dinari runs four sessions: regular, extended (pre-market 4:00 to 9:30 am ET and after-hours 4:00 to 8:00 pm ET), overnight (8:00 pm to 4:00 am ET) and an open weekend session from Friday 8:00 pm to Sunday 8:00 pm ET. Outside regular hours only limit orders are accepted, and the weekend session covers a subset of dShares ([Dinari trading hours](https://docs.dinari.com/docs/trading-hours); [Dinari 24/7](https://docs.dinari.com/docs/24-7-trading)). Dinari says it "operates entirely on regulated US exchanges and ATS's" in the regular, pre-market, post-market and overnight sessions, and that it "only draws and distributes official US exchange data and does not collect or use data from any purely on-chain trading of dShares" ([Dinari pricing and quotes](https://docs.dinari.com/docs/pricing-quotes)). A weekend order may be "resting on the Dinari order book or waiting to re-route to the broker when the weekend session ends" ([Dinari order types](https://docs.dinari.com/docs/order-type)).

## 23/5 exchange sessions and smart order routing (23 Dec 2026)
On 23 Dec 2026 Dinari said it has added the five U.S. equity exchanges that began 23/5 trading on 6 Dec 2026 — Nasdaq, NYSE Arca, Cboe EDGX, MEMX and 24X National Exchange — to its real-time smart order routing. The trading week it describes runs from Sunday evening to Friday evening, with a one-hour pause from 8 to 9 p.m. ET Monday through Thursday. It says the change needs no update to the Dinari API integration or user experience. Before 6 Dec, overnight liquidity sat primarily in ATSs such as Blue Ocean ATS; Dinari says those venues remain established sources of liquidity, and that liquidity in the new exchange sessions will likely be thin at first. It also says the consolidated tape now runs 23/5, so a fill can be measured against a live consolidated quote rather than a quote from a single off-exchange venue ([Dinari](https://dinari.com/blog/23-5-is-here-dinari-already-built-for-it)).

## What this means for holders
- You can sell or burn dShares for payment tokens (stablecoin proceeds); the custodian sells the share. No in-kind delivery of the share was found in issuer docs ([placing orders](https://docs.dinari.com/docs/placing-orders); [dShares](https://dinari.com/dshares)).
- Eligible holders can vote the underlying shares through Broadridge's proxy process ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)).
- Eligible US investors can buy dShares since 4 Aug 2026 ([Dinari](https://dinari.com/blog/dinari-launches-724-tokenized-stocks-available-to-u-s-investors-and-businesses)).
- Dinari describes its tokens as records that mirror its brokerage books, so your claim runs through Dinari as [[concepts/glossary#broker-dealer|broker-dealer]] ([Dinari SEC input](https://www.sec.gov/files/ctf-written-input-dinari-inc-040226.pdf)).
- Dividends are paid in cash, with [[concepts/glossary#stablecoin|USDC]] support ([Dinari](https://dinari.com/blog/dinari-launches-724-tokenized-stocks-available-to-u-s-investors-and-businesses)).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://docs.dinari.com/docs/placing-orders>
- <https://docs.dinari.com/docs/faqs>
- <https://dinari.com/dshares>
- <https://dinari.com/blog/dinari-launches-724-tokenized-stocks-available-to-u-s-investors-and-businesses>
- <https://www.globenewswire.com/news-release/2026/08/04/3338495/0/en/dinari-inc-opens-platform-licenses-to-u-s-financial-institutions.html>
- <https://docs.dinari.com/docs/quickstart>
- <https://fensory.com/best/tokenized-stocks-platforms>
- <https://www.sec.gov/files/ctf-written-input-dinari-inc-040226.pdf>
- <https://docs.dinari.com/docs/what-is-dshare>
- <https://docs.dinari.com/docs/us>
- <https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche>
- <https://docs.dinari.com/docs/blockchain>
- <https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities>
- <https://dinari.com/blog/anthropic-is-coming-to-dshares>
- <https://www.sec.gov/rules-regulations/2026/12/s7-2026-41>
- <https://docs.dinari.com/docs/trading-hours>
- <https://docs.dinari.com/docs/24-7-trading>
- <https://dinari.com/us/disclosures>
- <https://files.brokercheck.finra.org/crs_329672.pdf>
- <https://files.brokercheck.finra.org/firm/firm_329672.pdf>
- <https://docs.dinari.com/docs/pricing-quotes>
- <https://docs.dinari.com/docs/order-type>
- <https://docs.dinari.com/docs/fees>
- <https://dinari.com/blog/23-5-is-here-dinari-already-built-for-it>

*Last checked 2026-12-25. Headline fields only; `unknown` means not yet verified from a source.*
