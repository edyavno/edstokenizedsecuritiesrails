---
name: Ondo Stocks (Ondo Global Markets)
jurisdiction: British Virgin Islands
product_name: Ondo Stocks (tokenized US stocks and ETFs)
structure: Structured notes giving economic exposure; no shareholder voting/information rights
chains:
- Ethereum
- BNB Chain
- Solana
- (select tokens transferable to HyperEVM and Robinhood Chain via bridge)
who_can_buy: Excludes US persons and other prohibited jurisdictions (including Canada and the sanctioned jurisdictions listed in Ondo docs); Brazil, the EEA, Hong Kong, Malaysia, Singapore, Switzerland (entities only) and the UK require professional or qualified status
num_assets: 452 tokenized stocks and ETFs (Ondo registry, 2026-11-10); 7 Intelligent Portfolios are a separate product
structure_short: Structured notes
who_can_buy_short: Non-US; some professional-only
last_checked: '2026-12-25'
title: Ondo Stocks (Ondo Global Markets)
tags:
- issuers
type: issuer
chain:
- Ethereum
- BNB Chain
- Solana
- (select tokens transferable to HyperEVM and Robinhood Chain via bridge)
status: unknown
last_updated: '2026-12-25'
description: Ondo Stocks are tokenized US stocks and ETFs issued as BVI structured notes for eligible non-US investors.
---

Ondo Stocks (formerly Ondo Global Markets) are tokenized US stocks and ETFs issued as BVI structured notes for eligible non-US investors. They are not offered to US persons; each token tracks a stock or ETF held through US custodial broker-dealers, and you hold a note, not the share.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** British Virgin Islands  
> **Chain:** Ethereum, BNB Chain, Solana, (select tokens transferable to HyperEVM and Robinhood Chain via bridge)  
> **Status:** unknown  
> **Last updated:** 2026-12-25  

| Field | Value |
|---|---|
| name | Ondo Stocks (Ondo Global Markets) |
| jurisdiction | British Virgin Islands |
| product_name | Ondo Stocks (tokenized US stocks and ETFs) |
| structure | Structured notes giving economic exposure; no shareholder voting/information rights |
| chains | Ethereum, BNB Chain, Solana, (select tokens transferable to HyperEVM and Robinhood Chain via bridge) |
| who_can_buy | Excludes US persons and other prohibited jurisdictions (including Canada and the sanctioned jurisdictions listed in Ondo docs); Brazil, the EEA, Hong Kong, Malaysia, Singapore, Switzerland (entities only) and the UK require professional or qualified status |
| num_assets | 452 tokenized stocks and ETFs (Ondo registry, 2026-11-10); 7 Intelligent Portfolios are a separate product |

- **Issuer:** Ondo Global Markets (BVI) Limited, a [[concepts/glossary#bankruptcy-remote|bankruptcy-remote]] BVI [[concepts/glossary#spv|SPV]], 90.01% owned by Flux Finance Inc. (a wholly owned subsidiary of the Ondo Foundation) and 9.99% by Ondo Finance Inc. Ondo Finance is the technology and service provider, not the issuer ([legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory); [trust and transparency](https://docs.ondo.finance/ondo-stocks/trust-and-transparency)).
- **Backing:** 1:1 plus a buffer by the corresponding US stocks or ETFs (and cash in transit) held through US custodial [[concepts/glossary#broker-dealer|broker-dealers]]; Ankura Trust Company is security agent and daily verification agent.
- **Law and offer:** holder rights are governed by Swiss law under the issuer's Sales Terms; offered under Regulation S, not to US persons or into the United States except under a registration or valid exemption (legal notice above).
- **Not the stock:** Ondo says the tokens are not themselves stocks, ETFs or ADRs and give no right to receive the underlying assets. An EEA/EU base prospectus approved by the Financial Market Authority Liechtenstein (FMA) is published on each token page at [app.ondo.finance](https://app.ondo.finance) ([Ondo Stocks](https://ondo.finance/ondo-stocks)).

## When did Ondo Global Markets launch, and how big is it?
Launched September 2025 (now branded Ondo Stocks), per Ondo ([Ondo PR Newswire](https://www.prnewswire.com/news-releases/ondo-stocks-surpasses-1-billion-in-value-as-ecosystem-surges-302852154.html)). On 27 Oct 2026 Ondo claimed \$1.3B in total value locked and more than 450,000 cumulative holders (issuer claim) ([Ondo blog](https://ondo.finance/blog/ondo-stocks-live-on-robinhood-chain-and-uniswap)). More figures are under "What figures are published" below.

## How does minting and redemption work?
| Route | Who | How | Pays out |
|---|---|---|---|
| Direct [[concepts/glossary#mint|mint]] / [[concepts/glossary#redeem|redeem]] on the Ondo Stocks platform | Eligible investors with [[concepts/glossary#kyc|KYC]]/KYB | Signed quotes (IGMTokenManager); buy with USDon (Ondo's 1:1 dollar stablecoin) or USDC swapped 1:1 atomically when the swapper has liquidity; \$1 minimum; minting instant and atomic | Redemption to USDon always instant; to USDC instant if the swapper has enough USDC; no bank-wire redemption. Stablecoin, not the share ([investing and redeeming](https://docs.ondo.finance/ondo-stocks/investing-and-redeeming); [API overview](https://docs.ondo.finance/api-reference/overview)) |
| Ondo Prime (2 Dec 2026) | Eligible investors | The primary-market interface (below) | Settles onchain in stablecoin to the connected wallet |
| Institutional in-kind via Alpaca's Instant Tokenization Network (ITN), announced 12 Nov 2026 | Approved institutions | Transfer existing shares from an Alpaca account; receive Ondo Stocks | Redemption returns shares, not cash ([Ondo](https://ondo.finance/blog/ondo-stocks-as-collateral-on-spout)) |

- **Fees:** Ondo says no mint or burn fees on the direct path. The quoted price is what the investor pays or receives and may differ slightly from Ondo's price in the underlying; any difference and fees are kept by Ondo. Investors pay their own gas; secondary venues may charge their own fees ([fees and taxes](https://docs.ondo.finance/ondo-stocks/fees-and-taxes); [overview](https://docs.ondo.finance/ondo-stocks/overview)).
- **ITN issuer value:** "ondo" is one of the issuer values in Alpaca's ITN mint API ([Alpaca mint API](https://docs.alpaca.markets/us/reference/posttokenizationmintbroker); [[build/trading-reference-architecture#primary-market-mint-and-redeem-broker-custodied-model|mint and redeem, step by step]]). That shows Ondo is set up as an ITN issuer, not which broker holds its backing assets.
- **Spout Finance (planned, not live):** per Ondo, Spout will accept Ondo Stocks on Solana as collateral when it launches there: USDC loans up to 50% LTV, no interest charged by Spout, funded by premiums from weekly covered calls sold on the underlying after an in-kind redemption into Spout's Alpaca brokerage account. If the calls are exercised, borrowers can end up with fewer tokens while the loan balance stays the same. Brokerage holdings and onchain records are to be reconciled before each options cycle.

## What is Ondo Prime, and can individuals mint directly? (2 Dec 2026)
On 2 Dec 2026 Ondo announced Ondo Prime, which it describes as transforming "the existing mint/redeem experience into an institutional-grade platform." Eligible investors "can connect a wallet, complete onboarding, and mint or redeem tokens backed by real US stocks and ETFs"; "all eligible investors can now mint Ondo Stocks and Ondo Intelligent Portfolios directly through the primary market or access them permissionlessly on secondary markets," and the platform also supports Ondo Private Markets ([Ondo](https://ondo.finance/blog/introducing-ondo-prime)).
- **What it is:** the primary-market interface, not a change to who may subscribe. A confirmed mint settles onchain in stablecoin with the token delivered to the wallet; "all tokens are backed by the underlying shares, which are held with one or more U.S.-registered custodial broker-dealers." A confirmed redemption returns the tokens to the issuer and settles proceeds to the connected wallet.
- **What it isn't:** Ondo's line that Prime "opens onchain issuance to individuals" does not mean every individual can mint. Eligibility is unchanged on a 3 Dec 2026 recheck (next section). Onboarding stays "open to institutional participants and retail users/individuals in supported jurisdictions," with KYC or KYB ([onboarding](https://docs.ondo.finance/ondo-stocks/onboarding-and-kyc)).

## Who can buy Ondo Stocks?
Eligible non-US investors in supported jurisdictions; in several markets only professional or qualified buyers. See also [[topics/who-can-buy|Who can buy]] ([eligibility](https://docs.ondo.finance/ondo-stocks/eligibility); [legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)).

| Group | Rule |
|---|---|
| Prohibited | The United States ("or any of its states, possessions, territories or federal districts"), Canada, and sanctioned or restricted jurisdictions including Afghanistan, Belarus, Cuba, Iran, Libya, Myanmar, North Korea, Russia, Somalia, South Sudan, Sudan, Syria and specified regions of Ukraine; anyone located, residing or (entities) organized or based there |
| US persons | "U.S. persons" within the meaning of Rule 902 of Regulation S, anyone acting for their account or benefit, and "persons who place buy orders from within the United States" are "also prohibited from subscribing for, acquiring or redeeming Ondo Stocks" |
| Professional or qualified test | Brazil, EEA member states, Hong Kong, Malaysia, Singapore, Switzerland and the United Kingdom (residents, and in certain cases citizens, and entities, must meet a professional, qualified, accredited or equivalent test). Switzerland is entities only; Ondo says the tokens "are not available to Individuals in this jurisdiction" |
| Everyone | [[concepts/glossary#kyc|KYC]] or KYB for direct mint and redeem; onboarding page rechecked 10 Nov 2026 |

## Which chains are Ondo Stocks on?
- **Chains:** [[concepts/glossary#ethereum|Ethereum]], BNB Chain and [[concepts/glossary#solana|Solana]] ([overview](https://docs.ondo.finance/ondo-stocks/overview)). The API overview says [[concepts/glossary#erc-20|ERC-20]] on EVM chains and SPL [[concepts/glossary#token-2022|Token-2022]] on Solana (retrieved 12 Nov 2026); the Ondo Stocks overview and technical docs do not name the standard ([API overview](https://docs.ondo.finance/api-reference/overview)).
- **Bridge:** select tokens also transfer to HyperEVM and [[issuers/robinhood-stock-tokens|Robinhood Chain]]; minting and redemption stay on Ethereum and BNB Chain for the Robinhood route ([transferability](https://docs.ondo.finance/ondo-stocks/transferability); [Ondo blog, 27 Oct 2026](https://ondo.finance/blog/ondo-stocks-live-on-robinhood-chain-and-uniswap)). On 10 Nov 2026 Ondo said the Fidelity Center for Applied Technology (FCAT) is a required verifier for Ondo Bridge transfers, with FCAT's LayerZero DVN alongside a quorum: 35 Ondo Stocks to HyperEVM and all 450+ on other supported chains, in Ondo's wording. Cross-chain transfers are for eligible investors outside the United States ([Ondo blog, 10 Nov 2026](https://ondo.finance/blog/ondo-bridge-adds-fcat-as-required-verifier)).
- **Catalog:** as of 10 Nov 2026 the registry lists 452 tokenized stocks and ETFs plus 7 Ondo Intelligent Portfolios as a separate line ([token registry](https://docs.ondo.finance/partner-docs/tokens)). Older docs pages say "100+" (stale) and a "450+" headline came from Zerion, a secondary source; the registry supersedes both. Ondo tokenizes securities that trade on the NYSE and Nasdaq ([available assets](https://docs.ondo.finance/ondo-stocks/available-assets)).

## How are dividends and fees handled?
Dividends are reinvested, not paid out. Ondo Stocks are total-return trackers: dividends and similar income are reinvested in the underlying, net of withholding tax, so one token does not necessarily represent one share and the token price can diverge from the share price ([token and quote pricing](https://docs.ondo.finance/ondo-stocks/token-and-quote-pricing); [corporate actions](https://docs.ondo.finance/ondo-stocks/corporate-actions)).
- Standard withholding on US dividends to the BVI issuer: 30% ([fees and taxes](https://docs.ondo.finance/ondo-stocks/fees-and-taxes)).
- On Solana and BNB Chain some wallets show a display [[concepts/glossary#multiplier|multiplier]]; it changes the display only, not the onchain balance.
- Trading may pause around ex-dividend dates and other corporate actions; status at [status.ondo.finance](https://status.ondo.finance). No shareholder voting or information rights ([legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). See [[topics/corporate-actions-and-dividends|corporate actions and dividends]].

## When can Ondo Stocks be traded?
- **Sessions:** generally 8:05 pm ET Sunday to 7:59 pm ET Friday when US markets are open: pre-market, core, post-market and overnight (the overnight session relies on the Blue Ocean ATS).
- **Off-Hours session:** weekends, market holidays and early-close days on Ethereum, BNB Chain and Solana. At a 16 Nov 2026 snapshot, 32 assets were enabled (including AAPLon, NVDAon, TSLAon, SPYon, QQQon, IBITon and SPCXon); buys and sells are still quoted, minted and redeemed instantly, each asset has its own dynamic limit, quotes can be declined at the limit, and spreads may be wider. Current status: [status.ondo.finance/market](https://status.ondo.finance/market) ([Ondo Off-Hours](https://docs.ondo.finance/ondo-stocks/off-hours-trading)).
- **Halts:** outside regular hours and on NYSE holidays (except Off-Hours assets), at risk thresholds, for maintenance, and per asset during corporate actions ([market hours](https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability)).
- **Demand:** Ondo said its tokens traded "about 10x its usual volume after the closing bell" on US election night, 4 Nov 2026 (company-reported, [Ondo on X](https://x.com/Ondo/status/2118090005071396987)).
- **RFQ:** Ondo quotes are reachable through Jito Labs' JTX terminal ([SolanaFloor](https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks), Jito-affiliated outlet); see [[comparisons/trading-venue-architectures|Trading venue architectures]].
- **7 Oct 2026, Assetera:** the Austrian MiFID II firm listed 100+ Ondo tokenized stocks and ETFs for eligible investors in 30 EEA countries, widening to 450+ through Q4 2026 ([Assetera](https://www.assetera.com/media/assetera-x-ondo)). Ondo's legal notice also says certain Ondo Stocks are admitted to trading on Nest Exchange, a Binance-operated multilateral trading facility in Abu Dhabi Global Market ([Ondo Stocks](https://ondo.finance/ondo-stocks)).
- **27 Oct 2026, Robinhood Chain:** 15 Ondo Stocks added via the Ondo Bridge; 11 of them, including NVDAon, SPYon, TSLAon and QQQon, sit in Uniswap v4 StablePair pools against the matching Robinhood Stock Token, with dynamic LP fees when the pair drifts from its expected rate. Ondo pitches it as a weekend supply and exit route while Robinhood's mint and redeem window is closed.

## How do Ondo Stocks compare with other tokenized-stock products?
| Product | Legal wrapper | Who can buy |
|---|---|---|
| Ondo Stocks | BVI structured note; economic exposure, not title to the share ([[concepts/legal-taxonomy|legal taxonomy]]; [[comparisons/implementations-by-model|implementations by model]]) | Non-US; excludes US persons |
| [[issuers/xstocks-backed|xStocks]] | Jersey tracker certificates | Excludes US persons |
| [[issuers/robinhood-stock-tokens|Robinhood Stock Tokens]] | Jersey debt securities | Excludes US persons |
| [[issuers/dinari|Dinari dShares]] | Broker-dealer mirror records | Has a US path |

Catalog size: as of 10 Nov 2026 Ondo's registry lists 452 tokenized stocks and ETFs, more than the 131 assets on Kraken's xStocks FAQ as of 25 Oct 2026; different dates, not a live league table ([Ondo registry](https://docs.ondo.finance/partner-docs/tokens)).

## What figures are published on size and trading?
Dated, attributed volume figures for Ondo and other venues are in [[comparisons/reported-trading-volume-by-venue|Reported trading volume by venue]]; they are not like-for-like. Dated figures also here:
- **11 May 2026:** an earlier \$18B cumulative total at the \$1B TVL mark ([Ondo](https://ondo.finance/blog/ondo-tokenized-stocks-surpass-one-billion-tvl)); not the same as the August CEX subset.
- **14 Aug 2026:** \$27B cumulative trading volume since September 2025 launch, across CEXs, DEXs and primary mint/redeem, of which \$18B was CEX (company-reported, [Ondo PR Newswire](https://www.prnewswire.com/news-releases/ondo-stocks-surpasses-1-billion-in-value-as-ecosystem-surges-302852154.html)).
- **October 2026, IMF:** tokenized stocks about \$2.3B in July 2026, more than 70% from Ondo and xStocks; over half of trading happened when US markets were closed ([IMF GFSR Oct 2026, ch. 3](https://www.imf.org/-/media/files/publications/gfsr/2026/october/english/ch3.pdf); also on the [[overview|overview]]).
- **31 Oct 2026, Bitquery:** \$3.2B of tokenized stocks from six large issuers held outside issuer wallets; excluding exchange wallets, Ondo first at \$848M. A third-party onchain estimate ([Bitquery](https://bitquery.io/investigations/tokenized-stocks-market-size); [[topics/who-can-buy|Who can buy]]).

## Anthropic IPO (legal model)
- **6 Nov 2026:** Ondo said Anthropic exposure would launch on IPO day ([Ondo on X](https://x.com/Ondo/status/2118725675204919420)).
- **18 Nov 2026:** release announced ANTon, "a token providing exposure to Anthropic stock", for "eligible investors outside the U.S.", from \$1, zero mint fees, lowered redemption fees (network fees apply), minting and redemption 24/7 ([Ondo release](https://www.prnewswire.co.uk/news-releases/ondo-stocks-to-launch-anton-with-247-mint-and-redeem-live-on-ipo-day-302943767.html)).
- **Legal model:** an Ondo Global Markets (BVI) Limited token, not an Anthropic share. Ondo says it "is not a participant in Anthropic's initial public offering" and ANTon "is not issued, sponsored, or endorsed by Anthropic."
- **19 Nov 2026:** Anthropic's final prospectus (Form 424B4) lists the shares for Nasdaq as "ANT" and does not mention tokenized shares ([424B4](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm)). Anthropic's Help Center warns that third parties selling Anthropic shares through "tokenized securities" are "likely offering an investment that may have no value due to our transfer restrictions"; it covers private-stock transfers and does not mention Ondo or the IPO ([Claude Help Center](https://support.claude.com/en/articles/13704655-unauthorized-anthropic-stock-sales-and-investment-scams)). See [[comparisons/implementations-by-model|Implementations by model]].

## What this means for holders
- You hold a structured note from a BVI SPV, described as bankruptcy-remote and overcollateralized by assets at US broker-dealers ([Ondo docs](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)).
- Direct redemption pays USDon or USDC, not the share (institutional in-kind via Alpaca's ITN returns shares); no voting or information rights.
- Not offered to US persons; some jurisdictions require professional or qualified status; KYC applies. Ondo Prime does not change those limits ([[#what-is-ondo-prime-and-can-individuals-mint-directly-2-dec-2026|What is Ondo Prime, and can individuals mint directly?]]).
- Dividends are reinvested net of withholding tax, so one token may not equal one share.

*Reference information only, not investment advice.*

## Cboe memorandum of understanding (9 Dec 2026)
Cboe Global Markets and Ondo Finance announced an MOU to explore joint initiatives in tokenized markets. Exploratory, not a launch: no products, securities, chains, fees or dates, and anything resulting is subject to definitive agreements, regulatory approvals and Cboe's admission standards. Four areas ([Cboe](https://ir.cboe.com/news/news-details/2026/Cboe-and-Ondo-Finance-to-Explore-Expanding-Global-Access-to-Tokenized-Securities/default.aspx)):
- tokenized Cboe-listed ETFs and equities on the Ondo platform for eligible investors outside the US, with ETF issuers;
- an onshore US venue for tokenized equities "within the current U.S. regulatory framework";
- Cboe market data and indices in tokenized and index-linked products, under separate licensing;
- how Cboe's derivatives could support risk management in tokenized markets.

The release does not say any such token has been issued.

## DTCC ecosystem
Ondo is named among the collaborators and partners in DTCC's Tokenization Service ecosystem at its 28 Oct 2026 launch ([[infrastructure/dtcc-tokenization-pilot|DTCC]]; [DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).

## Governance ruling and USDY on Solana (Dec 2026)
- **Governance.** The Block, citing The Wall Street Journal, reported on 20 Dec 2026 that a Delaware court ruled that Kathleen Allman, mother of late founder Nathan Allman, validly appointed herself CEO and formed the board, while Ian De Bode remains acting CEO under a September status quo order ([The Block](https://www.theblock.co/news/ecosystems/2026-12-20-late-ondo-founders-mother-wins-delaware-ruling-in-fight-for-control-of-tokenization-firm-wsj-456249)). In a letter posted by Ondo on 21 Dec 2026 (ET), Allman, as Acting Chair of the Board, said the court's status quo order "remains in place for now", that the executive team continues to run the company day to day, and that she intends to ask the Board to search for and appoint a new CEO ([Ondo on X](https://x.com/Ondo/status/2135165430436147279)).
- **USDY on Solana (21 Dec 2026).** Ondo said instant minting and redemption for USDY is live on Solana for eligible investors outside the U.S., subject to applicable limits ([Ondo on X](https://x.com/Ondo/status/2135022434273378789)).

## Asset Management One: exploring Japanese ETFs (23 Dec 2026)
On 23 Dec 2026 Ondo said Asset Management One, owned by the Mizuho Financial Group and the Daiichi Life Group, with about $500 billion in assets under management as of March 2026, is partnering with Ondo to explore tokenizing its ETFs and other investment products for eligible investors outside the U.S. Ondo said the partnership aims to open a path for tokenized exposure to Japanese ETFs on a public blockchain. Asset Management One offers more than 500 funds. This is exploratory: the post does not announce a live product, a launch timeline, or a legal wrapper ([Ondo](https://ondo.finance/blog/ondo-finance-and-asset-management-one)).

## Sources
Public originals for the facts on this page.

- <https://docs.ondo.finance/ondo-stocks/legal-and-regulatory>
- <https://docs.ondo.finance/ondo-stocks/eligibility>
- <https://docs.ondo.finance/ondo-stocks/investing-and-redeeming>
- <https://docs.ondo.finance/ondo-stocks/trust-and-transparency>
- <https://docs.ondo.finance/ondo-stocks/overview>
- <https://docs.ondo.finance/ondo-stocks/fees-and-taxes>
- <https://docs.ondo.finance/ondo-stocks/onboarding-and-kyc>
- <https://docs.ondo.finance/partner-docs/tokens>
- <https://docs.ondo.finance/ondo-stocks/corporate-actions>
- <https://docs.ondo.finance/ondo-stocks/transferability>
- <https://docs.ondo.finance/ondo-stocks/token-and-quote-pricing>
- <https://docs.ondo.finance/ondo-stocks/available-assets>
- <https://ondo.finance/ondo-stocks>
- <https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability>
- <https://docs.ondo.finance/api-reference/overview>
- <https://ondo.finance/blog/ondo-stocks-live-on-robinhood-chain-and-uniswap>
- <https://docs.alpaca.markets/us/reference/posttokenizationmintbroker>
- <https://www.assetera.com/media/assetera-x-ondo>
- <https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live>
- <https://www.imf.org/-/media/files/publications/gfsr/2026/october/english/ch3.pdf>
- <https://bitquery.io/investigations/tokenized-stocks-market-size>
- <https://ondo.finance/blog/ondo-bridge-adds-fcat-as-required-verifier>
- <https://www.prnewswire.com/news-releases/ondo-stocks-surpasses-1-billion-in-value-as-ecosystem-surges-302852154.html>
- <https://ondo.finance/blog/ondo-tokenized-stocks-surpass-one-billion-tvl>
- <https://ondo.finance/blog/ondo-stocks-as-collateral-on-spout>
- <https://docs.ondo.finance/ondo-stocks/off-hours-trading>
- <https://ondo.finance/blog/introducing-ondo-prime>
- <https://www.prnewswire.co.uk/news-releases/ondo-stocks-to-launch-anton-with-247-mint-and-redeem-live-on-ipo-day-302943767.html>
- <https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm>
- <https://support.claude.com/en/articles/13704655-unauthorized-anthropic-stock-sales-and-investment-scams>
- <https://ir.cboe.com/news/news-details/2026/Cboe-and-Ondo-Finance-to-Explore-Expanding-Global-Access-to-Tokenized-Securities/default.aspx>
- <https://www.theblock.co/news/ecosystems/2026-12-20-late-ondo-founders-mother-wins-delaware-ruling-in-fight-for-control-of-tokenization-firm-wsj-456249>
- <https://ondo.finance/blog/ondo-finance-and-asset-management-one>

*Last checked 2026-12-25. Headline fields only; `unknown` means not yet verified from a source.*
