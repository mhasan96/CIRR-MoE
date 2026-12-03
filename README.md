<div align="center">

# CIRR-MoE
### Cross-Inductive Reliability-Guided Mixture of Experts for Decision-Specific Trustworthy Industrial Prediction

**Mehedi Hasan · Aniqua Nusrat Zereen · Mohammad M. Abdullah-Al-Wadud · Jia Uddin**

[Manuscript](paper/paper.pdf) · [Results](#reported-results) · [Reliability](#decision-specific-reliability) · [Code availability](#code-availability)

**Expert selection · Prediction error risk · Unfamiliar inputs**

</div>

![CIRR-MoE architecture and decision flow](assets/architecture.png)

*Figure 2 from the accompanying manuscript.*

## Overview

CIRR-MoE addresses three questions: **which model is best suited to an input**, **whether the combined prediction is likely to be wrong**, and **whether the input differs from the training data**. It learns how to weight the models from their out-of-fold prediction errors. Separate components estimate error risk, detect unfamiliar conditions, and calibrate prediction intervals. The system can also abstain from making a prediction when risk is high.

**Research status:** manuscript under review; acceptance is not claimed. This repository contains the author-supplied [manuscript](paper/paper.pdf), selected figures, and documentation of its reported experiments.

## Method

The five models are **XGBoost, CatBoost, LightGBM, ExtraTrees, and histogram gradient boosting**. Cross-fitting generates predictions for samples excluded from each model's training fold. Their errors are used to learn which models to trust for each input.

| Quantity | Question | Use |
| --- | --- | --- |
| R_C | Which model should have more weight for this input? | Temperature-controlled routing and fusion |
| R_F | Is the final prediction likely to fail? | Risk ranking, abstention, interval scaling |
| R_O | Does this input differ from the training data? | Unknown-condition detection and rejection |

Development folds are used to fit the reliability models and select routing temperatures. Some known classes are withheld during development to simulate unfamiliar inputs. The unknown classes used in final evaluation remain separate.

## Benchmarks and protocols

| Dataset | Task | Evaluation design |
| --- | --- | --- |
| EngineFaultDB | RPM estimation and four-class fault analysis | 55,999 records; held-out development/evaluation |
| NASA C-MAPSS FD001 | Remaining useful life | Engine-grouped development and official test engines |
| Tennessee Eastman Process | Unknown-fault detection | Batch-separated; faults 4, 8, 12, 16, and 20 withheld |
| PHM 2009 gearbox | Classification and unknown-condition detection | Archive-grouped records and held-out unknown conditions |

EngineFaultDB RPM is an operating-state target, **not remaining useful life**. Its strong Speed-RPM correlation (r = 0.99689) helps explain the very high R². C-MAPSS provides the distinct external RUL experiment.

## Reported results

These values are transcribed from the accompanying manuscript and have not been independently rerun for this repository.

| Task | Metric | CIRR-MoE |
| --- | --- | ---: |
| EngineFaultDB RPM | R² | 0.99696 |
| EngineFaultDB RPM | RMSE | 51.42646 |
| C-MAPSS FD001 RUL | R² | 0.77130 |
| C-MAPSS FD001 RUL | RMSE, cycles | 19.87277 |
| C-MAPSS FD001 RUL | MAE, cycles | 15.26274 |
| PHM gearbox classification | Accuracy | 0.93750 |
| PHM gearbox classification | Macro-F1 | 0.93651 |
| PHM gearbox classification | NLL / ECE | 0.18679 / 0.07810 |

### External RUL comparison

| Method | RMSE, cycles ↓ |
| --- | ---: |
| **CIRR-MoE** | **19.87277** |
| Static optimized fusion | 21.20148 |
| Stacking | 21.51239 |
| XGBoost | 22.05274 |
| CatBoost | 22.52183 |
| ExtraTrees | 23.09952 |
| LightGBM | 23.39218 |

![External C-MAPSS FD001 regression results](assets/rul-results.png)

*Figure 4: the manuscript's engine-grouped RUL comparison.*

## Decision-specific reliability

| Evaluation | Reported result |
| --- | ---: |
| Regression failure-risk AUROC | 0.79905 |
| Classification error-awareness AUROC | 0.94074 |
| TEP true-unknown AUROC | 0.90822 |
| PHM true-unknown AUROC, decision-specific fusion | 0.82448 |
| Conformal empirical coverage at nominal 90% | 0.90964 |
| Highest-risk quartile coverage | 0.89600 |
| Global conformal highest-risk quartile coverage | 0.74800 |

![Overall and high-risk conformal coverage](assets/coverage-results.png)

*Figure 9: reliability-conditioned conformal coverage. The high-risk-quartile result is an empirical subgroup measurement, not a general conditional-coverage guarantee.*

Ablation experiments test the contribution of cross-fitting, routing, model disagreement, error-risk estimation, out-of-distribution detection, and conformal calibration. Further tests remove individual models or add sensor noise to assess how performance changes.

## Interpretation and limitations

- EngineFaultDB lacks true acquisition-session identifiers, so performance on new acquisition sessions remains uncertain.
- PHM archive grouping keeps related records together, reducing leakage between splits. It also leaves fewer independent groups for evaluating unknown conditions.
- Different reliability signals perform best on different tasks: unfamiliarity and prediction error are not interchangeable.
- Results after abstention apply only to the retained samples. Perfect scores on a small retained subset do not describe performance on all inputs.
- Conformal guarantees depend on exchangeability; distribution shift and sensor corruption can invalidate transferred calibration.

## Code availability

**Code will be available upon acceptance of the paper.** The current release contains documentation and figures; it does not yet contain training scripts, dataset manifests, model artifacts, or a runnable reproduction package.

## Reference

Mehedi Hasan, Aniqua Nusrat Zereen, Mohammad M. Abdullah-Al-Wadud, and Jia Uddin. *CIRR-MoE: Cross-Inductive Reliability-Guided Mixture of Experts for Decision-Specific Trustworthy Industrial Prediction*. Manuscript, 2026. [PDF](paper/paper.pdf).

See [figure provenance](assets/README.md). Dataset redistribution and use remain subject to the respective original providers' terms.

[Research profile](https://github.com/mhasan96) · [Website](https://sites.google.com/view/i-am-mehedi) · [Contact](mailto:hasanme1@msu.edu)
