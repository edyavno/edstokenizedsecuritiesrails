---
name: Superstate Opening Bell
jurisdiction: unknown
product_name: Tokenized company shares (e.g. GLXY)
structure: Actual company shares (e.g. Galaxy Class A common)
chains:
- Ethereum
- Solana
who_can_buy: KYC-verified investors in self-custody wallets
num_assets: 3 on RWA.xyz
structure_short: Issuer shares, TA record
who_can_buy_short: KYC'd investors
last_checked: '2026-12-23'
title: Superstate Opening Bell
tags:
- issuers
type: issuer
chain:
- Ethereum
- Solana
status: live
last_updated: '2026-12-23'
description: Superstate Opening Bell puts real company shares on a blockchain, with Superstate, an SEC-registered transfer agent, keeping the official register.
---

Superstate Opening Bell puts real company shares on a blockchain, with Superstate, an SEC-registered transfer agent, keeping the official register. Galaxy (GLXY) Class A stock is tokenized on Solana this way, for KYC-checked investors.

> [!info] At a glance
> **Type:** issuer  
> **Jurisdiction:** unknown  
> **Chain:** Ethereum, Solana  
> **Status:** live  
> **Last updated:** 2026-12-23  

| Field | Value |
|---|---|
| name | Superstate Opening Bell |
| jurisdiction | unknown |
| product_name | Tokenized company shares (e.g. GLXY) |
| structure | Actual company shares (e.g. Galaxy Class A common) |
| chains | Ethereum, Solana |
| who_can_buy | KYC-verified investors in self-custody wallets |
| num_assets | 3 on RWA.xyz |

Galaxy (GLXY) Class A common stock is tokenized on [[concepts/glossary#solana|Solana]] via Opening Bell; Superstate, an SEC-registered [[concepts/glossary#transfer-agent|transfer agent]], updates ownership records ([Galaxy](https://www.galaxy.com/newsroom/galaxy-superstate-launch-glxy-tokenized-public-shares); [Superstate docs](https://docs.superstate.com/investors/tokenized-equities)).

Superstate acts as SEC-registered transfer agent and keeps the cap table onchain ([Superstate](https://www.superstate.com/opening-bell)). Galaxy's research describes [[concepts/glossary#allowlist|allowlisted]] self-custody and transfer-agent mechanics ([Galaxy](https://www.galaxy.com/insights/research/tokenized-glxy)); launch exhibit on EDGAR ([SEC](https://www.sec.gov/Archives/edgar/data/1859392/000185939225000052/galaxyxsuperstateoblaunchf.htm)).

## FundOS: a registered fund's official register (Nov 2026)
Superstate's FundOS platform now also runs a registered fund. Invesco's Stablecoin Reserves Onchain Fund (IROXX), a Rule 2a-7 government money market fund launched 17 Nov 2026 and aimed at stablecoin reserves, is the first publicly registered fund on FundOS ([Invesco](https://www.prnewswire.com/news-releases/invesco-launches-the-invesco-stablecoin-reserves-onchain-fund-bringing-invescos-established-liquidity-management-onchain-302941734.html)). It is a fund, not a stock, but its prospectus spells out the register design ([IROXX prospectus, 485BPOS](https://www.sec.gov/Archives/edgar/data/205007/000110465926117813/tm2627770d1_485bpos.htm)):
- Superstate, as sub-transfer agent, keeps the official record. The Ethereum token records "together with an off-chain register associating wallet addresses with shareholder personal identifying information, will constitute the official shareholder register."
- Only wallets on an allowlist can hold shares. Superstate's smart contracts enforce transfer restrictions, can freeze shares, and can burn and re-mint them if a holder loses control of the wallet.
- Orders must reach Superstate by 5:00 p.m. ET for that day's NAV; purchases in USDC go through a third-party intermediary, and holders pay gas for their own transactions.

## VanEck VLTXX / VAULT: a registered government money market fund on FundOS (22 Dec 2026)
On 22 Dec 2026 VanEck announced the launch of the VanEck Automated U.S. Government Liquidity Trust (VLTXX), a tokenized government money market fund whose onchain shares are called VAULT tokens, one VAULT token per VLTXX share ([Superstate](https://superstate.com/newsroom/vaneck-launches-tokenized-money-market-fund-vltxx-deepening-its-capabilities-where-traditional-and-digital-assets-converge)).
- **Registered fund, stablecoin-reserve design.** Its summary prospectus (21 Dec 2026) says the fund intends to qualify as a Rule 2a-7 government money market fund and invests only in eligible reserve assets that payment stablecoin issuers may hold under the GENIUS Act: cash, U.S. Treasury securities with a remaining maturity of 93 days or less, and overnight repos collateralized by Treasuries. It seeks a stable $1.00 NAV and has a 0.20% fee and a $1,000 initial minimum ([SEC summary prospectus](https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm)).
- **Register.** Superstate Services LLC is the fund's digital transfer agent ("Co-Transfer Agent"). The blockchain records, the off-chain register linking wallets to shareholder identity and any book-entry shares together form the official record of ownership, reconciled at least daily. Only allowlisted wallets can hold tokenized shares, and shares can also be held in book-entry form. The prospectus says it is "anticipated" that shares will be recorded on Ethereum ([SEC summary prospectus](https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm)).
- **Gas and stablecoin settlement.** The co-transfer agent bears blockchain fees for transactions the fund or it initiates (share issuance, allowlist updates, dividend reinvestment); shareholders bear fees for transactions they initiate, including redemptions and peer-to-peer transfers. Purchases and redemptions can use U.S. dollars or a settlement stablecoin, currently USDC, with conversion by a third-party provider ([SEC summary prospectus](https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm); [VanEck](https://www.vaneck.com/us/en/investments/automated-us-government-liquidity-trust-vltxx/)).
- **Size.** VanEck's fund page shows an inception date of 21 Dec 2026 and net assets of $10.00M as of 22 Dec 2026 ([VanEck](https://www.vaneck.com/us/en/investments/automated-us-government-liquidity-trust-vltxx/)).

## Exposure on Solana (announced 16 Nov 2026)
Superstate, Formation (described in the release as "Formation by Orca") and Corda announced Exposure, which the release calls the official Solana RWA Launchpad. It is a design, not a live product: as of the release, no Exposure Token was live, and the first was "expected to go live in the coming weeks" ([Superstate](https://superstate.com/newsroom/superstate-formation-and-corda-join-forces-to-launch-exposure-the-official-solana-rwa-launchpad)).
- **Permissioned at the edges.** Third-party issuers mint each Exposure Token against tokenized real-world assets, at launch funds tokenized with Superstate. Only authorized non-US persons can mint and burn ([Superstate](https://superstate.com/newsroom/superstate-formation-and-corda-join-forces-to-launch-exposure-the-official-solana-rwa-launchpad); [Exposure](https://exposuretokens.com/)).
- **Open in the middle.** Once minted, Exposure Tokens "are permissionless": they can trade on Solana DEXs and be used in lending markets, vaults and Earn products ([Exposure](https://exposuretokens.com/)).
- **What a holder has.** The disclaimer says holders "have no claim on any backed asset, on the issuer, or on Superstate," and tokens "may trade at prices that differ from the value of any backed asset." Superstate says it is only a technology provider here and does not act as transfer agent for Exposure Tokens ([Superstate](https://superstate.com/newsroom/superstate-formation-and-corda-join-forces-to-launch-exposure-the-official-solana-rwa-launchpad)).

## APRIME: an Apollo-linked credit fund (3 Dec 2026)
On 3 Dec 2026 Superstate announced APRIME, an open-ended fund managed by Superstate Advisers LLC that gives qualified purchasers access to Apollo's rated, multi-asset structured-credit program, Apollo Multi-Asset Prime Securities (AMAPS), with daily subscriptions and redemptions. Shares come in traditional book-entry form or as tokens on Tempo, Solana and Ethereum, built on Superstate's FundOS platform. Superstate Services LLC is the transfer agent; for tokenized shares it records ownership onchain in its own recordkeeping system, and the release says holders can transfer them among allowlisted wallets and, "as integrations go live," use them as collateral in approved DeFi venues. Apollo gives limited, non-discretionary sub-advisory services and says it does not market or endorse the fund ([Superstate](https://superstate.com/newsroom/superstate-launches-the-first-fund-dedicated-to-apollo-multi-asset-prime-securities)). This is a private fund for qualified purchasers, not a stock token.

## Proxy voting through Broadridge (15 Dec 2026)
Superstate's digital transfer agent clients will be able to use [[infrastructure/broadridge|Broadridge]]'s proxy voting, shareholder communications and annual meeting services, so issuers can plan votes before they issue shares onchain; it extends the work done for Galaxy's annual meeting. Robert Leshner, Superstate's CEO: "Superstate issues the real registered shares and Broadridge handles the proxy" ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities)).

## Buyer checklist facts (checked 9 Dec 2026, updated 12 Dec 2026)

- **Exit.** "Unlike funds, burning equity tokens does not trigger a payout. To sell your tokens you must use a supported DEX (if available)." Tokens can be converted back into book-entry shares ([Superstate docs](https://docs.superstate.com/investors/tokenized-equities)).
- **Trading.** "Investors cannot trade directly on Superstate"; the investor portal links to supported decentralized exchanges ([Superstate docs](https://docs.superstate.com/issuers/opening-bell)). Trading hours and the off-hours price source are not stated.
- **Register.** Superstate says it "maintains an SEC-compliant shareholder registry across book-entry holdings, tokenized holdings, and integrated DeFi protocols" ([Superstate docs](https://docs.superstate.com/issuers/opening-bell)). No independent audit or attestation of the register was found.
- **Rights.** Superstate says shares issued directly to investors are recorded in the investor's name and "carry the same economic and governance rights as traditional shares" ([Superstate docs](https://docs.superstate.com/issuers/opening-bell)). Superstate's docs do not describe how dividends and votes reach token holders, but Exodus filed its Digital Transfer Agency Agreement with Superstate (dated 8 Aug 2025) as a 10-K exhibit. It says dividends are paid "in cash or additional Shares (or other agreed to form, such as stablecoins, in the future), at the election of each shareholder, as determined by the Issuer's Board of Directors", that "Superstate will coordinate with the RTA to process dividends, payments, and tax forms", and that Superstate "will coordinate with the RTA to enable shareholder communication and proxy material distribution" ([Exodus–Superstate agreement](https://www.sec.gov/Archives/edgar/data/1821534/000182153426000009/digitaltransferagencyagree.htm)). That is one issuer's agreement; others may differ. Broadridge said on 6 Apr 2026 that Galaxy would use its on-chain proxy voting, recorded on Broadridge's Avalanche-based chain, for its May annual meeting ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-live-with-on-chain-governance)).

## What this means for holders
- Tokenized GLXY is the actual Class A share recorded by Superstate as SEC-registered [[concepts/glossary#transfer-agent|transfer agent]]: a [[concepts/glossary#native-token|native token]], not a [[concepts/glossary#wrapper|wrapper]] ([Galaxy](https://www.galaxy.com/newsroom/galaxy-superstate-launch-glxy-tokenized-public-shares)).
- You need [[concepts/glossary#kyc|KYC]] and a self-custody [[concepts/glossary#wallet|wallet]] ([Superstate docs](https://docs.superstate.com/investors/tokenized-equities)).

*Reference information only, not investment advice.*

## Sources
Public originals for the facts on this page.

- <https://www.galaxy.com/newsroom/galaxy-superstate-launch-glxy-tokenized-public-shares>
- <https://investor.galaxy.com/ir-resources/tokenized-glxy-shares>
- <https://docs.superstate.com/investors/tokenized-equities>
- <https://app.rwa.xyz/stocks>
- <https://zerion.io/blog/best-tokenized-stock-platforms/>
- <https://www.superstate.com/opening-bell>
- <https://www.galaxy.com/insights/research/tokenized-glxy>
- <https://www.sec.gov/Archives/edgar/data/1859392/000185939225000052/galaxyxsuperstateoblaunchf.htm>
- <https://www.prnewswire.com/news-releases/invesco-launches-the-invesco-stablecoin-reserves-onchain-fund-bringing-invescos-established-liquidity-management-onchain-302941734.html>
- <https://www.sec.gov/Archives/edgar/data/205007/000110465926117813/tm2627770d1_485bpos.htm>
- <https://superstate.com/newsroom/superstate-formation-and-corda-join-forces-to-launch-exposure-the-official-solana-rwa-launchpad>
- <https://exposuretokens.com/>
- <https://superstate.com/newsroom/superstate-launches-the-first-fund-dedicated-to-apollo-multi-asset-prime-securities>
- <https://docs.superstate.com/issuers/opening-bell>
- <https://www.sec.gov/Archives/edgar/data/1821534/000182153426000009/digitaltransferagencyagree.htm>
- <https://www.broadridge.com/press-release/2026/broadridge-live-with-on-chain-governance>
- <https://www.broadridge.com/press-release/2026/broadridge-and-superstate-to-collaborate-on-tokenized-securities>
- <https://www.sec.gov/Archives/edgar/data/1137360/000113736026001169/vaneckautomatedusgovernmen.htm>
- <https://www.vaneck.com/us/en/investments/automated-us-government-liquidity-trust-vltxx/>
- <https://superstate.com/newsroom/vaneck-launches-tokenized-money-market-fund-vltxx-deepening-its-capabilities-where-traditional-and-digital-assets-converge>

*Last checked 2026-12-23. Headline fields only; `unknown` means not yet verified from a source.*
