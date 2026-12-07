# economic-mobility-modeling
# Upward Economic Mobility & Infrastructure Modeling

Cross-sectional econometric and machine learning pipeline analyzing structural drivers of upward economic mobility across **572 U.S. commuting zones** using combined Harvard Opportunity Atlas outcomes and County Health Rankings data.

* **Econometric & Interaction Modeling:** Estimated baseline and controlled OLS specifications in `statsmodels`—evaluating multicollinearity (VIF), nested ANOVA comparisons, and interaction terms via Johnson-Neyman threshold analysis to pinpoint inflection points for municipal policy.
* **Variable Selection & Regularization:** Executed Best Subsets (`mlxtend`), Sequential Feature Selection (SFS), LASSO, Elastic Net, and Group LASSO (`scikit-learn`, `skglm`) with cross-validation to build a dual-tier predictive framework.
* **Deliverables:** Full Quarto analysis (`mobility_analysis.qmd`), executive presentation slides, and final research report.

Developed for DATA 5600 (Introduction to Regression and Machine Learning for Analytics), Utah State University — instructed by Prof. Barrett, PhD
