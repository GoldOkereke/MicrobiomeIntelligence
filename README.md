# Microbiome Intelligence

**Computational microbiome research and intelligence platform**

![Status](https://img.shields.io/badge/status-inception-orange)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Workflows](https://img.shields.io/badge/workflows-Nextflow%20%2F%20Snakemake-2E7D32)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> **Status: inception.** This repository currently contains planning and design documentation only.
> No analysis code exists yet. Everything below describes intended work, in the order it will be built.

---

## What this is

Microbiome Intelligence is a computational research platform for analysing human microbiome sequencing
data — and, over time, a commercial bioinformatics product.

The platform works **entirely computationally** on sequencing data produced by existing laboratories.
There is no wet lab: no sample collection, no extraction, no sequencing performed in-house. The value
sits in what can be extracted from data other people have already generated.

The build deliberately starts from science rather than from software. A pipeline that produces numbers is
worthless if the underlying research question is not defensible, if the metadata is not understood, or if
the statistics ignore compositionality and confounding. So the order of work is:

**understand the domain → choose a question → get and inspect data → build reproducible analysis →
produce defensible findings → then productise.**

## What this is not

- **Not a diagnostic tool.** Nothing here is validated for clinical use, and outputs must never be used to
  diagnose, treat, or advise an individual patient.
- **Not a wellness or supplement recommendation engine.** Microbiome–disease associations are overwhelmingly
  correlational; the platform is designed to state that plainly rather than sell certainty.
- **Not a claims-first product.** Publication-grade rigour precedes commercial packaging.

---

## Contents

- [Scientific scope](#scientific-scope)
- [Roadmap](#roadmap)
- [Final deliverables](#final-deliverables)
- [Planned architecture](#planned-architecture)
- [Scientific rigour](#scientific-rigour)
- [Planned technology stack](#planned-technology-stack)
- [Planned repository structure](#planned-repository-structure)
- [Documentation standard](#documentation-standard)
- [Engineering principles](#engineering-principles)
- [Data governance and ethics](#data-governance-and-ethics)
- [Commercial pathway](#commercial-pathway)
- [Getting started](#getting-started)
- [License](#license)

---

## Scientific scope

The domain spans five areas that must be understood before any code is written:

| Area | Why it matters |
| --- | --- |
| **Human microbiome** | Body-site ecology, temporal stability, inter-individual variation |
| **Gut microbiome** | The best-characterised site and the primary study target |
| **Sequencing technologies** | 16S rRNA amplicon vs shotgun metagenomics — different resolution, bias and cost |
| **Microbial ecology** | Community structure, diversity, stability, colonisation resistance |
| **Gut–brain axis** | The most active research area and the most prone to over-claiming |

### Methodological reality the platform must respect

- **16S and shotgun are not interchangeable.** 16S gives genus-level resolution with primer bias; shotgun
  gives species/strain and functional potential at higher cost and greater computational load.
- **The data is compositional.** Sequencing produces proportions, not absolute abundances. Anything that
  treats them as independent counts will produce spurious results.
- **Batch effects are the norm.** Extraction kit, primer set, sequencing centre and run date confound
  biology with technology, often more strongly than the effect being studied.
- **Effect sizes are small.** Most reported microbiome associations are modest and frequently fail
  replication.

---

## Roadmap

| Phase | Focus | Expected outcome |
| --- | --- | --- |
| **1. Scientific foundations** | Microbiome biology, sequencing methods, microbial ecology, gut–brain axis, current research | Strong grasp of the domain and its open questions |
| **2. Research direction and data acquisition** | Specific research question; assessment of public datasets, metadata, methods, quality | A defensible research direction and suitable datasets |
| **3. Bioinformatics pipeline** | QC, preprocessing, taxonomic profiling, functional profiling, reproducible workflows | A working computational analysis pipeline |
| **4. Statistical and exploratory analysis** | Alpha/beta diversity, differential abundance, compositionality, confounding, multiple testing | Scientifically defensible findings and reproducible reports |
| **5. Machine learning and discovery** | Classification, clustering, feature selection, biomarker candidates, validation | Evaluated models and testable hypotheses |
| **6. Research intelligence** | Literature ingestion, embeddings, hybrid search, RAG, reranking, citation-grounded answers | A research assistant for investigating and synthesising evidence |
| **7. Platform engineering** | Dataset management, analysis APIs, job orchestration, access control, provenance, reporting | A reusable microbiome analysis platform |
| **8. MLOps and AI infrastructure** | Experiment tracking, data/model versioning, deployment, monitoring, orchestration | Reliable, reproducible analytical services |
| **9. Research and validation** | External datasets, independent replication, statistical robustness, wet-lab collaboration | Stronger evidence and a path to publication |
| **10. Commercialisation** | Customer discovery, B2B services, partnerships, subscriptions, proprietary methods | A viable computational microbiome business |

Progress is tracked here and updated as each phase lands. Phases are sequential: the statistics in Phase 4
cannot rescue a question chosen badly in Phase 2.

---

## Final deliverables

- Reproducible bioinformatics pipeline
- Microbiome statistical analysis and ML workflows
- A research question with evidence-based findings
- Scientific literature intelligence system
- Deployable microbiome analysis platform
- Research documentation and potential publications
- A commercial service offering and a path to a software product

---

## Planned architecture

The target is a layered platform, not a monolith of scripts. Each layer is independently testable, and
the analysis layers stay usable both from a notebook and from the API.

```mermaid
flowchart TD
    SRC["Sequencing data<br/>16S · shotgun"] --> ING["Ingestion<br/>metadata validation · provenance"]
    ING --> QC["QC and preprocessing"]
    QC --> TAX["Taxonomic profiling"]
    QC --> FUN["Functional profiling"]
    TAX --> STAT["Statistics<br/>diversity · differential abundance"]
    FUN --> STAT
    STAT --> ML["ML and discovery"]
    STAT --> REP["Reproducible reports"]
    ML --> REP

    LIT["Scientific literature"] --> IDX["Indexing and embeddings"]
    IDX --> RAG["Hybrid search · rerank · grounded answers"]

    REP --> API["Analysis API"]
    RAG --> API
    API --> UI["Research interface"]

    API --> MLO["MLOps<br/>tracking · versioning · monitoring"]
    STAT --> MLO
    ML --> MLO
```

**Non-negotiable:** every analysis stage must be re-runnable from raw inputs plus a recorded configuration,
producing identical outputs where determinism is achievable.

### Layer responsibilities

| Layer | Responsibility |
| --- | --- |
| Ingestion | Dataset registration, metadata validation, provenance capture |
| QC | Read quality, trimming, contamination and host-read removal |
| Profiling | Taxonomic composition and functional potential |
| Statistics | Diversity, differential abundance, confounding control |
| ML | Classification, clustering, feature selection, validated prediction |
| Reports | Reproducible, self-contained analysis output |
| Research intelligence | Literature retrieval with citation-grounded answers |
| API | Programmatic access to datasets, analyses and jobs |
| MLOps | Experiment tracking, versioning, deployment, monitoring |

---

## Scientific rigour

These are the commitments that separate a research platform from a script collection. Each maps to a
concrete engineering requirement.

| Commitment | Engineering consequence |
| --- | --- |
| **Compositional awareness** | Differential abundance uses compositional methods (CLR/ILR transforms, ALDEx2, ANCOM-BC) — never raw-count tests |
| **Confounding control** | Batch, kit, site and run date are first-class metadata, never silently dropped |
| **Multiple-testing correction** | FDR control by default; uncorrected p-values are not reported as findings |
| **Effect sizes, not just p-values** | Every association reports magnitude and uncertainty |
| **Replication before claims** | A candidate must survive an independent dataset before it is called a finding |
| **Power and sample size** | Underpowered analyses are labelled exploratory, explicitly |
| **Grounded literature answers** | Answers cite retrieved text; unsupported questions are refused rather than answered |
| **Deterministic validation** | Automated checks separate "supported by the data" from "plausible but unproven" |

Any output that cannot meet these is reported as exploratory, and says so.

---

## Planned technology stack

| Layer | Intended technologies |
| --- | --- |
| **Language** | Python (analysis), R (statistical ecology where appropriate), TypeScript (interface) |
| **QC** | FastQC, MultiQC |
| **Profiling** | DADA2 / QIIME 2 (16S), Kraken2 / MetaPhlAn (taxonomic), HUMAnN (functional) |
| **Ecology statistics** | scikit-bio, phyloseq, ALDEx2 / ANCOM-BC |
| **Machine learning** | scikit-learn, SHAP, cross-validation with grouped and stratified splits |
| **Workflows** | Nextflow or Snakemake, containerised per step |
| **Research intelligence** | Sentence embeddings, hybrid retrieval, cross-encoder reranking, grounded generation |
| **Platform** | FastAPI, Pydantic, SQLAlchemy, React + TypeScript |
| **MLOps** | MLflow, DVC, Docker, orchestration, monitoring |
| **Quality** | pytest, ruff, mypy, ESLint, Prettier |

Versions are pinned once each phase begins. Nothing is installed or validated yet.

---

## Planned repository structure

```text
MicrobiomeIntelligence/
│
├── pipeline/                  # Reproducible analysis workflow
│   ├── qc/                    # Read QC and trimming
│   ├── profile/               # Taxonomic and functional profiling
│   ├── stats/                 # Diversity, differential abundance
│   ├── ml/                    # Classification, feature selection, validation
│   └── workflows/             # Nextflow / Snakemake definitions
│
├── platform/                  # Application layer
│   ├── api/                   # HTTP routes
│   ├── core/                  # Configuration, logging, errors
│   ├── data/                  # Dataset registry and metadata validation
│   ├── jobs/                  # Job orchestration
│   ├── reporting/             # Reproducible report generation
│   └── provenance/            # Lineage and audit trail
│
├── research/                  # Literature intelligence
│   ├── ingestion/
│   ├── indexing/
│   └── rag/
│
├── frontend/                  # React + TypeScript research interface
├── infrastructure/            # Docker, orchestration, deployment
├── docs/                      # Research notes and architecture decisions
├── tests/                     # Unit, integration, regression suites
├── README.md
└── LICENSE
```

Directories are created as each phase begins. This section will be updated to reflect what actually exists.

---

## Documentation standard

Every significant file and component follows a four-part standard — because this codebase must be
defensible to a scientist, a reviewer and an interviewer.

| Part | Explains |
| --- | --- |
| **1. Purpose** | Why this file or component exists |
| **2. Function** | What it does and how it works |
| **3. Design decisions** | Why this approach over the alternatives |
| **4. Tests** | What is tested, and what those tests prove |

```python
"""
Purpose:
    ...

Function:
    ...

Design decisions:
    ...

Testing:
    ...
"""
```

Comments are reserved for non-obvious *why* statements. If the code already says what it does, a comment
repeating that is noise.

### Definition of done

A component is complete when it has an implemented function, a docstring covering the four parts, tests
that assert real behaviour, and a passing test run. Behaviour is verified by execution, never by
description.

---

## Engineering principles

- **Reproducibility over convenience** — pinned versions, recorded configurations, containerised steps.
- **Explicit over implicit** — no silent sample filtering, no dropped metadata, no hidden defaults.
- **Testable boundaries** — analysis functions accept data and return data; they do not read globals.
- **Negative results are results** — the pipeline must be able to report that an effect is absent.
- **Fail loudly** — bad metadata and malformed input raise errors rather than produce plausible numbers.
- **Science before product** — analytical validity is established before anything is packaged.

---

## Data governance and ethics

The platform analyses third-party data, so governance is a first-class concern rather than a later
addition.

- **Public and licensed data only.** Every dataset must permit its stated use; data use agreements and
  licences are recorded alongside the data.
- **No re-identification.** Human-associated metadata is handled at the minimum resolution the analysis
  requires; no attempt is made to re-identify participants.
- **Provenance is mandatory.** Every dataset carries its source, version, access date and processing history.
- **Raw data is not committed.** Large or restricted datasets live outside version control; only manifests,
  checksums and retrieval instructions are stored.
- **Findings are population-level.** Results describe cohorts, never individuals.

---

## Commercial pathway

Commercialisation is Phase 10 and follows evidence rather than preceding it. Candidate routes:

- **B2B analysis services** — reproducible analysis and reporting for research groups and small biotech
  teams without in-house bioinformatics capacity.
- **Research partnerships** — collaborative studies with wet-lab groups that generate data and need
  computation.
- **Software subscription** — the platform as a hosted product once pipeline and reporting are proven.
- **Proprietary methods** — validated analytical approaches that are genuinely differentiated.

Sequencing is performed by partner laboratories. The offering is interpretation, rigour and reproducibility.

---

## Getting started

There is nothing to run yet. This repository is at inception; the scientific foundations and research
direction are the current work.

Once Phase 3 begins, this section will document environment setup, pipeline invocation and dataset
preparation with verified commands.

**Prerequisites for the work ahead**

- Python 3.11+
- Conda or Mamba (for bioinformatics tool environments)
- Nextflow or Snakemake
- Docker (for containerised pipeline steps)
- R (for statistical ecology packages)

---

## License

No license has been chosen yet. Until one is added, all rights are reserved.
