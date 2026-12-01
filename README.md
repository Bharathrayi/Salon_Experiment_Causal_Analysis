# Salon & Spa Experimentation & Causal Impact Analysis

End-to-end causal inference and A/B experimentation pipeline evaluating a 22-outlet salon and spa chain (~300,000 POS appointment records across Coimbatore and Control Tamil Nadu outlets).

## Repository Contents
- `Salon_Experiment_Causal_Analysis.ipynb`: Full Python analysis notebook (POS data hygiene, power analysis, SRM & balance diagnostics, Welch's t-test, CUPED variance reduction, segmented heterogeneous treatment effects, and outlet-clustered Difference-in-Differences).
- `Salon_Experiment_Causal_Analysis_Report.docx`: Executive decision memo, experiment design specification, statistical findings, visualizations, and threats to validity.

## Key Results
- **A/B Experiment (Smart Confirmation + Micro-Deposit):** Reduced scheduled no-shows by **-4.66 pp** (`95% CI: [-5.83 pp, -3.48 pp]`, `p = 8.29e-15`), with **9.87% variance reduction** via CUPED.
- **Q4 Coimbatore Rollout (Difference-in-Differences):** Isolated **+INR 159.29/visit** (`95% CI: [+INR 131.94, +INR 186.63]`) true causal lift from +INR 154.14/visit festive seasonality (parallel trends verified, `p = 0.4531`).
