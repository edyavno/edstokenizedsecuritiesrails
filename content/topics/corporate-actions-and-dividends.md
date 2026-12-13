---
title: Corporate actions & dividends
tags:
- topics
last_checked: '2026-12-09'
sources:
- https://zerion.io/blog/best-tokenized-stock-platforms/
- https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks
- https://docs.xstocks.fi/docs/dividends-and-stock-splits
- https://support.kraken.com/articles/xstocks-faq
- https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html
- https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm
- https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/
- https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join
- https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed
- https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf
- https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html
- https://www.onchainrights.org/
- https://www.onchainrights.org/docs
- https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf
- https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html
- https://bitquery.io/investigations/securitize-apple-dividend-onchain
- https://x.com/carlosdomingo/status/2123822462194643349
- https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf
- https://docs.xstocks.fi/docs/frequently-asked-questions
- https://docs.ondo.finance/ondo-stocks/legal-and-regulatory
- https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf
- https://robinhood.com/eu/en/support/articles/stock-tokens-faq/
- https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx
- https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities
- https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities
- https://x.com/Securitize/status/2128211688222757138
- https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance
description: Dividends, stock splits and votes reach tokenized stock holders in different ways, depending on how the token is built.
---

Dividends, stock splits and votes reach tokenized stock holders in different ways, depending on how the token is built. The sections below compare the approaches, including the multiplier (rebasing) model and whether stock tokens come with voting rights.

How a dividend or split reaches a token holder depends on the model (see [[overview|the overview]]).

## Multiplier (rebasing) model
[[concepts/glossary#wrapper|Wrapped]] tokens usually reinvest dividends and raise a multiplier rather than pay cash.
- **xStocks**: dividends are reinvested net of withholding; splits and reverse splits scale the multiplier ([xStocks docs](https://docs.xstocks.fi/docs/dividends-and-stock-splits)). Kraken computes the change as the net dividend (after 30% US withholding) divided by the prior close, and updates it around 8 p.m. EST the day before the ex-date ([Kraken FAQ](https://support.kraken.com/articles/xstocks-faq)). Holders get no voting rights.
- **Coinbase on Base ([[standards/b20|B20]])**: cash dividends are converted to shares and reflected in the multiplier (e.g. 1.02 means one token [[concepts/glossary#redeem|redeems]] for 1.02 shares). Scheduled updates give advance onchain notice via ERC-8056 ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks)).
- [[issuers/robinhood-stock-tokens|Robinhood]]: where the final terms say dividends are passed on, the issuer reinvests the net amount by buying more of the underlying and increasing token balances through a smart-contract multiplier. A 9 November 2026 supplement lets the issuer pre-fund that purchase and, if the net dividend later falls short, make a downward adjustment to the tokens. The same supplement lets the issuer pass through certain underlying fees or costs by applying a multiplier below one, which reduces the number of tokens held ([supplement, 9 Nov 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf)).


## Entitlement tokens
- **Securitize CETs**: a 13 Nov 2026 Securitize article says that, on supported EVM deployments, it uses display [[concepts/glossary#multiplier|multipliers]] based on the ERC-8056 approach for splits, and Scaled UI Amount on [[concepts/glossary#solana|Solana]], so the economic representation can change without liquidity providers withdrawing and recreating positions. Dividends and other entitlements, in the same article, are handled by Securitize's corporate-actions processing rather than described as reinvested into the multiplier ([Securitize](https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed)).

## Securitize Apple dividend (16 Nov 2026)
On 16 Nov 2026, Apple's pay date, [[issuers/securitize|Securitize]] paid Apple's \$0.27 cash dividend in USDC on Solana to holders of its Securitize Stocks Apple token. Securitize described this as its first onchain dividend on a tokenized public stock ([Carlos Domingo on X](https://x.com/carlosdomingo/status/2123822462194643349)). A Securitize payment notice states the dividend per CET as \$0.27.

Bitquery, which traced the Solana transfers (figures verified 17 Nov 2026), reported a total of \$43.14 paid in four transfers to 20 wallets, with about 93% (\$40.03) going to the market maker's inventory wallet and \$3.11 shared by 19 outside wallets. Bitquery said the amounts matched Apple's rate to the cent, that some payments were 15% or 30% short — consistent, in its reading, with US withholding on foreign holders — and that a buyer on the ex-dividend date received nothing. Apple's record date was 12 Nov 2026 ([Bitquery](https://bitquery.io/investigations/securitize-apple-dividend-onchain)).

## Issuer-sponsored and fund tokens
The token is the share, so corporate actions follow the register (Superstate). Exodus's tokens carry no economic rights of their own; those attach to the Class A share ([Exodus offering circular](https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm)). WisdomTree's WTGXX accrues income daily and pays monthly in cash or [[concepts/glossary#stablecoin|stablecoin]], or reinvests it ([WisdomTree FAQ](https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/)).

[[infrastructure/vertalo|Vertalo]], a [[concepts/glossary#transfer-agent|transfer agent]] in the [[concepts/issuer-sponsored-token-coalition|Issuer Sponsored Token Coalition]], says [[concepts/glossary#issuer-sponsored-token|issuer-sponsored tokens]] work because the shareholder records and the token agree, and that agreement drives corporate actions ([Bullish](https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join)).

## DTC
At launch, [[concepts/glossary#dtc|DTC]] pays Treasury distributions in fiat to participants' traditional accounts. Equity and [[concepts/glossary#etf|ETF]] corporate actions on tokens are on the 2027+ roadmap ([DTCC tear sheet](https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html)).

IOSCO's 2026 monitoring report finds that corporate actions on tokenized shares still "rely on traditional operational processes," with plans to add smart-contract features such as converting cash dividends into stablecoins or tokenized deposits; it quotes DTC's no-action materials describing that option for later versions of the service ([IOSCO 2026](https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf), p. 44).

On 7 Dec 2026 DTCC and [[infrastructure/broadridge|Broadridge]] announced that proxy voting for equities tokenized through the DTCC Tokenization Service is planned for the first half of 2027, pending any necessary regulatory review and approval. Broadridge's proxy standard and smart contracts would link the tokens to meeting agendas, voting rules and verifiable results, through ProxyVote and ProxyEdge, and the release says shareholders would have the same rights and voting experience as with traditional securities. It covers voting only, and is a plan, not a live service ([DTCC](https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance)).

Chainlink Labs' 11 Nov 2026 comment letter on the [[concepts/innovation-exemption|Innovation Exemption]] proposes principles for how a TSV should give equivalent rights effect across systems: retain verifiable evidence of issuer-notice receipt; reconcile event data across systems, including record dates, differences in finality, and transfers in progress at a cutoff, under rules approved by the party responsible for the authoritative entitlement record; and name in the Notice who maintains that record and who makes issuer communications available. Chainlink is a vendor of corporate-action infrastructure of the kind the letter discusses, and the letter is advocacy, not a Commission requirement ([Chainlink Labs](https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf)).
On 19 Nov 2026 Chainlink said UBS used the Chainlink Runtime Environment (CRE) in a production pilot to run lifecycle servicing for a tokenized structured note on Ethereum, including real-time visibility of coupon entitlements, barrier proximity and product status. This is a structured note, not a stock. Settlement using UBS digital money is described as future automation, not a live feature ([Chainlink / PR Newswire](https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html)).


## A proposed open notice standard (16 Nov 2026)
On 16 Nov 2026 Coinbase and [[infrastructure/broadridge|Broadridge]] published a proposed open standard, Onchain Rights, for delivering shareholder communications (notices and corporate actions) to wallets holding tokenized shares, and said they also submitted it as an Ethereum Improvement Proposal (EIP) for review. Broadridge also launched a data oracle designed to give participating firms aggregate evidence that communications were distributed ([Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html)). The announcement builds on Broadridge's existing ProxyVote-in-wallet work, including the 5 Nov 2026 [[issuers/dinari|Dinari]] dShares integration ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)).

The standard's docs describe an onchain announcement — an identifier, a short description and a link to a JSON corporate-action document — which can optionally group related token changes in the same transaction. The overview states that the specifications "communicate the action" and "do not establish legal rights, calculate a particular holder's entitlement, determine eligibility, or submit votes and elections." The document format "uses corporate action vocabulary from ISO 15022 and ISO 20022, with type names from the Broadridge BRx data model" ([Onchain Rights docs](https://www.onchainrights.org/docs)). The FAQ says the standard "announces and describes events" and "doesn't take votes or move money"; "Onchain voting is the next phase" ([Onchain Rights](https://www.onchainrights.org/)). As of 16 Nov 2026, the project's EIP References page lists both "Onchain Announcements" and "Corporate Action Announcement Content" as "Coming soon," and the canonical JSON schema is marked "Publication pending" ([EIP References](https://www.onchainrights.org/docs/specs/eip-references); [JSON Schema](https://www.onchainrights.org/docs/specs/json-schema)).

This is a communications layer, not an entitlement engine. It sits alongside, rather than replacing, the reconciliation questions in Chainlink Labs' 11 Nov 2026 letter ([Chainlink Labs](https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf)), which asked how a TSV should retain evidence of issuer-notice receipt, reconcile record dates and transfers in progress, and name who maintains the authoritative entitlement record. Implementation of the Coinbase and Broadridge standard "will depend on the applicable share structure, intermediaries and legal requirements" ([Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html)). See also [[issuers/coinbase-tokenized-stocks|Coinbase tokenized stocks]] and [[concepts/token-primitives|token primitives]].


## Do stock tokens come with voting rights?

It depends on the legal structure. Tracker certificates and similar issuer instruments typically do not. Security entitlements may pass voting through under the product terms. Issuer-sponsored tokens are, or feed, the official shareholder register, so voting follows the share itself.

**Tracker certificates and similar instruments.** [[issuers/xstocks-backed|xStocks]] are tracker certificates and "do not convey shareholder rights, such as voting rights" ([xStocks FAQ](https://docs.xstocks.fi/docs/frequently-asked-questions)). [[issuers/ondo-global-markets|Ondo Stocks]] are structured notes designed for economic exposure, with no shareholder voting or other shareholder rights from the underlying issuer ([Ondo legal](https://docs.ondo.finance/ondo-stocks/legal-and-regulatory)). [[issuers/robinhood-stock-tokens|Robinhood Stock Tokens]] are debt securities that give no rights in the underlying shares ([base prospectus, 25 June 2026](https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf)); Robinhood's separate EU Classic product similarly says holders "will not have certain shareholder rights like voting" ([Classic FAQ](https://robinhood.com/eu/en/support/articles/stock-tokens-faq/)). [[issuers/bstocks|bStocks]] are ADGM certificates over shares: "Holders of Certificates do not have shareholder voting rights or other direct rights against Underlying by virtue of holding Certificates" ([NVIDIA bStocks prospectus, 11 Jun 2026](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf)).

**Security entitlements.** [[platforms-venues/okxice-tsv|OKXICE]] tokens are [[concepts/glossary#security-entitlement|security entitlements]] backed one-to-one by an underlying share. OKX's launch announcement says they come "with applicable shareholder rights and economic benefits, including dividends, voting rights and corporate actions" ([OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live)). [[issuers/securitize|Securitize]] describes Securitize Stocks as security entitlements, not shares registered in the holder's name, and says references to "rights" mean "applicable economic benefits and voting entitlements passed through under the product terms" ([Securitize, 19 Nov 2026](https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx)). Eligible holders of [[issuers/dinari|Dinari]] dShares can exercise voting rights of the underlying securities through Broadridge's proxy infrastructure; those votes are part of the formal shareholder vote ([Broadridge, 5 Nov 2026](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)). On 2 Dec 2026 Securitize said holders of Securitize Stocks were casting votes through Securitize Stocks ahead of Tesla's 3 Dec 2026 annual meeting ([Securitize on X](https://x.com/Securitize/status/2128211688222757138)). A commentator's description of the vote path (the holder votes in Securitize's portal, Securitize totals the instructions and sends them to RQD Clearing and then to VOTR, which tabulates them, and the shares are not lent) is on the [[issuers/securitize#tesla-annual-meeting-vote-2-to-3-dec-2026|Securitize page]]; Securitize's own account of that route was not found.

**Issuer-sponsored register tokens.** Where the onchain record is, or feeds, the issuer's official register, the token is the share (or feeds the official record of the share), so voting rights are the share's voting rights, exercised through the issuer's or transfer agent's process ([SEC staff statement, 28 Jan 2026](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities)). See [[concepts/legal-taxonomy|legal taxonomy]].

**Notices are not votes.** The proposed Onchain Rights standard delivers shareholder communications to wallets. Its docs say the specifications "communicate the action" and "do not establish legal rights, calculate a particular holder's entitlement, determine eligibility, or submit votes and elections." The project's FAQ says the standard "doesn't take votes or move money" and that "Onchain voting is the next phase" ([Onchain Rights docs](https://www.onchainrights.org/docs); [Onchain Rights](https://www.onchainrights.org/)).

## What this means for holders
- Wrapped tokens often reflect dividends and splits through a [[concepts/glossary#multiplier|multiplier]] instead of cash; native shares and DTC-based tokens follow the normal share's corporate actions.
- Voting rights depend on the structure: tracker certificates and similar instruments typically have none; some security entitlements pass votes through under the product terms; issuer-sponsored tokens follow the share itself. See [[#do-stock-tokens-come-with-voting-rights|Do stock tokens come with voting rights?]].
- A 16 Nov 2026 proposed standard aims to deliver the same structured shareholder notice to any wallet, broker or custodian that can read it; the standard itself does not create legal rights, calculate a holder's entitlement, or submit votes ([Onchain Rights docs](https://www.onchainrights.org/docs)).
- Where a field says `unknown`, the sources so far do not say how that issuer handles it.

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://zerion.io/blog/best-tokenized-stock-platforms/>
- <https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks>
- <https://docs.xstocks.fi/docs/dividends-and-stock-splits>
- <https://support.kraken.com/articles/xstocks-faq>
- <https://dtcclearning.com/documents/dtcc-digital-assets/digital-asset-solutions/tokenization-service/5699-dtcc-tokenization-service-product-tear-sheet-and-high-level-roadmap/file.html>
- <https://www.sec.gov/Archives/edgar/data/1821534/000114036121012255/nt10013846x18_253g2.htm>
- <https://dataspanapi.wisdomtree.com/pdr/documents/WEBSITE_FUND_DETAILS/WDT/US/EN-US/WTGXX_3/>
- <https://www.bullish.com/us/news-insights/issuer-sponsored-token-coalition-gains-momentum-as-qrt-vertalo-and-zerohash-join>
- <https://medium.com/securitize/the-tsv-stack-you-bring-execution-and-liquidity-we-bring-the-stock-b2cb64c744ed>
- <https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf>
- <https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html>
- <https://www.onchainrights.org/>
- <https://www.onchainrights.org/docs>
- <https://www.iosco.org/library/pubdocs/pdf/IOSCOPD832.pdf>
- <https://www.prnewswire.com/news-releases/chainlink-develops-blockchain-solution-with-ubs-for-the-2-trillion-global-structured-products-market-302944470.html>
- <https://bitquery.io/investigations/securitize-apple-dividend-onchain>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus_supplement_09_november_2026.pdf>
- <https://docs.xstocks.fi/docs/frequently-asked-questions>
- <https://docs.ondo.finance/ondo-stocks/legal-and-regulatory>
- <https://cdn.robinhood.com/assets/robinhood/legal/rhj_base_prospectus.pdf>
- <https://robinhood.com/eu/en/support/articles/stock-tokens-faq/>
- <https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings-prospectus----11-june---nvidia-bstocks_06_11_2026_16-44-54.pdf>
- <https://investors.securitize.io/news/news-details/2026/Securitize-Tokenizes-Anthropic-Stock-Onchain-on-First-Day-of-Public-Trading/default.aspx>
- <https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities>
- <https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826-statement-tokenized-securities>
- <https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance>
