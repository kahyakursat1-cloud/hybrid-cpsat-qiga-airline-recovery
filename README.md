# Hybrid CP-SAT and Quantum-Inspired Optimization for Airline Disruption Recovery with Explainable Decision Support

Companion repository to the manuscript of the same title, submitted to *Expert Systems with Applications* (Elsevier).

This repository contains exactly the materials a reviewer or interested reader needs to assess and reproduce the work:

```
.
├── main.tex                 — Manuscript LaTeX source
├── main.pdf                 — Compiled manuscript (37 pages)
├── figures/                 — All figures referenced from main.tex
├── experiments/             — Reproduction scripts, datasets, cached results
└── submission_docs/         — Cover letter, highlights, supplementary README,
                              CRediT statement, conflict-of-interest declaration
```

## Reading the manuscript

Open `main.pdf`. For the LaTeX source, see `main.tex`. The compile chain is:

```bash
pdflatex main.tex
pdflatex main.tex   # second pass for cross-references
```

(No BibTeX run is required — references are inline via `\bibitem` in the `thebibliography` environment.)

## Reproducing the numerical results

See `submission_docs/SUPPLEMENTARY_README.md` for the full per-table reproduction guide. In brief:

| Manuscript table              | Script                                       |
|-------------------------------|----------------------------------------------|
| Tab 4 (Baseline-150)          | `experiments/run_baselines.py`               |
| Tab 6 (RealCal-300)           | `experiments/run_all_methods_realdata.py`    |
| Tab 10 (Stochastic-50/100)    | `experiments/run_baselines.py --stochastic`  |
| Tab 11 (SysVal-140)           | `experiments/run_baselines.py --sysval`      |
| Tab 12 (Scale-1/4/8/12d)      | `experiments/run_scalability.py`             |
| Tab 16 (XAI metrics)          | `experiments/run_xai_quantitative.py`        |
| Tab 18 (FTL sensitivity)      | `experiments/run_ftl_sensitivity.py`         |
| Case Study (Sec. 7)           | `experiments/case_study_nov2023.py`          |

### Environment

- Python ≥ 3.9
- `ortools ≥ 9.11` (Google OR-Tools, CP-SAT solver)
- `numpy`, `pandas`, `xgboost`, `shap`, `matplotlib`, `seaborn`

Hardware reference: Intel i7-12700 @ 4.9 GHz, 32 GB DDR5 RAM. The 32 GB memory ceiling is binding for the monolithic CP-SAT runs at Scale-8d and Scale-12d (Table 12 — these rows report `OOM @ 32 GB`).

## Headline result

The manuscript maps airline disruption recovery into four operational regimes governed by CP-SAT's residual optimality gap:

| Regime                                  | Instance       | Recommended method            | Hybrid effect                  |
|-----------------------------------------|----------------|--------------------------------|--------------------------------|
| Deterministic, CP-SAT converged (gap=0) | RealCal-300    | CP-SAT alone (~10 ms)         | warm-started QIGA: **−0.7%**   |
| Deterministic, gap-bounded (gap≈2%)     | Baseline-150   | Hybrid (CP-SAT + QIGA)        | warm-started QIGA: **+5%**     |
| Stochastic uncertain                    | Stochastic-50/100 | Hybrid (CP-SAT may time out)| feasible across 90–92% of scenarios in <5 s |
| Multi-day large-scale (>500 flights)    | Scale-8d/12d   | Rolling Horizon + CP-SAT/QIGA | only practical path (monolithic CP-SAT runs out of memory) |

The warm-start mechanism preserves feasibility unconditionally and bounds the worst-case objective regression to −0.7% (formalised in Empirical Property 1 — *Q-bit measurement drift*). This is an honest characterisation, not a monotonic-improvement guarantee.

## Data and code availability

Synthetic datasets in `experiments/real_calibrated_tk_*.csv` are generated from publicly available Turkish Airlines route network data and IATA 2024 statistics; no proprietary airline data is included. Author identifiers in script headers have been replaced with placeholders for the review process; upon acceptance the repository will be re-pointed to a permanent Zenodo DOI and the anonymisation reverted.

## Licence

Code (`experiments/`): MIT licence will apply upon publication.
Synthetic datasets: CC BY 4.0 will apply upon publication.

## Contact

See the manuscript for corresponding-author details. Pre-acceptance review queries should go through the journal editorial system.
