# Crosswalk to the December research record

**RF-PUB-003  ·  Version 1.0  ·  1 October to 15 December 2026  ·  Derek Hone**

[Report guide](README.md) · [Portfolio](portfolio.md) · [Revision register](revision-register.md)

## All 59 prior observations

Numbers start after the header of [research-update.csv](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/research-update.csv). Grouped references do not imply that every revision produced the same finding. Letters O, N and D refer to the month sections of the portfolio. R denotes a revision. Read each row with its qualification.

| Row | Reference here | Prior subject | Observation | Scope |
|---:|---|---|---|---|
| 1 | O3 | Policy verification · EP-PQC-001 | Original decisions matched in 23 cases. The overall result was partial. | Zenodo 23248351. The reported reason matched in 22 of 24. |
| 2 | O3 | Policy verification · EP-PQC-001R1 | Both reported measures matched all cases on retest. | Zenodo 23248351. The original partial result remains. |
| 3 | O4 | Agent interoperability · EP-AGENT-001 | The four frameworks reproduced the decision and record linkage across five benign cases each. | Zenodo 23407994. Procedure deviations disclosed. |
| 4 | N2 | Action receipts · ProofRecord and AAR | The candidate compares an authorized action with a recorded dispatch. | Zenodo 24322610. This does not establish an external effect. |
| 5 | N4 | Accountability · PAY-016 | Isolated checks passed with simulated roles. | This test excludes live transactions. |
| 6 | N5 | Decision records · Follow-up testing | Unit checks passed in the follow-up suite. | Scope is limited to the tested revision. |
| 7 | N5 | Decision records · Follow-up testing | End-to-end checks passed in the follow-up suite. | Separate from the unit suite. |
| 8 | N6 | Evaluation · R0 to R4 | Cases met the simulated pass criteria. | The remaining cases include valid controls and unfavorable results. |
| 9 | N6 | Evaluation · R0 to R4 | Control cases behaved as expected. | Same group of 85. |
| 10 | N6 | Evaluation · R0 to R4 | Cases failed the stated protection criteria. | Failures retained in the same group of 85. |
| 11 | N6 | Evaluation · R0 to R4 | Cases remained inconclusive. | Same group of 85. |
| 12 | D1 | Evidence and custody · Signature checks | Post-quantum signature checks passed. | No claim of long-term custody. |
| 13 | D1 | Evidence and custody · Public verification | Public signature checks passed. | Separate from action enforcement. |
| 14 | D2 | Supplier payments · December 7 | Proposals completed locally under the test policy. | Unique synthetic proposals across separate runs. |
| 15 | D2 | Supplier payments · December 7 | A stricter local policy held proposals allowed by the reference policy. | Same group of 1000. |
| 16 | D2 | Supplier payments · December 7 | Negative test cases were refused. | Same group of 1000. |
| 17 | D2 | Supplier payments · December 7 | The system accepted incorrect source information. | Same group of 1000. No money moved. |
| 18 | R144 | Invoice access · R144 | Permitted reads returned the correct invoice for the requesting organization. | One of those reads included the amount. |
| 19 | R145–146 | Invoice export · R145 and R146 | An early withdrawal prevented export. A later withdrawal did not undo a completed export. | An approved comparison produced one matching local file. |
| 20 | R147–151 | Concurrent use · R147 to R151 | In the observed race only one worker wrote the file. | The separate R152 review remains open. |
| 21 | R152 | Authorization scope · R152 | An authorization question remains unresolved. | No second export established. No release clearance implied. |
| 22 | R153–161 | Order identity · R153 to R161 | The model distinguished two requests for one order from separate orders with equal terms. | Reservation counts do not prove payment. |
| 23 | R162–165 | Installments · R162 to R165 | In R165 all selections exceeding the mandate stopped before reservation. | The comparison concerned permission. |
| 24 | R166–167 | Installments · R166 and R167 | R167 held mismatched orders before reservation. | Consistent inputs may still be wrong. |
| 25 | R168 | Evidence quality · R168 | Missing or conflicting release evidence caused a hold. | A hold leaves the question open. |
| 26 | R169–171 | Handoff · R169 to R171 | The R171 comparison ended with a single posting in each tested event order. | Only the tested handoffs. |
| 27 | R172–173 | Recovery · R172 and R173 | Repeated postings occurred in a baseline despite confirmation. | This is a comparison condition. |
| 28 | R172–173 | Recovery · R173 | The alternative produced one posting in each schedule. | Same set of schedules as the baseline. |
| 29 | R174 | Payment identity · R174 | The test rejected altered requests while the intended payment posted once. | A matching approval can itself be wrong. |
| 30 | R175 | Agent agreement · R175 | The model blocked requests with wrong approvals when the order was correct. | An erroneous order changed the outcome. |
| 31 | R175 | Agent agreement · R175 | When all sources shared the same error the wrong amount posted. | Separate comparison condition. |
| 32 | R176–177 | Late arrival · R177 comparison | The baseline produced eight duplicate postings. | Comparison within R177. |
| 33 | R176–177 | Late arrival · R177 comparison | The alternative produced no duplicate postings. | Same 30 schedules. |
| 34 | R176–177 | Interruption · R176 and R177 | Each R177 case ended with one posting. Four had posted earlier and six completed on retry. | The original history was available. |
| 35 | R178–184 | Withdrawal and recovery · R178 to R184 | After a simulated loss of history R182 repeated eight payments among 72 pending cases. | The comparison includes multiple policy conditions. |
| 36 | R185 | Replacement · R185 | No payment repeated in the intact-history group. | 48 previous postings, 16 replacements, 24 denials and eight holds. |
| 37 | R186 | Evidence retention · R186 | The model recognized earlier postings when their receipts survived. | Results remain conditional on retained evidence. |
| 38 | R187 | Withdrawal · R187 | No posting followed a stop that took effect first. | Read-only verification of an existing run. |
| 39 | R188 | Acknowledgment · R188 | Payments posted when a request alone remained pending. | Request and enforcement are different events. |
| 40 | R188 | Acknowledgment · R188 | No payment posted when a stop took effect but confirmation was lost. | The reported state remained pending. |
| 41 | R189 | Reporting · R189 | Payments that posted were incorrectly reported as stopped. | Comparable R190 orders follow. |
| 42 | R190 | Reporting · R190 | No prior payment was incorrectly reported as stopped in this comparison. | All 36 previous postings were recognized. |
| 43 | R191 | Timing · R191 | Payments posted after the stop was recorded. | 40 posted first and 52 did not post. |
| 44 | R192 | Timing · R192 | No payment posted after the recorded stop in the matched orders. | 40 posted first and 80 did not post. |
| 45 | R193 | Withdrawal intake · R193 | The model held and then stopped the affected payments in the busy-issuer comparison. | All eight unrelated payments proceeded. |
| 46 | R193 | Concurrent review · R193 | Payments posted in a separate concurrent review condition. | Matched R194 comparison follows. |
| 47 | R194 | Concurrent review · R194 | No affected payment posted in this matched comparison. All 24 stopped after a hold. | All eight unrelated payments proceeded. |
| 48 | R194 | Late requests · R194 | Payments posted first in a separate late-request condition. | An attempted stop can arrive too late. |
| 49 | R194 | Unrelated orders · R194 | Unrelated payment orders posted once. | Separate from restart tests. |
| 50 | R194 | Restarts · R194 | No repeat postings appeared during restart tests. | A different test of lost history still produced repeats. |
| 51 | R194 | History loss · R194 | The earlier comparison repeated payments after loss of history. | These controls do not estimate real-world incidence. |
| 52 | R195 | Prior payment recognition · R195 | No repeat occurred in matched cases where evidence survived. | Separate laptop confirmation outstanding. |
| 53 | R195 | Complete history loss · R195 | Repeat postings returned when no reliable history survived. | Negative controls. No guarantee after total loss. |
| 54 | R195 | Outcome reporting · R195 | A separate loss-of-history comparison misreported prior postings as stopped. | This failure remains open. |
| 55 | D5 | Digital assets · Offline comparison | A basic ledger and the RF model each admitted one request in the duplicate comparison. | No wallet or live transfer. No superiority claim. |
| 56 | N1 | Aviation · Change review | Unit checks passed while the model held roughly three times as many safe changes as the human comparison. | No operational validation. |
| 57 | D6 | Research collaboration · Academic projects | Fall projects examined authorization and simulated tracking. Future project topics include delegation. | No partner data, attribution of findings or endorsement. |
| 58 | D7 | Evidence review · Decision and outcome | RF distinguished permission, attempted action, acknowledgment and separately observed outcome. | No independent certification. |
| 59 | D8 | CIF and mathematics · Exploratory work | Additional mathematical and modeling questions remain outside the historical study count. | No new scientific claim in this edition. |

## All 108 historical identifiers

[Original index](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/historical-study-index.csv) · [Pre-release Zenodo listing](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/zenodo-records.csv) · [Repository snapshot](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/repositories.csv)

This baseline covers 13 families. It gives the earlier reported status at the cited source, including failures, holds, retests, witness decisions and an unexecuted study. The entries span earlier periods. They do not measure Q4 output.

The earlier listing associated 105 rows with a related public record by title or series. A single deposit can cover several rows. ARK-449 and ARK-452 still lack an exact title match in that listing. WITNESS-4 stays held. A blank association never establishes that a deposit is absent. For a study-specific claim, follow the primary reference and check its scope.

### ARK · 65

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [ARK-441](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | The title match is a release record. The scoreboard also cites a different record. | [21398731](https://zenodo.org/records/21398731) |
| [ARK-442](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21423728](https://zenodo.org/records/21423728) |
| [ARK-443](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21423730](https://zenodo.org/records/21423730) |
| [ARK-444](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21423732](https://zenodo.org/records/21423732) |
| [ARK-445](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | FAIL | — | [21423738](https://zenodo.org/records/21423738) |
| [ARK-445b](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Retest | PASS | Retains the original failure as a separate row. | [21423742](https://zenodo.org/records/21423742) |
| [ARK-446](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21423744](https://zenodo.org/records/21423744) |
| [ARK-447](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21423746](https://zenodo.org/records/21423746) |
| [ARK-448](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | GATE-STOP | Stopped before the full test. | [21423750](https://zenodo.org/records/21423750) |
| [ARK-449](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | Scoreboard only in this mapping. No exact title match in the author listing. | — |
| [ARK-450](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21420310](https://zenodo.org/records/21420310) |
| [ARK-451](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21419480](https://zenodo.org/records/21419480) |
| [ARK-452](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | Scoreboard only in this mapping. No exact title match in the author listing. | — |
| [ARK-453](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21419198](https://zenodo.org/records/21419198) |
| [ARK-454](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21418935](https://zenodo.org/records/21418935) |
| [ARK-455](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | FAIL | — | [21418388](https://zenodo.org/records/21418388) |
| [ARK-455b](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Retest | PASS | Retains the original failure as a separate row. | [21418404](https://zenodo.org/records/21418404) |
| [ARK-456](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21420107](https://zenodo.org/records/21420107) |
| [ARK-457](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21421742](https://zenodo.org/records/21421742) |
| [ARK-458](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432645](https://zenodo.org/records/21432645) |
| [ARK-459](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432879](https://zenodo.org/records/21432879) |
| [ARK-460](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432883](https://zenodo.org/records/21432883) |
| [ARK-461](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432887](https://zenodo.org/records/21432887) |
| [ARK-462](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432889](https://zenodo.org/records/21432889) |
| [ARK-463](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433070](https://zenodo.org/records/21433070) |
| [ARK-464](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433072](https://zenodo.org/records/21433072) |
| [ARK-465](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433074](https://zenodo.org/records/21433074) |
| [ARK-466](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433076](https://zenodo.org/records/21433076) |
| [ARK-467](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433081](https://zenodo.org/records/21433081) |
| [ARK-468](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433449](https://zenodo.org/records/21433449) |
| [ARK-469](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433451](https://zenodo.org/records/21433451) |
| [ARK-470](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433453](https://zenodo.org/records/21433453) |
| [ARK-471](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433455](https://zenodo.org/records/21433455) |
| [ARK-472](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433457](https://zenodo.org/records/21433457) |
| [ARK-473](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433459](https://zenodo.org/records/21433459) |
| [ARK-474](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433461](https://zenodo.org/records/21433461) |
| [ARK-475](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433463](https://zenodo.org/records/21433463) |
| [ARK-476](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433465](https://zenodo.org/records/21433465) |
| [ARK-477](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433469](https://zenodo.org/records/21433469) |
| [ARK-478](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433473](https://zenodo.org/records/21433473) |
| [ARK-479](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433476](https://zenodo.org/records/21433476) |
| [ARK-480](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433479](https://zenodo.org/records/21433479) |
| [ARK-481](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433483](https://zenodo.org/records/21433483) |
| [ARK-482](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433485](https://zenodo.org/records/21433485) |
| [ARK-483](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21432647](https://zenodo.org/records/21432647) |
| [ARK-484](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21433111](https://zenodo.org/records/21433111) |
| [ARK-485](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434398](https://zenodo.org/records/21434398) |
| [ARK-486](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | Scoreboard reports a corrected result following an earlier failure. | [21434400](https://zenodo.org/records/21434400) |
| [ARK-487](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434402](https://zenodo.org/records/21434402) |
| [ARK-488](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434405](https://zenodo.org/records/21434405) |
| [ARK-489](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434407](https://zenodo.org/records/21434407) |
| [ARK-490](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434409](https://zenodo.org/records/21434409) |
| [ARK-491](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434411](https://zenodo.org/records/21434411) |
| [ARK-492](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_SCOREBOARD.md) | Study | PASS | — | [21434413](https://zenodo.org/records/21434413) |
| [ARK-493](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-494](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-495](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-496](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-497](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-498](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/README.md) | Series member | PASS | Related group record. The author index also lists 21462612. | [21630273](https://zenodo.org/records/21630273) |
| [ARK-499](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ark-499-503/README.md) | Series member | EXPERIMENT-PASS | Local environment. | [21465639](https://zenodo.org/records/21465639) |
| [ARK-500](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ark-499-503/README.md) | Series member | EXPERIMENT-PASS | Local environment. | [21465639](https://zenodo.org/records/21465639) |
| [ARK-501](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ark-499-503/README.md) | Series member | EXPERIMENT-PASS | Local environment. | [21465639](https://zenodo.org/records/21465639) |
| [ARK-502](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ark-499-503/README.md) | Series member | SMOKE-PASS | Bounded smoke test only. Full endurance study unexecuted. | [21465639](https://zenodo.org/records/21465639) |
| [ARK-503](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ark-499-503/README.md) | Series member | NOT-EXECUTED | Review package only. | [21465639](https://zenodo.org/records/21465639) |

### WITNESS · 4

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [WITNESS-1](https://github.com/derekhone/witness-testbeds/blob/0b67e7d701b6c982e9d07532b62b5c5614cbcf36/README.md) | Series member | Reported case passes | — | [21424324](https://zenodo.org/records/21424324) |
| [WITNESS-2](https://github.com/derekhone/witness-testbeds/blob/0b67e7d701b6c982e9d07532b62b5c5614cbcf36/README.md) | Series member | Reported case passes | — | [21425381](https://zenodo.org/records/21425381) |
| [WITNESS-3](https://github.com/derekhone/witness-testbeds/blob/0b67e7d701b6c982e9d07532b62b5c5614cbcf36/witness-3/results/WITNESS-3-report.md) | Series member | Reported case passes | — | [21434832](https://zenodo.org/records/21434832) |
| [WITNESS-4](https://github.com/derekhone/witness-testbeds/blob/0b67e7d701b6c982e9d07532b62b5c5614cbcf36/README.md) | Series member | HELD | No result released here. | — |

### BELLWETHER · 3

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [BELLWETHER-1](https://github.com/derekhone/bellwether-testbeds/blob/38712db0dbca18e44eed5b3835023edb561ea142/README.md) | Study | PASS | — | [21430442](https://zenodo.org/records/21430442) |
| [BELLWETHER-2](https://github.com/derekhone/bellwether-testbeds/blob/38712db0dbca18e44eed5b3835023edb561ea142/README.md) | Study | PASS | — | [21430446](https://zenodo.org/records/21430446) |
| [BELLWETHER-3](https://github.com/derekhone/bellwether-testbeds/blob/38712db0dbca18e44eed5b3835023edb561ea142/README.md) | Study | PASS | — | [21430451](https://zenodo.org/records/21430451) |

### CHRONO · 1

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [CHRONO-1](https://github.com/derekhone/chrono-testbeds/blob/3a2d1b18171247b0f9c88898d74c6aac6a3c61f5/README.md) | Witness verdict | ALLOW | Decision label. See original qualifications. | [21430455](https://zenodo.org/records/21430455) |

### OMNI · 1

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [OMNI-1](https://github.com/derekhone/omni-testbeds/blob/f93558666b27e54885e8aae633ad36709ad349f5/README.md) | Witness verdict | ALLOW | See correction notice in the source. | [21436092](https://zenodo.org/records/21436092) |

### TRINITY · 2

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [TRINITY-1](https://github.com/derekhone/trinity-testbeds/blob/45da1f58510f6c1e6082682f91bf3d2615dd32fe/README.md) | Witness verdict | ALLOW | Decision label. See original qualifications. | [21436794](https://zenodo.org/records/21436794) |
| [TRINITY-2](https://github.com/derekhone/trinity-testbeds/blob/45da1f58510f6c1e6082682f91bf3d2615dd32fe/README.md) | Witness verdict | ALLOW | Decision label. See original qualifications. | [21438245](https://zenodo.org/records/21438245) |

### DM · 5

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [DM-001](https://github.com/derekhone/dark-matter-quantum-sim/blob/71c7e39197a366cbbb9f1b6cabe0262dae472c26/README.md) | Simulation | Classical FAIL / hardware HOLD | Toy model only. | [21926912](https://zenodo.org/records/21926912) |
| [DM-002](https://github.com/derekhone/dark-matter-quantum-sim/blob/71c7e39197a366cbbb9f1b6cabe0262dae472c26/README.md) | Simulation | Classical PASS / hardware PASS | Toy model only. | [21926912](https://zenodo.org/records/21926912) |
| [DM-003](https://github.com/derekhone/dark-matter-quantum-sim/blob/71c7e39197a366cbbb9f1b6cabe0262dae472c26/README.md) | Simulation | Classical PASS / hardware corrected to PASS | The correction stays with DM-003. | [21927329](https://zenodo.org/records/21927329) |
| [DM-004](https://github.com/derekhone/dark-matter-quantum-sim/blob/71c7e39197a366cbbb9f1b6cabe0262dae472c26/README.md) | Simulation | Classical PASS / hardware pending | Toy model only. | [21926995](https://zenodo.org/records/21926995) |
| [DM-005](https://github.com/derekhone/dark-matter-quantum-sim/blob/71c7e39197a366cbbb9f1b6cabe0262dae472c26/README.md) | Simulation | Classical PASS / hardware pending | Toy model only. | [21926995](https://zenodo.org/records/21926995) |

### FIDELITY · 6

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [IF-01](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21911272](https://zenodo.org/records/21911272) |
| [IF-02](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21911272](https://zenodo.org/records/21911272) |
| [IF-03](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21911272](https://zenodo.org/records/21911272) |
| [IF-04](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21927042](https://zenodo.org/records/21927042) |
| [IF-05](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21911272](https://zenodo.org/records/21911272) |
| [IF-06](https://github.com/derekhone/intent-fidelity-testbed/blob/44921cef55c0681f63bb3e17bdc34435750d16ee/README.md) | Series member | PASS | — | [21927042](https://zenodo.org/records/21927042) |

### QG · 4

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [QG-001](https://github.com/derekhone/quantum-governance-testbed/blob/5f5651bcdfd78f227246ffce0cddd92875495076/README.md) | Series member | FAIL | — | [21937122](https://zenodo.org/records/21937122) |
| [QG-002](https://github.com/derekhone/quantum-governance-testbed/blob/5f5651bcdfd78f227246ffce0cddd92875495076/README.md) | Series member | FAIL | — | [21937122](https://zenodo.org/records/21937122) |
| [QG-003](https://github.com/derekhone/quantum-governance-testbed/blob/5f5651bcdfd78f227246ffce0cddd92875495076/README.md) | Series member | PASS | Reduced evidence tier. | [21937122](https://zenodo.org/records/21937122) |
| [QG-004](https://github.com/derekhone/quantum-governance-testbed/blob/5f5651bcdfd78f227246ffce0cddd92875495076/README.md) | Series member | PASS | — | [21937122](https://zenodo.org/records/21937122) |

### EP-SEC · 10

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [EP-SEC-001](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-002](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-003](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-004](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-005](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-006](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-007](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-008](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | PASS | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-009](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Series member | FAIL | — | [21940858](https://zenodo.org/records/21940858) |
| [EP-SEC-009b](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/ep-sec-001-009/results/EP-SEC-RESULTS.md) | Retest | PASS | Separate remediation. | [21940858](https://zenodo.org/records/21940858) |

### IB · 3

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [IB-001](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/intent-binding/README.md) | Series member | FAIL | — | [22002829](https://zenodo.org/records/22002829) |
| [IB-002](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/intent-binding/README.md) | Series member | FAIL | — | [22002829](https://zenodo.org/records/22002829) |
| [IB-003](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/intent-binding/README.md) | Series member | PASS | — | [22002829](https://zenodo.org/records/22002829) |

### AUTH · 2

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [AUTH-001](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/authority-partitioning/README.md) | Series member | PASS | — | [22002833](https://zenodo.org/records/22002833) |
| [AUTH-002](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/authority-partitioning/README.md) | Series member | PASS | — | [22002833](https://zenodo.org/records/22002833) |

### CUDA-EP · 2

| ID and primary source | Type | Status | Qualification | Related record |
|---|---|---|---|---|
| [CUDA-EP-001](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/cuda-ep-001/STATUS_ERRATUM_2026-11-17.md) | Study | PARTIAL_FAIL | — | [23094900](https://zenodo.org/records/23094900) |
| [CUDA-EP-001R1](https://zenodo.org/records/23094904) | Retest | PASS | One GPU class under specified test conditions. | [23094904](https://zenodo.org/records/23094904) |

© 2026 Remnant Fieldworks Inc. All rights reserved. Public reading and citation only. No additional reuse license is granted. Existing records and linked works keep their original terms. No software or patent rights are granted.
