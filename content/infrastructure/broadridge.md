---
name: Broadridge
jurisdiction: United States
product_name: On-chain governance, digital transfer agency, DLX / Distributed Ledger Repo
structure: Proxy voting, transfer agency and tokenization infrastructure
chains: unknown
who_can_buy: unknown
num_assets: unknown
structure_short: Governance + transfer agent (B2B)
who_can_buy_short: B2B
last_checked: '2026-12-17'
title: Broadridge
tags:
- infrastructure
type: infrastructure
chain: unknown
status: NYSE partner announced 2 Nov 2026; platform awaiting approval
last_updated: '2026-12-17'
description: Broadridge runs most US shareholder voting and plans to let holders of tokenized NYSE shares vote from their wallets once NYSE's platform launches.
---

Broadridge runs most US shareholder voting and plans to let holders of tokenized NYSE shares vote from their wallets once NYSE's platform launches. It announced the NYSE partnership on 2 Nov 2026; the platform awaits regulatory approval.

> [!info] At a glance
> **Type:** infrastructure  
> **Jurisdiction:** United States  
> **Chain:** unknown  
> **Status:** NYSE partner announced 2 Nov 2026; platform awaiting approval  
> **Last updated:** 2026-12-17  

| Field | Value |
|---|---|
| name | Broadridge |
| jurisdiction | United States |
| product_name | On-chain governance, digital transfer agency, DLX / Distributed Ledger Repo |
| structure | Proxy voting, transfer agency and tokenization infrastructure |
| chains | unknown |
| who_can_buy | unknown |
| num_assets | unknown |

## What it does and NYSE wallet voting (2 Nov 2026)
Broadridge said it will bring on-chain shareholder governance and digital [[concepts/glossary#transfer-agent|transfer agency]] to NYSE's tokenized securities platform once it launches after regulatory approval ([Broadridge](https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx)).
- **Voting:** governance smart contracts link tokens to meeting agendas, voting rules and verifiable results; wallets are checked against verified voting entitlements; holders vote through supported wallets, broker apps or ProxyVote.
- **Transfer agency:** NYSE-listed issuers can tokenize stock through Broadridge's digital transfer agency, alongside its traditional transfer agency and proxy services.
- **Scope:** issuer-listed tokens, synthetic securities issued outside the US, and third-party tokenized shares in the US.
- **DLX and DLR:** DLX is its tokenization platform; its Distributed Ledger Repo settles over \$360B a day, by Broadridge's count.

## On-chain proxy voting and shareholder communications
- **Dinari dShares (5 Nov 2026):** proxy voting for [[issuers/dinari|Dinari]]'s custodial dShares: eligible holders vote the underlying shares through Broadridge's proxy infrastructure, counted in the formal shareholder vote with traditional shareholders; wallet login to vote is a future step. Broadridge calls it "the first platform in the U.S. to support all models of tokenization, including custodial tokenized securities and issuer-sponsored tokens" (its claim, not checked) ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)). Voting paths compared: [[build/trading-reference-architecture#how-do-holder-rights-and-compliance-controls-work-onchain|Holder rights and compliance controls]].
- **Onchain Rights standard (16 Nov 2026):** Coinbase and Broadridge published an open technical standard for delivering shareholder communications to wallets holding tokenized shares, also submitted as an Ethereum Improvement Proposal (EIP). Broadridge also launched a data oracle "designed to help participating firms demonstrate, in aggregate, the distribution of shareholder communications." It builds on ProxyVote in digital wallets (the 5 Nov Dinari integration); implementation "will depend on the applicable share structure, intermediaries and legal requirements" ([Broadridge / PR Newswire](https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html); [Broadridge IR copy](https://www.broadridge-ir.com/news/news-details/2026/Coinbase-and-Broadridge-Publish-Proposed-Standard-for-Onchain-Shareholder-Communications-Broadridge-Launches-Data-Oracle/default.aspx)).
  - **Covers:** per the standard's site, Onchain Announcements (a token contract publishes a structured notice) and a Corporate Action Schema for the linked document.
  - **Doesn't:** the specifications "communicate the action" and "do not establish legal rights, calculate a particular holder's entitlement, determine eligibility, or submit votes and elections"; the format uses ISO 15022 and ISO 20022 vocabulary with type names from the Broadridge BRx data model ([Onchain Rights docs](https://www.onchainrights.org/docs)). The FAQ: it "announces and describes events" and "doesn't take votes or move money"; "Onchain voting is the next phase" ([Onchain Rights](https://www.onchainrights.org/)).
  - **Status (16 Nov 2026 snapshot):** the EIP References page lists "Onchain Announcements" and "Corporate Action Announcement Content" as "Coming soon"; the canonical JSON schema is "Publication pending" ([EIP References](https://www.onchainrights.org/docs/specs/eip-references); [JSON Schema](https://www.onchainrights.org/docs/specs/json-schema)). See [[topics/corporate-actions-and-dividends|corporate actions]] and [[issuers/coinbase-tokenized-stocks|Coinbase tokenized stocks]].

## Financing DTCC-tokenized Treasuries with Talos and Marex (17 Nov 2026)
Talos, Marex and Broadridge announced a collaboration to let institutions trade and finance tokenized securities, and move collateral, outside traditional market hours, on the [[infrastructure/dtcc-tokenization-pilot|DTCC Tokenization Service]]; initial focus is financing tokenized U.S. Treasuries ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-to-enable-institutional-trading-of-dtcc-tokenized-securities)).
- **Execution:** Talos connects counterparties through its RFQ network.
- **Financing:** Marex is prime broker to clients financing tokenized Treasuries.
- **Settlement:** Talos integrates with DLX, "always-on, multi-asset digital operating system for tokenized finance," whose settlement orchestrator is to settle atomically onchain and connect to books and records, interest calculations and P&L reporting.

Announced, not launched; no go-live date. The release says Broadridge processes "more than \$350 billion in tokenized repo daily," versus \$360B on 2 Nov above; both are its own counts.

## DTCC on-chain proxy voting (7 Dec 2026)
DTCC and Broadridge announced on-chain asset servicing and governance for tokenized securities, starting with proxy voting for equities tokenized through the DTCC Tokenization Service. Broadridge's proxy servicing standard and smart contracts would connect DTC-tokenized equities to meeting agendas, voting rules and verifiable results through ProxyVote and ProxyEdge, chain-agnostic; launch planned for the first half of 2027 pending regulatory review. Tested in the DTCC Launchpad environment; the release calls Broadridge the first service provider to collaborate with DTCC on on-chain proxy voting. A plan, not a live service ([DTCC](https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance)).

## Superstate's digital transfer agent clients (15 Dec 2026)
Broadridge and [[issuers/superstate-opening-bell|Superstate]] announced that Superstate's digital [[concepts/glossary#transfer-agent|transfer agent]] clients will get direct access to Broadridge's proxy solution, so issuers can deliver proxy materials and support voting for eligible shareholders "from issuance" ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities)).
- It extends the proxy services the two firms provided for holders of Galaxy's tokenized shares at Galaxy's annual meeting to more issuers.
- They will also explore tokenized funds and securitized notes, integrations with DLX, and whether Broadridge's traditional transfer agency could serve Superstate's clients.
- The release puts DLR at "more than \$397 billion of repos a day", another Broadridge count.

## Issuers
One of six NYSE transfer agent partners as of 2 Nov 2026 ([[platforms-venues/nyse-ice-tokenized-platform#transfer-agent-partners|NYSE / ICE]]).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx>
- <https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities>
- <https://www.prnewswire.com/news-releases/coinbase-and-broadridge-publish-proposed-standard-for-onchain-shareholder-communications-broadridge-launches-data-oracle-302939893.html>
- <https://www.broadridge-ir.com/news/news-details/2026/Coinbase-and-Broadridge-Publish-Proposed-Standard-for-Onchain-Shareholder-Communications-Broadridge-Launches-Data-Oracle/default.aspx>
- <https://www.onchainrights.org/>
- <https://www.onchainrights.org/docs>
- <https://www.broadridge.com/press-release/2026/broadridge-to-enable-institutional-trading-of-dtcc-tokenized-securities>
- <https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance>
- <https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities>

*Last checked 2026-12-17. Headline fields only; `unknown` means not yet verified from a source.*
