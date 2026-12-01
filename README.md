# Salon Experimentation & Causal Impact Analysis

End-to-end experimentation and causal inference pipeline evaluating a 22-outlet salon and spa network (12 Coimbatore treatment outlets and 10 comparable control outlets across 300,000 simulated POS records and 18,000 experimental bookings).

> **Methodological & Data Transparency Notice:** This project uses reproducible synthetic data (`SEED = 42`) because no proprietary raw POS or production experiment logs were supplied with the starter package. All empirical figures represent controlled simulation outputs engineered to validate causal inference pipelines rather than observed commercial records.

## Repository Structure
- `Salon_Experiment_Causal_Analysis.ipynb`: Full Python analysis notebook covering POS data hygiene, two-proportion power analysis, SRM & SMD balance checks, Welch's $t$-test, $2,000\times$ bootstrap CIs, CUPED variance reduction, service segmentation, and outlet-clustered Two-Way Fixed Effects (TWFE) Difference-in-Differences.
- `Salon_Experiment_Causal_Analysis_Complete_Report.docx`: Complete 15-section capstone report including cover page, abstract, database architecture, experiment design, statistical results, embedded charts, threats to causal validity, and executive **GO** decision memo.
- `outputs/`: Generated high-resolution visualizations (`did_trends.png`, `cuped_comparison.png`, `service_segments.png`).

## Summary of Benchmark Findings
| Workstream / Analysis | Baseline | Estimated Causal Effect | 95% Confidence Interval | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **A/B Test: Scheduled No-Show Rate (Raw)** | $21.57\%$ | $-4.61\text{ pp}$ ($-21.4\%$ rel) | $[-5.76\text{ pp}, -3.45\text{ pp}]$ | **GO** ($p = 5.69 \times 10^{-15}$) |
| **A/B Test: No-Show Rate (CUPED)** | $21.57\%$ | $-4.78\text{ pp}$ | $[-5.89\text{ pp}, -3.67\text{ pp}]$ | **$7.58\%$ Variance Reduction** |
| **Guardrail: Advance Cancellations** | $8.99\%$ | $+0.23\text{ pp}$ | $[-0.61\text{ pp}, +1.07\text{ pp}]$ | **Safe / Neutral** ($p = 0.592$) |
| **Guardrail: Completed Rev / Visit** | $\text{INR } 2,244$ | $-\text{INR } 76.28$ | $[-\text{INR } 174.30, +\text{INR } 21.74]$ | **Neutral** ($p = 0.127$) |
| **Q4 DiD: Coimbatore Rollout Lift** | $\text{INR } 2,243.62$ | $+\text{INR } 139.16/\text{visit}$ | $[+\text{INR } 91.71, +\text{INR } 186.61]$ | **Validated** ($p = 9.03 \times 10^{-9}$) |

## How to Reproduce
```bash
pip install numpy pandas scipy statsmodels matplotlib jupyter
jupyter notebook Salon_Experiment_Causal_Analysis.ipynb
