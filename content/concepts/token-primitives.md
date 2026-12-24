---
title: Token primitives
type: concept
tags:
- concepts
last_checked: '2026-12-23'
sources:
- https://docs.robinhood.com/chain/building-with-stock-tokens/
- https://docs.ondo.finance/ondo-stocks/overview
- https://docs.ondo.finance/api-reference/overview
- https://docs.xstocks.fi/developers/multipliers
- https://docs.base.org/specifications/b20/reference/interfaces/ib20/update-policy
- https://docs.base.org/specifications/b20/reference/events
- https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf
- https://www.onchainrights.org/docs
- https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html
- https://www.sec.gov/Archives/edgar/data/205007/000110465926117813/tm2627770d1_485bpos.htm
- https://www.onchainrights.org/docs/specs/eip-references
- https://www.onchainrights.org/docs/specs/json-schema
- https://ethereum-magicians.org/t/erc-onchain-announcements/30428
- https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/
- https://ir.wisdomtree.com/news-events/press-releases/detail/821/wisdomtree-privy-and-tempo-bring-tokenized-money-market
- https://tempo.com/blog/wisdomtree-wtgxx-on-tempo/
- https://docs.digitalasset.com/registry/features/blocklist
description: Token primitives are the technical building blocks tokenized stocks are made of, such as identity-gated transfers and transfer hooks.
---

Token primitives are the technical building blocks tokenized stocks are made of, such as identity-gated transfers and transfer hooks. The list below shows which projects use which.

The building blocks used by tokenized-stock implementations:
- **Identity-gated transfers**: [[standards/erc-3643|ERC-3643]] (identity registry + compliance), [[standards/erc-1400|ERC-1400]] (transfer validation, partitions), [[standards/solana-token-2022|Token-2022 transfer hooks]].
- **Plain ERC-20** with offchain eligibility: Robinhood Stock Tokens are standard ERC-20s ([Robinhood](https://docs.robinhood.com/chain/building-with-stock-tokens/)). Ondo Stocks are available on Ethereum, BNB Chain and Solana, and some wallets show a display [[concepts/glossary#multiplier|multiplier]] on Solana and BNB ([Ondo overview](https://docs.ondo.finance/ondo-stocks/overview)). The current Ondo API overview states that on-chain assets are issued as ERC-20 tokens for EVM-based chains and as SPL Token-2022 tokens on Solana ([Ondo API overview](https://docs.ondo.finance/api-reference/overview), retrieved 12 Nov 2026 and re-checked 14 Dec 2026); the current Ondo Stocks overview does not name the token standard.
- **[[concepts/glossary#multiplier|Multipliers]] for corporate actions**: on Solana and TON, build transactions in raw amounts and display raw x multiplier, while on EVM chains the xStocks contract adjusts balances itself (xStocks, [docs](https://docs.xstocks.fi/developers/multipliers)); [[concepts/glossary#solana|Solana]] scaled UI amount; see [[topics/corporate-actions-and-dividends|corporate actions]].
- **Permissioned [[concepts/glossary#amm-automated-market-maker|AMMs]]**: [[infrastructure/uniswap-permissioned-pools|Uniswap v4 permissioned pools]].
- **Shared policy registries**: [[standards/b20|B20]] tokens on Base point each policy scope (transfer sender, receiver and executor, mint receiver, seize-exempt and seize receiver) at a shared Policy Registry of allowlists and blocklists, so one list update applies to every token using it. Every scope defaults to `ALWAYS_ALLOW` until it is bound. The events include `seizeWithMemo`, a deprecated freeze-style `burnBlocked`, pause, a supply cap, and bytes32 memos for reconciliation ([Base updatePolicy](https://docs.base.org/specifications/b20/reference/interfaces/ib20/update-policy); [events](https://docs.base.org/specifications/b20/reference/events)). That is a shared registry of lists, in contrast to [[standards/erc-3643|ERC-3643]], where identity and compliance checks sit in the token's own registries. It also contrasts with Securitize's 12 Nov 2026 comment letter, which asks the SEC to require permissioning in the token itself rather than only in a pool allowlist, with freeze, burn and reissue as the fallback ([Securitize](https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf)).

- **Official register split between chain and offchain identity**: in Invesco's IROXX fund, the Ethereum token records plus Superstate's offchain register mapping wallets to holder identity together form the official shareholder register, with allowlisted wallets, freeze, and burn and re-mint for lost keys ([IROXX prospectus](https://www.sec.gov/Archives/edgar/data/205007/000110465926117813/tm2627770d1_485bpos.htm); see [[issuers/superstate-opening-bell|Superstate]]).
- **[[concepts/glossary#oracle|Oracles]]** for a 24/5 underlying traded 24/7: [[infrastructure/chainlink-equity-feeds|Chainlink]].
- **Onchain corporate-action announcements**: a 16 Nov 2026 proposed open standard from Coinbase and [[infrastructure/broadridge|Broadridge]] (Onchain Rights) defines how a token contract can emit a structured announcement — an identifier, a short description and a URI — and link it to a JSON corporate-action document. The document format "uses corporate action vocabulary from ISO 15022 and ISO 20022, with type names from the Broadridge BRx data model." The specs "communicate the action" and "do not establish legal rights, calculate a particular holder's entitlement, determine eligibility, or submit votes and elections." As of 14 Dec 2026 the Onchain Rights EIP references page still lists both EIPs as "Coming soon" and the JSON Schema page says publication of the canonical schema is pending ([EIP references](https://www.onchainrights.org/docs/specs/eip-references); [JSON Schema](https://www.onchainrights.org/docs/specs/json-schema)). A draft ERC for Onchain Announcements was opened for discussion on Ethereum Magicians on 18 Nov 2026 ([Ethereum Magicians](https://ethereum-magicians.org/t/erc-onchain-announcements/30428)); the proposal was announced on 16 Nov 2026 ([Onchain Rights docs](https://www.onchainrights.org/docs); [Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html)). See [[topics/corporate-actions-and-dividends|corporate actions]].
- **TIP-20 (Tempo native institutional token standard, 16 Dec 2026):** Tempo's native standard for institutional issuers embeds policy and permissioning controls at the token layer so issuers can enforce eligibility rules onchain alongside sub-second stablecoin settlement; WisdomTree issued its SEC-registered WTGXX money market fund natively as a TIP-20 token on Tempo ([WisdomTree](https://ir.wisdomtree.com/news-events/press-releases/detail/821/wisdomtree-privy-and-tempo-bring-tokenized-money-market); [Tempo](https://tempo.com/blog/wisdomtree-wtgxx-on-tempo/); [[issuers/wisdomtree|WisdomTree]]).
- **Pre-action verifiable controls (AWS + Chainlink CRE, 17 Dec 2026):** Reference architecture using AWS managed services and the Chainlink Runtime Environment (CRE) to verify fresh market prices, reserve/collateral backing, and governing rules before a token contract executes issuance, transfer, or redemption ([AWS Web3 Blog](https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/); [[infrastructure/chainlink-equity-feeds|Chainlink]]).

- **Protocol-native blocklists (DA Registry, Canton):** Digital Asset's Registry App lets issuers block specific parties from minting, receiving, transferring or burning an asset; checks run in smart contract logic before execution and respect Canton's privacy model ([DA Registry docs](https://docs.digitalasset.com/registry/features/blocklist)).

## Sources
Public originals for the facts on this page.

- <https://docs.robinhood.com/chain/building-with-stock-tokens/>
- <https://docs.ondo.finance/ondo-stocks/overview>
- <https://docs.ondo.finance/api-reference/overview>
- <https://docs.xstocks.fi/developers/multipliers>
- <https://docs.base.org/specifications/b20/reference/interfaces/ib20/update-policy>
- <https://docs.base.org/specifications/b20/reference/events>
- <https://www.sec.gov/comments/S7-2026-32/4927-1134705-4042498.pdf>
- <https://www.onchainrights.org/docs>
- <https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html>
- <https://www.sec.gov/Archives/edgar/data/205007/000110465926117813/tm2627770d1_485bpos.htm>
- <https://www.onchainrights.org/docs/specs/eip-references>
- <https://www.onchainrights.org/docs/specs/json-schema>
- <https://ethereum-magicians.org/t/erc-onchain-announcements/30428>
- <https://aws.amazon.com/blogs/web3/verifiable-controls-for-tokenized-assets-with-aws-and-the-chainlink-runtime-environment/>
- <https://ir.wisdomtree.com/news-events/press-releases/detail/821/wisdomtree-privy-and-tempo-bring-tokenized-money-market>
- <https://tempo.com/blog/wisdomtree-wtgxx-on-tempo/>
- <https://docs.digitalasset.com/registry/features/blocklist>
