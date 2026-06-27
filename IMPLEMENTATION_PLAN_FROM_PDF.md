# Implementation Plan From PDF

Source document: `C:/Users/qurba/OneDrive/Desktop/Model Performance Improvement Plan.pdf`

Repository audited: `C:/Users/qurba/OneDrive/Documents/AI social media manager`

Audit date: 2026-06-19

## PDF Summary

The PDF defines the next phase as a model performance improvement effort for a TEKNOFEST 2026 medical AI / clinical genomics binary classification project. The model predicts whether genetic variants are Pathogenic or Benign using ACMG-compatible clinical annotations.

The document explicitly says not to rewrite the project. The priority is measurable, leakage-safe improvement of the existing model pipeline, with medical reliability as important as leaderboard-style performance. The final model must be robust, calibrated, interpretable, and defensible in a clinical genomics setting.

The primary objective is to improve validation and expected hidden-test performance across medically relevant metrics, especially ROC-AUC, PR-AUC, F1 Macro, class-specific F1, MCC, Balanced Accuracy, Pathogenic recall, Specificity, PPV, NPV, Brier Score, calibration quality, and fold stability. Accuracy alone must not be optimized.

## Concrete Action Items Extracted From The PDF

1. Audit the existing project files, notebooks, training scripts, preprocessing, feature engineering, model outputs, validation strategy, metrics, feature set, thresholding, calibration, and ensembling.
2. Identify the current best model, weakest metric, overfitting or underfitting signals, fold instability, class-specific weaknesses, Pathogenic recall quality, calibration quality, suspicious features, and hidden-test realism.
3. Create a medical-metric evaluation module.
4. Compute ROC-AUC, PR-AUC, Accuracy, Balanced Accuracy, Precision, Recall, Specificity, F1 Binary, F1 Macro, MCC, Brier Score, Log Loss, Confusion Matrix, Sensitivity, PPV, and NPV.
5. Report metrics per fold and aggregate mean, standard deviation, minimum, maximum, and confidence interval where possible.
6. Define and use MedicalScore:

   `0.20 * ROC_AUC + 0.20 * PR_AUC + 0.20 * F1_Macro + 0.20 * MCC + 0.10 * Balanced_Accuracy + 0.10 * Pathogenic_Recall`

7. Replace simple random train/test validation with robust cross-validation if needed.
8. Compare StratifiedKFold, RepeatedStratifiedKFold, GroupKFold if group/panel/gene information exists, and leave-one-panel-out validation if panel identifiers can be inferred.
9. Use out-of-fold predictions for final model comparisons.
10. Save OOF predictions for every model.
11. Audit leakage and feature quality.
12. Detect constant, near-constant, duplicate, highly correlated, label-leaking, ID-like, suspiciously predictive, high mutual-information, and dataset-source-like categorical features.
13. For suspicious features, calculate target correlation or mutual information, check fold stability, test performance with and without the feature, then decide whether to keep, transform, or remove it.
14. Create a leakage report.
15. Add missingness indicators.
16. Test log1p, rank, quantile, and robust-scaling transformations for numeric features.
17. Test interactions between frequency-like, conservation-like, in-silico score, and missingness features.
18. Test row-wise aggregate features such as mean, standard deviation, min, max, missing count, high-risk score count, and low-frequency count.
19. Test categorical strategies: CatBoost native categorical handling, leakage-safe target encoding, frequency encoding, and rare-category grouping.
20. Train and compare Logistic Regression with ElasticNet, Random Forest, ExtraTrees, XGBoost, LightGBM, CatBoost, HistGradientBoosting, and calibrated linear models.
21. Save fold models, OOF probabilities, metrics, confusion matrices, and threshold sensitivity results.
22. Implement Optuna optimization for CatBoost, LightGBM, XGBoost, and ExtraTrees using MedicalScore.
23. Use early stopping, pruning, saved best trials, and saved optimization history.
24. Test class-handling strategies: no weighting, balanced weights, custom positive weighting, scale_pos_weight, and threshold adjustment.
25. Compare class strategies by Pathogenic Recall, Benign Specificity, MCC, F1 Macro, and PR-AUC.
26. Search thresholds from 0.05 to 0.95 for F1 Macro, MCC, Balanced Accuracy, Pathogenic Recall with minimum Specificity, and MedicalScore.
27. Report best threshold per objective, confusion matrix per threshold, trade-offs, and recommended final threshold.
28. Include a clinically safer threshold option prioritizing Pathogenic Recall while preserving acceptable Specificity.
29. Test calibration strategies: no calibration, Platt scaling, isotonic regression, and beta calibration if available.
30. Evaluate calibration with Brier Score, Log Loss, calibration curve, Expected Calibration Error, and reliability diagram.
31. Build ensembles using OOF predictions only.
32. Test simple average, weighted average, rank average, soft voting, and stacking with Logistic Regression, Ridge/ElasticNet, and LightGBM if safe.
33. Optimize ensemble weights on OOF predictions.
34. Reject ensembles that improve ROC-AUC while worsening MCC, F1 Macro, PR-AUC, or calibration.
35. Perform error analysis on false negatives, false positives, low-confidence errors, high-confidence errors, panel-specific errors, and feature-pattern-specific errors.
36. Generate error tables, error-associated feature summaries, probability distribution plots, per-fold confusion matrices, and threshold impact plots.
37. Analyze fold-to-fold metric variance, feature importance stability, SHAP stability, prediction variance, ensemble disagreement, and threshold stability.
38. Prefer stable hidden-test robustness over a slightly higher but unstable mean score.
39. Select the final model using MedicalScore, MCC, F1 Macro, PR-AUC, Pathogenic Recall, calibration, fold stability, interpretability, and hidden-test generalization expectation.
40. Produce a final comparison table with model name, feature set, threshold, calibration, ROC-AUC, PR-AUC, F1 Macro, MCC, Balanced Accuracy, Pathogenic Recall, Specificity, and Brier Score.
41. Deliver current baseline performance, improved performance, before/after comparison, best single model, best ensemble, best threshold, best calibration method, feature selection decision, leakage audit summary, medical metric report, error analysis summary, and hidden-test strategy.

## Prioritized Engineering Roadmap

### P0 - Safety, Measurement, And Audit Foundation

P0 work must happen before any model tuning. It prevents fake improvement, leakage, and metric chasing.

1. Confirm the correct repository checkout and ensure project files are present.
2. Audit the current pipeline before editing training behavior.
3. Add or verify a medical metrics module.
4. Add or verify leakage-safe cross-validation and OOF prediction generation.
5. Add or verify the MedicalScore calculation.
6. Add baseline metric reporting and artifact saving.
7. Add a leakage/feature-quality audit report.
8. Add threshold search based on OOF predictions, without changing the final model blindly.
9. Preserve existing training entry points and current working behavior.

### P1 - Model Improvement Experiments

P1 should run after P0 establishes trustworthy evaluation.

1. Compare robust validation strategies.
2. Add missingness, numeric transformation, interaction, aggregate, and categorical encoding experiments.
3. Train and compare candidate models under the same validation framework.
4. Add Optuna optimization for the strongest candidate families.
5. Compare class weighting and threshold strategies.
6. Save per-model OOF predictions and fold artifacts.

### P2 - Finalization, Calibration, Ensembling, And Interpretability

P2 should run only after P1 identifies stable candidate models.

1. Compare calibration strategies.
2. Build OOF-only ensembles and stacking models.
3. Perform detailed error analysis.
4. Analyze stability and interpretability.
5. Produce final model selection tables and hidden-test strategy.
6. Generate final deliverables and plots.

## Repository Audit Findings

### Current Workspace State

The current audited directory contains only Git metadata and no project files:

- `.git/`

Git state:

- Branch: `master`
- Commits: none detected
- Remote: none detected
- Working tree project files: none detected

Because there are no source files, notebooks, data files, configs, tests, or training scripts in this checkout, the existing model pipeline cannot be audited or modified here.

### Roadmap Comparison Against Current Repository

The PDF expects an existing clinical genomics ML project with training scripts, preprocessing, feature engineering, model outputs, and evaluation artifacts. This checkout does not contain those materials.

Implemented now:

- Add this implementation plan as a traceable source-of-truth artifact.

Blocked until correct repository files are available:

- Current model audit.
- Baseline performance measurement.
- Metrics module integration.
- Cross-validation implementation.
- Leakage audit implementation.
- Feature engineering implementation.
- Model search and tuning.
- Thresholding, calibration, ensembling, and error analysis.

## Keep, Refactor, Delete, Add

### Keep

- Keep existing Git metadata.
- Keep existing working functionality. No application or model code is present in this checkout, so no behavior should be changed.

### Refactor

- Nothing can be refactored in this checkout because no project files are present.

### Delete

- No files should be deleted now.
- Do not delete any remote or local project files until the actual repository contents are visible and audited.

### Add

- `IMPLEMENTATION_PLAN_FROM_PDF.md`

Recommended additions after the correct repo is available:

- `src/metrics.py`
- `src/model_selection.py`
- `src/thresholding.py`
- `src/leakage_audit.py`
- `src/train_improved.py`
- A config file for paths, target column, positive class, CV settings, random seed, artifact paths, and model settings.
- Tests for medical metric calculations and threshold search.

## P0 Implementation Status

Completed:

- PDF extracted and summarized.
- Concrete action items extracted.
- P0/P1/P2 roadmap created.
- Current checkout audited.
- Safest P0 repository change added: this implementation plan.

Not implemented because blocked by missing project files:

- Medical metrics module.
- CV and OOF prediction changes.
- Leakage audit code.
- Baseline performance generation.
- Any model training changes.

## Validation Plan For Next Phase

Once the correct repository is available:

1. Run existing tests.
2. Run the current baseline training or evaluation script without modifications.
3. Save baseline metrics and artifacts.
4. Add the metrics module with unit tests.
5. Validate metric formulas on deterministic toy labels and probabilities.
6. Add OOF reporting while preserving the existing training command.
7. Run the baseline again and confirm unchanged or explainable behavior.

