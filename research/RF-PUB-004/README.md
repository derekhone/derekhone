# Remnant Fieldworks Experiment Library

**RF-PUB-004   ·   Version 1.0   ·   Through 15 December 2026   ·   Derek Hone   ·   Remnant Fieldworks Inc.**

[Read the report](RF-PUB-004-Experiment-Library.pdf) · [Browse the catalog](catalog.md) · [Filter the results](experiments.csv) · [Find a publication](references.csv)

## When did the stop take effect?

In R193, 24 simulated payments posted while a stop request competed with a final check. In the matched R194 case, the system held all 24, then confirmed all 24 stops. Eight unrelated payments still went through. When the request came later, all 24 affected payments posted first.

The distinction matters to someone deciding whether to retry a payment. A request can arrive before the operator gets an answer, even though payment has already occurred. In R189 the model mistakenly reported 12 of 36 earlier payments as stopped. The studies used local, reversible mock payments. They establish no live settlement guarantee.

## What the library covers

The **196 entries** cover completed work only. They comprise 134 study rows, 16 simulation rows, 7 retests and 39 revision results. A study can appear in more than one row. Some entries group several checks. RF does not add these categories to estimate independent experiments or a pass rate.

| Section | Entries |
|---|---:|
| [Authorization and evidence](catalog.md#authorization-and-evidence) | 18 |
| [Repeated decision trials](catalog.md#repeated-decision-trials) | 25 |
| [Performance and applications](catalog.md#performance-and-applications) | 21 |
| [Witnesses and quantum evidence](catalog.md#witnesses-and-quantum-evidence) | 11 |
| [Physical models and reliability](catalog.md#physical-models-and-reliability) | 9 |
| [Intent, policy and permissions](catalog.md#intent,-policy-and-permissions) | 21 |
| [Coherent Inheritance Framework](catalog.md#coherent-inheritance-framework) | 13 |
| [Tracking simulations](catalog.md#tracking-simulations) | 14 |
| [CITADEL feasibility tests](catalog.md#citadel-feasibility-tests) | 15 |
| [October studies](catalog.md#october-studies) | 5 |
| [November studies](catalog.md#november-studies) | 2 |
| [December studies](catalog.md#december-studies) | 3 |
| [Invoices and permission](catalog.md#invoices-and-permission) | 12 |
| [Orders and disputes](catalog.md#orders-and-disputes) | 10 |
| [Recovery and retained evidence](catalog.md#recovery-and-retained-evidence) | 10 |
| [Withdrawal and payment order](catalog.md#withdrawal-and-payment-order) | 7 |

Of the 108 identifiers in the earlier historical index, 106 have a completed result in scope. One study stopped before testing and one was a prepared package. The current edition counts only the completed short test and the completed simulation for ARK-502. A separate set of [historical case studies](https://github.com/derekhone/cif-ancient-systems-test-series/blob/1655459ef415548fcd2a2e6c6e717a2bdb31b64f/README.md) provides context outside the results table.

## How to read the evidence

- **Results.** A local pass applies only to the stated comparison. The tables separate results from retests. Monthly sections describe the reporting cycle. A study may predate its entry.
- **Selection.** This edition selects completed results with a documented outcome. It omits trials with unsettled payments or inconclusive evaluations, preparatory work and repeat verifications. A completed experiment can have a negative or mixed outcome.

- **Coverage.** This edition reports the findings that could be substantiated and released by the cutoff. Confidential studies, original files, software, operational details, participant records and third-party materials remain outside the edition. Gaps in numbering do not establish a completed test. No new trial or independent reproduction was performed for this compilation.
- **References.** An archive link may cover a series. For ARK-441 the historical release and study records differ. The July 18 RF manifest and public scoreboard supply the study references for ARK-441, ARK-449 and ARK-452. The latter two were absent from the earlier exact-title matches. This compilation does not independently resolve those deposits. WITNESS-4 reports the existing public repository result only. 
- **Corrections.** ARK-445 and ARK-455 retain both the failure and the retest. ARK-486 and DM-003 report corrections in the same row. The six criteria for ARK-498 are separate from the preceding case counts. Tool tests do not qualify the product. The simulation year for ARK-502 does not establish a year of real operation.

## Related records

[RF-PUB-002](https://zenodo.org/records/25260623) retains the [original 59 observations](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/research-update.csv) and [historical index](https://github.com/derekhone/derekhone/blob/bfae6816f4ffcf3ec71158e8e6fc15a3d4c86932/research/RF-PUB-002/historical-study-index.csv). [RF-PUB-003](https://zenodo.org/records/25262535) supplies the [monthly portfolio](https://github.com/derekhone/derekhone/blob/667fa2b6c774f05d8d3fe6571f76c2ab86eeabfb/research/RF-PUB-003/portfolio.md) and [revision register](https://github.com/derekhone/derekhone/blob/667fa2b6c774f05d8d3fe6571f76c2ab86eeabfb/research/RF-PUB-003/revision-register.md). Those releases retain their historical scope. This edition reports completed comparisons across the research program.

The [file checksums](SHA256SUMS.txt) cover the five public documents and tables in this release. They identify the files distributed here. Private evidence is excluded.

## Citation and rights

Hone, Derek (2026). *Remnant Fieldworks Experiment Library. Findings through December 15, 2026.* Remnant Fieldworks Inc. RF-PUB-004, version 1.0. Cite the entry identifier with the report. When an original study is available, cite that record for its methods and interpretation.

© 2026 Remnant Fieldworks Inc. All rights reserved. Public reading and citation only. No additional reuse license is granted. Existing records and linked works keep their original terms. No software or patent rights are granted.
