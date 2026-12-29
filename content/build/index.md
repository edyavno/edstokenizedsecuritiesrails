---
title: Build with this wiki
type: build
description: Build with this wiki is a section for software engineers, architects and their AI coding agents working on tokenized securities systems.
tags:
- build
last_checked: '2026-12-09'
sources:
- https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf
- https://eips.ethereum.org/EIPS/eip-3643
- https://docs.base.org/upgrades/beryl/b20
- https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer
---

Build with this wiki is a section for software engineers, architects and their AI coding agents working on tokenized securities systems. It is an overview for now; pages will be added as the roadmap ships.

## Start here
[[build/trading-reference-architecture|Reference architecture for trading tokenized securities]]: how one trade flows on tokenized rails, from [[concepts/glossary#allowlist|allowlisting]] through [[concepts/glossary#atomic-settlement|atomic settlement]] to the register. Built from public documents; a design reference, not legal advice.

Inside it: [[build/trading-reference-architecture#primary-market-mint-and-redeem-broker-custodied-model|mint and redeem]] (Alpaca ITN sequence), the [[build/trading-reference-architecture#issuer-sponsored-register-permissions-and-recovery|issuer-sponsored register]] (CNTN worked example), [[build/trading-reference-architecture#how-do-tokenized-stock-venues-match-and-settle-trades|six matching designs]] and [[build/trading-reference-architecture#how-do-holder-rights-and-compliance-controls-work-onchain|holder rights and compliance controls]].

Compare venues side by side: [[comparisons/trading-venue-architectures|Trading venue architectures]].

## Point your coding agent here
- [llms.txt](/llms.txt) ([[concepts/glossary#llmstxt|what's that?]]) for a page index, [llms-full.txt](/llms-full.txt) for everything in one file, and the [guide for AI agents](/agents) for how to cite.
- Ask it to cite the wiki page and the original source (SEC order, EIP), and to say "unknown" rather than guess.

## Prompts for your coding agent
Copy-paste prompts for design, implementation and review are in [[starter-prompts#prompts-for-coding-agents|Prompts for coding agents]].

## Related
[[overview|Overview]] · [[topics/settlement-and-matching|Settlement & matching]] · [[concepts/token-primitives|Token primitives]] · [[concepts/glossary|Glossary]]

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf>
- <https://eips.ethereum.org/EIPS/eip-3643>
- <https://docs.base.org/upgrades/beryl/b20>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer>
