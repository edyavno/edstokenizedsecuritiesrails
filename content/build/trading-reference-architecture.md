---
title: Reference architecture for trading tokenized securities
type: build
description: 'How a tokenized securities trading system works end to end: KYC allowlists, order matching (CLOB, RFQ, AMM), token compliance hooks, settlement and custody.'
tags:
- build
last_checked: '2026-12-22'
sources:
- https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf
- https://eips.ethereum.org/EIPS/eip-3643
- https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer
- https://docs.alpaca.markets/us/docs/tokenization-guide-for-authorized-participant
- https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html
- https://www.sec.gov/comments/S7-2026-30/s7202630-1120639-3987647.pdf
- https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf
- https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf
- https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/
- https://group.boerse-stuttgart.com/en/seturion/
- https://github.com/SwarmMarkets/open-dotc
- https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals
- https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities
- https://blog.digitalasset.com/press-release/openassets-and-digital-asset-partner
- https://www.theblock.co/news/business/2026-11-09-nyse-settle-tokenized-stocks-avalanche-planned-24-7-market-436208
- https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats
- https://www.avalanche.com/about/blog/avalanche-is-bringing-settlement-up-to-the-speed-of-trading
- https://www.coindesk.com/business/2026/11/09/nyse-picks-avalanche-to-settle-tokenized-stocks-amid-wall-street-s-blockchain-race
- https://www.formationsecurities.com/notice.pdf
- https://ondo.finance/blog/ondo-bridge-adds-fcat-as-required-verifier
- https://www.okx.com/en-us/learn/okxice-tsv-launch
- https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live
- https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf
- https://docs.chain.link/data-streams/rwa-streams/24-5-us-equities-user-guide
- https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks
- https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427
- https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482
- https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability
- https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf
- https://ondo.finance/blog/ondo-stocks-as-collateral-on-spout
- https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-to-connect-with-solana
- https://investors.securitize.io/news/news-details/2026/Securitize-and-Ethena-Launch-100-Million-Liquidity-Facility-for-BlackRocks-BUIDL/default.aspx
- https://optimism.io/blog/xstocks-native-op-mainnet-ether-fi-launch
- https://www.avalanche.com/originals/the-invisible-layer-of-global-financial-infrastructure/
- https://www.youtube.com/watch?v=c8VAgn88uqs
- https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf
- https://docs.ondo.finance/ondo-stocks/off-hours-trading
- https://x.com/Backpack/status/2125212578670637316
- https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement
- https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690
- https://www.sec.gov/comments/4-927/4927-1161699-4108566.pdf
- https://x.com/RobinhoodCrypto/status/2127817905492443285
- https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/
- https://alpaca.markets/blog/wintermute-joins-alpacas-instant-tokenization-network-to-expand-liquidity-for-tokenized-us-equities/
- https://files.brokercheck.finra.org/firm/firm_288202.pdf
- https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs
- https://www.cftc.gov/csl/26-16/download
- https://www.blackrock.com/us/individual/literature/whitepaper/smart-contract-blockchains.pdf
- https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10
- https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats
- https://alpaca.markets/blog/short-to-mint-itn-weekend-liquidity/
- https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html
- https://docs.digitalasset.com/registry/features/allowlist
- https://developers.circle.com/stablecoins/canton-registry
- https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade
- https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/
---

This reference architecture shows how a tokenized stock trading system fits together, from investor onboarding to updating the official record.

## What are the core layers of a tokenized securities trading system?

A tokenized securities trading stack has four layers: Access (KYC/onboarding, identity registry or allowlist, wallets and keys), Trading (onchain permissioned pool or hybrid offchain matching, plus oracle and halt controller), Asset (token contract with compliance hook and cash token such as a stablecoin or tokenized deposit), and Records (mint/redeem and reconciliation, transfer agent/register or custodian, and corporate-actions multiplier).

<a href="/diagrams/explainer/ledger-and-trade-wide.png" title="Open full size"><img src="/diagrams/explainer/ledger-and-trade-wide.png" alt="The shared ledger and one trade, end to end. One shared ledger: issuer / TA, KYC provider, identity registry, token contract, venue, oracle, wallet holder and cash issuer (stablecoin or tokenized deposit) all connect to the same ledger; everyone works from the same record. One trade in five steps: Order: order book, RFQ or onchain pool. Match: oracle: open? price fresh? Halted: rejected. Check: both wallets eligible; both legs usually prefunded. Atomic swap: token and cash swap at once: both legs or neither. Record: balances update at once; native: the register; wrapped: reconcile. Reference information only. Not investment advice." width="1920" height="1080" loading="lazy" style="width:100%;height:auto"></a>

*Illustrated overview: the shared ledger and one trade, end to end. The text diagrams below give the detail.*

## End-to-end components
```mermaid
flowchart LR
    subgraph Access["1 · Access"]
      KYC["KYC /<br/>onboarding"] --> REG["Identity registry<br/>/ allowlist"]
      WAL["Wallets<br/>and keys"]
    end
    subgraph Trading["2 · Trading"]
      VEN["Onchain venue:<br/>permissioned pool"]
      HYB["Hybrid:<br/>offchain match"]
      ORA["Oracle and<br/>halt controller"]
    end
    subgraph Asset["3 · Asset"]
      TOK["Token contract<br/>+ compliance hook"]
      CASH["Cash token: stablecoin<br/>or tokenized deposit"]
    end
    subgraph Records["4 · Records"]
      MR["Mint / redeem<br/>+ reconciliation"]
      TA["Transfer agent / register<br/>or custodian"]
      CA["Corporate actions:<br/>multiplier"]
    end
    WAL --> VEN
    WAL --> HYB
    ORA --> VEN
    VEN --> TOK
    HYB --> TOK
    TOK --> REG
    VEN --> CASH
    TOK --> TA
    MR --> TOK
    MR --> TA
    CA --> TOK
    CA --> ORA
    classDef access fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef trading fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef asset fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef records fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class KYC,REG,WAL access
    class VEN,HYB,ORA trading
    class TOK,CASH asset
    class MR,TA,CA records
    style Access fill:#eff6ff,stroke:#2563eb
    style Trading fill:#fffbeb,stroke:#d97706
    style Asset fill:#f0fdf4,stroke:#16a34a
    style Records fill:#f5f3ff,stroke:#7c3aed
```
Terms: [[concepts/glossary#kyc|KYC]] · [[concepts/glossary#allowlist|allowlist]] · [[concepts/glossary#wallet|wallets]] · [[concepts/glossary#admin-keys|keys]] · [[concepts/glossary#permissioned-pool|permissioned pool]] · [[concepts/glossary#hybrid-matching|hybrid matching]] · [[concepts/glossary#onchain--offchain|offchain]] · [[concepts/glossary#oracle|oracle]] · [[concepts/glossary#halt|halt]] · [[concepts/glossary#compliance-hook|compliance hook]] · [[concepts/glossary#stablecoin|stablecoin]] · [[concepts/glossary#tokenized-deposit|tokenized deposit]] · [[concepts/glossary#mint|mint]] · [[concepts/glossary#redeem|redeem]] · [[concepts/glossary#reconciliation|reconciliation]] · [[concepts/glossary#transfer-agent|transfer agent]] · [[concepts/glossary#custodian|custodian]] · [[concepts/glossary#corporate-action|corporate actions]] · [[concepts/glossary#multiplier|multiplier]]

Colors: **blue** = access, **amber** = trading, **green** = asset and cash, **purple** = records.

## One trade, end to end
```mermaid
sequenceDiagram
    autonumber
    participant I as Investor<br/>wallet
    participant K as KYC /<br/>registry
    participant O as Oracle +<br/>halt control
    participant V as Venue: pool<br/>or matcher
    participant T as Stock token<br/>+ compliance
    participant C as Cash<br/>token
    participant R as Transfer<br/>agent
    rect rgb(219, 234, 254)
    Note over I,K: Onboard
    I->>K: onboard
    K-->>I: wallet allowlisted
    end
    rect rgb(254, 243, 199)
    Note over I,O: Order and pre-trade checks
    I->>V: order or swap
    V->>O: symbol open?<br/>price fresh?
    O-->>V: open / halted
    end
    alt halted or stale
        V-->>I: reject
    else open
        rect rgb(220, 252, 231)
        Note over V,C: Settle: atomic DvP, both legs or neither
        V->>T: canTransfer<br/>(seller, buyer)?
        T->>K: both verified?
        K-->>T: yes
        V->>T: deliver stock token
        V->>C: deliver cash
        end
        rect rgb(237, 233, 254)
        Note over T,R: Record
        T-->>R: transfer event
        Note over R: update<br/>register,<br/>reconcile
        end
    end
```
Terms: [[concepts/glossary#dvp|DvP]] · [[concepts/glossary#atomic-settlement|atomic settlement]] · [[concepts/glossary#oracle|oracle]] · [[concepts/glossary#halt|halted]] · [[concepts/glossary#compliance-hook|compliance]] · [[concepts/glossary#transfer-agent|transfer agent]] · [[concepts/glossary#reconciliation|reconcile]]

Phases: **blue** = onboard, **amber** = order and checks, **green** = atomic settlement, **purple** = record. Same colors as the component map above.

## Components
| Component | What it does |
|---|---|
| Token contract + [[concepts/glossary#compliance-hook|compliance hook]] | Only eligible wallets can hold or receive (for example ERC-3643, or a Solana Token-2022 transfer hook) |
| [[concepts/glossary#mint|Mint]] / [[concepts/glossary#redeem|redeem]] + [[concepts/glossary#reconciliation|reconciliation]] | Supply matches real shares ([[#primary-market-mint-and-redeem-broker-custodied-model|how mint and redeem work]]) |
| Venue ([[concepts/glossary#permissioned-pool|permissioned pool]] or [[concepts/glossary#hybrid-matching|hybrid]]) | Matches and settles trades ([[#how-do-tokenized-stock-venues-match-and-settle-trades|six designs]]) |
| [[concepts/glossary#oracle|Oracle]] + [[concepts/glossary#halt|halt]] control | Fresh prices; stop when the stock is halted. A permissioned AMM can instead price from the pool formula and use offchain market data only to pause trading |
| [[concepts/glossary#transfer-agent|Transfer agent]] / register | The official record stays in sync with the chain ([[#issuer-sponsored-register-permissions-and-recovery|issuer-sponsored register]]) |

## Key rules
1. Only allowlisted wallets ever receive the stock token ([ERC-3643](https://eips.ethereum.org/EIPS/eip-3643)).
2. Both legs of a trade settle or neither does ([[concepts/glossary#atomic-settlement|atomic settlement]]).
3. No trading while the primary exchange has the stock halted ([SEC order](https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf)).

> [!note] vs traditional trading infrastructure
> Traditional trading uses broker order routing, exchange order books or RFQ, CCP netting and T+1 settlement at DTC, with eligibility enforced by brokers and the transfer agent. Tokenized rails move eligibility into the token, settle atomically and run 24/7. See [[topics/settlement-and-matching|Settlement & matching]] and [[concepts/post-trade-reg-nms-model|Post-trade (Reg NMS) model]].

## Primary market: mint and redeem (broker-custodied model)
Before a backed stock token can trade, a large firm swaps real shares for new tokens. On Alpaca's Instant Tokenization Network (ITN), the broker-side system several issuers plug into, the [[concepts/glossary#authorized-participant|authorized participant]] (AP) holds shares in its Alpaca account, Alpaca moves the shares, and the issuer checks the wallet and mints or burns. The ITN mint API accepts the issuer values binance, coinbase, ondo, st0x and xstocks; that shows they are set up as ITN issuers, not which firm holds every backing share ([Alpaca mint API](https://docs.alpaca.markets/us/reference/posttokenizationmintbroker)).

**Mint** ([AP guide](https://docs.alpaca.markets/us/docs/tokenization-guide-for-authorized-participant); [issuer guide](https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer)):
1. The AP sends a mint request (issuer, network, quantity, wallet, optional `Idempotency-Key`) to `POST /v1/accounts/{account_id}/tokenization/mint`.
2. Alpaca checks the AP is authorized and holds the shares.
3. Alpaca submits the request to the issuer, which checks the wallet is registered to the AP and the token exists on that network.
4. Alpaca moves the shares from the AP's account to the issuer's designated Alpaca account.
5. Alpaca confirms the transfer to the issuer.
6. The issuer deposits the tokens in the AP's wallet and calls back with the wallet and transaction hash.

**Redeem** ([redeem API](https://docs.alpaca.markets/us/reference/posttokenizationredeem)):
7. The AP sends tokens to the issuer's redemption wallet.
8. The issuer removes them from circulation and calls Alpaca's redeem endpoint with the quantity and transaction hash.
9. Alpaca moves the shares back from the issuer's account to the AP's account.

Terms: [[concepts/glossary#mint|mint]] · [[concepts/glossary#redeem|redeem]] · [[concepts/glossary#wallet|wallet]] · [[concepts/glossary#custodian|custodian]]

- **No double mints:** the same `Idempotency-Key` with the same body replays the first response; a different body gets a 422 ([mint API](https://docs.alpaca.markets/us/reference/posttokenizationmintbroker)). Issuers treat Alpaca's `tokenization_request_id` as an idempotency key, so a repeated delivery mints at most once.
- **Precision:** underlying quantities are capped at 9 decimal places for mint and redeem.
- **What the model means:** the shares stay at a broker; the token is backed by that position, not recorded on the company's register. Several issuers share the same broker-side dependency; Alpaca operates the ITN but is not automatically the custodian of every token here (see [[topics/custody#who-holds-the-shares-behind-most-tokens|Who holds the shares behind most tokens]]).

**Other routes and changes on the ITN** (detail on [[infrastructure/alpaca|Alpaca]], [[issuers/ondo-global-markets|Ondo Stocks]] and [[issuers/robinhood-stock-tokens|Robinhood Stock Tokens]]):

| Date | Route or change | One line |
|---|---|---|
| 15 Oct 2026 | Planned prime brokerage | Alpaca's CEO Yoshi Yokokawa said on NYSE Live it would launch "next year" (2027); a plan ([NYSE Live](https://www.youtube.com/watch?v=c8VAgn88uqs)) |
| 12 Nov 2026 | Ondo in-kind conversion (institutional) | Approved institutions swap existing Alpaca shares for Ondo Stocks and redeem for shares; direct Ondo mint/redeem stays USDon or USDC; Spout's in-kind covered-call plan is not live ([Ondo](https://ondo.finance/blog/ondo-stocks-as-collateral-on-spout)) |
| 1 Dec 2026 | Robinhood in-kind subscription and redemption | Eligible market makers onboarded with Alpaca, not retail; no cash leg; tokens stay Robinhood Assets (Jersey) Limited debt securities; tokens, fees, timing unknown ([Robinhood Crypto on X](https://x.com/RobinhoodCrypto/status/2127817905492443285)) |
| 2 Dec 2026 | FINRA approval for Alpaca Clearing | Custody, clearing and trading of digital asset securities, token and share in one framework; Broker API offered to over 300 partners "subject to applicable regulatory requirements" ([Alpaca](https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/); [BrokerCheck](https://files.brokercheck.finra.org/firm/firm_288202.pdf); [CoinDesk](https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs)) |
| 3 Dec 2026 | Wintermute live as AP | Mints and redeems in kind, 24/7, against shares in custody at Alpaca; "Alpaca is the custodian of those shares, not the tokenized stock itself" ([Alpaca](https://alpaca.markets/blog/wintermute-joins-alpacas-instant-tokenization-network-to-expand-liquidity-for-tokenized-us-equities/)) |
| 10 Dec 2026 | Short to Mint | Eligible market makers mint beyond shares held, booked as a short; Easy-To-Borrow stocks only; aimed at weekend liquidity ([Alpaca](https://alpaca.markets/blog/short-to-mint-itn-weekend-liquidity/); [[infrastructure/alpaca#short-to-mint-on-itn-10-dec-2026|Alpaca]]) |

## Issuer-sponsored register: permissions and recovery
In the issuer-sponsored model, the company's own transfer agent writes the token holder onto the official shareholder list. Worked example: Canton Strategic Holdings (CNTN) with [[infrastructure/fairmint|Fairmint]] as transfer agent, first traded on 4 Nov 2026.
```mermaid
flowchart TD
    subgraph Onboard["1 · Onboard"]
      BD["Shares at a<br/>broker-dealer"] --> REQ["Holder asks for<br/>tokenized form"] --> KYC["TA verifies<br/>identity + wallet"]
    end
    subgraph Register["2 · Register (transfer agent)"]
      TA["Official onchain<br/>register"]
      AL["Allowlist: verified<br/>holders + wallets"]
      CTRL["Transfer<br/>controls"]
    end
    subgraph Trade["3 · Trade (venue)"]
      POOL["TSV permissioned pool<br/>on Tradecraft"]
    end
    subgraph Recover["4 · Key lost"]
      LOST["Holder re-verifies<br/>identity with TA"] --> RESTORE["TA restores<br/>access to shares"]
    end
    KYC --> TA
    KYC --> AL
    AL --> POOL
    CTRL --> POOL
    POOL -->|"atomic settlement<br/>on Canton"| TA
    TA --> LOST
    classDef access fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef trading fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef records fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class BD,REQ,KYC,LOST,RESTORE access
    class POOL trading
    class TA,AL,CTRL records
```
Terms: [[concepts/glossary#transfer-agent|transfer agent]] · [[concepts/glossary#issuer-sponsored-token|issuer-sponsored token]] · [[concepts/glossary#allowlist|allowlist]] · [[concepts/glossary#permissioned-pool|permissioned pool]] · [[concepts/glossary#atomic-settlement|atomic settlement]] · [[concepts/glossary#canton|Canton]]

1. **Onboarding:** an existing shareholder asked for its CNTN shares in tokenized form; Fairmint recorded them with the holder's verified wallet, "moving its position from a broker-dealer account onto the Company's onchain shareholder register" ([CNTN release](https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html)).
2. **Register and allowlist:** Fairmint keeps the official onchain record, runs the allow list and applies the company's transfer controls; only verified, approved holders can hold or trade.
3. **Trade:** the venue is separate. TSV LLC runs a permissioned pool on the Tradecraft AMM; on 4 Nov a buyer bought from the seller with a pool liquidity provider, settled atomically on Canton (size and price not disclosed). See [[platforms-venues/tsv-llc|TSV LLC]].
4. **Transfer-agent powers:** record, correct, freeze or stop, reverse or cancel, and produce a true copy of the master record ([Fairmint letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1120639-3987647.pdf), its proposed definition of "exclusive control").
5. **Lost key:** "Lose it, and the transfer agent can verify it's you & restore your shares" ([Joris Delanoue on X](https://x.com/Joris_DLN/status/2116483159587992022), attributed); "A lost or compromised key should not change who owns the security" (Fairmint letter).
6. **Proof in a wallet (planned):** CIP-0133, approved by Canton's Super Validators on 8 Dec 2026, would let Fairmint TA give holders a wallet-viewable proof of ownership to share with lenders. The register stays the record; the release gives no go-live date ([Fairmint release](https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html); [[infrastructure/fairmint|Fairmint]]).

The SEC's transfer agent proposal would add a holder name and mailing address baseline, which Coinbase opposes ([Coinbase letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf)).

### Proposed by Fairmint, not current law or production
Fairmint's own proposals in that letter (one recordkeeping agent per issue with co-transfer agents per venue, reporting within one business day and daily reconciliation, DvP registration, stablecoins and tokenized deposits as funds, keys not equal to authority, CUSIP kept with the contract address as detail) are advocacy, not rules; see [[infrastructure/fairmint|Fairmint]], which also covers its Open Cap Table Protocol Canton SDK ([OCP quickstart](https://opencaptableprotocol.org/sdk/canton/quickstart/); Apache-2.0 on GitHub as of 9 Nov 2026).

### Broker-backed vs issuer-sponsored register
| | Broker-backed (Alpaca ITN) | Issuer-sponsored register (Fairmint / CNTN) | Securitize entitlement (OKXICE) |
|---|---|---|---|
| Where the share sits | Issuer's designated Alpaca account | On the company's register, kept onchain by its transfer agent | Behind the tokenizer, Securitize Markets, LLC, acting through its broker-dealer |
| What the token is | Minted against shares moved into the issuer's account | The registered share in token form, per the company | A security entitlement backed one-to-one by a share, with dividends, voting and corporate actions, per OKX |
| Who creates supply | APs, through the 6-step mint | The transfer agent | The tokenizer's mint and redemption |
| Eligibility | Alpaca checks the AP; issuer checks its wallet | Transfer agent verifies every holder and wallet | Eligible U.S. OKX Inc. customers with identity checks and a self-custodial CeDeFi Wallet; contracts restrict trading to eligible wallets |
| Reconciliation | Token supply against shares in the issuer's account | The register is the record; no separate mirror ([Fairmint](https://www.fairmint.com/blog/what-issuer-sponsored-tokenized-stock-looks-like-cntn-selects-fairmint/)) | Onchain ownership reconciled with the tokenizer's books and records |
| Lost key | Issuer's token terms | Transfer agent re-verifies and restores (attributed) | Self-custody; venue holds no keys |
| Examples | binance, coinbase, ondo, st0x, xstocks (ITN issuer values) | CNTN on TSV LLC | COIN, SECZ, MSTR, BTGO, HOOD, CRCL against USDC from 23 Nov 2026 ([[platforms-venues/okxice-tsv|OKXICE TSV]]; [OKX](https://www.okx.com/en-us/learn/okxice-tsv-launch-going-live); [OKXICE notice, 20 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.20.pdf)) |

None of the columns rules out a DTC or broker role elsewhere in the chain. The OKXICE column is OKX's description, not a legal conclusion, and is distinct from [[issuers/securitize|Securitize Stocks]] on Solana. All legal models: [[comparisons/implementations-by-model|Implementations by model]].

## How do tokenized stock venues match and settle trades?
"Trading onchain" can mean six different machines. Side-by-side table with 18 venues: [[comparisons/trading-venue-architectures|Trading venue architectures]].

| Design | Examples | How it works | Latency | Who holds the share | Allowlist | Off-hours price | Settlement asset |
|---|---|---|---|---|---|---|---|
| 1. Onchain order book | [[platforms-venues/21x\|21X]] | Orders, matching and settlement in one onchain transaction against a stablecoin, whitelisted wallets, circuit breaker ([21X](https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/)); 10,000 matches per second in a private pilot (company-reported) | Chain throughput | Depends on the token | Whitelisted wallets | Order book | Stablecoin |
| 2. Offchain match, onchain settle | [[platforms-venues/seturion\|Seturion]], [[issuers/dinari\|Dinari]], NYSE and Nasdaq (planned) | A venue or broker engine matches; an onchain layer settles ([Seturion](https://group.boerse-stuttgart.com/en/seturion/); [Dinari](https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche)) | Venue engine | Depends on the token | Venue or broker | Venue | Central bank money, fiat or onchain cash |
| 3. Permissioned AMM pool | [[platforms-venues/okxice-tsv\|OKXICE TSV]], [[platforms-venues/tsv-llc\|TSV LLC]], [[platforms-venues/formation-securities\|Formation Securities]] | Each trade executes against the pool in one transaction, with no order priority; prices from the pool formula, market data only to pause | One transaction | Depends on the token | Pool allowlist | Pool price | Stablecoin |
| 4. Issuer RFQ | JTX routing to [[issuers/ondo-global-markets\|Ondo]], [[issuers/backpack\|Backpack]], [[issuers/xstocks-backed\|xStocks]] | A trader asks; the issuer or its market maker quotes; an onchain swap fills it | Quote round-trip | Issuer's model | Issuer's rules | Issuer's sessions | Varies |
| 5. P2P escrow (OTC) | Swarm | Maker's assets sit in escrow until a taker fills, with price, size, window and counterparty limits ([GitHub](https://github.com/SwarmMarkets/open-dotc)) | Until a taker fills | Depends on the token | Offer-level | Counterparties | Asset named in the offer |
| 6. Perps engine | [[platforms-venues/hyperliquid-equity-perps\|Hyperliquid HIP-3, Ostium]] | Stablecoin margin, cash PnL, no shares; on HIP-3 the deployer runs the oracle and HyperCore matching, margin and liquidation ([Hyperliquid docs](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals)); Ostium uses its own consensus oracle and hedges offchain ([Ostium docs](https://docs.ostium.com/protocol/how-ostium-works)) | Order book or oracle update | No share at all | Venue rules | Oracle | Stablecoin margin (USDC on Ostium; deployer's quote asset on HIP-3) |

**Planned exchange platforms split the layers** (subject to regulatory approval):

| Layer | NYSE Digital ATS (announced 9 Nov 2026) | Nasdaq Latitude ATS (announced 10 Dec 2026) |
|---|---|---|
| Matching | NYSE's Pillar engine ("millions of messages per second, with tens of microseconds in latency," per Michael Blaugrund) ([Avalanche Originals](https://www.avalanche.com/originals/the-invisible-layer-of-global-financial-infrastructure/)) | "Nasdaq Eqlipse Trading technology", a "unified order book", "Displayed Limit Orders"; run by LeveL Markets, LLC ([Nasdaq release](https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10)) |
| Clearing and settlement | Clear Street as clearing broker (10 Dec 2026), operator Archipelago Trading Services, Inc.; a ledger "built using the Avalanche blockchain" settling against stablecoins in one DvP transaction ([Clear Street](https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats); [Avalanche](https://www.avalanche.com/about/blog/avalanche-is-bringing-settlement-up-to-the-speed-of-trading)) | "T+0 with intraday net settlement cycles through BNY and Payward"; no clearing broker named ([Nasdaq Latitude page](https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats)) |
| Ledger and issuance | Stocks may be issued on a range of chains, not only the settlement ledger ([The Block](https://www.theblock.co/news/business/2026-11-09-nyse-settle-tokenized-stocks-avalanche-planned-24-7-market-436208); [CoinDesk](https://www.coindesk.com/business/2026/11/09/nyse-picks-avalanche-to-settle-tokenized-stocks-amid-wall-street-s-blockchain-race)) | "Initially the Canton network"; the issuer or its transfer agent keeps the authoritative record |

Detail: [[platforms-venues/nyse-ice-tokenized-platform|NYSE / ICE]] and [[platforms-venues/nasdaq-tokenized-securities#latitude-ats-planned|Nasdaq]]. Pool mechanics (OKXICE contracts and audits, Formation's Orca pools and router, halts) are on the venue pages; Injective Labs' 23 Nov 2026 request to extend the TSV definition to permissioned onchain order books is on [[concepts/innovation-exemption#comment-file-4-927|Comment file (4-927)]] ([Injective Labs](https://www.sec.gov/comments/4-927/4927-1161699-4108566.pdf)). Groma's GRO/USDC pool (5 Nov 2026) is a real-estate trust token on [[infrastructure/uniswap-permissioned-pools|Uniswap v4 permissioned pools]] ([Groma](https://groma.substack.com/p/bringing-real-estate-to-uniswap-introducing)). Issuer RFQ hours follow each issuer (Ondo's sessions are on [[topics/settlement-and-matching#what-prices-a-stock-token-when-the-market-is-closed|Settlement & matching]]); JTX quotes go up to \$1M ([SolanaFloor](https://solanafloor.com/news/jtx-equities-discoverability-rfq-execution-1650-tokenized-stocks)), and Backpack lets outside makers quote its stock RFQs over the API ([Backpack on X](https://x.com/Backpack/status/2125212578670637316); [Backpack docs](https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement)).

Off-hours demand, attributed: Ondo said its tokenized stocks traded "about 10x its usual volume after the closing bell" on US election night ([Ondo on X](https://x.com/Ondo/status/2118090005071396987), company-reported).

## Off-hours pricing and collateral
When the cash market is closed, a token can still trade, but the official price feed may be stale, paused or on a different method, and loans against the token can still be liquidated. The canonical detail (23-hour sessions, overnight price bands, oracle flags, issuer off-hours sessions, weekend loans, Reg SHO locate relief) is on [[topics/settlement-and-matching|Settlement & matching]]; this is the builder's checklist.

| Control | What to build | Where the detail is |
|---|---|---|
| Market status | Use the oracle's market-status flag, not timestamps, to decide whether the market is open ([Chainlink Data Streams](https://docs.chain.link/data-streams/rwa-streams/24-5-us-equities-user-guide)) | [[topics/settlement-and-matching#what-prices-a-stock-token-when-the-market-is-closed|Off-hours pricing]] |
| Staleness and pauses | Staleness bounds on `updatedAt`; never settle or liquidate against a frozen or paused feed; mint and redeem can pause offchain during corporate actions without blocking transfers ([Base docs](https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks)) | Same |
| Overnight bands and halts | Respect LULD overnight bands (market-wide for NMS stocks) and Regulatory Halts | [[topics/settlement-and-matching#do-short-sales-of-us-equities-still-need-a-reg-sho-locate-outside-regular-hours|Reg SHO and overnight bands]] |
| Weekend collateral | Expect a gap at the reopen when a feed holds the last price; size collateral factors for it (Aave's LlamaRisk ARFC of 23 Nov 2026 does; 24/7 feeds were "expected later" per the 21 Sep 2026 update to the deployment ARFC) ([ARFC](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482); [ARFC, Deploy Aave V4 on Base](https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427)) | [[platforms-venues/aave|Aave]]; [[topics/settlement-and-matching#what-happens-to-a-stock-token-loan-over-the-weekend|weekend loans]] |
| Liquidator rights | A seizing liquidator may hold tokens it cannot redeem (unvested [[issuers/coinbase-tokenized-stocks|Coinbase]] tokens) ([LlamaRisk](https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690)); Kamino's Backpack Market can liquidate while the underlying is shut ([Business Wire](https://www.businesswire.com/news/home/20261104930970/en/Kamino-and-Backpack-Securities-Expand-Credit-for-Tokenized-U.S.-Equities)) | Same |
| Issuer off-hours quotes | Per-asset limits and wider spreads; quotes can diverge from the next reopen (Ondo: 32 enabled assets at a 16 Nov 2026 snapshot) ([Ondo Off-Hours](https://docs.ondo.finance/ondo-stocks/off-hours-trading); [Ondo docs](https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability)) | [[issuers/ondo-global-markets|Ondo Stocks]] |
| Pre-funded inventory | Securitize and Ethena's 24/7 BUIDL facility (12 Nov 2026): \$50 million initial (\$25 million USDC, \$25 million BUIDL), up to another \$50 million within about an hour, \$100 million maximum, not continuously funded; a tokenized fund, not a stock ([Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-and-Ethena-Launch-100-Million-Liquidity-Facility-for-BlackRocks-BUIDL/default.aspx)) | [[issuers/securitize|Securitize]] |
| Trade reporting data | Chainlink Labs' 11 Nov 2026 letter (vendor advocacy): comparable TSV trade reports (stable identifiers, stated USD conversion, linked corrections, a free open API) and principles for external data ([Chainlink Labs](https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf)) | [[concepts/innovation-exemption|Innovation Exemption]] |

**24/7 operations checklist (CFTC staff Letter 26-16, 29 May 2026; derivatives, "informational and does not create new obligations")** ([CFTC](https://www.cftc.gov/csl/26-16/download)); full summary on [[topics/settlement-and-matching#what-has-cftc-staff-said-about-247-trading-and-clearing-of-derivatives|Settlement & matching]]:
1. Monitoring, surveillance and pause or halt controls that work overnight and on weekends ("reduced liquidity, increased volatility, widened bid/ask spreads").
2. High availability: no single points of failure, redundant infrastructure, real-time data synchronization, duplicate production environments for rolling upgrades, live cutovers and back-out.
3. Staffing across operations, risk, compliance, surveillance, cybersecurity and incident response, and vendor coverage for cloud, network and market-support services.
4. Margin and liquidity that cover the weekend, "including over multi-day bank closures."
5. For brokers: segregation and "residual interest" targets, customer prefunding, and disclosure of weekend auto-liquidation risk.

## Chains and bridges
- **Bridge verifiers (Ondo, 10 Nov 2026):** the Fidelity Center for Applied Technology (FCAT) is a required verifier for Ondo Bridge transfers, its LayerZero DVN alongside a quorum: 35 Ondo Stocks to HyperEVM and all 450+ on other chains, in Ondo's wording (the vault records 452 on Ondo's registry as of 10 Nov 2026); for eligible investors outside the United States ([Ondo blog, 10 Nov 2026](https://ondo.finance/blog/ondo-bridge-adds-fcat-as-required-verifier)).
- **Native vs bridged (xStocks, 12 Nov 2026):** xStocks' 1,500+ catalog has been natively minted and redeemed on OP Mainnet for several months, with no OFT bridge, and ether.fi's native mint and redeem went live that day after a wrapped summer 2026 offering ([Optimism](https://optimism.io/blog/xstocks-native-op-mainnet-ether-fi-launch)). Other catalog counts: [[issuers/xstocks-backed|xStocks]].
- **DTC to Solana (12 Nov 2026):** [[infrastructure/dtcc-tokenization-pilot|DTCC]] plans to connect its Tokenization Service to Solana's L1, with DTC-tokenized assets expected there in the second half of 2027 ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-to-connect-with-solana)).

**Chain-selection criteria (BlackRock, "Smart Contract Blockchains", Dec 2026; PDF dated 1 Dec 2026; research, not a standard)** ([BlackRock](https://www.blackrock.com/us/individual/literature/whitepaper/smart-contract-blockchains.pdf)). It weighs trust (validator spread, staked capital, operating record, post-quantum preparation) against performance (capacity, finality, cost, reliability under load); the balance "ultimately depends on which applications the blockchain is being optimized for," and for tokenized assets "the blockchain records transfers, while the underlying ownership and redemption rights still depend on the issuer and associated legal arrangements." Adoption, October 2026 (citing DefiLlama, not checked here): about \$31 billion of non-stablecoin tokenized real-world assets; Ethereum and its layer-2s about 51%, BNB Chain about 16%, Stellar about 10%, Solana about 8%.

| Chain | Operating record in the paper | Time to finality (Figure 9) |
|---|---|---|
| Ethereum | No consensus halt; two finality delays in May 2023 | About 13 minutes (12-second blocks) |
| Solana | 7 major outages; latest Feb 2024; longest about 19 hours | Not quoted (depends on Alpenglow, described inconsistently) |
| BNB Smart Chain | 1 full halt (Oct 2022, about 9 hours) | About 650 ms |
| TRON | 1 full halt (Nov 2020, 2 hours) | 57 seconds |
| XRP Ledger | 2 major stalls (latest Feb 2025, about 1 hour) | 3 to 5 seconds |
| Avalanche C-Chain | 3 halts or major stalls (latest Feb 2024, about 5 hours) | 1 to 2 seconds |
| Hyperliquid | No consensus halt; trading outage under 1 hour in July 2025 | — |

Fees and throughput in Figure 9 mix simple transfers with contract calls, as the paper notes. It links Avalanche's customizable layer-1s ("select validators, restrict participation and tailor fees") and Stellar's eligibility and transfer controls to tokenized securities.

## How do holder rights and compliance controls work onchain?
Who can vote, who can hold, and which record counts, by model. Working mechanisms and clearly labelled proposals only.

| Model | Voting path | Status |
|---|---|---|
| Custodial token (Dinari dShares) | Broadridge's proxy process; votes count in the formal shareholder vote ([Broadridge](https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities)) | Announced 5 Nov 2026; wallet login and onchain ballots are future steps |
| Issuer-sponsored (NYSE platform) | Broadridge governance smart contracts; wallets, broker apps or ProxyVote ([Broadridge](https://www.broadridge-ir.com/news/news-details/2026/Broadridge-to-Bring-OnChain-Governance-and-Digital-Transfer-Agency-to-New-York-Stock-Exchange-Tokenized-Securities-Platform/default.aspx)) | Planned; awaits approval |
| Issuer-sponsored (CNTN) | Same rights as Nasdaq holders, per the company ([CNTN release](https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html)) | Issuer claim; mechanism not described |
| Synthetic / perps | None | No share behind the position |

See [[infrastructure/broadridge|Broadridge]] (including its "first US platform" claim) and [[issuers/dinari|Dinari]].

**Allowlists and transfer approvals**
| Who | Control |
|---|---|
| DA Registry (Canton) | Allowlists, blocklists and transfer approvals tied to external KYC and AML providers; "more than 30 issuers and tokenization platforms" (company claim) ([Digital Asset](https://blog.digitalasset.com/press-release/openassets-and-digital-asset-partner)). Its docs (undated, read 14 Dec 2026): credential rules set per instrument decide who may hold, receive, transfer, mint or redeem; the protocol checks credentials before a transaction executes; administration can be delegated to compliance providers ([DA Registry docs](https://docs.digitalasset.com/registry/features/allowlist)) |
| OKXICE TSV | Operations team adds and removes wallets and can pause pools with a single-signature admin key; upgrades, new pools and liquidity withdrawals need multi-signature ([OKXICE notice, 5 Nov](https://www.okx.com/cdn/assets/okfe/web3-activities/okxicetsv/notices/OKXICE_Tokenized_Securities_Venue_Public_Notice_26.11.05.pdf)) |
| Fairmint (CNTN) | Transfer agent runs the allow list of verified holders and wallets |
| [[platforms-venues/formation-securities\|Formation Securities]] | Solana Token-2022 transfer hooks (9 Nov 2026 notice); the hook doesn't change pricing, ticks or trade size ([Formation notice](https://www.formationsecurities.com/notice.pdf)) |

**Offchain compliance registry and post-quantum key agility (Canton examples, Dec 2026):**
- **Disclosed-contract offchain registry (Circle native USDC, CIP-0112):** Because Canton limits contract visibility to stakeholders, wallets fetch Circle's transfer factory, instrument state and blocklist from Circle's public, read-only HTTP registry (`https://canton.circle.com`) as disclosed contracts validated by the ledger; every transfer depends on registry availability ([Circle docs](https://developers.circle.com/stablecoins/canton-registry)).
- **Staged post-quantum signing migration (Canton MainNet, 19 Dec 2026):** Canton activated NIST-standardized ML-DSA-65 signing on MainNet (Splice 0.10.6) while supporting multiple signature schemes concurrently, letting institutions opt in without altering asset ownership records; Q1 2027 targets in-place key switching and July 2027 targets full-stack post-quantum signing and hybrid/symmetric encryption ([Canton release](https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade); [Canton Foundation roadmap](https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/)).

**Which record counts: competing asks to the SEC (advocacy, not law).** On the September 2026 transfer agent proposal (Release 34-106246, File S7-2026-30):
- **Nasdaq (5 Nov):** interoperable onchain and offchain master files, linked to national clearance and settlement, and fungibility at the recordkeeping layer ([Nasdaq letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf)).
- **Coinbase (3 Nov):** the chain can be the master file; wallet addresses can identify holders without name and mailing address; "exclusive control" needn't require reversal keys or approved-wallet limits ([Coinbase letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf)).
- **Fairmint (3 Nov):** one recordkeeping agent with co-transfer agents per venue; record, correct, freeze and reverse powers stay with the agent ([Fairmint letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1120639-3987647.pdf)).
- **Metrika (3 Nov):** for a public-chain master file the agent doesn't control, treat network risk as material under Rule 17ad-12 with real-time monitoring; count the token's privileged functions (issue, cancel, freeze, force-transfer) and the address-to-holder mapping as exclusive control; post at the agent's documented finality standard and reconcile supply across networks; name the networks on Form TA-2 ([Metrika letter](https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf)). Its incident figures are its own monitoring data.

An official onchain register already exists (CNTN); open questions are the name-and-address baseline and how far final rules follow these letters.

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf>
- <https://eips.ethereum.org/EIPS/eip-3643>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-issuer>
- <https://docs.alpaca.markets/us/docs/tokenization-guide-for-authorized-participant>
- <https://www.prnewswire.com/news-releases/first-trades-of-tokenized-us-equity-under-sec-innovation-exemption-executed-on-the-canton-network-302929795.html>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1120639-3987647.pdf>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1119719-3983946.pdf>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1122619-3995826.pdf>
- <https://21x.eu/smart-contracts-and-the-role-of-regulated-market-infrastructures/>
- <https://group.boerse-stuttgart.com/en/seturion/>
- <https://github.com/SwarmMarkets/open-dotc>
- <https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals>
- <https://www.broadridge.com/press-release/2026/broadridge-brings-proxy-voting-to-dinaris-dshares-tokenized-us-equities>
- <https://blog.digitalasset.com/press-release/openassets-and-digital-asset-partner>
- <https://www.theblock.co/news/business/2026-11-09-nyse-settle-tokenized-stocks-avalanche-planned-24-7-market-436208>
- <https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats>
- <https://www.avalanche.com/about/blog/avalanche-is-bringing-settlement-up-to-the-speed-of-trading>
- <https://www.coindesk.com/business/2026/11/09/nyse-picks-avalanche-to-settle-tokenized-stocks-amid-wall-street-s-blockchain-race>
- <https://www.formationsecurities.com/notice.pdf>
- <https://ondo.finance/blog/ondo-bridge-adds-fcat-as-required-verifier>
- <https://docs.chain.link/data-streams/rwa-streams/24-5-us-equities-user-guide>
- <https://docs.base.org/build-on-base/integrate-defi/list-tokenized-stocks>
- <https://governance.aave.com/t/arfc-deploy-aave-v4-on-base/25427>
- <https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482>
- <https://docs.ondo.finance/ondo-stocks/market-hours-and-trading-availability>
- <https://www.sec.gov/comments/S7-2026-30/s7202630-1119921-3984266.pdf>
- <https://ondo.finance/blog/ondo-stocks-as-collateral-on-spout>
- <https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-to-connect-with-solana>
- <https://investors.securitize.io/news/news-details/2026/Securitize-and-Ethena-Launch-100-Million-Liquidity-Facility-for-BlackRocks-BUIDL/default.aspx>
- <https://optimism.io/blog/xstocks-native-op-mainnet-ether-fi-launch>
- <https://www.avalanche.com/originals/the-invisible-layer-of-global-financial-infrastructure/>
- <https://www.youtube.com/watch?v=c8VAgn88uqs>
- <https://www.sec.gov/comments/4-927/4927-1133160-4036827.pdf>
- <https://docs.ondo.finance/ondo-stocks/off-hours-trading>
- <https://docs.backpack.exchange/#section/Stock-Trading/Deferred-settlement>
- <https://governance.aave.com/t/coinbase-b20-equities-on-base-assessments/25690>
- <https://www.sec.gov/comments/4-927/4927-1161699-4108566.pdf>
- <https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/>
- <https://alpaca.markets/blog/wintermute-joins-alpacas-instant-tokenization-network-to-expand-liquidity-for-tokenized-us-equities/>
- <https://files.brokercheck.finra.org/firm/firm_288202.pdf>
- <https://www.coindesk.com/business/2026/12/02/alpaca-s-finra-approval-could-bring-tokenized-stocks-to-hundreds-of-brokers-and-fintechs>
- <https://www.cftc.gov/csl/26-16/download>
- <https://www.blackrock.com/us/individual/literature/whitepaper/smart-contract-blockchains.pdf>
- <https://www.nasdaq.com/press-release/nasdaq-launch-issuer-centric-venue-tokenized-equities-2026-12-10>
- <https://www.nasdaq.com/products/digital-liquidity-networks/latitude-ats>
- <https://alpaca.markets/blog/short-to-mint-itn-weekend-liquidity/>
- <https://www.globenewswire.com/news-release/2026/12/11/3419925/0/en/fairmint-s-open-nft-standard-for-finance-wins-approval-from-canton-super-validators.html>
- <https://docs.digitalasset.com/registry/features/allowlist>
- <https://developers.circle.com/stablecoins/canton-registry>
- <https://www.canton.network/canton-network-press-releases/canton-network-fast-tracks-its-first-post-quantum-upgrade>
- <https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/>
