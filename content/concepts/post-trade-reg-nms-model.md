---
title: Post-trade / Reg NMS-inside model
type: concept
tags:
- concepts
last_checked: '2026-12-09'
sources:
- https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf
- https://www.sec.gov/files/tm/no-action/dtc-nal-121125.pdf
- https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf
- https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live
- https://www.federalregister.gov/documents/2026/12/23/2026-26206/the-trade-through-rule-and-locked-and-crossed-markets-provisions-of-regulation-nms
description: In the post-trade (Reg NMS-inside) model, a tokenized share is the same share as the ordinary one, trading on the same exchanges with the same rights.
---

In the post-trade (Reg NMS-inside) model, a tokenized share is the same share as the ordinary one, trading on the same exchanges with the same rights. Only the record-keeping behind it changes.

In this model the security does not change: tokenized and traditional shares share one order book, priority, CUSIP, symbol and rights, and settle through [[concepts/glossary#dtc|DTC]]'s tokenization pilot ([SEC Nasdaq approval](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)). Components:
- **DTC Tokenized Entitlements** under the 11 Dec 2025 [[concepts/glossary#no-action-letter|no-action letter]] ([[infrastructure/dtcc-tokenization-pilot|DTCC]]; [SEC staff letter](https://www.sec.gov/files/tm/no-action/dtc-nal-121125.pdf)). DTC's Tokenization Service went live on 28 Oct 2026 ([DTCC](https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live)).
- **Exchange rules**: [[platforms-venues/nasdaq-tokenized-securities|Nasdaq]] (approved 18 Mar 2026; takes effect once DTC's services are in place, with at least 30 calendar days' notice to members) ([SEC](https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf)), and [[platforms-venues/nyse-ice-tokenized-platform|NYSE]] (rule change filed for immediate effectiveness on 9 Apr 2026, for the same DTC pilot) ([SEC notice](https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf)).
Contrast with the [[concepts/innovation-exemption|onchain-venue model]] ([[concepts/glossary#tsv|TSVs]]).

**Update, 18 Dec 2026: Reg NMS Rules 611 and 610(e) rescinded.** The SEC adopted final amendments (Release 34-107265) rescinding Regulation NMS Rule 611, the trade-through rule, and Rule 610(e), the locked and crossed quotation restrictions. They take effect on 21 June 2027, 180 days after publication in the Federal Register on 23 Dec 2026 ([SEC press release 2026-136](https://www.sec.gov/newsroom/press-releases/2026-136-sec-rescinds-regulation-nms-rules-611-610e); [Federal Register](https://www.federalregister.gov/documents/2026/12/23/2026-26206/the-trade-through-rule-and-locked-and-crossed-markets-provisions-of-regulation-nms)). What this does and does not change for tokenized stocks: [[topics/settlement-and-matching#what-does-repealing-reg-nms-rule-611-change--and-not-change--for-tokenized-stocks|What does repealing Reg NMS Rule 611 change, and not change, for tokenized stocks?]].

## Sources
Public originals for the facts on this page.

- <https://www.sec.gov/files/rules/sro/nasdaq/2026/34-105047.pdf>
- <https://www.sec.gov/files/tm/no-action/dtc-nal-121125.pdf>
- <https://www.nyse.com/publicdocs/nyse/markets/nyse/rule-filings/sec-approvals/2026/%28SR-NYSE-2026-17%29_34-105260.pdf>
- <https://www.dtcc.com/press-releases/2026/dtcc-tokenization-service-goes-live>
- <https://www.federalregister.gov/documents/2026/12/23/2026-26206/the-trade-through-rule-and-locked-and-crossed-markets-provisions-of-regulation-nms>
