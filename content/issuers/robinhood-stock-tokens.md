---
name: Robinhood Stock Tokens
jurisdiction: Jersey
product_name: Stock Tokens
structure: Debt securities
chains:
- Robinhood Chain
who_can_buy: Not US, Canada, UK, Switzerland; other restrictions apply
num_assets: 190+ (Robinhood)
structure_short: Tokenised debt securities
who_can_buy_short: Non-US; excl. CA, UK, CH
last_checked: '2026-12-14'
title: Robinhood Stock Tokens
tags:
- issuers
type: issuer
chain:
- Robinhood Chain
status: live
last_updated: '2026-12-14'
description: Robinhood Stock Tokens are tokenised debt securities issued in Jersey that track a stock's price, with no shareholder rights.
---

Robinhood Stock Tokens are tokenised debt securities issued in Jersey that track a stock's price, with no shareholder rights. They are not offered to US persons, the issuer's documents exclude further countries such as Canada, the UK and Switzerland, and EU Classic Stock Tokens are a separate product.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** Jersey  
> **Chain:** Robinhood Chain  
> **Status:** live  
> **Last updated:** 2026-12-14  

| Field | Value |
|---|---|
| name | Robinhood Stock Tokens |
| jurisdiction | Jersey |
| product_name | Stock Tokens |
| structure | Debt securities |
| chains | Robinhood Chain |
| who_can_buy | Not US, Canada, UK, Switzerland; other restrictions apply |
| num_assets | 190+ (Robinhood) |

Stock Tokens are tokenised debt securities issued by Robinhood Assets (Jersey) Limited under a [base prospectus](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf); they give economic exposure without rights in the underlying ([docs](https://docs.robinhood.com/chain/stock-tokens/); [product page](https://robinhood.com/rhj/stocktokens/)). Separately, EU **Classic** Stock Tokens are MiFID II derivatives ([FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)).

On Robinhood Chain, trading at launch is via [[concepts/glossary#rfq|RFQ]] plus [[concepts/glossary#amm-automated-market-maker|AMMs]] and Lighter, with onchain price feeds ([Robinhood](https://docs.robinhood.com/chain/building-with-stock-tokens/)). Mainnet announcement: [Arbitrum](https://blog.arbitrum.io/robinhood-chain-mainnet/).

## How much do Robinhood Stock Tokens trade?
Bitwise's Q4 2026 staking report says issuer-matched DEX volume in Stock Tokens on Robinhood Chain was \$526 million in July, \$2.21 billion in August and \$11.31 billion in September, or \$14.05 billion from 1 Jul to 30 Sep 2026, and that average daily volume rose just over 22x over those three months. The chain generated \$51.11 million in fees in that first quarter. Those monthly dollar figures are in the full report, which cites Allium; they are not on Bitwise's public summary page, and they match what [CNBC](https://www.cnbc.com/2026/10/21/tokenized-stocks-us-companies-object.html) cited on 21 Oct 2026. This is third-party analysis, not a Robinhood primary disclosure ([Bitwise full report](https://s3.us-east-1.amazonaws.com/static.bitwiseinvestments.com/Research/Bitwise-Staking-Report-Q4-2026.pdf); [summary page](https://bitwiseinvestments.com/crypto-market-insights/the-bitwise-staking-report-q4-2026); [CNBC](https://www.cnbc.com/2026/10/21/tokenized-stocks-us-companies-object.html)). Dated volume figures for this and other venues are in [[comparisons/reported-trading-volume-by-venue|Reported trading volume by venue]].

On 9 Dec 2026 Robinhood Crypto posted that "63% of Stock Token trading in November happened outside of normal market hours." Its chart, credited to Entropy Advisors, splits November 2026 as: regular session (9:30 to 16:00) 36.07%, pre-market (4:00 to 9:30) 18.38%, overnight (20:00 to 4:00) 17.71%, weekends and holidays 15.63%, after hours (16:00 to 20:00) 12.20%. The post does not say whether the shares are of dollar volume or number of trades ([Robinhood Crypto on X](https://x.com/RobinhoodCrypto/status/2130744726248935849)).

On 14 Sep 2026 Robinhood's CEO said in-kind redemption and voting are coming for Robinhood Stock Tokens ([CoinDesk](https://www.coindesk.com/business/2026/09/14/robinhood-plans-share-redemptions-voting-rights-for-stock-tokens-after-criticism), news). A 9 November 2026 supplement to the 25 June 2026 base prospectus, approved that day by Liechtenstein's FMA, keeps ordinary investors on a cash redemption: they "are not entitled to receive physical delivery of the relevant Underlying" and receive the Redemption Amount in the specified currency. On an Investor Redemption Option, though, the issuer may, "in its sole discretion and with the agreement of the relevant Custodian, agree to a request from an Authorised Participant for physical delivery to that Authorised Participant" of a quantity of the underlying equal in value to the Redemption Amount, instead of cash; the issuer may decline that request ([supplement, 9 Nov 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf)). The same supplement lets the issuer accept the underlying from an Authorised Participant, instead of cash, when new tokens are issued. Direct issuer redemption for ordinary holders remains available only in limited no-authorised-participant or issuer-notice cases, plus KYC/AML.

The 9 November supplement also lets actively managed exchange-traded products be specified as an underlying. If fees or costs are charged to the issuer in connection with an underlying, it may pass them through by applying a multiplier below one, which reduces the number of tokens in the holder's wallet, separately from any Investor Fee or Management Fee. Where the final terms say dividends are passed on, the issuer reinvests the net amount by buying more of the underlying and increasing token balances through a multiplier; it may pre-fund that purchase and, if the net dividend later falls short, make a downward adjustment to the tokens ([supplement, 9 Nov 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf)).

Since 27 Oct 2026, 11 Robinhood Stock Tokens (e.g. NVDArh) have Uniswap v4 StablePair pools against the matching [[issuers/ondo-global-markets|Ondo]] token on Robinhood Chain. Ondo notes that when Robinhood's mint and redeem window is closed, Stock Tokens keep trading onchain but supply can't expand and holders can't redeem, which can cause price gaps; the pools give an exit through Ondo's 24/7 redemption ([Ondo](https://ondo.finance/blog/ondo-stocks-live-on-robinhood-chain-and-uniswap), issuer blog).

## In-kind subscription and redemption for market makers via Alpaca (1 Dec 2026)
On 1 Dec 2026 Robinhood Crypto announced in-kind subscription and redemption for certain Stock Tokens, "a new service offered by Alpaca." From that day eligible market makers can use shares they already hold to subscribe for supported Stock Tokens, or redeem supported Stock Tokens for underlying shares, through Alpaca. They move between shares and tokens directly instead of selling one for cash to buy the other, subject to corporate action pauses; Robinhood says this means faster movement between onchain and traditional markets and more control over the price at which a market maker acquires tokens. The service is offered by Alpaca and is available only to eligible market makers that onboard directly with Alpaca, with eligibility set by Alpaca under its terms; it is not available to retail investors. The tokens themselves are unchanged: tokenised debt securities issued by Robinhood Assets (Jersey) Limited that confer no ownership of or rights in the underlying shares ([Robinhood Crypto on X](https://x.com/RobinhoodCrypto/status/2127817905492443285)).

This follows the 9 Nov 2026 supplement above, which lets the issuer deliver the underlying to an Authorised Participant on an Investor Redemption Option and accept it on issuance, and the CEO's 14 Sep 2026 statement that in-kind redemption was coming. The announcement itself does not name the supported tokens, fees, settlement timing or the market makers onboarded, and does not say how the Alpaca service relates to the Authorised Participant mechanics in the prospectus; those details are unknown. Ordinary holders are unaffected: they still redeem for cash. See also the [[build/trading-reference-architecture|reference architecture]] for how Alpaca's broker-side mint and redeem network works.

## Robinhood Chain ordering: Priority Gas Auction and Fast Feed (17 Dec 2026)

On 17 Dec 2026 Robinhood Chain switched its mainnet sequencer ordering policy from first-come, first-served (FCFS) to a **Priority Gas Auction (PGA)** (tip collection began 17:15 UTC; testnet activated 14 Dec) and launched its paid **Fast Feed** (first ticket round at 17:00 UTC) ([Priority Gas Auction docs](https://docs.robinhood.com/chain/priority-gas-auction); [Sequencer Feed docs](https://docs.robinhood.com/chain/sequencer-feed)).

- **Priority Gas Auction:** Senders bid for earlier transaction ordering via the standard EIP-1559 `maxPriorityFeePerGas` tip paid in ETH on L2 execution gas (tips are optional; base fee floor is 0.02 gwei; higher tips go first and ties break by earlier arrival at the sequencer). Block time, gas limits, and the private mempool do not change.
- **Sequencer Feed:** Alongside free open Public and Public Backup feeds, market makers can buy one-hour round tickets in WETH onchain for the **Fast Feed**, which streams transactions, receipts, and logs as soon as the sequencer executes them (saving roughly 10 ms versus waiting on a local node). Tickets use EIP-4844-style variable pricing (target 25, cap 200 per round) with simultaneous delivery to all subscribers.

## Weekend trading of US stocks on Bruce ATS (Dec 2026)
This concerns ordinary US equities, not the tokens above. Robinhood is a backer of Bruce ATS, which began a Friday-to-Monday weekend session on 11 Dec 2026. Robinhood's Steve Quirk said "Coming soon, Robinhood customers will be able to trade select equities 24/7, including weekends"; the Bruce release says Robinhood begins internal testing and aims to launch to all customers "in the coming weeks" ([Bruce](https://www.brucemarkets.com/markets-go-seven-days-a-week-starting-december-11-in-historic-shift/)). CEO Vlad Tenev posted on 12 Dec 2026: "First weekend trade on Robinhood? Done. Excited to bring 24/7 trading to our customers soon." ([Vlad Tenev on X](https://x.com/vladtenev/status/2131645291522904350)). These sources give no launch date.

## Anthropic Stock Token (19 Nov 2026)
Robinhood CEO Vlad Tenev posted on 19 Nov 2026 that Robinhood's Anthropic Stock Token was "already live on Robinhood Chain", adding that Stock Tokens "are tokenized debt securities" not available in the US or to US persons and restricted elsewhere, including Canada, the UK and Switzerland ([Vlad Tenev on X](https://x.com/vladtenev/status/2123560388318912562)). The Final Terms dated 19 Nov 2026 cover Series 218 (ISIN JE00C0C8R651), up to USD 5 billion of tokenised securities linked to Anthropic, PBC, issued by Robinhood Assets (Jersey) Limited, with the securities ledger at 0xbbB6c29bCc3a1028A2B54310DF73F4F7A3bcB373 on Robinhood Chain. They name Bitstamp Global Ltd. as the only Authorised Offeror and Alpaca Securities LLC as custodian and broker, set the investor fee at 0.00% with no management fee, and base the redemption amount on the Nasdaq price. Collateral "primarily comprises the Underlying", and the shares "may be lent out to the Prime Borrower" against collateral. Investors "do not have any shareholder rights" and "are not entitled to exercise voting rights" ([Final Terms](https://cdn.robinhood.com/assets/robinhood/legal/rhj_final_terms_for_tokenised_debt_securities_linked_to_anthropic_pbc.pdf)). The issuer site lists a 0.05% redemption fee from 90 days after the date of issuance ([RHJ](https://docs.robinhood.com/rhj/product)). See [[comparisons/implementations-by-model|Implementations by model]].

## T. Rowe Price Technology ETF (TTEQ) (Final Terms 20 Nov 2026)
Final Terms dated 20 November 2026 cover Series 219 (ISIN JE00C0C8R768), up to USD 5 billion of tokenised securities linked to the T. Rowe Price Technology ETF (ticker TTEQ; underlying ISIN US87283Q7925), which the Final Terms describe as an actively managed ETF — a product type the 9 November supplement first allowed as an underlying. The securities ledger is at 0x80E10255A83B257F5A8674D363F547842aa53b8e on Robinhood Chain. They name Bitstamp Global Ltd. as the only Authorised Offeror at that date and Alpaca Securities LLC as custodian and broker, set the investor fee at 0.00% with no management fee, and say the issuer will pass on the benefit of dividends under Condition 10. The expected issue date is one business day after publication of the Final Terms ([Final Terms](https://cdn.robinhood.com/assets/robinhood/legal/rhj_final_terms_for_tokenised_debt_securities_linked_to_t_rowe_price_technology_etf.pdf)).

## Buyer checklist facts (checked 9 Dec 2026, updated 12 Dec 2026)

- **Proof of reserves.** Security Agent Services AG is Verification Agent for each series. The base prospectus says "The results of this independent verification will be published on the Issuer Website within three (3) months of Issuer's financial year end" ([RHJ base prospectus](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf)).
- **KYC.** Investors buying from or selling to an Authorised Participant are subject to that firm's KYC requirements ([RHJ base prospectus](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf)).
- **Hours.** Robinhood publishes no trading schedule for the tokens in the base prospectus or its docs, but its chart of November 2026 Stock Token trading shows activity in every session: regular hours 36.07%, pre-market 18.38%, overnight 17.71%, weekends and holidays 15.63% and after-hours 12.20% ([Robinhood Crypto on X, 9 Dec 2026](https://x.com/RobinhoodCrypto/status/2130744726248935849)).

## What this means for holders
- Robinhood Stock Tokens are tokenised debt securities from Robinhood Assets Jersey: you get economic exposure to the stock, with no rights in the underlying share ([Robinhood](https://robinhood.com/rhj/stocktokens/); [docs](https://docs.robinhood.com/chain/stock-tokens/)). Ordinary holders redeem for cash and are not entitled to physical delivery of the underlying. On an Investor Redemption Option the issuer may, at its discretion and with the custodian's agreement, deliver the underlying in kind to an Authorised Participant instead of cash ([supplement, 9 Nov 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf)). Ordinary holders generally sell on the secondary market.
- Since 1 Dec 2026, eligible market makers that onboard directly with Alpaca can swap shares for supported Stock Tokens, and tokens for shares, in kind through an Alpaca service; it is not available to retail investors, and the tokens remain debt securities with no rights in the underlying shares ([Robinhood Crypto on X](https://x.com/RobinhoodCrypto/status/2127817905492443285)).
- In the EU, Classic Stock Tokens are a separate product: MiFID II derivative contracts with Robinhood Europe. They cannot be redeemed for shares; you sell them back to Robinhood Europe in the app for euros (0.10% FX fee, €1 minimum) ([KID, 1 July 2026](https://cdn.robinhood.com/assets/robinhood/legal/stock_tokens_kid_eu.pdf); [Robinhood EU FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)).
- Not offered to US persons ([Robinhood](https://robinhood.com/rhj/stocktokens/)).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://cdn.robinhood.com/assets/robinhood/legal/stock_tokens_kid_eu.pdf>
- <https://bitwiseinvestments.com/crypto-market-insights/the-bitwise-staking-report-q4-2026>
- <https://s3.us-east-1.amazonaws.com/static.bitwiseinvestments.com/Research/Bitwise-Staking-Report-Q4-2026.pdf>
- <https://www.cnbc.com/2026/10/21/tokenized-stocks-us-companies-object.html>
- <https://docs.robinhood.com/chain/stock-tokens/>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf>
- <https://robinhood.com/rhj/stocktokens/>
- <https://robinhood.com/eu/en/support/articles/stock-tokens-faq/>
- <https://docs.robinhood.com/chain/building-with-stock-tokens/>
- <https://blog.arbitrum.io/robinhood-chain-mainnet/>
- <https://ondo.finance/blog/ondo-stocks-live-on-robinhood-chain-and-uniswap>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_final_terms_for_tokenised_debt_securities_linked_to_anthropic_pbc.pdf>
- <https://docs.robinhood.com/rhj/product>
- <https://docs.robinhood.com/rhj/service-providers>
- <https://docs.robinhood.com/rhj/faq>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_final_terms_for_tokenised_debt_securities_linked_to_t_rowe_price_technology_etf.pdf>
- <https://www.brucemarkets.com/markets-go-seven-days-a-week-starting-december-11-in-historic-shift/>
- <https://docs.robinhood.com/chain/priority-gas-auction>
- <https://docs.robinhood.com/chain/sequencer-feed>

*Last checked 2026-12-14. Headline fields only; `unknown` means not yet verified from a source.*
