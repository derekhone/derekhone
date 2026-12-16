# Derek Hone
**Founder & CEO, Remnant Fieldworks Inc. · Builder of ExecutionProof**

---

## What I'm Building

[**ExecutionProof**](https://executionproof.io) is an independent pre-execution governance layer for consequential AI actions. It returns **ALLOW / HOLD / DENY** before any downstream system is ever called.

Payment authorization is the first production deployment boundary. The same architecture governs infrastructure commands, data release, access changes, and any irreversible AI agent action.

> ExecutionProof doesn't process payments. It governs whether AI agents are authorized to initiate them.

---

## Research library · December 15, 2026

[**Investor brief · 1 page**](research/RF-ExecutionProof-Investor-Brief.pdf) · [**Browse by research area**](research/README.md) · [**Experiment catalog**](research/RF-PUB-004/catalog.md) · [**Cite on Zenodo**](https://doi.org/10.5281/zenodo.25263762)

The library collects **196 findings across 16 sections**. It includes 134 study entries, 16 simulation entries, seven retests and 39 revision results. Some share test cases. The count describes the catalog and cannot be used as a count of independent experiments.

**Can a buyer still stop a payment?** Across the same 120 simulated event sequences, 28 payments posted after a recorded stop in R191 and zero in R192. In a separate R194 timing test, the stop came too late in all 24 cases. RF used local mock payments. No funds moved.

| Publication | Read on GitHub | Cite the archived edition |
| --- | --- | --- |
| RF-PUB-004 · Experiment Library | [36-page report](research/RF-PUB-004/RF-PUB-004-Experiment-Library.pdf) · [Results table](research/RF-PUB-004/experiments.csv) | [10.5281/zenodo.25263762](https://doi.org/10.5281/zenodo.25263762) |
| RF-PUB-003 · Q4 Research Reconciliation | [Portfolio](research/RF-PUB-003/portfolio.md) · [Revision register](research/RF-PUB-003/revision-register.md) | [10.5281/zenodo.25262535](https://doi.org/10.5281/zenodo.25262535) |
| RF-PUB-002 · Research Record | [Five-page report](research/RF-PUB-002/RF-PUB-002-Research-Record.pdf) · [Historical index](research/RF-PUB-002/historical-study-index.csv) | [10.5281/zenodo.25260623](https://doi.org/10.5281/zenodo.25260623) |

© 2026 Remnant Fieldworks Inc. All rights reserved for these reports and tables. Public reading and citation only. Earlier works retain their own terms.

---

## Public Repository Map

### 🏢 Product
| Repository | Role |
|-----------|-------|
| [rf-100](https://github.com/derekhone/rf-100) | RF-100 Pre-Execution Control Standard — open public review |
| [vaultproof-agent-guard](https://github.com/derekhone/vaultproof-agent-guard) | VaultProof Agent Guard — open-source, live |

### 🔬 Authorization Boundary Research
| Repository | Role |
|-----------|-------|
| [executionproof-testbeds](https://github.com/derekhone/executionproof-testbeds) | ARK series (65 experiments) + EP-SEC adversarial security series (10 experiments, incl. preserved FAIL + remediation) |

### 🛡️ Adversarial Security
| Repository | Series |
|-----------|-------|
| [executionproof-testbeds](https://github.com/derekhone/executionproof-testbeds) `/ep-sec-001-009/` | EP-SEC policy tests. EP-SEC-009 failed and the separate EP-SEC-009b retest passed. [Zenodo DOI](https://doi.org/10.5281/zenodo.21940858) |

### ⚙️ Intent Binding & Authority Partitioning
| Series | Location | Experiments | Status |
|-------|---------|------------|-------|
| Intent Binding (IB-001-003) | [executionproof-testbeds](https://github.com/derekhone/executionproof-testbeds/tree/main/intent-binding) `/intent-binding/` | 3 | IB-001 FAIL (K2) → IB-002 FAIL (K3) → IB-003 PASS (12/12) — validated remediation sequence |
| Authority Partitioning (AUTH-001-002) | [executionproof-testbeds](https://github.com/derekhone/executionproof-testbeds/tree/main/authority-partitioning) `/authority-partitioning/` | 2 | AUTH-001 PASS (18/18 separation-of-duties), AUTH-002 PASS (18/18 composition safety) |

These experiments test whether authenticated human intent survives machine transformation (Intent Binding) and whether independently authorized actions compose safely under separation-of-duties constraints (Authority Partitioning). Full evidence packages (preregistrations, ledgers, ProofRecords, per-experiment results) and the connecting RESEARCH-NOTE-001 are in the linked subdirectories.

### ⚛️ Quantum Witness Research
| Repository | Series |
|-----------|-------|
| [witness-testbeds](https://github.com/derekhone/witness-testbeds) | WITNESS — quantum-sourced authorization nonces |
| [bellwether-testbeds](https://github.com/derekhone/bellwether-testbeds) | BELLWETHER — Bell-violation entropy witness |
| [chrono-testbeds](https://github.com/derekhone/chrono-testbeds) | CHRONO — Leggett-Garg temporal witness |
| [omni-testbeds](https://github.com/derekhone/omni-testbeds) | OMNI — threefold spatial/temporal/contextual witness |
| [trinity-testbeds](https://github.com/derekhone/trinity-testbeds) | TRINITY — three-processor CHSH fusion |
| [quantum-governance-testbed](https://github.com/derekhone/quantum-governance-testbed) | QG — verdict stability, cross-backend reproducibility, IBM hardware studies |

### 🎯 Intent Fidelity
| Repository | Role |
|-----------|-------|
| [intent-fidelity-testbed](https://github.com/derekhone/intent-fidelity-testbed) | FIDELITY — measuring whether AI models preserve human intent before the execution boundary |

### 🔭 Exploratory
| Repository | Role |
|-----------|-------|
| [dark-matter-quantum-sim](https://github.com/derekhone/dark-matter-quantum-sim) | DM series — toy Hamiltonian simulations. Honest scope, no real DM detection claimed |

### 🧬 Coherent Inheritance Framework (CIF)
| Repository | Role |
|-----------|-------|
| [cif-phase1-testbeds](https://github.com/derekhone/cif-phase1-testbeds) | Phase 1 — closed falsification program (4 confirmed, 5 falsified) |
| [cif-phase1-testbeds](https://github.com/derekhone/cif-phase1-testbeds) `/cif-laad-stage0/` | CIF-LAAD Stage 0 — coherence-gated inheritance falsification + batch-mode observation (SIMULATION-ONLY, TRL 3). Pre-registered hypothesis FALSIFIED. |
| [cif-phase1-testbeds](https://github.com/derekhone/cif-phase1-testbeds) `/cif-laad-validation-series/` | CIF-LAAD Validation Series — 8 preregistered experiments (42 scenario-mode units, 30 seeds each). Track continuity, false-track suppression, provenance validated; coherence-gate and identity-stability falsified; Stone-Soup/SORT benchmark pending. [Zenodo DOI](https://doi.org/10.5281/zenodo.22255738) |
| [cif-ancient-systems-test-series](https://github.com/derekhone/cif-ancient-systems-test-series) | Ancient systems case studies — 16 records |
| [inheritance-math](https://github.com/derekhone/inheritance-math) | IMF Python library + formal whitepaper — v1.2.1 |

---

## Historical research snapshots

These counts reflect what RF reported at the dates shown. The [December library](research/README.md) distinguishes studies, simulations, retests and engineering revisions.

### September 1, 2026 · Federal snapshot
**106** documented design-before-execution experiments across **12 research families**

**95 PASS · 8 preserved FAIL · 4 remediated FAIL→PASS** — negatives preserved, not deleted
**3 special-status:** 1 GATE-STOP · 1 SMOKE-PASS · 1 NOT-EXECUTED
**16** public repositories · **86** Zenodo publications · **8** pending non-provisional USPTO patent applications
**Hardware-backed ML-DSA-65** post-quantum signing live via AWS KMS

*On September 1, 2026, Remnant Fieldworks Inc. submitted NSF PESOSE Track 3 Proposal #2641427 titled "ExecutionProof — An Open-Source Ecosystem for Verifiable Pre-Execution Authorization of Autonomous Actions." The proposal references a founder-led experimental corpus of 106 preregistered experiments across 12 research families. Submission does not constitute NSF endorsement, peer review, validation, or award.*

### October 2026 snapshot
**108** canonical experiments across **13** research families
**96 PASS · 9 preserved FAIL · 3 special-status** — negatives preserved, not deleted
**93** published Zenodo works — [remnant-fieldworks community](https://zenodo.org/communities/remnant-fieldworks/)
**16** public repositories · **8** pending non-provisional USPTO patent applications

Internal/founder-led experimental corpus; independent academic validation is the next phase.

---

## Methodology

Every experiment in this portfolio follows the same discipline:
**Document before execution → define kill conditions → execute → publish outcome regardless of result.**

Negative results are preserved. Remediation experiments are run and preregistered separately — they do not overwrite the original FAIL (see EP-SEC-009 → 009b, ARK-445 → 445b, ARK-455 → 455b, IB-001 → IB-003). Claims are narrowed when evidence demands it. The CIF Phase 1 closure is the clearest example: when the data did not support the stronger "Unified" designation, the name was retired and the claim narrowed. That is the standard.

---

## Where to Start

- **Commercial product:** [executionproof.io](https://executionproof.io)
- **Company:** [remnantfieldworks.com](https://remnantfieldworks.com)
- **Governance standard:** [RF-100 on GitHub](https://github.com/derekhone/rf-100) · [DOI](https://doi.org/10.5281/zenodo.21777032)
- **EP-SEC adversarial series:** [Zenodo DOI](https://doi.org/10.5281/zenodo.21940858)
- **Research community:** [Zenodo community](https://zenodo.org/communities/remnant-fieldworks/)
- **Contact:** derek@ownerremnantfieldworks.com

---

*Built in faith. Tested in public. Claims kept narrower than the evidence.*

