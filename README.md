# Hydrogen-3-DEMATEL-VIKOR-ABM
├── data/ # Expert-elicitation datasets and results
│ ├── dematel_E1.csv … dematel_E10.csv # Ten expert direct-relation matrices (19 × 19)
│ ├── dematel_results.csv # Aggregated DEMATEL results (D, R, prominence, relation, group)
│ ├── vikor_weights.csv # VIKOR criterion weights (normalised prominence)
│ ├── vikor_results.csv # VIKOR S, R, Q for A1–A3
│ ├── vikor_sensitivity.csv # VIKOR v-sensitivity and ±10% weight perturbations
│ ├── abm_params_all.csv # ABM parameter elicitation (10 experts × 12 parameters)
│ ├── abm_initial_all.csv # ABM initialisation data (10 experts × 5 items)
│ ├── abm_face_validation_all.csv # Face-validation ratings (10 experts × 10 statements)
│ ├── abm_scenario_plausibility_all.csv # Scenario plausibility ratings (10 experts × 4 scenarios)
│ ├── abm_output_ranks_all.csv # Output-indicator rankings (10 experts × 6 indicators)
│ └── kendall_w_summary.csv # Kendall's W concordance across all expert-elicited stages
├── results/
│ ├── calibrated_config.csv # Calibrated ABM parameters (expert medians, IQR, SD)
│ ├── abm_results_raw_400runs.csv # Raw ABM output (100 replications × 4 scenarios × 26 years)
│ ├── abm_summary_mean_sd.csv # Per-year mean ± SD and 95% CI per scenario
│ ├── abm_2050_outcomes.csv # 2050 outcomes per scenario
│ └── abm_sensitivity.csv # Full-factorial sensitivity sweep
├── figures/
│ ├── dematel_network_heatmap.png/.pdf # DEMATEL total-relation matrix heatmap
│ ├── vikor_bar_chart.png/.pdf # VIKOR S, R, Q bar chart
│ ├── abm_trajectories_updated.png/.pdf # Figure 6 — ABM trajectories 2025–2050
│ ├── abm_2050_boxplots_updated.png/.pdf # Figure 7 — 2050 outcome distributions
│ ├── abm_sensitivity_heatmap_updated.png/.pdf # Figure 8 — sensitivity heatmap
│ ├── figure2a_workflow_updated.png/.pdf # Figure 2a — simulation workflow flowchart
│ └── figure2b_dataflow_updated.png/.pdf # Figure 2b — DEMATEL → VIKOR → ABM data flow
├── notebooks/
│ ├── Hydrogen ABM.ipynb # Main analysis notebook
│ ├── cell18_abm_eq8.py # ABM simulation with Eq. (9) threshold (standalone)
│ └── make_diagrams.py # Script to generate Figures 2a and 2b
├── manuscript/
│ └── (manuscript and response documents)
└── README.md
