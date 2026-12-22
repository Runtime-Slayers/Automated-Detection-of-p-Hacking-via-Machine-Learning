# Automated p-Hacking Detection in Scientific Literature: A Multi-Test Statistical Audit Framework with Reproducibility Credit Scoring

<!-- STANDARDS_BADGES_START -->
[![CI](https://github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/actions/workflows/ci.yml/badge.svg)](https://github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/actions/workflows/codeql.yml/badge.svg)](https://github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/badge)](https://scorecard.dev/viewer/?uri=github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning)
[![fair-software.eu (2/5)](https://img.shields.io/badge/fair--software.eu-%E2%97%8F%20%20%E2%97%8B%20%20%E2%97%8B%20%20%E2%97%8F%20%20%E2%97%8B-orange)](https://fair-software.eu)
[![REUSE status](https://api.reuse.software/badge/github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning)](https://api.reuse.software/info/github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning)
[![codecov](https://codecov.io/gh/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning/graph/badge.svg)](https://codecov.io/gh/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
<!-- ZENODO_DOI_BADGE -->
<!-- SWHID_BADGE -->
<!-- RRID_BADGE -->
<!-- BIOTOOLS_BADGE -->
<!-- OSF_BADGE -->
<!-- OPENSSF_BEST_PRACTICES_BADGE -->
<!-- READTHEDOCS_BADGE -->
<!-- PREPRINT_OR_JOSS_BADGE -->
<!-- STANDARDS_BADGES_END -->

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
![p-hacking](https://img.shields.io/badge/Domain-p-hacking-blue) ![reproducibility](https://img.shields.io/badge/Domain-reproducibility-blue) ![p-curve analysis](https://img.shields.io/badge/Domain-p-curve%20analysis-blue) ![caliper test](https://img.shields.io/badge/Domain-caliper%20test-blue)

This repository implements the research pipeline for the **Automated p-Hacking Detection in Scientific Literature: A Multi-Test Statistical Audit Framework with Reproducibility Credit Scoring** project, developed by the Runtime-Slayers research group.

---

## 📊 Pipeline Architecture

The flowchart below visualizes the methodology, code modules, and logical execution sequence of the project:

```mermaid
graph TD
    subgraph "Phase 1: Environment & System Setup"
        N0["Ingest & Parse: Automated p-Hacking Detection in Scientific Literature: A Multi-Test Statistical Audit Framework with Reproducibility Credit Scoring"]
        N1["Introduction"]
    end
    subgraph "Phase 2: Signal & Core Processing"
        N2["Do automated statistical tests reliably flag p-hacking in syn"]
        N3["Can the RCS differentiate p-hacked from honest papers"]
        N4["Paper"]
    end
    subgraph "Phase 3: Validation & Performance Evaluation"
        N5["Generate Corpus"]
        N6["Phackingdetector"]
        N7["Collect Significant Ps"]
    end
    N0 --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N5 --> N6
    N6 --> N7
    N7 -->|"Optimize Parameters / Adaptive Loop"| N2
    N1 -->|"Secondary Analysis Path"| N_branchA["Secondary Parallel Process"]
    N_branchA --> N3
```

---

## 🔍 Abstract & Research Context

The reproducibility crisis in science has highlighted the prevalence of p-hacking — the practice of selectively reporting statistical tests to achieve significance. This paper presents a comprehensive automated audit framework for detecting p-hacking in corpora of published papers. Applied to a synthetic corpus of **500 papers** (37.6% p-hacked), the framework employs four complementary detection methods: p-curve analysis, the caliper test, GRIM (Granularity-Related Inconsistency of Means), and a Reproducibility Credit Score (RCS). The caliper test detects a statistically significant excess of p-values in [0.04, 0.05) (ratio = 1.432, p = 0.041). The RCS discriminates p-hacked from honest papers with an 17.6-point gap (86.7 vs 69.1 mean RCS). The file-drawer inflation factor is estimated at 1.537×, suggesting substantial unpublished null results. This framework provides journal editors and meta-analysts with an automated, scalable tool for screening submissions for suspicious statistical patterns.

**Keywords:** p-hacking, reproducibility, p-curve analysis, caliper test, GRIM test, file-drawer problem, meta-science, statistical auditing

---

## 📊 Key Evaluation Metrics

| Criterion | Weight |
|---|---|
| Adequate sample size (N ≥ 64 for 80% power, d = 0.5) | 2.0 |
| Single a-priori test (n_tests ≤ 2) | 1.5 |
| Effect size reported | 1.0 |
| No caliper-zone p-value | 2.0 |
| GRIM test pass | 1.5 |
| No p close to 0.045–0.05 | 1.0 |
| Large effect size (d > 0.3) | 1.0 |

---

## 📁 Repository Structure

The project directory consists of the following core structures:
  - `code/` — Pipeline execution scripts and model training modules
  - `figures/` — Plots, charts, and visualizations generated by the pipeline
  - `validation/` — Automated test metrics and results
  - `BT10_pHacking_Detection.md`
  - `code`
  - `figures`
  - `data`
  - `validation`
  - `paper.pdf` — Compiled research manuscript
  - `README.md` — Project documentation and setup guide

---

## 🚀 Setup and Usage

### Prerequisites
* Python 3.8 or higher
* Pip package manager

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/Runtime-Slayers/Automated-Detection-of-p-Hacking-via-Machine-Learning.git
   cd Automated-Detection-of-p-Hacking-via-Machine-Learning
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Analysis
To run the primary analysis pipeline and regenerate all models, figures, and metrics:
```bash
python code/*.py
```
*(Look in the `code/` directory for specific pipeline execution files)*

---

## 📄 License and Copyright

This work is licensed under a [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

© 2026 Runtime-Slayers / Bhavanam Rajendra Reddy et al. All rights reserved.
