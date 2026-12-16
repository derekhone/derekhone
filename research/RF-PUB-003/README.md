# Remnant Fieldworks Q4 Research Reconciliation

**RF-PUB-003  ·  Version 1.0  ·  1 October to 15 December 2026  ·  Derek Hone**

[Five-page report](RF-PUB-003-Q4-Reconciliation.pdf) · [Portfolio by month](portfolio.md) · [Revision register](revision-register.md) · [Crosswalk to RF-PUB-002](coverage.md)

## What changes when someone presses stop?

In one local test a withdrawal request arrived during a payment check. The earlier version let all 24 affected mock payments post. The next version held all 24, then confirmed each stop. Eight unrelated payments still went through. Move the request later and all 24 affected payments posted first. A report that says “stop requested” cannot tell the reader which outcome occurred.

That distinction also matters after an interruption. Among ten uncertain cases, four payments had posted and six had not. The model resolved all ten when it could consult the earlier history. In a separate test, losing that history led to repeat payments. See R176–177 and R193–195 in the revision register.

## What this edition adds

This Q4-to-date supplement expands the [December research record](https://doi.org/10.5281/zenodo.25260623). The earlier release remains unchanged. It contains a historical index and selected observations. This edition maps all 108 prior identifiers and all 59 observation rows, separates 62 December revision labels from study counts and adds detail on 48 distinct local checks. Each revision has a short finding or a statement of what the record establishes.

The dates apply to the review window. Earlier records appear for context. The portfolio includes public studies, local results, ongoing work and design activity across disciplines. Some studies have separate registration, results and correction records. RF makes no claim that each record represents another experiment or that every internal trial is public.

## Evidence limits

The authors reviewed existing records. No new experiment was run for this report. RF used local applications, synthetic data and reversible mock payments. No real funds moved. The comparisons provide neither independent certification nor a field failure rate. R152 remains under review. R194 has a local result. R195 is development evidence only. A hold leaves the result unresolved until later evidence distinguishes a stop from an earlier payment.

Only aggregate findings, qualifications and public references appear here. The edition excludes software, execution instructions, raw evidence, confidential work and third-party materials. [File checksums](SHA256SUMS.txt) identify these public files. They do not authenticate underlying experimental results.

## Citation and rights

Hone, Derek (2026). *Remnant Fieldworks Q4 Research Reconciliation. October 1 through December 15, 2026.* Remnant Fieldworks Inc. RF-PUB-003, version 1.0. Cite the study, row or revision alongside the report. For an earlier finding, use its own study record where available.

© 2026 Remnant Fieldworks Inc. All rights reserved. Public reading and citation only. No additional reuse license is granted. Existing records and linked works keep their original terms. No software or patent rights are granted.
