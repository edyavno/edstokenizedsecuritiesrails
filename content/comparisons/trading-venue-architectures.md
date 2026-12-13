---
title: Trading venue architectures compared
type: comparison
description: 'How tokenized-stock venues are built, side by side: legal form of what trades, custody, matching design, settlement asset, chains, hours, KYC/allowlists, corporate actions and oracle, for 18 venues and platforms.'
tags:
- comparisons
- build
last_checked: '2026-12-11'
sources:
- https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats
- https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/
- https://group.boerse-stuttgart.com/en/seturion/
- https://www.prometheum.com/trading
- https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals
- https://docs.ostium.com/protocol/how-ostium-works
- https://github.com/SwarmMarkets/open-dotc
- https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks
- https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html
- https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche
- https://learn.backpack.exchange/articles/what-is-backpack-securities
- https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.05.pdf
- https://www.okx.com/en-us/learn/okxice-tsv-launch
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf
- https://www.formationsecurities.com/notice.pdf
- https://www.payward.com/press-release/xstocks-uk-eu-equities
- https://optimism.io/blog/xstocks-native-op-mainnet-ether-fi-launch
- https://www.payward.com/press-release/xstocks-dax-40
- https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf
- https://www.broadridge.com/press-release/2026/broadridge-to-enable-institutional-trading-of-dtcc-tokenized-securities
- https://www.globenewswire.com/news-release/2026/11/20/3407521/0/en/fairmint-announces-plans-for-fairmint-tsv-a-venue-connecting-amms-to-issuer-sponsored-tokenized-shares-with-tradecraft-as-first-amm.html
- https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption
- https://x.com/Backpack/status/2125212578670637316
- https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement
- https://www.fairmint.com/tokenized-securities-venue/notice/
- https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf
- https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf
- https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/
- https://www.nasdaq.com/press-release/nasdaq-deepens-relationship-payward-advance-tokenized-equities-and-always
- https://x.com/NYSE/status/2119812983224213903
- https://ir.theice.com/press/news-details/2026/New-York-Stock-Exchange-and-Securitize-Agree-to-Memorandum-of-Understanding-to-Support-Tokenized-Securities/default.aspx
- https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx
- https://ir.cboe.com/news/news-details/2026/Cboe-and-Ondo-Finance-to-Explore-Expanding-Global-Access-to-Tokenized-Securities/default.aspx
- https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10
- https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats
- https://www.payward.com/press-release/building-always-on-capital-markets-nasdaq-partnership
- https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926
---

*In plain English: the same tokenized stock can trade in very different ways. This table shows, venue by venue, what you actually hold, who holds the share, how orders meet and what pays for them.*

Details and sources are on each linked page; the design patterns are explained with diagrams in [[build/trading-reference-architecture#how-venues-match-and-settle|How venues match and settle]]. `unknown` means no source checked yet. For the legal models behind each row, see [[comparisons/implementations-by-model|Implementations by model]].

## Matching designs at a glance
| Design | Examples | Where orders meet | Settlement |
|---|---|---|---|
| Onchain order book | [[platforms-venues/21x\|21X]] | Smart-contract order book | Same transaction, against a stablecoin |
| Offchain match, onchain settle | [[platforms-venues/seturion\|Seturion]], [[issuers/dinari\|Dinari]] | Venue or broker systems | Onchain settlement layer |
| Permissioned AMM pool | [[platforms-venues/okxice-tsv\|OKXICE TSV]], [[platforms-venues/tsv-llc\|TSV LLC]], [[platforms-venues/formation-securities\|Formation Securities]], [[infrastructure/fairmint\|Fairmint TSV]] (notice filed 23 Nov 2026, not live) | Pool of allowlisted liquidity | Atomic swap in the pool |
| Issuer RFQ | JTX routing to [[issuers/ondo-global-markets\|Ondo]], [[issuers/backpack\|Backpack]], [[issuers/xstocks-backed\|xStocks]] | Quote from the issuer or its market maker | Onchain swap at the quoted price |
| Venue RFQ with competing makers | [[issuers/backpack\|Backpack]] (24 Nov 2026) | Outside makers compete with the executing broker on the venue's own stock order flow | Immediate settlement for public-API makers who already hold inventory; deferred settlement for the broker ([Backpack docs](https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement)) |
| P2P escrow (OTC) | Swarm open dOTC | Maker offer, taker fill | Escrow contract releases both legs |
| Perps engine | [[platforms-venues/hyperliquid-equity-perps\|HIP-3, Ostium]] | Perp order book or oracle-priced pool | Stablecoin margin, no shares |
| Exchange, same book | [[platforms-venues/nasdaq-tokenized-securities\|Nasdaq]] | Existing exchange order book | DTC settlement |
| Broker-dealer ATS | [[platforms-venues/prometheum\|Prometheum]], [[issuers/securitize\|Securitize]] | Broker or ATS systems | Broker-dealer books and custody |
| Institutional RFQ plus prime broker (announced) | Talos, Marex and [[infrastructure/broadridge\|Broadridge]] DLX on [[infrastructure/dtcc-tokenization-pilot\|DTC]] tokenized Treasuries | Talos RFQ network | Atomic onchain settlement through the DLX orchestrator, synced to books and records ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-to-enable-institutional-trading-of-dtcc-tokenized-securities)) |

Securitize's 12 Nov 2026 comment letter on the [[concepts/innovation-exemption|Innovation Exemption]] asks the SEC to explicitly permit PropAMMs: AMMs that reprice onchain liquidity from an offchain model, with every swap still settling onchain, as described in Jump Crypto research the letter cites. Securitize says they are arguably already within the order's scope but should be unambiguously allowed, because they can keep TSV prices closer to the underlying stock ([Securitize](https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf)). That is a comment-letter ask, not a change to the order. The Securitize Stocks row below already records a PropAMM on Solana with Jump as market maker.

## Full table
| Venue / platform | Legal form of what trades | Custody | Matching | Settlement asset | Chains | Hours | KYC / allowlist | Corporate actions | Oracle |
|---|---|---|---|---|---|---|---|---|---|
| [[platforms-venues/21x\|21X]] | EU DLT financial instruments | unknown | Onchain CLOB ([21X](https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/)) | Stablecoin | unknown (pilot on private Zero) | unknown | Whitelisted wallets only | unknown | None needed (order book) |
| [[platforms-venues/seturion\|Seturion]] | Tokenized assets on connected EU venues | Participants' own wallets | Offchain at the venue ([Seturion](https://group.boerse-stuttgart.com/en/seturion/)) | Central bank money/fiat or onchain cash | Public and selected private | 24/7 settlement (per Seturion) | Via connected venues | unknown | n/a |
| [[platforms-venues/prometheum\|Prometheum]] | Tokenized and digitally native securities | Prometheum Capital (broker-dealer, 15c3-3) | ATS; does not trade against customers ([Prometheum](https://www.prometheum.com/trading)) | unknown | unknown | unknown | Broker-dealer onboarding | unknown | n/a |
| [[issuers/securitize\|Securitize Stocks]] | UCC Art. 8 entitlements | Broker-dealer / RQD Clearing | PropAMM on Solana, Jump as market maker | USDC | Solana | see page | Broker-dealer onboarding | see page | see page |
| [[issuers/xstocks-backed\|Kraken / xStocks]] | Jersey tracker certificates | see page | Exchanges and Solana DeFi | Venue-dependent | Solana, Ethereum, TON, Ink, X Layer (Payward, 11 Nov 2026); OP Mainnet native (Optimism, 12 Nov 2026) | see page | Non-US eligible persons | Multiplier | see page |
| [[issuers/robinhood-stock-tokens\|Robinhood]] | Debt securities | US custody partner | RFQ, AMMs and Lighter on Robinhood Chain | see page | Robinhood Chain | see page | Not US, Canada, UK, Switzerland | Reinvested via multiplier | see page |
| [[issuers/dinari\|Dinari]] | Custodial dShares (US: secondary ledger) | Qualified custody | Dinari Financial Network order book (Avalanche L1) ([Dinari](https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche)) | unknown | Ethereum, Arbitrum, Avalanche, Base, HyperEVM, HyperCore, Plume | see page | Broker-dealer KYC; US tokens non-transferable | Cash dividends; proxy voting via Broadridge | see page |
| [[issuers/backpack\|Backpack]] | Art. 8 entitlement plus separate 1:1 token | RQD Clearing and Atomic Vault Securities | Backpack platform RFQ: from 24 Nov 2026, third-party makers can compete with the executing broker on all stock order flow ([Backpack on X](https://x.com/Backpack/status/2125212578670637316); [docs](https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement)); also quotes into JTX RFQ | USD | Solana | Selected names 24/7 | Backpack KYC; not US/UK/UAE/Japan/EU | Cash dividends on the entitlement | unknown |
| [[platforms-venues/hyperliquid-equity-perps\|Hyperliquid HIP-3]] | Synthetic perp | None (no shares) | HyperCore order book | Deployer's chosen quote asset (collateral) | Hyperliquid | Set by deployer (trading sessions) | unknown | None | Deployer-set (e.g. trade[XYZ] relayers, ~3 s) |
| [[platforms-venues/hyperliquid-equity-perps\|Ostium]] | Synthetic perp | None; USDC in vault | Oracle-priced, hedged offchain ([Ostium](https://docs.ostium.com/protocol/how-ostium-works)) | USDC | Arbitrum | unknown | unknown | None | In-house consensus oracle |
| Swarm open dOTC | Tokenized RWAs (SX1155) | Escrow contract during trade | P2P maker/taker offers ([GitHub](https://github.com/SwarmMarkets/open-dotc)) | Counter-asset in the offer | Ethereum, Polygon, Base, BNB Chain | unknown | Offer-level counterparty restrictions | unknown | Allowlisted price feeds |
| JTX (RFQ terminal) | Issuer tokens (Ondo, Backpack, xStocks) | Issuer's model | RFQ to issuers, swaps up to \$1M ([SolanaFloor](https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks), Jito-affiliated) | unknown | Solana | Issuer-dependent (e.g. [Ondo hours](https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability)) | Issuer-dependent | Issuer-dependent | Issuer quote |
| [[platforms-venues/okxice-tsv\|OKXICE TSV]] | Security entitlement tokens (Securitize Markets as tokenizer), backed 1:1 ([OKX, 23 Nov 2026](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live); [OKXICE notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)) | Self-custodial wallets; venue holds neither assets nor keys ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)) | Permissioned AMM on XLayer: Uniswap v4 pools plus TSVRegistryV1, TSVSwapRouterV1, TSVVolumeLedgerV1, TSVLPManagerV1, TSVHookV1, PermissionsAdapterFactory and an SBT contract; Uniswap v4 PoolManager is third-party ([OKXICE notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)) | Payment stablecoins (e.g. USDC, USDG); the six launch stocks are paired with USDC ([OKXICE notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)) | XLayer | Live; launched 23 Nov 2026 at noon ET, per OKX, with 24/7 trading ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)) | Eligible U.S. OKX Inc. customers: identity verification, CeDeFi Wallet and OKX Inc. onboarding; soulbound tokens / permissioning list ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live); [notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)) | None at venue (tokenizer processes corporate actions, per the 20 Nov notice) | Pool price |
| [[platforms-venues/tsv-llc\|TSV LLC / Tradecraft]] | Issuer-sponsored shares (CNTN) | Register kept by [[infrastructure/fairmint\|Fairmint]] | Permissioned AMM pool on Tradecraft ([CNTN release](https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html)) | USDC or SBC | Canton | Designed 24/7 with required stoppages | Transfer-agent-verified holders and wallets | Same rights as Nasdaq holders (issuer claim) | Pool price; Alpaca market data for caps |
| [[platforms-venues/nasdaq-tokenized-securities\|Nasdaq]] | Same security, tokenized form | DTC | Same order book, same priority | Cash via DTC | unknown | unknown | DTC Pilot eligible participants | Same as the share | n/a |
| [[platforms-venues/nasdaq-tokenized-securities#latitude-ats-planned\|Nasdaq Latitude ATS]] (announced 10 Dec 2026; planned, subject to regulatory approval) | Nasdaq Equity Tokens: "digital versions of U.S. listed securities sponsored by the issuer"; a transfer "will represent transfers of the actual underlying securities" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)) | Not stated; the issuer or its transfer agent keeps "the authoritative securityholder record"; BNY and Payward are "expected to serve as initial settlement counterparties" ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)) | Unified order book, displayed limit orders, price/time priority, on Nasdaq Eqlipse Trading; run by LeveL Markets, LLC ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) | Not stated; T+0 with intraday net settlement cycles through BNY and Payward ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) | Canton initially ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) | Nasdaq's page is inconsistent: FAQ "9pm - 8pm ET; 365 days a year", subtitle "23-hour/day trading", benefits "23/7 Liquidity" ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) | Through U.S. broker-dealers; asset managers, hedge funds and foreign institutions by sponsored access ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) | Not stated | Nasdaq market data: L1, L2, last sale ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) |
| [[platforms-venues/formation-securities\|Formation Securities]] | Tokenized NMS Stock (issuer-sponsored or third-party tokenizer) | None at venue (non-custodial) | Permissioned concentrated-liquidity AMM (licensed Orca) plus offchain router ([Formation notice](https://www.formationsecurities.com/notice.pdf)) | Non-security crypto asset or tokenized MMF | Solana | 24/7, subject to required stoppages | KYC/KYB, sanctions and wallet screening, plus tokenizer approval; Token-2022 transfer hook | Tokenizer, reviewed by the TSV; not at the venue | None for pricing (pool formula); third-party market data for halts and volume caps |
| [[infrastructure/fairmint\|Fairmint TSV]] (notice filed 23 Nov 2026, not live) | Issuer-sponsored shares recorded by Fairmint TA (planned) | Register kept by Fairmint TA (planned) | Permissioned AMM; Tradecraft named as first AMM (planned) | unknown | Canton first, Ethereum planned | unknown | Fairmint TA would verify holders (planned) | unknown | unknown |


## NYSE vs Nasdaq: two tokenization models

Both exchanges have a rule to trade a tokenized form of the same listed security on the existing order book, settled through the [[concepts/glossary#dtc|DTC]] tokenization pilot. The contrast that is usually meant by "two models" is Nasdaq's approved same-book rule versus NYSE/ICE's separate planned 24/7 tokenized platform, which would use approved digital transfer agents and an Avalanche-based settlement ledger. NYSE also filed a DTC-pilot rule along Nasdaq's lines, so the two houses are not a clean either/or.

| | [[platforms-venues/nasdaq-tokenized-securities|Nasdaq]] (approved exchange rule) | [[platforms-venues/nyse-ice-tokenized-platform|NYSE / ICE]] |
|---|---|---|
| What is tokenized | The same listed security in tokenized form: same order book and priority, same [[concepts/glossary#cusip|CUSIP]], symbol and rights ([SEC Rel. 34-105047](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). Scope in the rule: Russell 1000 constituents and certain ETPs. | (1) The same kind of DTC-pilot rule, SR-NYSE-2026-17 (Rel. 34-105260), immediately effective ([NYSE](https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf)). (2) Separately, a planned 24/7 platform for [[concepts/glossary#issuer-sponsored-token|issuer-sponsored tokens]] minted by approved digital transfer agents, with trades recorded and settled on an Avalanche-based ledger for the clearing firm, Clear Street, named on 10 Dec 2026 and still pending regulatory approval ([Clear Street](https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats); [ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/); [NYSE on X](https://x.com/NYSE/status/2119812983224213903)). |
| Settlement | Through the DTC tokenization pilot ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). | The planned platform: onchain settlement on an Avalanche-based ledger; issuance described as multi-chain; funding in [[concepts/glossary#stablecoin|stablecoin]], subject to approval and DTC readiness ([ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/); [NYSE on X](https://x.com/NYSE/status/2119812983224213903)). |
| Hours | Tokenized-form trading would take place on Nasdaq's exchange order book, on the exchange's hours. The 23-hour session that began on 6 Dec 2026 is about NMS stock trading hours, not a tokenization rule; see [[topics/settlement-and-matching#what-does-23-hour-exchange-trading-change-for-tokenized-stocks|What does 23-hour exchange trading change for tokenized stocks?]]. | The planned platform is designed, subject to regulatory approvals, to support 24/7 trading, clearing and settlement ([NYSE on X](https://x.com/NYSE/status/2119812983224213903)). It is not live. |
| Who may trade / who records the token | DTC Pilot eligible participants ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). | On the planned platform, the company's [[concepts/glossary#transfer-agent|transfer agent]] mints the token and keeps the official record. As of 2 Nov 2026 NYSE had named six digital transfer agents: Securitize, tZERO, Broadridge, Computershare, Equiniti and Superstate ([ICE](https://ir.theice.com/press/news-details/2026/New-York-Stock-Exchange-and-Securitize-Agree-to-Memorandum-of-Understanding-to-Support-Tokenized-Securities/default.aspx); see the [[platforms-venues/nyse-ice-tokenized-platform#transfer-agent-partners|NYSE page]]). Broadridge plans to run on-chain shareholder voting ([Broadridge](https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx)). |
| Status | Rule approved 18 Mar 2026 (Rel. 34-105047). This wiki does not record that tokenized trading under the rule has started. Nasdaq later agreed to invest in Payward to build Nasdaq Equity Tokens linked to xStocks, expected in Q2 2027, which is a related but separate product track ([Nasdaq](https://www.nasdaq.com/press-release/nasdaq-deepens-relationship-payward-advance-tokenized-equities-and-always)). On 10 Dec 2026 Nasdaq announced Latitude ATS, a planned separate venue for issuer-sponsored tokenized stocks, expected in Q2 2027 and subject to regulatory approval ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)); see the Nasdaq Latitude ATS row above. | SR-NYSE-2026-17 is on file. The 24/7 platform still needs regulatory approval, and NYSE and ICE have not given a launch date ([ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/); [NYSE on X](https://x.com/NYSE/status/2119812983224213903)). |

Details and sources are on the [[platforms-venues/nasdaq-tokenized-securities|Nasdaq]] and [[platforms-venues/nyse-ice-tokenized-platform|NYSE / ICE]] pages. Issuer objection rights under the [[concepts/innovation-exemption|Innovation Exemption]] apply to Tokenized Securities Venues offering third-party tokens, venue by venue, and are a different process from these exchange rules; see [[platforms-venues/okxice-tsv|OKXICE TSV]].

## Reading the table
- The **Nasdaq Latitude ATS** row is a planned venue, not a live one. Nasdaq announced it on 10 Dec 2026, expects a Q2 2027 launch subject to regulatory approval, and ran only a proof of concept "in a test environment" on Canton ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)). The release and page name no clearing broker; "Not stated" means the Nasdaq sources do not say.
- The Fairmint TSV row is not a live venue. Fairmint TSV LLC published a notice on 23 Nov 2026, and the SEC lists it as the fifth written notice of intent to operate as a TSV, with a 23 Nov 2026 submission date ([SEC](https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption); [Fairmint notice](https://www.fairmint.com/tokenized-securities-venue/notice/)). The notice says operations have not commenced and that trading will not begin until at least 30 calendar days after the notice is published.
- **Rules may change under the ATS rows.** On 9 Dec 2026 the SEC's Trading and Markets Director said the Division will "evaluate potential changes to Regulation ATS, modifications to the 'exchange' definition, and recommendations for an updated approach to 'facilities'" for onchain trading of tokenized securities over the next two years. That is a staff plan in a speech, not a Commission proposal ([SEC speech](https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926)).
- Dated, attributed trading-volume figures — which are not like-for-like and are not a league table — are in [[comparisons/reported-trading-volume-by-venue|Reported trading volume by venue]].
- **Cboe** is not a row. On 9 Dec 2026 Cboe and Ondo signed an exploratory memorandum of understanding that names no venue, product, chain or date, so there is nothing to compare yet ([Cboe](https://ir.cboe.com/news/news-details/2026/Cboe-and-Ondo-Finance-to-Explore-Expanding-Global-Access-to-Tokenized-Securities/default.aspx); [[issuers/ondo-global-markets#cboe-memorandum-of-understanding-9-dec-2026|Ondo Stocks]]).
- **Who holds the share** matters more than the chain: the rows run from no share at all (perps), through broker or entitlement custody, to the company's own register (TSV LLC/CNTN).
- **Hours** on most onchain venues follow either the venue's own design (24/7 pools and order books) or the underlying market's sessions (e.g. Ondo's four US sessions plus an Off-Hours session for selected assets, with halts during corporate actions: [Ondo docs](https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability)).
- Reference information only, not investment advice.

## Sources
Public originals for the facts on this page.

- <https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats>
- <https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/>
- <https://group.boerse-stuttgart.com/en/seturion/>
- <https://www.prometheum.com/trading>
- <https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals>
- <https://docs.ostium.com/protocol/how-ostium-works>
- <https://github.com/SwarmMarkets/open-dotc>
- <https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks>
- <https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html>
- <https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche>
- <https://learn.backpack.exchange/articles/what-is-backpack-securities>
- <https://www.formationsecurities.com/notice.pdf>
- <https://www.payward.com/press-release/xstocks-uk-eu-equities>
- <https://optimism.io/blog/xstocks-native-op-mainnet-ether-fi-launch>
- <https://www.payward.com/press-release/xstocks-dax-40>
- <https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf>
- <https://www.broadridge.com/press-release/2026/broadridge-to-enable-institutional-trading-of-dtcc-tokenized-securities>
- <https://www.globenewswire.com/news-release/2026/11/20/3407521/0/en/fairmint-announces-plans-for-fairmint-tsv-a-venue-connecting-amms-to-issuer-sponsored-tokenized-shares-with-tradecraft-as-first-amm.html>
- <https://www.sec.gov/about/divisions-offices/division-trading-markets/innovation-exemption>
- <https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement>
- <https://www.fairmint.com/tokenized-securities-venue/notice/>
- <https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf>
- <https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf>
- <https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/>
- <https://www.nasdaq.com/press-release/nasdaq-deepens-relationship-payward-advance-tokenized-equities-and-always>
- <https://ir.theice.com/press/news-details/2026/New-York-Stock-Exchange-and-Securitize-Agree-to-Memorandum-of-Understanding-to-Support-Tokenized-Securities/default.aspx>
- <https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx>
- <https://ir.cboe.com/news/news-details/2026/Cboe-and-Ondo-Finance-to-Explore-Expanding-Global-Access-to-Tokenized-Securities/default.aspx>
- <https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10>
- <https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats>
- <https://www.payward.com/press-release/building-always-on-capital-markets-nasdaq-partnership>
- <https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926>
