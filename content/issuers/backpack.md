---
name: Backpack Securities
jurisdiction: Introducing broker Backpack Securities Global Limited is a New Zealand corporation; clearing and custody in the US (Backpack support); the token-issuing SPV is not named
product_name: Backpack Securities stocks and tokenized securities
structure: NY UCC Article 8 security entitlements; selected names also tokenized 1:1 on Solana as separate instruments
chains: Solana
who_can_buy: Eligible verified Backpack users in supported regions; not US, UK, UAE, Japan or Backpack EU
num_assets: unknown
structure_short: Entitlements + 1:1 tokens
who_can_buy_short: Non-US eligible users
last_checked: '2026-12-12'
title: Backpack Securities
tags:
- issuers
type: issuer
chain: Solana
status: Live; tokens accepted as Kamino collateral from 4 Nov 2026
last_updated: '2026-12-12'
description: Backpack Securities holds US stocks and ETFs for eligible non-US users as security entitlements, a brokerage-style claim on a real share.
---

Backpack Securities holds US stocks and ETFs for eligible non-US users as security entitlements, a brokerage-style claim on a real share. You can also turn selected stocks into a separate 1:1 token on Solana and back again.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** Introducing broker Backpack Securities Global Limited is a New Zealand corporation; clearing and custody in the US (Backpack support); the token-issuing SPV is not named  
> **Chain:** Solana  
> **Status:** Live; tokens accepted as Kamino collateral from 4 Nov 2026  
> **Last updated:** 2026-12-12  

| Field | Value |
|---|---|
| name | Backpack Securities |
| jurisdiction | Introducing broker Backpack Securities Global Limited is a New Zealand corporation; clearing and custody in the US (Backpack support); the token-issuing SPV is not named |
| product_name | Backpack Securities stocks and tokenized securities |
| structure | NY UCC Article 8 security entitlements; selected names also tokenized 1:1 on Solana as separate instruments |
| chains | Solana |
| who_can_buy | Eligible verified Backpack users in supported regions; not US, UK, UAE, Japan or Backpack EU |
| num_assets | unknown |

Backpack Securities holds customers' US stocks and ETFs as [[concepts/glossary#security-entitlement|security entitlements]] under New York UCC Article 8, with cash dividends, corporate actions and ACATS/DTCC transfers ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)). The underlying holdings are cleared and custodied by RQD Clearing, LLC and Atomic Vault Securities, LLC, per Backpack Securities ([Business Wire](https://www.businesswire.com/news/home/20261104930970/en/Kamino-and-Backpack-Securities-Expand-Credit-for-Tokenized-U.S.-Equities)).

## Two instruments
- **Entitlement:** what you own when you buy a stock in the Backpack account ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)).
- **Token:** selected stocks can be tokenized 1:1 on [[concepts/glossary#solana|Solana]] (with Sunrise) and redeemed 1:1 by depositing the token back to a Backpack account. Backpack says the tokens "are distinct instruments from the security entitlement itself" ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)).
- Selected equities trade 24/7, including weekends and holidays, with USD settlement; off-hours liquidity may differ ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)).

## Where the tokens are used
- **Collateral:** since 4 Nov 2026 the tokens (starting with MU, SKHY, SPCX and SNDK) can back USDC loans in an isolated Backpack Market on Kamino, with liquidation risk even when the underlying market is closed ([Business Wire](https://www.businesswire.com/news/home/20261104930970/en/Kamino-and-Backpack-Securities-Expand-Credit-for-Tokenized-U.S.-Equities)).
- **RFQ quotes:** Backpack is named among the issuers quoting into JTX's request-for-quote swaps on Solana ([SolanaFloor](https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks), Jito-affiliated outlet).
- **DFlow Equities API (1 Dec 2026):** @solana and DFlow announced that every Backpack Securities stock is live on Solana through DFlow's new Equities API, which gives a Solana app one integration for stock trading with quotes from institutional market makers; the announced apps (fomo, Solflare, Kamino, Raydium, Meteora, Orca) are described as "coming" ([@solana on X](https://x.com/solana/status/2127794731602026565), promotional). DFlow's docs describe an RFQ service in which DFlow requests quotes from market makers and returns a transaction for the user to sign; access needs an API key enabled for equities, US users must be geofenced, and outside US market hours orders route to AMMs ([DFlow docs](https://pond.dflow.net/equities/introduction)). The docs page does not itself name Backpack; the Backpack link rests on the posts, and supported tickers, fees and volumes are not stated. The Block (1 Dec 2026) adds, from DFlow's CEO and the launch statement: DFlow is owned by MoonPay, which acquired it earlier in 2026; the API covers more than 100 stocks, including all those Backpack Securities offers through its brokerage; the six apps already offered Backpack's tokens through onchain pools, so the API adds institutional RFQ quotes; and it is available first to eligible users outside the US and other restricted jurisdictions, with DFlow saying it aims to offer it to US users "in the coming months" (an intention, not a commitment). DFlow's statement, as reported, describes each Backpack Securities token as a claim on a special purpose vehicle that holds the actual stock, not a share; the structure Backpack itself describes is above ([The Block](https://www.theblock.co/news/web3/2026-12-01-moonpays-dflow-api-tokenized-stock-trading-solana-448231), news; [DFlow on X](https://x.com/dflow/status/2127782293024424157)).
- **Backpack RFQ for stocks (24 Nov 2026):** Backpack said traders can compete directly with its executing broker by providing two-sided quotes for all stock order flow, combining native liquidity with traditional-finance liquidity ([Backpack on X](https://x.com/Backpack/status/2125212578670637316)). Its docs say third-party makers can quote stock-market RFQs through the public API if they hold the inventory to deliver, and that those API quotes settle immediately on acceptance; deferred settlement quoting, where acceptance is binding and settlement follows, is used by the exchange broker and is not available over the public API ([Backpack docs](https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement)).
- **Titan Equities (3 Dec 2026):** Titan said Titan Equities is live on Titan Exchange and through the Titan Swap API, offering tokenized stocks issued by Backpack Securities with best execution from Titan routing and RFQ quotes from the Sunrise API ([Titan on X](https://x.com/Titan_Exchange/status/2128489442444800157); [Sunrise docs](https://docs.sunrise.xyz/equities/backpack-securities)). Titan's post does not state tickers, fees, volumes or who can use it.

Separately from its stock tokens, Backpack said on 16 Nov 2026 that the CFTC approved its US derivatives exchange (DCM) and clearing house (DCO), for crypto perpetual futures, not tokenized stocks ([Backpack](https://learn.backpack.exchange/blog/backpack-receives-landmark-cftc-approval); [CFTC Chairman Selig's statement](https://www.cftc.gov/PressRoom/SpeechesTestimony/seligstatement111626), which does not name the firm).

## Anthropic (ANT)
Backpack announced on 11 Nov 2026 that tokenized Anthropic stock (ANT) would come to Solana on IPO day, with Backpack Securities as issuer and Sunrise as distribution partner, according to [crypto.news](https://crypto.news/tokenized-anthropic-stock-solana-backpack-securities/) (secondary; the X announcement was not retrieved, [Sunrise docs](https://docs.sunrise.xyz/equities/backpack-securities)). Backpack and Sunrise docs do not name ANT. They describe the general design: investors hold "real security entitlements" with dividend eligibility and corporate action participation, and "every tokenized security issued by Backpack is redeemable 1:1 for the real underlying share" ([Sunrise docs](https://docs.sunrise.xyz/equities/backpack-securities)). Moving between account and token is a conversion: withdrawal carries an estimated platform fee of about \$0.50 paid in the token, and conversions pause around dividend rebases and stock splits ([Backpack support](https://support.backpack.exchange/backpack-securities/tokenized-securities/conversion-flow)). ANT-specific eligibility and voting terms were not found. Anthropic's 424B4 does not mention tokenized shares ([Anthropic 424B4](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm)). See [[comparisons/implementations-by-model|Implementations by model]].

Compare with SPV-note and wrapper models in [[comparisons/implementations-by-model|Implementations by model]] and [[comparisons/trading-venue-architectures|Trading venue architectures]].

## Buyer checklist facts (checked 9 Dec 2026, updated 12 Dec 2026)

- **Who runs it.** "The introducing broker is Backpack Securities Global Limited, a New Zealand corporation." RQD Clearing, LLC (CRD 134284) and Atomic Vault Securities, LLC (CRD 317194) clear and custody; both are SEC-registered broker-dealers and FINRA and SIPC members ([Backpack legal framework](https://support.backpack.exchange/backpack-securities/real-ownership-and-legal-framework)).
- **What the token is.** Backpack's comparison table describes its tokenized securities as a "Claim on SPV holding the underlying assets," redeemable for the shares they represent through Backpack Securities ([Backpack support](https://support.backpack.exchange/backpack-securities/tokenized-securities)). Backpack's Issuer Terms (effective 10 Jun 2026, linked from its [User Agreement page](https://support.backpack.exchange/legal/general-legal/user-agreement)) name the issuer as "Trek Nexus Markets Ltd, a British Virgin Islands business company", which holds the shares as bare trustee; the tokens are "digital receipts" of a pro rata beneficial entitlement under that trust, and "The Company and the Tokens are not registered with, endorsed, or approved by the British Virgin Islands Financial Services Commission or any other regulatory authority" ([Backpack Securities issuer terms](https://drive.google.com/file/d/1stJoNwPAOaHDbFmL72OGSkAxyCf-_RCo/view)). The risk disclosure adds that, ordinarily, the issuer recognises only Trek Forge Ltd, a Backpack affiliate, as the beneficiary entitled to redeem, not the onchain holder, unless a defined contingency such as Backpack's insolvency occurs ([Backpack issuer risk disclosure](https://drive.google.com/file/d/1Bw7oNVFsrqu8SE41-xAIJfPJnhdNnNms/view)). No attestation for the trust assets was found.
- **Voting.** "Shareholder voting is not currently available in your Backpack account" ([Backpack legal framework](https://support.backpack.exchange/backpack-securities/real-ownership-and-legal-framework)).
- **Dividends on the token.** Dividends are reinvested through a rebase on the ex-dividend date, raising the shares each token represents ([Backpack support](https://support.backpack.exchange/backpack-securities/tokenized-securities)).

## What this means for holders
- In the account you hold an Article 8 entitlement; the onchain token is a separate instrument redeemable 1:1 ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)).
- Not available in the US, UK, UAE, Japan or Backpack EU ([Backpack](https://learn.backpack.exchange/articles/what-is-backpack-securities)).
- Borrowing against the token on Kamino can lead to liquidation, including when US markets are shut ([Business Wire](https://www.businesswire.com/news/home/20261104930970/en/Kamino-and-Backpack-Securities-Expand-Credit-for-Tokenized-U.S.-Equities)).
- Reference information only, not investment advice.

## Sources
Public originals for the facts on this page.

- <https://learn.backpack.exchange/articles/what-is-backpack-securities>
- <https://www.businesswire.com/news/home/20261104930970/en/Kamino-and-Backpack-Securities-Expand-Credit-for-Tokenized-U.S.-Equities>
- <https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks>
- <https://learn.backpack.exchange/blog/backpack-receives-landmark-cftc-approval>
- <https://www.cftc.gov/PressRoom/SpeechesTestimony/seligstatement111626>
- <https://docs.sunrise.xyz/equities/backpack-securities>
- <https://support.backpack.exchange/backpack-securities/tokenized-securities/conversion-flow>
- <https://crypto.news/tokenized-anthropic-stock-solana-backpack-securities/>
- <https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement>
- <https://pond.dflow.net/equities/introduction>
- <https://www.theblock.co/news/web3/2026-12-01-moonpays-dflow-api-tokenized-stock-trading-solana-448231>
- <https://support.backpack.exchange/backpack-securities/tokenized-securities>
- <https://support.backpack.exchange/backpack-securities/real-ownership-and-legal-framework>
- <https://support.backpack.exchange/legal/general-legal/user-agreement>
- <https://drive.google.com/file/d/1stJoNwPAOaHDbFmL72OGSkAxyCf-_RCo/view>
- <https://drive.google.com/file/d/1Bw7oNVFsrqu8SE41-xAIJfPJnhdNnNms/view>

*Last checked 2026-12-12. Headline fields only; `unknown` means not yet verified from a source.*
