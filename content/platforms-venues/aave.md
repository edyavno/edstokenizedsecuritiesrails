---
name: Aave
jurisdiction: unknown
product_name: Aave V4 Equities Hub on Base; Aave Horizon RWA market on Ethereum
structure: Non-custodial lending protocol; Equities Hub is an isolated V4 liquidity hub for tokenized-equity collateral; Horizon is a separate, licensed Aave Labs instance forked from V3.3 for permissioned RWA collateral
chains:
- Base (Equities Hub)
- Ethereum (Horizon)
who_can_buy: Equities Hub access is limited to users in eligible jurisdictions outside the U.S., per Aave Labs; Horizon RWA collateral is limited to issuer-allowlisted qualified users, while stablecoin supply is permissionless
num_assets: Fifteen Coinbase B20 tokens live as Equities Hub reserves on Base per Aave's public V4 API on 23 Dec 2026 (the original seven, SPCXc, and NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc and ANTc); Horizon's reserves on 23 Dec 2026 per Aave's public V3 API were ACRED, HINC, JAAA, JTRSY, USCC, USTB, USYC, VBILL, mGLOBAL and mWIN, plus the stablecoins GHO, RLUSD and USDC
structure_short: Lending protocol (Equities Hub + Horizon)
who_can_buy_short: Equities Hub, eligible non-US; Horizon collateral, issuer-allowlisted
last_checked: '2026-12-23'
title: Aave
tags:
- platforms-venues
type: venue
chain:
- Base (Equities Hub)
- Ethereum (Horizon)
status: Equities Hub live on Base from 25 Sep 2026, per Aave Labs; Horizon live on Ethereum from 26 Aug 2025, per Aave Labs. By 23 Dec 2026 the November 2026 proposals to add seven Coinbase tokens and to lower collateral factors were reflected in the live reserves, per Aave's public V4 API.
last_updated: '2026-12-23'
description: Aave is a lending protocol whose Equities Hub on Base accepts some Coinbase tokenized stocks as collateral to borrow USDC.
---

Aave is a lending protocol whose Equities Hub on Base accepts some Coinbase tokenized stocks as collateral to borrow USDC. Its separate Horizon market on Ethereum lets allowlisted holders of tokenized funds and other RWAs borrow stablecoins. Aave sources and Aave's public APIs checked on 23 Dec 2026 do not list Securitize stock tokens, xStocks, Backpack or Ondo equities as Aave collateral.

> [!info] At a glance
> **Type:** venue  
> **Jurisdiction:** unknown  
> **Chain:** Base (Equities Hub), Ethereum (Horizon)  
> **Status:** Equities Hub live on Base from 25 Sep 2026, per Aave Labs; Horizon live on Ethereum from 26 Aug 2025, per Aave Labs. By 23 Dec 2026 the November 2026 proposals to add seven Coinbase tokens and to lower collateral factors were reflected in the live reserves, per Aave's public V4 API.  
> **Last updated:** 2026-12-23  

| Field | Value |
|---|---|
| name | Aave |
| jurisdiction | unknown |
| product_name | Aave V4 Equities Hub on Base; Aave Horizon RWA market on Ethereum |
| structure | Non-custodial lending protocol; Equities Hub is an isolated V4 liquidity hub for tokenized-equity collateral; Horizon is a separate, licensed Aave Labs instance forked from V3.3 for permissioned RWA collateral |
| chains | Base (Equities Hub), Ethereum (Horizon) |
| who_can_buy | Equities Hub access is limited to users in eligible jurisdictions outside the U.S., per Aave Labs; Horizon RWA collateral is limited to issuer-allowlisted qualified users, while stablecoin supply is permissionless |
| num_assets | Fifteen Coinbase B20 tokens live as Equities Hub reserves on Base per Aave's public V4 API on 23 Dec 2026 (the original seven, SPCXc, and NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc and ANTc); Horizon's reserves on 23 Dec 2026 per Aave's public V3 API were ACRED, HINC, JAAA, JTRSY, USCC, USTB, USYC, VBILL, mGLOBAL and mWIN, plus the stablecoins GHO, RLUSD and USDC |

Aave is a non-custodial lending protocol. This page covers two markets that touch tokenized securities: the V4 Equities Hub on Base, which lists [[issuers/coinbase-tokenized-stocks|Coinbase tokenized stocks]], and [[#aave-horizon|Aave Horizon]] on Ethereum, a permissioned RWA market. It is not a complete guide to Aave.

## Equities Hub on Base
Aave Labs said the official Aave V4 deployment on Base, including the Equities Hub, was approved and activated on 25 Sep 2026 ([Aave Labs 180-day report](https://governance.aave.com/t/aave-labs-180-day-report/26342); [Aave](https://aave.com/blog/coinbase-tokenized-stocks)). "Access is limited to users in eligible jurisdictions outside the U.S." The 25 Sep launch post names seven collateral tokens (AAPLc, AMZNc, GOOGLc, METAc, MSFTc, NVDAc, TSLAc) used to borrow USDC, offered under Regulation S only to eligible non-U.S. persons in permitted jurisdictions.

- **Structure:** a dedicated hub isolated from other Aave markets on Base; USDC suppliers explicitly opt into lending against tokenized-equity collateral. One USDC reserve, two spokes: the Mag-7 Spoke (any mix of the equity tokens as collateral, each with its own collateral factor, borrow USDC) and a supply-only Tokenized USDC Spoke. Equities are collateral-only at launch: not borrowable, no equity-against-equity positions ([ARFC, Deploy Aave V4 on Base](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427); [Aave](https://aave.com/blog/coinbase-tokenized-stocks)).
- **Pricing:** Chainlink 24/5 tokenized-equity feeds, published Sunday 20:00 ET to Friday 20:00 ET, holding the last price over weekends and U.S. market holidays; collateral values then do not change and health factor falls only through interest accrual. The market stays open 24/7, except a reserve is paused during corporate actions such as splits until the token multiplier is updated ([Aave](https://aave.com/blog/coinbase-tokenized-stocks)). The 3 Aug 2026 deployment ARFC, updated 21 Sep 2026, called 24/5 an intermediate step, expected Chainlink 24/7 feeds, and said parameters might then be revisited so liquidations could run through the weekend ([ARFC](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427)). Chainlink now documents 24/7 Smoothed Tokenized Equity Feeds for a select set of assets, which keep updating on weekends and US market holidays from an off-hours price derived from perpetual futures markets ([Chainlink](https://docs.chain.link/data-feeds/tokenized-equity-feeds/24-7)). LlamaRisk's 2 Dec 2026 mid-term update said GOOGL, NVDA and TSLA "already run on Chainlink's 24/7 feeds" and the other stock markets stay on 24/5 ([LlamaRisk](https://governance.aave.com/t/llamarisk-mid-term-update-epoch-4/26630)). On 23 Dec 2026, though, Aave's public V4 API showed the GOOGLc, NVDAc and TSLAc reserves priced by the separate feeds named "Coinbase GOOGL", "Coinbase NVDA" and "Coinbase TSLA", and on Base those feeds had no updates between Friday 18 Dec 2026 20:00 ET and Sunday 20 Dec 2026 20:00 ET, while the separate Coinbase GOOGL, NVDA and TSLA 24/7 feeds did update over that weekend ([Aave V4 API](https://api.v4.aave.com/graphql)).
- **Liquidator redemption:** LlamaRisk's pre-listing assessment of the seven launch tokens says secondary-market buyers, including a liquidator that seizes tokens, hold them as unvested holders: economic exposure and transferable, but no redemption right until they complete the issuer's vesting process; no separate onboarding path for a liquidator or lending contract ([Coinbase B20 Equities on Base Assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).
- **Size (2 Nov 2026, Aave Labs October update):** on Base "the market for loans backed by tokenized stocks crossed $9M in deposits and approached $4M in loans"; Aave Labs' figures, not independently verified ([update](https://governance.aave.com/t/al-development-update-october-2026/25979)). Aave Labs' 1 Dec 2026 November update said that on Base "the market for loans backed by tokenized stocks grew to $25M in deposits and a new high of $7.7M in loans" ([November update](https://governance.aave.com/t/al-development-update-november-2026/26595)).

### SPCXc
Coinbase's B20 tokenized form of SpaceX Class A shares, on the same Base stack as the original seven, per LlamaRisk ([Direct-to-AIP, SPCXc](https://governance.aave.com/t/direct-to-aip-asset-listing-spcxc-to-the-aave-v4-equities-hub-on-base/25850)). The opening Aave Labs motivation in that thread calls it "issued by Base" and says SpaceX trades on Nasdaq under the same ticker; that conflicts with LlamaRisk and is not used.
- **15 Oct 2026, 9:36 AM ET:** Aave Labs posted the Direct-to-AIP listing. LlamaRisk supported onboarding with a 55% collateral factor, 6.5% maximum liquidation bonus, 1,000 bps of collateral risk and an add cap of 37,000 SPCXc.
- **27 Oct 2026, 10:41 AM ET:** Aave Labs said AIP #537 had been re-created and voting would start in under an hour. The onchain execution date is not stated.
- **23 Nov 2026, 10:00 AM ET:** LlamaRisk's collateral-factor ARFC lists SPCXc as a live Equities Hub reserve at 55%, the official-forum evidence that it is live ([ARFC](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482); on 23 Dec 2026 SPCXc was still a live reserve, at 53%).
- **Technical assessment (23 Oct 2026, posted 29 Oct, 10:00 AM ET):** technically eligible. A Base-native B20 precompile, not a conventional verified Solidity contract; issuer blocklist; no onchain timelock on admin actions; an operator can change the share-per-token multiplier immediately. The dedicated Chainlink feed is 24/5, with weekend gaps of 49.14 hours and a longest gap of 52.47 hours in the prior month; Chainlink classified its pricing risk as high; 24/7 work in progress. Redemption is restricted to six authorized addresses, so a liquidator would exit through onchain liquidity. No onchain proof of reserves ([assessment](https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943)).

### November 2026 proposals, live by 23 Dec 2026
Two LlamaRisk proposals from November 2026 are reflected in the live reserves. On 23 Dec 2026 Aave's public V4 API listed 15 active Coinbase equity reserves on the Base spoke, all collateral-only: the original seven, SPCXc, and NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc and ANTc ([Aave V4 API](https://api.v4.aave.com/graphql)). The price oracles of those seven added reserves were created on 16 Dec 2026 at 11:33 AM ET. No official Aave post reviewed on 23 Dec 2026 gives an execution date.

| Date (ET) | Asset(s) | Proposal | Status on 23 Dec 2026 |
|---|---|---|---|
| 18 Nov 2026, 3:58 PM | NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc | LlamaRisk: add as collateral-only on the Mag-7 Spoke, on the same Chainlink 24/5 total-return template ([ARFC, expand Coinbase tokenized equities](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441)) | Live reserves |
| 23 Nov 2026, 3:26 AM | ANTc (Anthropic) | Addendum to the same ARFC: collateral-only, 45% collateral factor; a lender reply (23 Nov 2026, 2:38 PM) asked to hold it | Live reserve at 45% |
| 23 Nov 2026, 10:00 AM | MSFTc, AAPLc, GOOGLc, AMZNc, NVDAc, SPCXc (METAc, TSLAc unchanged) | LlamaRisk: lower six of eight live collateral factors ([ARFC, collateral-factor update](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482)) | Live factors match the proposal. Before → after: MSFTc 79% → 65%, AAPLc 78% → 65%, GOOGLc 76% → 65%, AMZNc 73% → 65%, NVDAc 70% → 65%, SPCXc 55% → 53%; METAc and TSLAc stay 65% |
| 26 Nov 2026, 9:04 AM | NFLXc, MSTRc, ANTc | LlamaRisk, after community feedback: NFLXc collateral factor to 60%, MSTRc to 40% with an 8% maximum liquidation bonus and a halved add cap, ANTc add cap lowered to $1 million | Live: NFLXc 60%, MSTRc 40% with 8% bonus, ANTc add cap 10,291 tokens |

- **Votes:** the Snapshot vote on the expansion, covering all seven tokens, ran from 24 to 27 Nov 2026 and closed with 387,176 AAVE for and none against. The Snapshot vote on the collateral-factor update, with the 26 Nov addendum, ran from 29 Nov to 2 Dec 2026 and closed with 397,201 AAVE for and none against ([Snapshot, expand](https://snapshot.box/#/s:aavedao.eth/proposal/0xf17a31524dcdba99714f7e7283f2c05c22050257168f5f18f2fb4eb09e4fe8fd); [Snapshot, collateral factors](https://snapshot.box/#/s:aavedao.eth/proposal/0xc477e52b43154d7cd9fa799e2af87d3fce389172a3da1a21126e8dd926587b66)). Aave Labs' 1 Dec 2026 update still described the six tokens other than ANTc as "set to join" ([November update](https://governance.aave.com/t/al-development-update-november-2026/26595)).
- **As first proposed:** NFLXc 65%, ORCLc 58%, PLTRc 58%, AMDc 49%, NOWc 50%, MSTRc 47%, each with a $5 million add cap; ANTc 45% with a $5.00 million add cap (51,456 tokens). LlamaRisk said ANT had one session of its own trading history, and further early share releases start 15 Dec 2026. See [[issuers/coinbase-tokenized-stocks#anthropic-antc|Coinbase ANTc]] and [[analyses/anthropic-ipo-tokenized-stock-use-case|the Anthropic use case]].
- **Factor sizing:** in V4 the collateral factor is both borrowing limit and liquidation threshold, sized for a 24/5 off-hours fall into the next regular open, plus a 0.5% feed-deviation allowance, the maximum liquidation bonus, and interest over the longest closure (92 hours 35 minutes). Figures are LlamaRisk's as of those posts.

## Aave Horizon
- **Launch (26 Aug 2025):** a lending market on Ethereum, built on Aave Protocol version 3.3, where qualified users borrow stablecoins against issuer-permissioned real-world assets. Launch collateral from Superstate (USTB, USCC) and Centrifuge (JRTSY, JAAA); partners named included Securitize, VanEck, Chainlink and LlamaRisk. Anyone may supply USDC, RLUSD or GHO; RWA aTokens are non-transferable; issuers control whitelisting, KYC and asset management ([Aave](https://aave.com/blog/horizon-launch)).
- **Design:** a licensed, separate Aave Labs instance: only issuer-allowlisted holders can supply RWA collateral, it cannot be borrowed, and only those suppliers can borrow the stablecoins. Chainlink DON bounds, configured with LlamaRisk, reject NAV updates outside set ranges and keep the last valid price; an emergency multisig can then freeze new exposure. Issuers can migrate a position to a new wallet (for example if keys are lost) and can prevent a user from increasing a borrow ([Aave Horizon docs](https://aave.com/docs/aave-v3/horizon)).
- **24 Feb 2026:** Aave Labs said Horizon lets qualified investors borrow against "tokenized securities or tokenized real-world assets," and partners can allow RWAs "including tokenized stocks and ETFs as they are added." A stated design, not a statement that those are listed ([Aave](https://aave.com/blog/horizon-built-for-institutions)).
- **From 14 Aug 2026:** new Horizon assets go through standard DAO governance, not the earlier delegated listing ([Horizon onboarding process](https://governance.aave.com/t/update-on-aave-horizon-asset-onboarding-process/25481)).
- **HINC:** on 18 Aug 2026 Securitize proposed onboarding HINC, the tokenized share class of the Neuberger Securitize High Income Tokenized Fund, as supply-only Horizon collateral; a permissioned Securitize DS Protocol fund token, not a Securitize Stocks entitlement token. LlamaRisk's 15 Sep 2026 assessment supported listing (proposed 55% LTV, 67% liquidation threshold, 8% liquidation bonus) with two pre-activation conditions: a timelock on the token's `MASTER` upgrade role, and formal liquidator SLAs ([HINC ARFC](https://governance.aave.com/t/arfc-onboard-hinc-neuberger-securitize-high-income-tokenized-fund-to-aave-horizon/25500)). Aave Labs' 2 Nov 2026 update said the community approved HINC and mWIN through Snapshot votes ([update](https://governance.aave.com/t/al-development-update-october-2026/25979)). On 24 Nov 2026 Securitize said HINC "is live on @aave Horizon" and eligible investors can use it as collateral to borrow USDC, GHO and RLUSD ([Securitize on X](https://x.com/Securitize/status/2125228557848723756)); that post does not repeat the ARFC's supply-only wording. Aave Labs' 1 Dec 2026 update said mWIN and HINC "went live as collateral on Aave Horizon" ([November update](https://governance.aave.com/t/al-development-update-november-2026/26595)).
- **Not listed:** Aave sources checked on 23 Dec 2026 do not list [[issuers/securitize|Securitize]] stock entitlement tokens, [[issuers/xstocks-backed|xStocks]], [[issuers/backpack|Backpack]] or [[issuers/ondo-global-markets|Ondo]] equities as collateral; Securitize's own launch materials still describe Aave lending as planned. On 23 Dec 2026 Aave's public V3 API listed Horizon's reserves as ACRED, HINC, JAAA, JTRSY, USCC, USTB, USYC, VBILL, mGLOBAL and mWIN, plus GHO, RLUSD and USDC, with no stock tokens ([Aave V3 API](https://api.v3.aave.com/graphql)); the Base V4 spoke listed only Coinbase tokens and USDC.

## Securities-finance blueprint (June 2026)
On 29 Jun 2026, before the Equities Hub launched, Aave Labs published research on how V4 hubs and spokes could host securities-backed lending, repo and securities lending, including a possible higher-risk equities hub and permissioned or jurisdiction-scoped venues enforcing KYC and eligible-asset rules while drawing on shared liquidity. A proposed market structure, not a live product ([Aave](https://aave.com/blog/rebuilding-securities-finance-v4)).

## What this means for holders
- Some Coinbase B20 tokens can be posted as collateral to borrow USDC on the Equities Hub if the holder is in an eligible non-U.S. jurisdiction; the tokens themselves are not borrowable ([Aave](https://aave.com/blog/coinbase-tokenized-stocks); [Aave Labs 180-day report](https://governance.aave.com/t/aave-labs-180-day-report/26342)).
- Weekend and holiday prices are held at the last Chainlink 24/5 print, so a gap at the reopen can move a position's health in one step ([Aave](https://aave.com/blog/coinbase-tokenized-stocks)).
- A liquidator that seizes B20 tokens is, per LlamaRisk, an unvested holder and may not be able to redeem until vesting is completed ([B20 assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).
- By 23 Dec 2026 the November 2026 additions, including ANTc, and the collateral-factor cuts were reflected in the live reserves on Base, per Aave's public V4 API.
- HINC, a tokenized high-yield fund, is live as Horizon collateral per Securitize's 24 Nov 2026 post.

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://aave.com/blog/coinbase-tokenized-stocks>
- <https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427>
- <https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690>
- <https://governance.aave.com/t/direct-to-aip-asset-listing-spcxc-to-the-aave-v4-equities-hub-on-base/25850>
- <https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943>
- <https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441>
- <https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482>
- <https://aave.com/blog/horizon-launch>
- <https://aave.com/blog/horizon-built-for-institutions>
- <https://aave.com/docs/aave-v3/horizon>
- <https://aave.com/blog/rebuilding-securities-finance-v4>
- <https://governance.aave.com/t/update-on-aave-horizon-asset-onboarding-process/25481>
- <https://governance.aave.com/t/arfc-onboard-hinc-neuberger-securitize-high-income-tokenized-fund-to-aave-horizon/25500>
- <https://governance.aave.com/t/al-development-update-october-2026/25979>
- <https://governance.aave.com/t/aave-labs-180-day-report/26342>
- <https://governance.aave.com/t/al-development-update-november-2026/26595>
- <https://governance.aave.com/t/llamarisk-mid-term-update-epoch-4/26630>
- <https://docs.chain.link/data-feeds/tokenized-equity-feeds/24-7>
- <https://snapshot.box/#/s:aavedao.eth>

*Last checked 2026-12-23. Headline fields only; `unknown` means not yet verified from a source.*
