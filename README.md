# Microbiome Intelligence

**A computational intelligence platform for human microbiome sequencing data.**

![Status](https://img.shields.io/badge/status-week%201%20of%2010-blue)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> **Status: Week 1 of 10 — product foundation.** The repository currently holds the product
> specification and the Week 1 Day 1 records. No analysis code exists yet; the Python foundation
> lands on Day 4.

---

## Contents

- [What this is](#what-this-is)
- [Who it is for](#who-it-is-for)
- [What it is not](#what-it-is-not)
- [The first use case](#the-first-use-case)
- [Scope: first release vs later](#scope-first-release-vs-later)
- [Step by step: 10 weeks, 60 working days](#step-by-step-10-weeks-60-working-days)
- [Where we are now](#where-we-are-now)
- [Architecture](#architecture)
- [Planned repository structure](#planned-repository-structure)
- [Documentation](#documentation)
- [How we will manage the project](#how-we-will-manage-the-project)
- [Getting started](#getting-started)
- [License](#license)

---

## What this is

Microbiome Intelligence enables research and biotechnology organisations to transform human microbiome
sequencing data into reproducible biological analyses, discoverable patterns, predictive models and
evidence-supported research insights.

It is built as a real software platform — independent analytical engines, an API, a database, a web
interface, AI capabilities and deployable infrastructure — **not** another list of possibilities.

Sequencing is performed by external laboratories. The value is what can be extracted from data that
already exists.

## Who it is for

| User | What they need |
| --- | --- |
| Microbiome researchers | Analyse datasets, investigate microbial patterns and generate reproducible results |
| Bioinformatics teams | Automate and standardise computational workflows |
| Biotechnology companies | Extract functional and predictive insights from their sequencing data |
| Pharmaceutical research teams | Investigate microbial signatures and their potential relevance to research programmes |
| Clinical research organisations | Analyse cohort-level microbiome data for research studies |
| Research institutions | Manage datasets, collaborate and produce evidence-supported reports |

## What it is not

- It does not collect samples or perform sequencing.
- It does not replace sequencing laboratories.
- It does not diagnose patients.
- It does not recommend supplements or treatments.
- It does not claim that statistical associations prove causation.
- It does not automatically turn every discovered microbial signature into a validated biomarker.

These boundaries exist for scientific credibility and commercial trust.

---

## The first use case

**Inflammatory bowel disease (IBD) and human gut microbiome variation.**

| Decision | Choice | Status |
| --- | --- | --- |
| Research area | IBD cohort comparison | Locked |
| Sequencing modality | Shotgun metagenomics | Locked |
| Primary dataset | HMP2 / IBDMDB | Selected — suitability to be verified on Day 2 |
| Secondary dataset | PRJNA400072 | Selected — independent validation |
| Future extension | PRJNA1198911 | Deferred — 3.39 TB raw data |

**Primary research question:**

> Can reproducible differences in gut microbial composition, functional potential and community
> structure be identified between individuals with Crohn's disease, ulcerative colitis and non-IBD
> controls, and can these features support robust cohort-level prediction?

**Why shotgun metagenomics:** species-level resolution and direct functional profiling, which the
research questions require. The costs are higher compute per sample, mandatory host-read depletion in QC,
fewer candidate datasets, and a limit on cross-modality validation (16S cohorts can only validate at
genus level).

**Important:** Crohn's disease and ulcerative colitis remain separate cohort labels where the dataset
supports that distinction; they are not merged into one IBD group by default.

**Success, first version:** register a dataset and its metadata → define cohorts from documented
metadata → generate taxonomic and functional profiles → identify differences with appropriate methods
and corrections → compare predictive models against baselines → test generalisation beyond training
data → produce a reproducible report with limitations and provenance.

---

## Scope: first release vs later

The complete platform is one thing; what can credibly be finished first is another. The first release
demonstrates breadth across the engineering stack **and** goes deep enough in the core analysis workflow
to be credible.

### In the first release

| Area | First-release scope |
| --- | --- |
| Workspace | Projects, datasets, sample metadata and user access |
| Data ingestion | At least one complete sequencing-data workflow, plus support for processed feature tables |
| Bioinformatics | QC, taxonomic profiling and functional profiling appropriate to the selected dataset |
| Microbial analytics | Diversity, differential abundance, compositional analysis and cohort comparison |
| Community modelling | Microbial association networks and community structure analysis |
| ML discovery | Clustering, classification, feature selection and model evaluation |
| Advanced ML | At least one substantive representation-learning or graph-learning experiment |
| Scientific AI | Literature retrieval, grounded generation, structured outputs and a controlled research assistant |
| Reports | Reproducible analytical and ML reports |
| Backend | API, PostgreSQL, background jobs and file storage |
| Frontend | Working research interface |
| MLOps | Experiment tracking, versioning, reproducible training and model serving |
| Infrastructure | Docker, cloud deployment, CI/CD and monitoring |
| Security | Authentication, permissions, secrets management and audit trail |

### Not in the first release

Part of the longer product direction, but not blocking the first release:

- Full multi-omics integration
- Multiple advanced sequencing workflows beyond the initial validated paths
- Large-scale distributed GPU training
- Sophisticated multi-agent research orchestration
- Enterprise billing and subscription management
- Extensive organisation-to-organisation collaboration
- Advanced generative biological modelling
- Clinical or patient-level applications, which need a different validation and regulatory pathway

---

## Step by step: 10 weeks, 60 working days

Six days per week, one rest/catch-up day. Every week's work contributes directly to the application.

| Week | Milestone | Focus |
| --- | --- | --- |
| **1** | Defined use case and data foundation | Product foundation, research question and data acquisition |
| **2** | Working ingestion pipeline | Data ingestion and bioinformatics foundation |
| **3** | Microbial feature generation | Taxonomic and functional profiling |
| **4** | Scientific analysis engine | Microbial analytics and statistical engine |
| **5** | First ML discovery workflows | ML discovery and predictive modelling |
| **6** | Advanced AI/ML capability | Advanced ML and model infrastructure |
| **7** | Scientific AI engine | Scientific intelligence, LLMs and agents |
| **8** | Usable integrated application | Backend, application and system integration |
| **9** | Deployed platform | Cloud, infrastructure and MLOps |
| **10** | First commercial demonstration | Reliability, security, validation and commercial demonstration |

The sequence is deliberate:

- Establish a research use case and data foundation first.
- Build the computational engine before the interface depends on it.
- Establish analytical validity before presenting ML findings.
- Integrate AI after there are real analysis outputs for it to work with.
- Build and deploy the platform around the actual workloads.

This is an ambitious first-release roadmap. It is not a promise that every advanced capability will be
production-grade after ten weeks. It is a promise that a working end-to-end platform exists, with depth
in the areas that matter most.

---

## Where we are now

### Week 1 — Product foundation, research question and data acquisition

**Objective:** decide what the first demonstration will prove, and establish the technical foundation.

| Day | Implementation | Status |
| --- | --- | --- |
| **1** | Finalise the first user workflow, define the initial research question, specify what a successful analysis should produce | ✅ Done |
| **2** | Evaluate candidate public gut microbiome datasets: sequencing type, sample size, metadata, study design, licensing, quality | In progress — candidates identified, inspection next |
| **3** | Select the initial dataset and define the data contract for sequencing files, sample metadata and cohort information | Planned |
| **4** | Initialise the repository, Python environment, Git workflow, configuration management, linting and type checking | Planned |
| **5** | Design the core data model: organisations, users, projects, datasets, samples, files and provenance | Planned |
| **6** | Implement the first dataset registration and metadata-validation workflow, with unit tests and a small end-to-end test | Planned |

**Day 1 delivered:** the initial use case, the decision record for IBD + shotgun metagenomics, three
candidate shotgun datasets, and a provisional dataset decision (HMP2 / IBDMDB primary, PRJNA400072
validation, PRJNA1198911 deferred).

**Week 1 deliverables:**

- A defined initial use case ✅
- A selected and documented dataset — candidates chosen; suitability pending Day 2 inspection
- A working project structure — pending Day 4
- Initial database models — pending Day 5
- Dataset registration and metadata validation — pending Day 6

---

## Architecture

Modular architecture with clear boundaries, rather than one large application containing all the
analytical logic.

```mermaid
flowchart TB
    UI["React + TypeScript<br/>workspace · dashboards · reports · AI assistant"]
    API["FastAPI<br/>auth · projects · datasets · analyses · jobs · reports"]
    PG[("PostgreSQL<br/>users · projects · metadata · jobs · provenance")]
    OBJ[("Object storage<br/>sequencing data · intermediates · models")]
    Q["Job queue and workflow engine<br/>retries · resource management · status"]

    BIN["Bioinformatics<br/>QC · taxonomic · functional profiling"]
    ANA["Analytics<br/>statistics · community modelling · ML"]
    SAI["Scientific AI<br/>retrieval · LLMs · agents · evaluation"]
    REP["Reporting<br/>visualisation · reports · exports"]
    INF["Infrastructure<br/>Docker · cloud · CI/CD · MLflow · monitoring"]

    UI --> API
    API --> PG
    API --> Q
    API --> OBJ
    Q --> BIN
    Q --> ANA
    Q --> SAI
    Q --> REP
    ANA --> OBJ
    BIN --> OBJ
    INF -.-> API
    INF -.-> Q
```

### Architectural decisions

1. **Separate analytical logic from the application.** The same analysis is callable from a Python
   workflow, a notebook or the API.
2. **Use asynchronous jobs.** Large bioinformatics and model-training tasks never block an HTTP request.
3. **Keep large data out of PostgreSQL.** Files live in object storage; the database holds metadata and
   references.
4. **Version everything important.** Dataset versions, pipeline configurations, software environments,
   analysis runs and model versions.
5. **Make components independently testable.** A failure in literature retrieval does not break microbial
   profiling.
6. **Design for reproducibility.** An analysis is rerunnable from its inputs and recorded configuration,
   with deterministic outputs wherever achievable.

---

## Planned repository structure

The codebase reflects the product architecture, not the order in which files happen to be written.
Directories are created as their components are implemented — no empty folders for appearance.

```text
MicrobiomeIntelligence/
│
├── apps/
│   └── web/                         # React + TypeScript
│
├── services/
│   ├── api/                         # FastAPI application
│   ├── worker/                      # Background job execution
│   └── ai/                          # LLM and agent services
│
├── microbiome/
│   ├── ingestion/                   # Dataset and metadata ingestion
│   ├── qc/                          # Quality control
│   ├── profiling/                   # Taxonomic and functional profiling
│   ├── statistics/                  # Statistical analysis
│   ├── ecology/                     # Community and network modelling
│   ├── discovery/                   # ML discovery
│   ├── models/                      # Predictive and deep learning models
│   └── evaluation/                  # Scientific and ML evaluation
│
├── scientific_intelligence/
│   ├── ingestion/                   # Literature and evidence ingestion
│   ├── indexing/
│   ├── retrieval/
│   ├── generation/
│   ├── agents/
│   └── evaluation/
│
├── platform/
│   ├── database/
│   ├── authentication/
│   ├── organisations/
│   ├── projects/
│   ├── datasets/
│   ├── jobs/
│   ├── reporting/
│   └── provenance/
│
├── workflows/
│   └── nextflow/                    # Orchestration definitions
│
├── infrastructure/
│   ├── docker/
│   ├── terraform/
│   ├── aws/
│   ├── kubernetes/
│   └── monitoring/
│
├── experiments/
│   ├── classical_ml/
│   ├── deep_learning/
│   ├── graph_learning/
│   └── representation_learning/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── end_to_end/
│   ├── performance/
│   └── security/
│
├── scripts/
├── configs/
├── docs/
├── pyproject.toml
└── README.md
```

---

## Documentation

| Document | Purpose |
| --- | --- |
| [docs/product/initial_use_case.md](docs/product/initial_use_case.md) | First use case: research area, question, cohorts, constraints |
| [docs/product/dataset_selection.md](docs/product/dataset_selection.md) | Dataset decision, rationale and acquisition strategy |
| [docs/roadmap/week-01/day-01-first-analysis-problem.md](docs/roadmap/week-01/day-01-first-analysis-problem.md) | Day 1 record, decision log and dataset candidates |

Every significant file and component follows a four-part standard: **Purpose** (why it exists),
**Function** (what it does), **Design decisions** (why this approach), **Tests** (what proves it works).
Comments are reserved for non-obvious *why* statements; a comment that repeats the code is noise.

---

## How we will manage the project

1. **No technology without a product requirement.** Every technology must answer why it is used, what
   problem it solves and what alternatives were considered.
2. **No feature is complete because it runs once.** It needs tests, meaningful evaluation and
   reproducibility.
3. **No invented results.** No claim of accuracy, performance, customer demand or scientific discovery
   until it has been measured.
4. **Every major implementation becomes an interview story.** For each significant feature we capture:
   the problem, the design, the alternatives considered, the trade-offs, what went wrong, how it was
   tested, and what we would improve.

---

## Getting started

Nothing to run yet. This repository is in Week 1 of the build — the Python foundation and first code
arrive on Day 4.

**Prerequisites for the work ahead**

- Python 3.11+
- PostgreSQL
- Docker
- Node.js 20+ (frontend, Week 8)
- Conda or Mamba, for bioinformatics tool environments

---

## License

No license has been chosen yet. Until one is added, all rights are reserved.
