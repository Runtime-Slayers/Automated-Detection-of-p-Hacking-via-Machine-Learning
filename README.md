# Automated p-Hacking Detector for Scientific Literature

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Statistical Auditing](https://img.shields.io/badge/Audit-p--curve%20%7C%20caliper%20%7C%20GRIM-green.svg)]()

This repository implements a multi-test statistical audit framework to detect p-hacking—the selective reporting of significant results—in scientific publications. Integrating four distinct meta-scientific diagnostics, the pipeline analyzes statistical reporting consistency and grades paper quality via a composite Reproducibility Credit Score (RCS).

---

## 🔍 Audit Pipeline Architecture

The flowchart below outlines the statistical audit workflow, from data ingestion through test application to publication bias analysis and quality score output:

```mermaid
graph TD
    subgraph Data Ingest
        A[Scientific Publication Corpus<br>N = 500 Papers] --> B[Data Extraction]
        B --> C[Statistical Variables<br>p-values, reported means, sample size N, effect size d]
    end

    subgraph Statistical Forensics
        C --> D1[p-Curve Analysis<br>Wilcoxon & Binomial Right-Skew Checks]
        C --> D2[Caliper Test<br>Density Ratio in 0.04-0.05 vs 0.03-0.04]
        C --> D3[GRIM Test<br>Integer consistency of reported means]
        C --> D4[Reproducibility Credit Score<br>Weighted 10-point Quality Grade]
    end

    subgraph Meta-Science Diagnostics
        D1 & D2 & D3 & D4 --> E[Publication Bias Analysis<br>Rosenthal Fail-Safe N]
        E --> F[File Drawer Estimation<br>Inflation Factor Calculation]
    end

    F --> G[Comprehensive Audit Report<br>Honest vs p-Hacked Classification]
```

---

## 📈 Audit Results and Metrics

Applied to a synthetic corpus of **500 papers** containing a 37.6% p-hacking contamination rate:

### 1. Caliper Test
The caliper test checks for an anomalous excess of p-values just below the $\alpha = 0.05$ threshold relative to the control region:
* **Caliper Ratio** (density in $[0.04, 0.05)$ vs. $[0.03, 0.04)$): **1.432**
* **Binomial Test p-value**: **0.041** (Statistically significant excess, indicating publication bias)

### 2. Reproducibility Credit Score (RCS)
The RCS is a 10-point weighted composite rating (expressed as a percentage) evaluating individual paper reporting rigor:

| Group | Mean RCS | N | Interpretation |
| :--- | :---: | :---: | :--- |
| **Honest Papers** | **86.7%** | 312 | Rigorous reporting, high sample size power |
| **p-Hacked Papers** | **69.0%** | 188 | Selection bias, inflated effect sizes |
| **Score Gap** | **17.7%** | — | Highly discriminative ($p < 0.001$) |

### 3. File Drawer Estimation
* **Observed Discovery Rate**: **76.9%** (compared to the expected rate under unbiased conditions)
* **File-Drawer Inflation Factor**: **1.537×** (suggesting that for every 100 published significant findings, approximately 54 null findings remain unpublished in the file drawer).

---

## ✍️ Reproducibility Credit Score (RCS) Criteria

The 10-point weighted scoring model evaluates the following components:

| Criterion | Weight | Description |
| :--- | :---: | :--- |
| **Sample Power** | 2.0 | Sample size $N \ge 64$ (sufficient for 80% power at $d=0.5$) |
| **Rigor** | 1.5 | Single a-priori hypothesis (number of tests $\le 2$) |
| **Effect Reporting** | 1.0 | Explicit reporting of effect sizes |
| **Caliper Integrity** | 2.0 | No reporting of boundary p-values in $[0.04, 0.05)$ |
| **GRIM Pass** | 1.5 | Reported means match mathematical sample sizes |
| **Boundary Margin** | 1.0 | No p-values close to the margin $0.045 - 0.05$ |
| **Effect Magnitude** | 1.0 | Effect size $d > 0.3$ |

---

## 📁 Repository Structure

```
.
├── code/
│   └── phacking_engine.py    # Primary engine generating corpus, running tests, and plotting
├── data/                      # Dataset output folder (created during runtime)
├── figures/                   # Generated evaluation plots (p-curves, caliper, RCS, etc.)
├── validation/                # Pipeline verification results & metrics JSON
├── paper.pdf                  # Compiled research manuscript
├── REPORT.md                  # Comprehensive technical preprint report
└── README.md                  # Project overview and documentation
```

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
   *(Note: Core requirements include `numpy`, `pandas`, `scipy`, `matplotlib`, and `seaborn`)*

### Running the Audit
Run the primary script to simulate the corpus, perform the statistical audits, generate figures, and export metrics:
```bash
python code/phacking_engine.py
```

---

## 📄 License and Copyright

This work is licensed under a [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

© 2026 Runtime-Slayers / Bhavanam Rajendra Reddy et al. All rights reserved.