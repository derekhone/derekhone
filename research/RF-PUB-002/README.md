# The Remnant Fieldworks Research Record

**Derek Hone · Remnant Fieldworks Inc. · 15 December 2026 · RF-PUB-002 · Version 1.0**

[Read the five-page report](RF-PUB-002-Research-Record.pdf) · [Compare the new observations](research-update.csv) · [Find a historical study](historical-study-index.csv)

## When can a payment be called stopped?

A supplier payment is authorized. The controller withdraws approval. Confirmation never arrives. Was the payment stopped, did it post first, or is the outcome still unknown?

In a matched comparison of 120 event orders, the earlier model posted 28 payments after a recorded stop. The later model posted zero after it. In both versions, 40 payments had already posted before the stop. In a separate late-request condition, all 24 payments posted first. The difference between requesting a stop and recording one matters.

A separate recovery test illustrates the importance of source evidence. In eight development cases where reliable evidence survived, all eight prior payments were recognized. When the complete payment history was lost, all eight comparison cases repeated payment. In 24 other cases the model incorrectly reported an earlier payment as stopped.

RF ran these comparisons with reversible, simulated payments on one host. These are deliberately chosen event orders, with no live processor, no movement of funds and no independent validation. They do not measure deployment reliability. R194 has a completed local result. R195 is development-only. The application question at R152 remains under review.

## What the tables cover

| Table | Unit and cutoff | How to use it |
| --- | --- | --- |
| [research-update.csv](research-update.csv) | 59 selected observations through December 15 | Read the comparison, evidence class, counted outcome and qualification together. A blank count indicates a qualitative observation. |
| [historical-study-index.csv](historical-study-index.csv) | 108 identifiers in the 13 families listed on October 2 | Follow the reference for each verdict. Original studies and retests have separate rows. |
| [zenodo-records.csv](zenodo-records.csv) | 97 distinct public record IDs in the exact-name author search before this release | Labels describe subjects in brief. Open the record for its exact title, creators, version and terms. |
| [repositories.csv](repositories.csv) | 20 public repositories, including the profile | The commit links preserve the public state inspected before this publication. Dates use UTC. |

## Reading the evidence

The December application tests, synthetic models, published studies, and review activities answer different questions. In the application review, 888 of 1,000 synthetic proposals completed locally, 62 were held, 45 were refused, and five were accepted despite incorrect source information. These are disjoint groups. In contrast, model comparisons often reuse the same cases under different conditions. Never sum the rows into a single success rate.

The historical table reconstructs the identifiers in the [October RF Research Index](https://remnantfieldworks.com/research) using public study records and the [November correction](https://github.com/derekhone/executionproof-testbeds/blob/e1769c910c97ab23288dc7144cbc9c3cf6a389f7/CORPUS_ERRATUM_2026-11-17b.md). The 65 ARK entries comprise ARK-441 through ARK-503 plus ARK-445b and ARK-455b. Other families contribute 43 entries. Some rows record a decision, a hold, a smoke test or a package without a completed run. The source columns preserve these distinctions. No current program-wide experiment total or pass rate is asserted.

The [Zenodo author search](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hone%2C%20Derek%22&sort=newest) and the [RF community](https://zenodo.org/communities/remnant-fieldworks/) have different membership. The author listing counts records displayed at the cutoff, without expanding all versions. We matched titles or series to 105 historical rows. Some links cover multiple studies. ARK-449 and ARK-452 have references on GitHub but no exact title match in this author listing. WITNESS-4 is held. The links convey topic relationships. They do not verify the contents of each deposit or certify equivalence between versions.

## Beyond the historical list

- [Cryptographic policy](https://zenodo.org/records/23248351) preserves the partial original result alongside its remediation.
- [Agent portability](https://zenodo.org/records/23407994) covers four frameworks and five benign cases per framework. Its [preregistration](https://zenodo.org/records/23407844) is a separate record for the same study.
- [ProofRecord and AAR](https://zenodo.org/records/24322610) documents a synthetic interoperability release candidate. The demonstration distinguishes an authorized action from a report of dispatch.
- [CompositionProof](https://zenodo.org/records/22666466) remains a longitudinal study without a final campaign verdict. [CIF Phase 1](https://zenodo.org/records/21343713), [mathematics](https://zenodo.org/records/21819351), simulation, case studies, standards and policy documents have separate scopes.

RF compiled its more recent observations from internal test summaries and controlled comparisons. Those rows communicate reported outcomes. The package excludes source code, execution instructions, raw data, private evidence, implementation designs and third-party review materials. RF makes no claim that this summary enables independent reproduction. The checksum list covers only the public files in this edition.

## Citation and rights

Hone, Derek (2026). *The Remnant Fieldworks Research Record, December 2026*. Remnant Fieldworks Inc. RF-PUB-002, version 1.0. Cite the specific study identifier or comparison when quoting a result.

© 2026 Remnant Fieldworks Inc. All rights reserved. RF makes this edition available for public reading and citation. No additional reuse license is granted. Existing records and linked works keep their original terms. No software or patent rights are granted.
