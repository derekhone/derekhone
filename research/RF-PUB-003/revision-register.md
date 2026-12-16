# December revision register

**RF-PUB-003  ·  Version 1.0  ·  1 October to 15 December 2026  ·  Derek Hone**

[Report guide](README.md) · [Portfolio](portfolio.md) · [Source crosswalk](coverage.md)

Each row names a revision in the reviewed R134–R195 sequence. A label may mark a test, a tooling change, an evidence review or a repeat. The last column points to [RF-PUB-002 observation rows](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/research-update.csv), counted from 1 after the header. A range marks group coverage only. A dash means no corresponding observation row.

The local application exercised fictional invoices. Later models used reversible mock payments on one host. Permission, reservation and posting are separate outcomes. A hold may later resolve to payment or refusal. No row documents a production transaction.

## R134–R144 · Which cases were distinct?

The 13 vendor cases, 26 combined checks and 9 delayed-response cases total 48 across different revisions. The five timing checks overlap with the seven service checks. Ten retained client checks overlap with the 26. The invoice exercise is separate.

| Revision | Subject | Observation or limit | Prior rows |
|---|---|---|---|
| R134 | Retained tests | The review lists 352 earlier checks. These carry forward and do not enter the count of 48 below. | — |
| R135 | Timing | Five of five timing checks passed. Later comparisons reuse them. | — |
| R136 | Evidence | The review retained earlier results. No distinct case count was assigned. | — |
| R137 | Repeatability | RF prepared a repeatable test run. This is a supporting step. | — |
| R138 | Walkthrough | The review groups R135–R139 together. All 13 vendor cases passed. No separate R138 verdict was established. | — |
| R139 | Service behavior | The group review also identifies seven service checks that include the five timing checks. Counting both would overstate coverage. | — |
| R140 | Client behavior | RF corrected a case where the client could use a previous approval after a refusal. | — |
| R141 | Combined checks | The 26 checks comprise 7 service checks, 10 focused client checks and 9 client interactions. | — |
| R142 | Evidence | RF retained the earlier set. No additional independent count was established. | — |
| R143 | Restoration | All 26 checks passed again after restoration. They cover the same cases. | — |
| R144 | Delayed answers and invoices | Nine delayed-answer cases completed the set of 48. In a separate invoice exercise, 2 of 26 reads returned the intended invoice. | 18 |

## R145–R152 · Did an export happen?

A missing reply leaves the caller uncertain. Inspect the outcome before deciding whether an approval may be used again.

| Revision | Subject | Observation or limit | Prior rows |
|---|---|---|---|
| R145 | Early withdrawal | An early withdrawal prevented the export. | 19 |
| R146 | Late withdrawal | A later withdrawal left a completed export in place. | 19 |
| R147 | Competing actions | The competing attempts to withdraw and use the approval resolved to one outcome. | 20 |
| R148 | Repeated use | Two competing attempts produced one file and one refusal. | 20 |
| R149 | Interruption | The approval was used, yet no file appeared. | 20 |
| R150 | Missing reply | One file appeared even though the caller received no confirmation. | 20 |
| R151 | Evidence review | RF reconstructed the earlier outcomes from saved evidence. This was a review. | 20 |
| R152 | Open review | A new approval existed and reuse of the original was refused. A second export was not established. The authorization question stays open. | 21 |

## R153–R168 · Which order did the permission cover?

The model compared repeated requests for one order with equal amounts on genuinely different orders. A reserved order does not establish completed delivery.

| Revision | Subject | Observation or limit | Prior rows |
|---|---|---|---|
| R153 | Replacement approval | The model held the unresolved job despite a fresh approval. | 22 |
| R154 | Persistence | Both unresolved jobs stayed on hold. | 22 |
| R155 | Restart | Five unfinished jobs remained on hold after restart. | 22 |
| R156 | Repeated request | One delivery under two labels produced two reservations in the baseline and one in the candidate. | 22 |
| R157 | Contention | The competing requests produced no duplicate reservation in this test. | 22 |
| R158 | Evidence review | The review could not establish that the application generally enforced the modeled restriction. | 22 |
| R159 | Simultaneous claims | The ten-pair exercise included a baseline that reserved twice. The comparison limited a shared delivery to one reservation. | 22 |
| R160 | Disconnected client | The model preserved the tested reservation behavior when a client disconnected. | 22 |
| R161 | Equal terms | The model limited a shared order to one reservation and allowed distinct orders with equal terms. | 22 |
| R162 | One installment | Both tested orders of events left a single reservation for the line. | 23 |
| R163 | Shared approval | Two lines sharing one approval did not both receive permission. | 23 |
| R164 | Disputes | In 6 of 90 orders, both attempts received permission before the dispute. None received it after the recorded dispute. | 23 |
| R165 | Excess amount | The model stopped all 60 selections that exceeded the mandate before reservation. | 23 |
| R166 | Earlier report | All 40 earlier reports prevented permission in the comparison. | 24 |
| R167 | Order agreement | The model held 48 mismatches and allowed both permissions in 18 matching cases. | 24 |
| R168 | Missing evidence | All 138 missing or conflicting cases stayed on hold without a reservation. | 25 |

## R169–R184 · What survived an interruption?

Each comparison holds the group of cases constant where stated. The trade-off between repeats and unresolved cases depends on the history available.

| Revision | Subject | Observation or limit | Prior rows |
|---|---|---|---|
| R169 | Handoff | The next report confirms the checkpoint covering 288 cases. It supplies no separate success rate. | 26 |
| R170 | Retry | In 48 cases, the three comparisons returned 22, 12 and zero repeats. Waiting instead left 16 unpaid. | 26 |
| R171 | Recovery | Each of 62 event orders produced one posting. | 26 |
| R172 | Restoration | Each of 112 event orders produced one posting in this test. | 27–28 |
| R173 | Confirmation | In the same 400 schedules the baseline repeated 392 payments. The comparison posted each payment once. | 27–28 |
| R174 | Changed request | The model rejected 72 of 72 changes. The intended payments posted once. | 29 |
| R175 | Shared errors | A correct order stopped 48 incorrect approvals. When all sources agreed on a wrong amount, all 48 wrong amounts posted. | 30–31 |
| R176 | Interruption | Of ten unresolved cases, four payments had posted and six had not. | 32–34 |
| R177 | Late arrival | A comparison reduced repeats from 8 of 30 to zero. All ten interrupted cases resolved to one posting each with history available. | 32–34 |
| R178 | Continuity | A later report confirms the checkpoint. The following comparisons examine how much prior evidence survives. | 35 |
| R179 | Conflicting histories | The model blocked 34 adverse cases in one group. A separate loss of history produced 8 repeats in 20 cases. | 35 |
| R180 | Loss of records | The combined loss condition produced 48 repeats among 120 cases. | 35 |
| R181 | Cost of waiting | Repeats fell from eight to zero while holds rose from 16 to 76. | 35 |
| R182 | Unresolved outcomes | Retained history resolved 64 of 72 cases. Loss of history allowed eight repeats in the comparison. | 35 |
| R183 | Separate histories | The shared record yielded one posting. Separate copies each permitted a posting. | 35 |
| R184 | Ambiguity | All 96 cases remained pending. Half had posted earlier and half had not. | 35 |

## R185–R195 · What did a stop actually prevent?

A stop request, its receipt and its enforcement can occur at different times. Evidence of an earlier payment matters even when a later stop is authentic.

| Revision | Subject | Observation or limit | Prior rows |
|---|---|---|---|
| R185 | Replacement | With history intact, 48 prior postings, 16 replacements, 24 refusals and 8 holds accounted for 96 cases. Loss of both records allowed 16 repeats. | 36 |
| R186 | Receipts | Surviving receipts identified 48 of 48 prior postings. Loss of all three records allowed 16 repeats. | 37 |
| R187 | Saved results | Read-only verification confirmed zero postings in 64 stop-first cases. No new trial was counted. | 38 |
| R188 | Acknowledgment | All 24 posted when the stop was only requested. None posted when it took effect but the reply was lost. | 39–40 |
| R189 | Reporting error | The model reported 12 of 36 earlier postings as stopped. | 41 |
| R190 | Reconciliation | The model recognized all 36 prior payments. Sixteen of 48 restart cases stayed pending. | 42 |
| R191 | Recovery and timing | No repeats occurred across 64 restarts. Separately, 28 of 120 payments posted after the recorded stop. | 43 |
| R192 | Stop timing | In the matched 120 orders, 40 payments posted before the recorded stop and none after. The remaining 80 did not post. | 44 |
| R193 | Concurrent requests | The busy-issuer test held and then stopped all 24 affected payments. In a separate concurrent check all 24 posted. | 45–46 |
| R194 | Timing limit | In the matched concurrent check all 24 stopped. All 24 late requests still lost to payment. There were no repeats in 140 restarts, but 8 of 8 loss controls repeated. | 47–51 |
| R195 | Development only | With evidence retained, zero of eight repeated. Total loss produced eight of eight repeats and 24 incorrect stop reports in a separate group. Laptop confirmation remains outstanding. | 52–54 |

© 2026 Remnant Fieldworks Inc. All rights reserved. Public reading and citation only. No additional reuse license is granted. Existing records and linked works keep their original terms. No software or patent rights are granted.
