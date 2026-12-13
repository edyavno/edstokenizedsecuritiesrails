---
name: Aave
jurisdiction: unknown
product_name: Aave V4 Equities Hub on Base; Aave Horizon RWA market on Ethereum
structure: Non-custodial lending protocol; Equities Hub is an isolated V4 liquidity hub for tokenized-equity collateral; Horizon is a separate, licensed Aave Labs instance forked from V3.3 for permissioned RWA collateral
chains:
- Base (Equities Hub)
- Ethereum (Horizon)
who_can_buy: Equities Hub access is limited to users in eligible jurisdictions outside the U.S., per Aave Labs; Horizon RWA collateral is limited to issuer-allowlisted qualified users, while stablecoin supply is permissionless
num_assets: Eight Coinbase B20 tokens treated as live Equities Hub reserves in LlamaRisk's 23 Nov 2026 collateral-factor ARFC (the original seven plus SPCXc); Horizon's live collateral set is not fully inventoried from the sources in this ingest
structure_short: Lending protocol (Equities Hub + Horizon)
who_can_buy_short: Equities Hub, eligible non-US; Horizon collateral, issuer-allowlisted
last_checked: '2026-11-25'
title: Aave
tags:
- platforms-venues
type: venue
chain:
- Base (Equities Hub)
- Ethereum (Horizon)
status: Equities Hub live on Base from 25 Sep 2026, per Aave Labs; Horizon live on Ethereum from 26 Aug 2025, per Aave Labs. Several 2026 listing and parameter items below are open proposals, not executed changes.
last_updated: '2026-11-25'
description: Aave is a lending protocol whose Equities Hub on Base accepts some Coinbase tokenized stocks as collateral to borrow USDC.
---

Aave is a lending protocol whose Equities Hub on Base accepts some Coinbase tokenized stocks as collateral to borrow USDC. Its separate Horizon market on Ethereum lets allowlisted holders of tokenized funds and other RWAs borrow stablecoins. Official Aave sources reviewed on 23 Nov 2026 do not list Securitize stock tokens, xStocks, Backpack or Ondo equities as Aave collateral.

> [!info] At a glance
> **Type:** venue  
> **Jurisdiction:** unknown  
> **Chain:** Base (Equities Hub), Ethereum (Horizon)  
> **Status:** Equities Hub live on Base from 25 Sep 2026, per Aave Labs; Horizon live on Ethereum from 26 Aug 2025, per Aave Labs. Several 2026 listing and parameter items below are open proposals, not executed changes.  
> **Last updated:** 2026-11-25  

| Field | Value |
|---|---|
| name | Aave |
| jurisdiction | unknown |
| product_name | Aave V4 Equities Hub on Base; Aave Horizon RWA market on Ethereum |
| structure | Non-custodial lending protocol; Equities Hub is an isolated V4 liquidity hub for tokenized-equity collateral; Horizon is a separate, licensed Aave Labs instance forked from V3.3 for permissioned RWA collateral |
| chains | Base (Equities Hub), Ethereum (Horizon) |
| who_can_buy | Equities Hub access is limited to users in eligible jurisdictions outside the U.S., per Aave Labs; Horizon RWA collateral is limited to issuer-allowlisted qualified users, while stablecoin supply is permissionless |
| num_assets | Eight Coinbase B20 tokens treated as live Equities Hub reserves in LlamaRisk's 23 Nov 2026 collateral-factor ARFC (the original seven plus SPCXc); Horizon's live collateral set is not fully inventoried from the sources in this ingest |

Aave is a non-custodial lending protocol. This page covers two markets that touch tokenized securities: the V4 Equities Hub on Base, which lists [[issuers/coinbase-tokenized-stocks|Coinbase tokenized stocks]], and [[#aave-horizon|Aave Horizon]] on Ethereum, a permissioned RWA market. It is not a complete guide to Aave.

## Equities Hub on Base
Aave Labs said the official Aave V4 deployment on Base, including the Equities Hub, was approved and activated on 25 Sep 2026 ([Aave Labs 180-day report](https://governance.aave.com/t/aave-labs-180-day-report/26342); [Aave](https://aave.com/blog/coinbase-tokenized-stocks)). "Access is limited to users in eligible jurisdictions outside the U.S." The 25 Sep launch post names seven collateral tokens (AAPLc, AMZNc, GOOGLc, METAc, MSFTc, NVDAc, TSLAc) used to borrow USDC, offered under Regulation S only to eligible non-U.S. persons in permitted jurisdictions.

- **Structure:** a dedicated hub isolated from other Aave markets on Base; USDC suppliers explicitly opt into lending against tokenized-equity collateral. One USDC reserve, two spokes: the Mag-7 Spoke (any mix of the equity tokens as collateral, each with its own collateral factor, borrow USDC) and a supply-only Tokenized USDC Spoke. Equities are collateral-only at launch: not borrowable, no equity-against-equity positions ([ARFC, Deploy Aave V4 on Base](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427); [Aave](https://aave.com/blog/coinbase-tokenized-stocks)).
- **Pricing:** Chainlink 24/5 tokenized-equity feeds, published Sunday 20:00 ET to Friday 20:00 ET, holding the last price over weekends and U.S. market holidays; collateral values then do not change and health factor falls only through interest accrual. The market stays open 24/7, except a reserve is paused during corporate actions such as splits until the token multiplier is updated ([Aave](https://aave.com/blog/coinbase-tokenized-stocks)). The 3 Aug 2026 deployment ARFC, updated 21 Sep 2026, called 24/5 an intermediate step, expected Chainlink 24/7 feeds, and said parameters might then be revisited so liquidations could run through the weekend; whether 24/7 feeds are in production is not stated in sources reviewed on 23 Nov 2026 ([ARFC](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427)).
- **Liquidator redemption:** LlamaRisk's pre-listing assessment of the seven launch tokens says secondary-market buyers, including a liquidator that seizes tokens, hold them as unvested holders: economic exposure and transferable, but no redemption right until they complete the issuer's vesting process; no separate onboarding path for a liquidator or lending contract ([Coinbase B20 Equities on Base Assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).
- **Size (2 Nov 2026, Aave Labs October update):** on Base "the market for loans backed by tokenized stocks crossed $9M in deposits and approached $4M in loans"; Aave Labs' figures, not independently verified ([update](https://governance.aave.com/t/al-development-update-october-2026/25979)).

### SPCXc
Coinbase's B20 tokenized form of SpaceX Class A shares, on the same Base stack as the original seven, per LlamaRisk ([Direct-to-AIP, SPCXc](https://governance.aave.com/t/direct-to-aip-asset-listing-spcxc-to-the-aave-v4-equities-hub-on-base/25850)). The opening Aave Labs motivation in that thread calls it "issued by Base" and says SpaceX trades on Nasdaq under the same ticker; that conflicts with LlamaRisk and is not used.
- **15 Oct 2026, 9:36 AM ET:** Aave Labs posted the Direct-to-AIP listing. LlamaRisk supported onboarding with a 55% collateral factor, 6.5% maximum liquidation bonus, 1,000 bps of collateral risk and an add cap of 37,000 SPCXc.
- **27 Oct 2026, 10:41 AM ET:** Aave Labs said AIP #537 had been re-created and voting would start in under an hour. The onchain execution date is not stated.
- **23 Nov 2026, 10:00 AM ET:** LlamaRisk's collateral-factor ARFC lists SPCXc as a live Equities Hub reserve at 55%, the official-forum evidence that it is live ([ARFC](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482), an open proposal, below).
- **Technical assessment (23 Oct 2026, posted 29 Oct, 10:00 AM ET):** technically eligible. A Base-native B20 precompile, not a conventional verified Solidity contract; issuer blocklist; no onchain timelock on admin actions; an operator can change the share-per-token multiplier immediately. The dedicated Chainlink feed is 24/5, with weekend gaps of 49.14 hours and a longest gap of 52.47 hours in the prior month; Chainlink classified its pricing risk as high; 24/7 work in progress. Redemption is restricted to six authorized addresses, so a liquidator would exit through onchain liquidity. No onchain proof of reserves ([assessment](https://governance.aave.com/t/tokenized-space-exploration-technologies-corp-shares-spcxc-on-aave-base-assessments/25943)).

### Open proposals as of 23 Nov 2026
Proposals on the official Aave forum, not stated as executed.

| Date (ET) | Asset(s) | Proposal | Collateral factor | Status |
|---|---|---|---|---|
| 18 Nov 2026, 3:58 PM | NFLXc, ORCLc, PLTRc, AMDc, NOWc, MSTRc | LlamaRisk: add as collateral-only on the Mag-7 Spoke, on the same Chainlink 24/5 total-return template, $5 million add caps each ([ARFC, expand Coinbase tokenized equities](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441)) | 65% (NFLXc) down to 47% (MSTRc) | Proposed |
| 23 Nov 2026, 3:26 AM | ANTc (Anthropic) | Addendum to the same ARFC: collateral-only, 6.5% maximum liquidation bonus, 10% collateral risk, $5.00 million add cap (51,456 tokens) | 45% | Proposed; a lender reply (23 Nov 2026, 2:38 PM) asked to hold it |
| 23 Nov 2026, 10:00 AM | MSFTc, AAPLc, GOOGLc, AMZNc, NVDAc, SPCXc (METAc, TSLAc unchanged) | LlamaRisk: lower six of eight live factors ([ARFC, collateral-factor update](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482)) | Current → proposed: MSFTc 79%, AAPLc 78%, GOOGLc 76%, AMZNc 73%, NVDAc 70% → 65%; SPCXc 55% → 53%; METAc and TSLAc stay 65% | Proposed; would not liquidate existing positions |

- **ANTc:** ANT had one session of its own trading history, so the factor sits below stand-in estimates; further early share releases start 15 Dec 2026. The lender reply asked to hold ANTc until after the 15 Dec release and first earnings, or stage a smaller cap and earlier review. The addendum says the ANTc and MSTRc feeds are live and the other five were not yet deployed ([ARFC](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441)). See [[issuers/coinbase-tokenized-stocks#anthropic-antc|Coinbase ANTc]] and [[analyses/anthropic-ipo-tokenized-stock-use-case|the Anthropic use case]].
- **Factor sizing:** in V4 the collateral factor is both borrowing limit and liquidation threshold, sized for a 24/5 off-hours fall into the next regular open, plus a 0.5% feed-deviation allowance, the maximum liquidation bonus, and interest over the longest closure (92 hours 35 minutes). Figures are LlamaRisk's as of that post, not confirmed onchain here.

## Aave Horizon
- **Launch (26 Aug 2025):** a lending market on Ethereum, built on Aave Protocol version 3.3, where qualified users borrow stablecoins against issuer-permissioned real-world assets. Launch collateral from Superstate (USTB, USCC) and Centrifuge (JRTSY, JAAA); partners named included Securitize, VanEck, Chainlink and LlamaRisk. Anyone may supply USDC, RLUSD or GHO; RWA aTokens are non-transferable; issuers control whitelisting, KYC and asset management ([Aave](https://aave.com/blog/horizon-launch)).
- **Design:** a licensed, separate Aave Labs instance: only issuer-allowlisted holders can supply RWA collateral, it cannot be borrowed, and only those suppliers can borrow the stablecoins. Chainlink DON bounds, configured with LlamaRisk, reject NAV updates outside set ranges and keep the last valid price; an emergency multisig can then freeze new exposure. Issuers can migrate a position to a new wallet (for example if keys are lost) and can prevent a user from increasing a borrow ([Aave Horizon docs](https://aave.com/docs/aave-v3/horizon)).
- **24 Feb 2026:** Aave Labs said Horizon lets qualified investors borrow against "tokenized securities or tokenized real-world assets," and partners can allow RWAs "including tokenized stocks and ETFs as they are added." A stated design, not a statement that those are listed ([Aave](https://aave.com/blog/horizon-built-for-institutions)).
- **From 14 Aug 2026:** new Horizon assets go through standard DAO governance, not the earlier delegated listing ([Horizon onboarding process](https://governance.aave.com/t/update-on-aave-horizon-asset-onboarding-process/25481)).
- **HINC:** on 18 Aug 2026 Securitize proposed onboarding HINC, the tokenized share class of the Neuberger Securitize High Income Tokenized Fund, as supply-only Horizon collateral; a permissioned Securitize DS Protocol fund token, not a Securitize Stocks entitlement token. LlamaRisk's 15 Sep 2026 assessment supported listing (proposed 55% LTV, 67% liquidation threshold, 8% liquidation bonus) with two pre-activation conditions: a timelock on the token's `MASTER` upgrade role, and formal liquidator SLAs ([HINC ARFC](https://governance.aave.com/t/arfc-onboard-hinc-neuberger-securitize-high-income-tokenized-fund-to-aave-horizon/25500)). Aave Labs' 2 Nov 2026 update said the community approved HINC and mWIN through Snapshot votes ([update](https://governance.aave.com/t/al-development-update-october-2026/25979)). On 24 Nov 2026 Securitize said HINC "is live on @aave Horizon" and eligible investors can use it as collateral to borrow USDC, GHO and RLUSD ([Securitize on X](https://x.com/Securitize/status/2125228557848723756)); that post does not repeat the ARFC's supply-only wording.
- **Not listed:** official Aave sources reviewed on 23 Nov 2026 do not list [[issuers/securitize|Securitize]] stock entitlement tokens, [[issuers/xstocks-backed|xStocks]], [[issuers/backpack|Backpack]] or [[issuers/ondo-global-markets|Ondo]] equities as collateral; Securitize's own launch materials still describe Aave lending as planned.

## Securities-finance blueprint (June 2026)
On 29 Jun 2026, before the Equities Hub launched, Aave Labs published research on how V4 hubs and spokes could host securities-backed lending, repo and securities lending, including a possible higher-risk equities hub and permissioned or jurisdiction-scoped venues enforcing KYC and eligible-asset rules while drawing on shared liquidity. A proposed market structure, not a live product ([Aave](https://aave.com/blog/rebuilding-securities-finance-v4)).

## What this means for holders
- Some Coinbase B20 tokens can be posted as collateral to borrow USDC on the Equities Hub if the holder is in an eligible non-U.S. jurisdiction; the tokens themselves are not borrowable ([Aave](https://aave.com/blog/coinbase-tokenized-stocks); [Aave Labs 180-day report](https://governance.aave.com/t/aave-labs-180-day-report/26342)).
- Weekend and holiday prices are held at the last Chainlink 24/5 print, so a gap at the reopen can move a position's health in one step ([Aave](https://aave.com/blog/coinbase-tokenized-stocks)).
- A liquidator that seizes B20 tokens is, per LlamaRisk, an unvested holder and may not be able to redeem until vesting is completed ([B20 assessments](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)).
- Proposed additions, including ANTc, and proposed collateral-factor cuts were not stated as executed as of 23 Nov 2026.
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

*Last checked 2026-11-25. Headline fields only; `unknown` means not yet verified from a source.*
