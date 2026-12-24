---
name: Coinbase Tokenized Stocks
jurisdiction: Abu Dhabi Global Market (FSRA-authorized, per Coinbase via Zerion)
product_name: B20 stock tokens
structure: Beneficial claim on backing shares
chains:
- Base
who_can_buy: Eligible jurisdictions outside the US; offered under Regulation S
num_assets: 58 prospectuses listed on coinbase.com/tokenize (2026-10-17)
structure_short: Beneficial claim, 1:1
who_can_buy_short: Non-US (Reg S)
last_checked: '2026-12-09'
title: Coinbase Tokenized Stocks
tags:
- issuers
type: issuer
chain:
- Base
status: live
last_updated: '2026-12-09'
description: Coinbase Tokenized Stocks are B20 tokens on Base backed 1:1 by US shares at Alpaca under ADGM FSRA rules; offered outside the US under Reg S, not to US persons.
---

Coinbase Tokenized Stocks are B20 tokens on Base, each a beneficial claim on a real US share held in bankruptcy-remote custody. They are offered outside the US under Regulation S, not to US persons.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** Abu Dhabi Global Market (FSRA-authorized, per Coinbase via Zerion)  
> **Chain:** Base  
> **Status:** live  
> **Last updated:** 2026-12-09  

| Field | Value |
|---|---|
| name | Coinbase Tokenized Stocks |
| jurisdiction | Abu Dhabi Global Market (FSRA-authorized, per Coinbase via Zerion) |
| product_name | B20 stock tokens |
| structure | Beneficial claim on backing shares |
| chains | Base |
| who_can_buy | Eligible jurisdictions outside the US; offered under Regulation S |
| num_assets | 58 prospectuses listed on coinbase.com/tokenize (2026-10-17) |

Each [[concepts/glossary#b20|B20]] token on Base is a beneficial claim on a real share in [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]] custody ([Coinbase](https://www.coinbase.com/tokenize); [Base](https://www.base.org/stocks)). Coinbase holds an [[concepts/glossary#fsra-adgm|FSRA]] permission in ADGM ([ADGM](https://www.adgm.com/media/announcements/coinbase-establishes-its-tokenization-hub-in-abu-dhabi-with-financial-services-permission-from-the-financial-services-regulatory-authority)).

On 27 Nov 2026 the official Base account stated that more than 100,000 addresses hold tokenized stocks on Base. That figure is Base's own self-reported claim and is not independently verified here ([Base on X](https://x.com/base/status/2126374204656472551)).

A public read-only API publishes records, [[concepts/glossary#multiplier|multipliers]] and prospectuses ([Base docs](https://docs.base.org/sdks/tokenized-stocks/overview)).

[[concepts/glossary#authorized-participant|Authorized participants]] (institutional market makers) buy the shares, which go to Alpaca, a regulated broker and [[concepts/glossary#custodian|custodian]] ([Base](https://blog.base.org/tokenized-stocks); [CoinDesk](https://www.coindesk.com/business/2026/08/24/coinbase-debuts-tokenized-stocks-on-base-network-joining-race-to-bring-equities-on-blockchain), news). Token format: [[standards/b20|B20]]. B20 tokens can point each policy scope (who may send, receive, mint or be seized) at a shared Policy Registry of allowlists and blocklists; scopes default to always-allow until they are bound, and the standard's events include seize, a freeze-style blocked burn, and pause ([Base updatePolicy](https://docs.base.org/specifications/b20/reference/interfaces/ib20/update-policy)). See [[concepts/token-primitives|token primitives]].

On Alpaca's Instant Tokenization Network (ITN), "coinbase" is one of the issuer values an authorized participant can name in a mint request; Alpaca moves the shares from the AP's account to the issuer's Alpaca account, and the issuer mints the tokens to the AP's wallet ([Alpaca mint API](https://docs.alpaca.markets/us/reference/posttokenizationmintbroker); [Alpaca issuer guide](https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer)). The API value shows Coinbase is set up as an ITN issuer; it is not by itself a statement about Coinbase's custody terms. See [[build/trading-reference-architecture#primary-market-mint-and-redeem-broker-custodied-model|mint and redeem, step by step]].

Since 25 Sep 2026, seven Coinbase tokenized stocks (AAPLc, AMZNc, GOOGLc, METAc, MSFTc, NVDAc, TSLAc) can be posted as collateral to borrow USDC on [[platforms-venues/aave|Aave]] V4's Equities Hub on Base. The tokens are collateral-only: they cannot be borrowed on that market. Prices come from Chainlink 24/5 feeds, which Aave says publish from Sunday 20:00 ET to Friday 20:00 ET and hold the last price over weekends and U.S. holidays ([Aave](https://www.aave.com/blog/coinbase-tokenized-stocks)). Aave Labs later said access to the Equities Hub "is limited to users in eligible jurisdictions outside the U.S." ([Aave Labs 180-day report](https://governance.aave.com/t/aave-labs-180-day-report/26342)).

LlamaRisk's assessment of those seven tokens says a liquidator that seizes them holds them as an unvested holder, with no redemption right until the issuer's vesting process is completed ([B20 assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).

SPCXc, Coinbase's B20 tokenized SpaceX Class A shares per LlamaRisk, is treated as a live Equities Hub reserve in LlamaRisk's 23 Nov 2026 collateral-factor ARFC (current factor 55%). Aave Labs posted a Direct-to-AIP listing on 15 Oct 2026 and said AIP #537 voting would start on 27 Oct 2026; the exact execution date is not stated ([Direct-to-AIP, SPCXc](https://governance.aave.com/t/direct-to-aip-asset-listing-spcxc-to-the-aave-v4-equities-hub-on-base/25850); [ARFC, collateral-factor update](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482)). See [[platforms-venues/aave|Aave]].

November 2026 proposals, live by 23 Dec 2026: LlamaRisk on 18 Nov 2026 proposed adding NFLXc, ORCLc, PLTRc, AMDc, NOWc and MSTRc as collateral, and on 23 Nov 2026 proposed ANTc as well (see below) and a cut to six of the eight live collateral factors. On 23 Dec 2026 Aave's public V4 API listed 15 active Coinbase equity reserves on the Base spoke, all collateral-only: the original seven, SPCXc, and NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc and ANTc ([Aave V4 API](https://api.v4.aave.com/graphql)). The price oracles of those seven added reserves were created on 16 Dec 2026 at 11:33 AM ET, and no official Aave post reviewed on 23 Dec 2026 gives an execution date. The live collateral factors match the proposed cuts ([ARFC, expand](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441); [ARFC, collateral-factor update](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482)).

John D'Agostino, head of strategy at Coinbase Institutional, said the initial offering covers about seven stocks and is planned to grow to 2,000 (a stated plan, not a launched figure) ([TheStreet via Yahoo Finance](https://finance.yahoo.com/markets/crypto/articles/tokenized-stocks-turn-share-collateral-165759306.html), news, 27 Oct 2026).

## Who can buy Coinbase Tokenized Stocks?

Eligible non-US investors under Regulation S; the tokens are not offered to US persons. The ADGM issuer named in the per-ticker prospectuses is Coinbase Onchain SPV Ltd, operating under an [[concepts/glossary#fsra-adgm|FSRA]] Financial Services Permission in Abu Dhabi Global Market ([ADGM](https://www.adgm.com/media/announcements/coinbase-establishes-its-tokenization-hub-in-abu-dhabi-with-financial-services-permission-from-the-financial-services-regulatory-authority); [Coinbase](https://www.coinbase.com/tokenize)).

## How are Coinbase Tokenized Stocks backed and held?

Each [[concepts/glossary#b20|B20]] token on Base represents a 1:1 beneficial claim on an underlying US share held in a [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]] custody structure at Alpaca, a regulated broker and custodian ([Coinbase](https://www.coinbase.com/tokenize); [Base](https://www.base.org/stocks)).

## Can you redeem Coinbase Tokenized Stocks for the underlying shares?

Redemption rights are limited to Vested Holders under the per-ticker ADGM prospectuses, rather than all secondary-market holders. Cash dividends on the underlying shares are automatically reinvested through a token [[concepts/glossary#multiplier|multiplier]].

## Coinbase research view (Jan 2026)
Coinbase Institutional's research team wrote that tokenized public equities were still under \$1B, versus about \$28B for tokenized Treasuries and private credit ([Coinbase Institutional, Major Trends in Tokenization](https://www.coinbase.com/institutional/research-insights/research/market-intelligence/major-trends-in-tokenization), 10 Jan 2026). It flagged three risks:
- **Market depth:** order books for tokenized stocks remain thin; [[concepts/glossary#slippage|slippage]] and volatility can be significantly higher than in the underlying stock, especially post-market or under stress.
- **[[concepts/glossary#oracle|Oracle]] risk:** off-chain prices must be brought onchain; errors, lags or manipulation can break the equivalence between token and underlying collateral.
- **Regulatory fragmentation:** jurisdictions differ on who can own what and how secondary transfers work.

The note says that if freely transferable designs are permitted, tokenized stocks could serve as collateral in lending markets; otherwise, with thin books, extended hours don't yet offset lower depth and higher friction ([Coinbase Institutional](https://www.coinbase.com/institutional/research-insights/research/market-intelligence/major-trends-in-tokenization)).

## Coinbase's SEC comment letter (3 Nov 2026)
In its letter on the SEC's proposed transfer agent rules (File S7-2026-30), Coinbase argues that a third-party tokenizer does not become a transfer agent just by issuing tokens that reference a security; that holders should be identifiable by wallet address "without a mandatory name and physical mailing address"; and that a blockchain record can itself be the master securityholder file ([Coinbase letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf)). This is advocacy, not law; see [[topics/regulation|Regulation]].

## Onchain Rights standard (16 Nov 2026)
On 16 Nov 2026 Coinbase and [[infrastructure/broadridge|Broadridge]] published a jointly developed open technical standard for delivering shareholder communications to wallets holding tokenized shares, and said they also submitted it as an Ethereum Improvement Proposal (EIP) for review. Broadridge also launched a supporting data oracle for aggregate evidence of distribution ([Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html)). The standard's site says Coinbase and Broadridge are the first authors, that standards are released under CC0, and that Ethereum comes first, "which includes EVM-compatible networks and layer 2s like Base" ([Onchain Rights](https://www.onchainrights.org/)). The FAQ says the standard announces and describes events and does not take votes or move money; onchain voting is the next phase ([Onchain Rights](https://www.onchainrights.org/)). As of 16 Nov 2026 the EIP texts and the canonical JSON schema were not yet published on the project's site ([EIP References](https://www.onchainrights.org/docs/specs/eip-references); [JSON Schema](https://www.onchainrights.org/docs/specs/json-schema)). See [[topics/corporate-actions-and-dividends|corporate actions]].

## Anthropic (ANTc)
Coinbase Onchain SPV Ltd, an ADGM company incorporated 17 June 2026, published a prospectus dated 18 Nov 2026 for "Anthropic CB Certificates (Certificates over Shares)", ticker ANTc, representing beneficial interests in Anthropic Class A shares; the offer commences 19 Nov, after Anthropic begins trading ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-antc---18nov2026.pdf)). The PDF's file title reads "DRAFT 17NOV2026" and ADGM disclaims responsibility for its content.
- **Entities:** Onchain Marketplace Ltd is the tokenisation entity; Alpaca Securities LLC is custodian and broker.
- **Claim:** the certificates "do not constitute direct investments in the Underlying"; the Underlying Issuer "is not involved in the offer or sale of the Securities" and does not sponsor, endorse or promote them.
- **Who can buy:** the offer is to Authorised Participants only; everyone else buys onchain or in DeFi markets and is an Unvested Holder until meeting Vesting Conditions (including AML/KYC). Not offered to US persons.
- **Rights:** "Only Vested Holders may exercise any rights", including redemption and voting. Holders have no direct voting right; the issuer may "endeavour to vote" on Vested Holders' written instructions. Holders do not receive cash dividends directly.
- **Fees:** creation fee 0.01%, redemption fee 0.05%.
The prospectus text does not name the blockchain network. Anthropic's 424B4 does not mention tokenized shares ([Anthropic 424B4](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm)). See [[comparisons/implementations-by-model|Implementations by model]].

On 23 Nov 2026, 3:26 AM ET, LlamaRisk posted an addendum to an 18 Nov Aave ARFC proposing to list ANTc as collateral-only on the Equities Hub, at a 45% collateral factor, a 6.5% maximum liquidation bonus, 10% collateral risk, and a $5.00 million add cap. LlamaRisk says ANT had one session of its own history when that factor was set, and it lists further early share releases starting 15 Dec 2026. A lender reply the same day, at 2:38 PM ET, asked to delay or stage the listing until after those releases and first earnings. By 23 Dec 2026 ANTc was a live Equities Hub reserve on Base at a 45% collateral factor, per Aave's public V4 API ([ARFC, expand Coinbase tokenized equities](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441); [Aave V4 API](https://api.v4.aave.com/graphql)). See [[platforms-venues/aave|Aave]] and [[analyses/anthropic-ipo-tokenized-stock-use-case|the Anthropic use case]].


## Further Coinbase Onchain SPV certificates (prospectuses dated 1 Dec 2026)
The FSRA approved ten further prospectuses dated 1 Dec 2026 for Certificates over Shares issued by Coinbase Onchain SPV Ltd, the same ADGM company already named in the ANTc prospectus (company number 37941, LEI 9845007BEC1A2C555705, incorporated 17 June 2026). Each certificate represents a beneficial interest in a named US-listed share and "does not constitute a direct investment in the Underlying." Alpaca Securities LLC is custodian and broker. The issuer is a wholly owned subsidiary of Onchain Marketplace Holdings Limited; Onchain Marketplace Limited is the tokenisation entity and CSD. The issuer's website is [coinbase.com/tokenize](https://www.coinbase.com/tokenize). The ten texts are the same form except for the underlying company, share class, ticker, ISIN and listing venue, and each is valid until 30 Nov 2027 ([Arcutis prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)).

The ten, with ISINs taken from each prospectus. The ADGM approved-prospectuses list ticker is in parentheses; the prospectus texts use the underlying share's trading symbol.

- Arcutis CB Certificates (ARQTc) — common stock of Arcutis Biotherapeutics, Inc. (ARQT, Nasdaq), ISIN AE000A4AY2W4 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf))
- Praxis CB Certificates (PRAXc) — common stock of Praxis Precision Medicines, Inc. (PRAX, Nasdaq), ISIN AE000A4AY2P8 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-praxc---1dec2026.pdf))
- Axsome CB Certificates (AXSMc) — common stock of Axsome Therapeutics, Inc. (AXSM, Nasdaq), ISIN AE000A4AY2R4 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-axsmc---1dec2026.pdf))
- Corcept CB Certificates (CORTc) — common stock of Corcept Therapeutics Incorporated (CORT, Nasdaq), ISIN AE000A4AY2Q6 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-cortc---1dec2026.pdf))
- Phathom Pharmaceuticals CB Certificates (PHATc) — common stock of Phathom Pharmaceuticals, Inc. (PHAT, Nasdaq), ISIN AE000A4AY2V6 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-phatc---1dec2026.pdf))
- Ardelyx CB Certificates (ARDXc) — common stock of Ardelyx, Inc. (ARDX, Nasdaq), ISIN AE000A4AY2U8 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-ardxc---1dec2026.pdf))
- Ironwood CB Certificates (IRWDc) — Class A common stock of Ironwood Pharmaceuticals, Inc. (IRWD, Nasdaq), ISIN AE000A4AY2T0 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-irwdc---1dec2026.pdf))
- Mirum CB Certificates (MIRMc) — common stock of Mirum Pharmaceuticals, Inc. (MIRM, Nasdaq), ISIN AE000A4AY2Y0 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-mirmc---1dec2026.pdf))
- Veradermics CB Certificates (MANEc) — common stock of Veradermics, Incorporated (MANE, NYSE), ISIN AE000A4AY2X2 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-manec---1dec2026.pdf))
- Collegium CB Certificates (COLLc) — common stock of Collegium Pharmaceutical, Inc. (COLL, Nasdaq), ISIN AE000A4AY2S2 ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-collc---1dec2026.pdf))

The offer is made in the ADGM to Authorised Participants only; no offer is made outside the ADGM. The certificates are not admitted to trading on any stock exchange, multilateral trading facility, organised trading facility or other centralised venue. Persons other than Authorised Participants may only acquire them on blockchain networks or in DeFi markets and hold them as Unvested Holders until they meet the vesting conditions. Only Vested Holders may redeem for the underlying. The securities have not been registered under the US Securities Act and may not be offered to US Persons (Regulation S).

These prospectuses do not name Base, B20 or any other specific blockchain. Like the ANTc prospectus, they refer only to a "Blockchain Network," and they do not say how these certificates relate to the B20 tokens already described on this page, beyond being issued by the same SPV and listed on the same issuer website. The ADGM list also shows other Coinbase Onchain SPV Ltd prospectuses dated 10–30 Nov 2026 that were not ingested here.

## 11 BlackRock iShares ETF tokens and volume milestones (16 Dec 2026)

On 16 Dec 2026 Coinbase expanded Coinbase Tokenized Stocks on Base with Coinbase-issued tokens referencing **11 BlackRock iShares ETFs** (covering international equities, US Treasuries, sector strategies, and commodities) ([Coinbase blog](https://www.coinbase.com/blog/the-next-phase-of-growth-for-coinbase-tokenized-stocks-on-base)).

- **Structure:** Issued by Coinbase Onchain SPV, Ltd (eligible non-US jurisdictions only) and backed 1:1 by underlying ETF shares held in trust with a regulated custodian. Coinbase explicitly states that "these tokens are separate products and not shares of the underlying iShares ETFs." Once minted, they trade 24/7 permissionlessly in Base DeFi (e.g., Aerodrome, 0x, LiFi, KyberSwap) with self-custody.
- **Company-reported figures (as of 16 Dec 2026, since August 2026 launch):** More than 200 liquid stocks live on Base, over \$11 billion in cumulative Base DEX trading volume, and over \$1 billion in weekly volume (all figures self-reported by Coinbase; see [[comparisons/reported-trading-volume-by-venue|Reported trading volume by venue]]).

## Buyer checklist facts (checked 9 Dec 2026)

- **Redemption fees.** The Arcutis (ARQTC) prospectus of 1 Dec 2026 sets a creation fee of 0.01% and a redemption fee of 0.05% of the redemption amount ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)). Minimum redemption sizes were not found in it.
- **Voting.** Holders do not vote directly; the issuer may endeavour to vote on timely instructions from Vested Holders only ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)).
- **Who can redeem.** Buyers on the secondary market are Unvested Holders until they meet the Vesting Conditions, which include AML and KYC checks ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)).
- **Proof of reserves.** The prospectus describes intraday reconciliation of the blockchain against the legal register by the central securities depository, and names Deloitte & Touche (M.E.) LLP as auditor, but it references no reserve attestation ([prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)). An Aave governance-forum assessment says no reserve attestation or systems-assurance report existed yet, citing Coinbase's due-diligence answers; that is a secondary source ([Aave governance forum](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).
- **Trading hours.** Token trading hours are not stated in the prospectus.

## What this means for holders
- A B20 stock token is a beneficial claim on a share held in [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]] custody, not a share on the company's register ([Coinbase](https://www.coinbase.com/tokenize); [Base](https://www.base.org/stocks)).
- Offered outside the US only; dividends are reinvested through a [[concepts/glossary#multiplier|multiplier]] ([Base](https://www.base.org/stocks)).
- [[concepts/glossary#redeem|Redemption]] terms are set in the issuer documents; check them before relying on redemption ([Base docs](https://docs.base.org/sdks/tokenized-stocks/overview)).
- The ten 1 Dec 2026 Coinbase Onchain SPV Ltd certificates are offered only in the ADGM to Authorised Participants, are not admitted to a trading venue, and may be redeemed for the underlying only by Vested Holders; their prospectuses do not name Base or B20 ([Arcutis prospectus](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf)).
- Some of these tokens can be posted as collateral to borrow USDC on [[platforms-venues/aave|Aave]]'s Equities Hub, for eligible non-U.S. users; a liquidator may hold seized tokens as an unvested holder ([Aave](https://www.aave.com/blog/coinbase-tokenized-stocks); [B20 assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://www.coinbase.com/tokenize>
- <https://www.base.org/stocks>
- <https://www.adgm.com/media/announcements/coinbase-establishes-its-tokenization-hub-in-abu-dhabi-with-financial-services-permission-from-the-financial-services-regulatory-authority>
- <https://docs.base.org/sdks/tokenized-stocks/overview>
- <https://blog.base.org/tokenized-stocks>
- <https://www.coindesk.com/business/2026/08/24/coinbase-debuts-tokenized-stocks-on-base-network-joining-race-to-bring-equities-on-blockchain>
- <https://www.coinbase.com/institutional/research-insights/research/market-intelligence/major-trends-in-tokenization>
- <https://finance.yahoo.com/markets/crypto/articles/tokenized-stocks-turn-share-collateral-165759306.html>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf>
- <https://docs.base.org/specifications/b20/reference/interfaces/ib20/update-policy>
- <https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html>
- <https://www.onchainrights.org/>
- <https://www.onchainrights.org/docs>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-antc---18nov2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-arqtc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-praxc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-axsmc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-cortc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-phatc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-ardxc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-irwdc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-mirmc---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-manec---1dec2026.pdf>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/coinbase-onchain-spv-ltd---prospectus-collc---1dec2026.pdf>
- <https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427>
- <https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690>
- <https://governance.aave.com/t/direct-to-aip-asset-listing-spcxc-to-the-aave-v4-equities-hub-on-base/25850>
- <https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943>
- <https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441>
- <https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482>
- <https://governance.aave.com/t/aave-labs-180-day-report/26342>
- <https://www.aave.com/blog/coinbase-tokenized-stocks>
- <https://www.coinbase.com/blog/the-next-phase-of-growth-for-coinbase-tokenized-stocks-on-base>

*Last checked 2026-12-09. Headline fields only; `unknown` means not yet verified from a source.*
