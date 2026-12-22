# Study-grouped explainable machine learning of AM fatigue life

Code and figures for the article *Study-grouped explainable machine learning of process-fatigue relationships in additively manufactured metals*, submitted to the *International Journal of Fatigue*.

![Graphical abstract](figures/graphical_abstract.png)

## What this work does

Machine-learning models of the fatigue life of additively manufactured (AM) metals are usually tested on random splits of data pooled from many studies, which puts specimens from the same study on both sides of the split. This project trains random forest, XGBoost and LightGBM models on 12,518 failed S-N specimens from 1,538 studies in the open FatigueData-AM2022 database and keeps every split, tuning fold and calibration set grouped by study. It then explains the model with SHAP, checks the explanations with feature-group ablation and three robustness tests, and calibrates 80% prediction intervals with conformalized quantile regression.

## Main results

| Result | Value |
| --- | --- |
| R² inflation from random splits (all three models) | about +0.22 |
| LightGBM, five-fold CV grouped by study | R² = 0.465 |
| LightGBM, five-fold CV with random splits | R² = 0.686 |
| LightGBM on 308 held-out studies | R² = 0.523, RMSE = 0.620 log cycles |
| Strongest SHAP features | stress amplitude, test frequency, σa/UTS, surface machining |
| Effect of HIP / surface machining on predicted life | +0.210 / +0.191 log cycles (about 1.6 times) |
| L-PBF energy density with the longest lives | about 50 to 100 J/mm³ |
| Coverage of 80% intervals, raw / conformal | 0.647 / 0.781 |

Test frequency is constant within each study and follows the test method, so it mostly stands in for the method. Removing it lowers grouped R² from 0.465 to 0.424 and leaves the rest of the ranking almost unchanged (Spearman ρ = 0.961). Coverage of the calibrated intervals stays below 0.5 for the shortest and longest 10% of lives.

## Repository contents

| Path | Contents |
| --- | --- |
| `notebooks/SHAP_AM_Fatigue_analysis.ipynb` | Full analysis, with the outputs of the run reported in the article |
| `figures/` | The nine article figures and the graphical abstract (PNG) |
| `requirements.txt` | Package versions used for the article |
| `CITATION.cff` | Citation information for this repository |
| `LICENSE` | MIT licence for the code |

## Data

The analysis uses the S-N table and the parameter table of FatigueData-AM2022 (Zhang and Xu, *Scientific Data* 10, 249, 2023, https://doi.org/10.1038/s41597-023-02150-x; data at https://doi.org/10.6084/m9.figshare.22337629). Both tables are embedded in the notebook as compressed text, so it runs without a separate download. After runouts (1,851 specimens) and ultrasonic tests above 1 kHz (777 specimens) are removed, 12,518 specimens from 1,538 studies and 96 alloys remain. Please credit the original authors when you reuse the data.

## Running the notebook

```bash
git clone https://github.com/aminulislam1992/AM-Fatigue-Explainable-ML.git
cd AM-Fatigue-Explainable-ML
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/SHAP_AM_Fatigue_analysis.ipynb
```

Run the cells in order. The random seed is 42. Hyperparameters are tuned with 50 Optuna trials per model inside five-fold GroupKFold, which is the slowest step. The notebook writes figures as 300 dpi PNG files and tables as CSV files into `figures_q1/` and `tables_q1/`.

## Figures

| File | Shows |
| --- | --- |
| `fig1_workflow.png` | Study-grouped workflow |
| `fig2_dataset_overview.png` | Top alloys, AM processes, feature missingness and the S-N data |
| `fig3_model_performance.png` | Grouped against random CV, measured against predicted life on unseen studies, and residuals |
| `fig4_shap_beeswarm.png` | SHAP beeswarm for the held-out studies |
| `fig5_feature_group_ablation.png` | Drop in grouped R² when each feature group is removed |
| `fig6_material_stratified_shap.png` | Leading features for four alloys |
| `fig7_process_postprocessing.png` | SHAP values for energy density, layer thickness, laser power, HIP, heat treatment and surface machining |
| `fig8_uncertainty.png` | Raw and conformal 80% interval coverage |
| `fig9_waterfall_best_worst.png` | SHAP waterfalls for the best and worst predicted specimens |

## Citation

If you use this code, please cite the article (details will be added after publication) and this repository. GitHub shows a "Cite this repository" button built from `CITATION.cff`.

## Author

Md. Aminul Islam, Materials Science and Engineering Department, Tuskegee University, AL 36088, USA. ORCID: [0009-0002-5753-791X](https://orcid.org/0009-0002-5753-791X)

## Licence

The code is released under the MIT licence. FatigueData-AM2022 keeps the licence set by its authors.
