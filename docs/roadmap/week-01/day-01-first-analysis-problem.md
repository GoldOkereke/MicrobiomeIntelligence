# Week 1 — Day 1: Define the first analysis problem

> **Week 1 objective:** establish what Microbiome Intelligence will analyse first, what data it
> needs, and how the platform will represent and manage that data.

This week is not about reading microbiome material and writing notes for its own sake. By the end of
Week 1 we should have a defined first use case, a selected real dataset, a documented data contract, the
initial repository, and a working dataset-registration and metadata-validation workflow.

---

## Week 1 deliverables

1. A defined initial research and commercial use case.
2. A dataset-selection decision supported by actual dataset inspection.
3. A data contract for sequencing files, samples and metadata.
4. A working Python project foundation.
5. Initial PostgreSQL data models.
6. A tested dataset-registration and metadata-validation workflow.

---

## Today's focus

Product requirements + research question + dataset requirements.

One central question:

**What specific problem will the first working version of Microbiome Intelligence solve, and what
evidence will it produce?**

The proposed starting point remains cohort comparison and microbial signature discovery, but that must be
made concrete before selecting a dataset.

---

## 1. The initial use case — locked

**Inflammatory bowel disease (IBD) and gut microbiome variation**, with **shotgun metagenomic
sequencing** as the primary modality.

Why it is a strong starting point:

- It is directly relevant to human gut microbiome research.
- It gives a meaningful cohort-comparison problem.
- It supports taxonomic, functional and community-level analysis.
- It provides opportunities for statistical analysis, biomarker discovery and predictive modelling.
- It is relevant to potential research, pharmaceutical and biotechnology customers.

With shotgun metagenomics the first dataset must support more than identifying which bacteria are present:
enough information to investigate microbial community composition, functional potential, cohort
differences and, if the study design permits, predictive modelling.

---

## 2. The first research problem (working question)

**Project:** Microbiome Intelligence — IBD Cohort Analysis

**Working research question:**

> Can reproducible differences in gut microbial composition, functional potential and community
> structure be identified between individuals with Crohn's disease, ulcerative colitis and non-IBD
> controls, and can these features support robust cohort-level prediction?

The initial analysis will investigate:

- Taxonomic composition and differential abundance.
- Functional pathways and metabolic potential.
- Alpha and beta diversity.
- Microbial community structure and associations.
- Candidate microbial signatures.
- Predictive performance and generalisation across cohorts.

We will account for repeated measurements, medication exposure, disease activity, age, sequencing batch
and other available covariates. For predictive modelling, samples from the same participant must not leak
across training and test sets.

We will also distinguish exploratory associations from validated biological findings.

**Secondary questions:**

1. Which microbial taxa differ between the cohorts?
2. Which microbial functions or pathways show differences?
3. Are there distinct microbial community patterns?
4. Can microbial features distinguish the cohorts in a predictive model?
5. Do discovered signatures remain consistent across independent datasets?

**Expected outputs:**

- Taxonomic composition analysis
- Functional profiling
- Diversity and community comparisons
- Differential abundance results
- Candidate microbial signatures
- Predictive model evaluation
- Independent validation where suitable data is available
- Evidence-supported research report

> **Important distinction:** Crohn's disease and ulcerative colitis remain separate cohort labels where
> the dataset supports that distinction. They are not automatically merged into one IBD group; each is
> analysed separately before any combined IBD analysis is considered.

---

## 3. Definition of success

| Requirement | Acceptance condition |
| --- | --- |
| Dataset ingestion | Register a dataset and its associated metadata |
| Cohort definition | Identify comparison groups using documented metadata |
| Taxonomic analysis | Generate and inspect microbial abundance profiles |
| Functional analysis | Analyse functional profiles when supported by the data |
| Statistical discovery | Identify differences using appropriate methods and corrections |
| ML | Compare predictive models against baselines |
| Validation | Test whether findings generalise beyond the training data |
| Reporting | Produce reproducible results with limitations and provenance |

No arbitrary accuracy target is set today. The dataset, study design and baseline performance will inform
appropriate evaluation criteria.

---

## 4. Today's implementation tasks

### File 1 — `docs/product/initial_use_case.md`

> Superseded by the final [docs/product/initial_use_case.md](../../product/initial_use_case.md),
> which reflects the locked research question and the selected datasets.

```markdown
# Microbiome Intelligence — Initial Use Case

## 1. Research Area
Human gut microbiome and inflammatory bowel disease (IBD).

## 2. Problem
Research organisations need reliable computational methods to
analyse gut microbiome sequencing data, compare cohorts, discover
microbial patterns and investigate functional differences.

## 3. Primary Research Question
Can reproducible differences in gut microbial composition,
functional potential and community structure be identified
between IBD cohorts and appropriate comparison cohorts?

## 4. Secondary Questions
- Which microbial taxa differ between cohorts?
- Which microbial functions or pathways differ?
- Are there distinct microbial community patterns?
- Can microbial features distinguish the cohorts?
- Are discovered signatures reproducible across independent datasets?

## 5. Initial Analytical Scope
- Dataset and metadata validation
- Sequencing quality control
- Taxonomic profiling
- Functional profiling where supported
- Diversity analysis
- Differential abundance analysis
- Microbial community analysis
- Candidate signature discovery
- Predictive modelling
- Independent validation

## 6. Intended Users
- Microbiome researchers
- Bioinformatics teams
- Biotechnology organisations
- Pharmaceutical research teams
- Clinical research organisations

## 7. Product Outputs
- Structured microbial feature tables
- Quality-control reports
- Statistical analysis results
- Candidate microbial signatures
- Model evaluation reports
- Evidence-supported research reports

## 8. Scientific Boundaries
- Findings are exploratory unless independently validated.
- Association does not establish causation.
- Model predictions are not clinical diagnoses.
- Results must include appropriate limitations.
- Dataset provenance and processing configurations must be retained.

## 9. Dataset Selection Status
Pending inspection and comparison of candidate public datasets.

## 10. Initial Use Case Status
Provisional — subject to dataset suitability.
```

### File 2 — `docs/product/initial_requirements.md`

```markdown
# Initial Product Requirements

## Functional Requirements

FR-001: Users can create research projects.

FR-002: Users can register microbiome datasets.

FR-003: Users can associate sample metadata with datasets.

FR-004: The platform validates dataset structure and metadata.

FR-005: The platform records dataset provenance.

FR-006: Users can define cohort groups.

FR-007: Users can submit supported analysis workflows.

FR-008: Users can inspect analysis results.

FR-009: Users can generate reproducible reports.

## Non-Functional Requirements

NFR-001: Analysis workflows must be reproducible.

NFR-002: Large files must not be stored as database blobs.

NFR-003: Invalid input must produce informative errors.

NFR-004: Dataset and analysis versions must be traceable.

NFR-005: Long-running workflows must support asynchronous execution.

NFR-006: Sensitive data must have appropriate access controls.

NFR-007: Analytical components must be independently testable.

## Initial Constraints

- Computational platform only.
- Publicly accessible, appropriately licensed datasets initially.
- No clinical diagnosis.
- No unsupported biological claims.
- No raw sequencing files committed to Git.
```

---

## 5. Engineering discussion — why separate entities?

Before writing ingestion code, one design decision must be understood:

**Why are the dataset, sample and sequencing file separate entities?**

Consider a realistic case:

- One research dataset contains 500 samples.
- Each sample has demographic and study metadata.
- Each sample may have multiple sequencing files.
- The dataset may be processed using multiple pipeline versions.
- The same sample could appear in different analytical runs.

Storing everything in one giant table creates duplication and makes it difficult to track individual files
and analysis history.

Initial conceptual relationship:

```text
Organisation
    |
    └── Research Project
            |
            └── Dataset
                  |
                  ├── Samples
                  |     └── Sample Metadata
                  |
                  ├── Sequencing Files
                  |
                  └── Analysis Runs
                         |
                         ├── Pipeline Version
                         ├── Configuration
                         └── Results
```

This is an early domain model, not the final database schema. It will be refined when the models are
implemented on Day 5.

---

## Day 1 checkpoint — decision locked

### Question 1 — Should IBD be the first research area?

- [x] **Yes** — use IBD as the first use case (locked).
- [ ] **No** — investigate colorectal cancer and the gut microbiome instead.
- [ ] **No** — investigate obesity and metabolic health instead.
- [ ] **Compare first** — evaluate these areas before selecting one.

### Question 2 — What should the first dataset support?

- [ ] **16S sequencing first**
- [x] **Shotgun metagenomics first**
- [ ] **Evaluate both**, then select the strongest dataset

### Decision log

| Item | Decision | Date |
| --- | --- | --- |
| First research area | Inflammatory bowel disease (IBD) and gut microbiome variation | 2026-12-10 |
| Primary sequencing modality | Shotgun metagenomics | 2026-12-10 |
| Use-case status | Locked; dataset suitability still to be verified on Day 2 | 2026-12-10 |

**Consequences of choosing shotgun metagenomics:**

- Species- and strain-level taxonomic resolution is available, not just genus.
- Functional potential can be profiled directly (pathways, gene families), which strengthens secondary
  question 2 without relying on inference from 16S.
- Candidate datasets are fewer and larger per study, and compute cost per sample is materially higher.
- 16S datasets remain useful for **independent validation** only if the comparison is made at a
  resolution both methods support (typically genus level) — otherwise results are not directly comparable.
- QC must handle host-read depletion, which shotgun data requires and 16S data does not.


---

## Dataset candidates

The locked direction — IBD + shotgun metagenomics — narrowed the search to three relevant shotgun
metagenomics datasets.

| Dataset | What it offers | Main limitation |
| --- | --- | --- |
| **HMP2 / IBDMDB** — PRJNA398089 and related projects | Longitudinal IBD cohort, healthy controls, Crohn's disease and ulcerative colitis; extensive multi-omics context | More complex study design; repeated samples per participant and potential treatment effects must be handled carefully |
| **PRJNA400072** | 220 SRA experiments, shotgun metagenomes paired with LC-MS metabolomics, and non-IBD controls | Smaller cohort and still substantial raw-data volume: approximately 0.62 TB |
| **PRJNA1198911** | 366 samples from newly diagnosed, treatment-naive patients; metadata includes disease subtype, disease location, severity and activity measures | Approximately 3.39 TB of sequence data — expensive and cumbersome for a first end-to-end implementation |

### Candidate 1 — HMP2 / IBDMDB (recommended primary research cohort)

The strongest foundation for the first research question.

- Includes healthy controls, Crohn's disease and ulcerative colitis.
- Longitudinal sampling makes it possible to study changes over time, not just differences between groups.
- Includes shotgun metagenomics and other molecular measurements.
- Has an established research history and published analytical workflows.

The original HMP2 research makes its raw and processed data available through IBDMDB, HMP DACC, Qiita
and SRA.

Resources: [IBDMDB data portal](https://ibdmdb.org/), [iHMP data resources](https://www.ihmpdcc.org/data.php),
[NCBI BioProject PRJNA398089](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA398089)

### Candidate 2 — PRJNA400072 (recommended secondary validation cohort)

Combines shotgun metagenomics with metabolomics, giving a possible future route into multi-omics
integration: associations between microbial features, functional potential and measured metabolites.

- 220 SRA experiments
- 224 BioSamples
- 928 gigabases of sequence data
- Approximately 0.62 TB of raw data

Resource: [NCBI BioProject PRJNA400072](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA400072)

### Candidate 3 — PRJNA1198911

Scientifically attractive: newly diagnosed, treatment-naive IBD patients — valuable for investigating
microbial patterns with potentially fewer treatment-related confounders. It also includes clinically
meaningful distinctions such as Crohn's disease location and endoscopic severity.

Its 3.39 TB of raw data is too large to be the first processing target. Revisit for a selected-sample
experiment or external validation.

Resource: [NCBI BioProject PRJNA1198911](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1198911)

---

## Dataset decision

| Role | Dataset | Purpose |
| --- | --- | --- |
| **Primary** | HMP2 / IBDMDB | Core analytical and ML development |
| **Secondary** | PRJNA400072 | Independent cohort comparison and validation |
| **Future extension** | PRJNA1198911 | Treatment-naive cohort analysis |

**Implementation decision:** do not download every raw FASTQ file immediately. Use the available
processed taxonomic and functional profiles to establish the analytical engine, inspect the data
structure and build the first reproducible analyses. Then select a manageable raw-read subset to
implement and benchmark the actual bioinformatics pipeline.

This gives two meaningful engineering problems:

1. Can we correctly ingest, validate and analyse existing microbiome profiles?
2. Can we independently process raw shotgun reads and reproduce comparable analytical outputs?

These are different capabilities, and the platform should demonstrate both.

**Caveat:** dataset selection is provisional until sample-level metadata, file availability,
licensing/access terms and study design have been inspected. Sample counts must not be confused with
participant counts.

---

## Next

**Week 1, Day 2 — dataset inspection and acquisition.** Inspect the actual HMP2 data rather than rely on
the published study description.

1. Which processed taxonomic and functional tables are available.
2. Which metadata fields exist and how they are represented.
3. How samples map to individual participants.
4. How many usable samples and participants belong to each cohort.
5. Whether medication, disease activity and longitudinal information are available.
6. What access conditions apply to each resource.
7. Which raw FASTQ files can be used for the first processing experiment.

The dataset is only fully selected once those checks are complete. There is a strong candidate, but
sample-level suitability is not yet verified.
