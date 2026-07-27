# Chasing-Whiffs-Pitch-Type-Zone-Analysis-of-Blue-Jays-2025-Postseason-Pitching

Which pitch types and locations generate the most swings and misses for Toronto Blue Jays pitchers? This project uses 2025 MLB postseason Statcast data to answer that question through exploratory data analysis, spatial visualization, and predictive modeling.

Research Questions
Which pitch types generate the highest whiff rate?
How does whiff rate vary across Statcast zones?
Does pitch type effectiveness depend on zone location (interaction effects)?

A "whiff" is defined as a swing with no contact (swinging strike, swinging strike blocked, or missed bunt).

Data
Source: MLB 2025 Statcast Postseason pitch-by-pitch data (14,096 records)
Scope: Filtered to 2,788 pitches thrown exclusively by Toronto Blue Jays pitchers
Rows missing critical tracking data (release speed, spin rate, movement, zone) were dropped to avoid imputation bias

Note: The raw dataset is not included in this repository. See Data Access below.

Methodology
Feature engineering: count-state leverage (Ahead/Behind/Neutral), pitch-zone interaction terms (e.g., SL Z14)
Preprocessing: StandardScaler on continuous physics variables, one-hot encoding for categorical features
Modeling: 70/30 stratified train-test split preserving the natural 13.2% whiff rate, with class_weight='balanced' to address class imbalance
Logistic Regression — interpretable baseline; test ROC-AUC 0.692 (5-fold CV average 0.685)
Random Forest — captures non-linear interactions; used for Gini feature importance
Key Findings
Off-speed/breaking pitches (Splitter, Sweeper, Slider, Knuckle Curve) produced far higher whiff rates than fastballs (50.3% vs. 14.2%)
Chase zones (13 & 14) were dramatically more effective than the strike zone, with Slider–Zone 14 reaching a 70.0% whiff rate
Pitch effectiveness is highly location-dependent — the pitch-zone interaction outperformed pitch type alone as a predictor
Because of severe class imbalance (13.2% whiffs), ROC-AUC and recall were prioritized over raw accuracy

Full details, limitations, and caveats (small-sample zones, postseason-only bias, missing confounders like pitch sequencing and catcher framing) are discussed in the written report.

Repository Structure
.
├── README.md
├── notebook/
│   └── Final_Project_Math_2130.ipynb   # EDA, feature engineering, and modeling
└── report/
    └── Math2130_Final_Report_GroupA.pdf 
Data Access

To reproduce the analysis, download the MLB 2025 Statcast Postseason pitch-by-pitch dataset and place it at the path referenced in the notebook (data/Data_MLB_2025_StatcastPostseason_PitchByPitch_...csv), or update the file_path variable in the first data-loading cell. The notebook was originally developed in Google Colab with the data mounted from Google Drive — update the drive.mount(...) cell or swap in a local path before running elsewhere.


Team Project 
