---
title: Ed’s Tokenized Securities Rails
description: A human-curated, LLM-maintained wiki on issuers, legal structures, custody, venues, settlement and regulation.
type: home
last_checked: '2026-12-27'
---

# Ed’s Tokenized Securities Rails

A human-curated, LLM-maintained, source-linked knowledge base on **tokenized securities infrastructure**

Issuers, legal structures, custody, chains, venues, settlement and regulation. Every fact links to a source; unverified fields say `unknown`.

- [Start with the overview](/overview)
- [Try a starter prompt](/starter-prompts)
- [Browse issuers, venues & infrastructure](/database)

## What is this wiki?
A reference on how stocks and bonds move onto blockchains: who issues the tokens, what you legally own, where they trade, how they settle and which rules apply. It's reference information, updated weekly. What it isn't: a broker or investment advice.

[![How tokenized securities work in four steps: issue, approve buyers, trade and settle, pay holders. Opens the overview](/diagrams/overview-desktop.svg)](/overview)

*How it fits together, in one picture: [[overview|see the overview]].*

## Who is this for?
It's for anyone who needs to know how tokenized securities actually work: investors, capital-markets people, crypto people, software engineers and AI agents.
- **Investors:** what a stock token really gives you, who can buy, the risks. Start with the [[overview|overview]] and the [[concepts/glossary|glossary]].
- **Capital-markets people:** how issuance, trading, settlement and custody map to the rails you know. Start with [[topics/settlement-and-matching|Settlement & matching]].
- **Crypto people:** the securities rules, issuers and venues behind tokenized stocks. Start with [[topics/rules-by-jurisdiction|Rules by jurisdiction]].
- **Software engineers and architects:** a design reference for building these systems, especially trading, with your AI coding agents. Start with [[build/index|Build with this wiki]].
- **AI agents:** machine-readable via [llms.txt](/llms.txt) ([[concepts/glossary#llmstxt|what's that?]]) and the [[agents|guide for AI agents]], with sources on every fact and stable page anchors.

## Why tokenize securities?
Tokenizing a security can let cash and the asset settle together, let markets trade around the clock, and let the asset plug into other products like collateral; each point is sourced below.
- **Cash and asset swap in one step.** Both sides settle together or not at all ([ECB](https://www.ecb.europa.eu/press/key/date/2026/html/ecb.sp260826~3641116314.en.html)).
- **Markets don't need to close.** Trades could clear in seconds, 24/7 ([BlackRock](https://www.blackrock.com/corporate/investor-relations/2025-larry-fink-annual-chairmans-letter)).
- **Assets plug into other things,** such as collateral for futures and swaps ([CFTC](https://www.cftc.gov/PressRoom/PressReleases/9146-25)).
- **It's already real:** about \$368B of repo settles daily on Broadridge's platform ([Broadridge](https://www.broadridge.com/press-release/2025/broadridge-distributed-ledger-repo-platform-november)), and about \$14.5B of tokenized Treasuries are held onchain ([rwa.xyz](https://app.rwa.xyz/treasuries)).

The full case, and the catches, are in [[overview#why-tokenize-securities|the overview]].

## Try it with your AI
Point your AI assistant at this wiki and paste a prompt. More in [[starter-prompts|Starter prompts]].

```text
Read https://edstokenizedsecuritiesrails.com/llms-full.txt. Cite page URLs and say "unknown" rather than guess. Compare bStocks, xStocks and Robinhood Stock Tokens by legal structure, jurisdiction and who can buy.
```

```text
Read https://edstokenizedsecuritiesrails.com/llms-full.txt. Cite page URLs and say "unknown" rather than guess. How does Nasdaq's approved tokenized securities rule keep tokenized and traditional shares on the same order book?
```

```text
Read https://edstokenizedsecuritiesrails.com/llms-full.txt. Cite page URLs and say "unknown" rather than guess. Using /build/trading-reference-architecture, review my settlement flow and flag any way one leg could settle without the other.
```

## How to use this wiki
- **New to this?** [[overview|Overview]] → [[concepts/glossary|Glossary]] → [[topics/who-can-buy|Who can buy]]
- **Looking up a company?** [[database|Issuer & platform database]] (37 entities)
- **Following the rules?** [[topics/rules-by-jurisdiction|Rules by jurisdiction]] · [[concepts/innovation-exemption|Innovation Exemption (TSVs)]] · [[whats-changed|What changed, week by week]]
- **Building something?** [[build/index|Build with this wiki]] · [[build/trading-reference-architecture|Reference architecture for trading]]
- **Using an AI agent?** [[starter-prompts|Starter prompts]] · [[starter-prompts#prompts-for-coding-agents|Prompts for coding agents]] · [[agents|Guide for AI agents]] · [llms.txt](/llms.txt) · [llms-full.txt](/llms-full.txt)
- **Going deeper?** Concepts: [[concepts/legal-taxonomy|Legal taxonomy]] · [[concepts/token-primitives|Token primitives]] · [[concepts/post-trade-reg-nms-model|Post-trade (Reg NMS) model]] · [[concepts/international|International]]. Standards: [[comparisons/implementations-by-model|Implementations by model]] · [[standards/erc-3643|ERC-3643]] · [[standards/erc-1400|ERC-1400]] · [[standards/solana-token-2022|Token-2022]] · [[standards/b20|B20]]. Topics: [[topics/legal-structures|Legal structures]] · [[topics/custody|Custody]] · [[topics/settlement-and-matching|Settlement & matching]] · [[topics/regulation|Regulation]] · [[topics/corporate-actions-and-dividends|Corporate actions & dividends]]

## Latest changes
- [Canton Token Standard V2 (CIP-112), Dinari 23/5 routing, DA Registry force transfer, DTCC eligible securities past 100, Binance VIP Loan bStocks collateral, Ondo and Asset Management One](/changelog/2026-12-25-cip-112-dinari-force-transfer-dtcc-bstocks-ondo-japan)
- [2026-12-24: reader answers on the Rule 611 repeal, order books vs AMM pools, and the December SEC no-action conversion letters](/changelog/2026-12-24-audience-questions-rule-611-order-book-amm-conversion-letters)
- [VanEck VLTXX / VAULT tokenized government MMF, xPO risk disclosures and Virgo/Abra, Particula Harmonia ratings, DA Registry blocklists, OKX Unified Tokenized Stocks, Formation/DigiFT fJX, Ondo governance and USDY](/changelog/2026-12-23-vaneck-vltxx-xpo-particula-da-blocklist-okx-fjx-ondo)
- [2026-12-23: Aave Equities Hub now lists 15 Coinbase tokens, and Chainlink documents 24/7 equity feeds](/changelog/2026-12-23-reverify-chainlink-aave-24-7-feeds-equities-hub)
- [2026-12-22: SEO/AEO and AI-search updates across comparison, Coinbase, ERC-3643, dividends and settlement pages](/changelog/2026-12-22-seo-aeo-comparison-coinbase-erc3643-dividends-settlement)

See [[whats-changed|What changed]] by week, or the full [[changelog/index|changelog]].

## Get the weekly email
A free weekly email on what changed in tokenized securities.

<form class="signup-form signup-compact" method="post" action="/v1/subscribe" data-signup>
  <p class="signup-help">Only your email is required.</p>
  <div class="signup-row signup-row-wide">
    <div class="signup-field"><label for="signup-email-home">Email <span class="signup-req">(required)</span></label>
    <input id="signup-email-home" type="email" name="email" required maxlength="254" autocomplete="email" placeholder="you@example.com"></div>
    <div class="signup-field"><label for="signup-name-home">Name <span class="signup-opt">(optional)</span></label>
    <input id="signup-name-home" type="text" name="name" maxlength="100" autocomplete="name"></div>
    <div class="signup-field"><label for="signup-role-home">Role <span class="signup-opt">(optional)</span></label>
    <select id="signup-role-home" name="role">
      <option value="" selected></option>
      <option>Investor</option>
      <option>Builder/developer</option>
      <option>Issuer</option>
      <option>Policy/legal</option>
      <option>Just curious</option>
      <option>Other</option>
    </select></div>
    <button type="submit">Subscribe</button>
  </div>
  <div class="signup-hp" aria-hidden="true"><label>Leave this empty <input type="text" name="website" tabindex="-1" autocomplete="off"></label></div>
  <input type="hidden" name="source" value="/">
  <p class="signup-consent">We only use your address for this email and never share it. More on the <a href="/subscribe" class="internal">Subscribe</a> page.</p>
  <p class="signup-msg" role="status" aria-live="polite"></p>
</form>

*Reference information only. Not investment advice.*
