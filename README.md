# PBS Utah Donor Prospect Modeling
**Abdullah Khan · Fall 2026 Capstone**

Team: Clahan Tran, Abdullah Khan, Owen Simon, and Tama Wihongi.

This portfolio presents our team's donor-prospect ranking recommendation alongside my individual modeling notebook. All reported results use synthetic data and demonstrate an analytical workflow; they are not estimates of performance on real PBS Utah donors.

## Business Problem and Project Objective
PBS Utah's fundraising staff have limited time for prospect research. Combining giving history, solicitation activity, and Passport viewing also requires effort. Our project asked which data sources improve prospect ranking enough to justify that effort.

The final group objective was to identify current donors giving more than $0 and less than $1,200 in a fiscal year who would reach at least $1,200 in the following fiscal year. PBS confirmed the focus on current donors. The final presentation identifies the precise treatment of eligible soft credits as a calculation requiring clarification before operational use.

## Our Group's Solution
We compared models and predictor sets using chronological evaluation. Development features covered FY2021–FY2024, with corresponding conversion outcomes in FY2022–FY2025. Candidate approaches included logistic regression, Elastic Net, and XGBoost.

A four-variable benchmark used current recognized giving, maximum annual recognized giving, number of giving years, and whether a constituent had received soft-credit recognition. Restricting the pool from all eligible constituents to current donors increased benchmark average precision from 0.1212 to 0.1919.

| Development model | Predictor set | Mean average precision |
|---|---|---:|
| Logistic regression | Baseline | 0.1919 |
| Logistic regression | Baseline + giving history | 0.2651 |
| XGBoost | Baseline + giving history | 0.2620 |
| Elastic Net | All predictor sets | 0.2503 |
| Elastic Net | Baseline + giving history | 0.2496 |
| XGBoost | All predictor sets | 0.2199 |

Development results favored logistic regression with giving history. In the FY2026 validation comparison reported in the final presentation, Elastic Net with all predictors achieved the strongest overall ranking, with average precision of **0.2961**. Its top 500 prospects included **55 of 80 conversions (68.75%)**.

The final team recommendation was to score the eligible population, rank prospects with Elastic Net, and give the Major Gifts team the highest-ranked 500 prospects for human review. Staff retain responsibility for outreach and solicitation decisions.

## My Contribution
My individual deliverable is the [modeling notebook](notebooks/modeling_assignment.qmd) and its [readable HTML report](reports/modeling_assignment_repaired.html).

My notebook documents constituent-year data preparation, feature engineering, a majority-class benchmark, logistic regression, Elastic Net, random forest, expanding-window validation, threshold selection, calibration diagnostics, lift, and outreach-capacity evaluation. It connects model results to retention, reactivation, and acquisition recommendations.

**The individual and group targets differ.** My notebook predicts any positive recognized giving next year across eligible individuals. The final group presentation instead predicts conversion to at least $1,200 among current donors below that threshold. The models and metrics below describe my individual task and should not be compared directly with the group's conversion results.

| Individual notebook measure | Reported result |
|---|---:|
| Constituent-year observations | 980,825 |
| Eligible constituents | 196,165 |
| Selected model | Unpenalized logistic regression |
| Mean development PR-AUC | 0.814 |
| FY2026 test PR-AUC | 0.830 |
| FY2026 test ROC-AUC | 0.929 |
| Precision at top 10% capacity | 92.5% |
| Recall at top 10% capacity | 47.3% |
| Lift at top 10% capacity | 4.73× |

## Business Value
The proposed staff review list concentrates research effort on prospects with a higher modeled likelihood of conversion. Capturing 55 of 80 synthetic conversions within 500 ranked prospects demonstrates the shortlist's potential value, but does not show that contacting those prospects causes additional giving.

A prospective pilot should compare the model list with current practice and track shortlist quality, staff effort, outreach costs, and incremental giving. Financial return remains unmeasured because contact costs, gift-value objectives, and experimental outreach outcomes were not supplied.

## Difficulties and How They Were Addressed
- **Defining success:** The individual any-giving task and the final major-donor conversion task answer different questions. The presentation narrowed the group objective to current donors; operational use still requires an agreed cash-versus-recognized-giving definition and soft-credit treatment.
- **Combining data at the correct level:** My notebook aggregates sources before joining and removes exact duplicate soft-credit records to avoid multiplying constituent-year observations. Recognized giving is distinguished from organizational cash revenue.
- **Imbalance and timing:** Accuracy can conceal poor donor identification. My notebook evaluates PR-AUC, lift, calibration, and balanced accuracy with chronological development folds and a later held-out year.
- **Uneven historical coverage:** The team identified historical coverage as a possible explanation for giving-history performance changes, not an established finding. The proposed next step is to report missingness by year and repeat comparisons among constituents with sufficient history.
- **Missing Passport records:** Missing records can represent no viewing, no linked account, or no consent. They should not automatically be interpreted as zero viewing.
- **Reproducible reporting:** The original HTML referenced external styling and chart files. The included repaired export embeds replacement styling and preserves 18 result tables, but four original chart images remain unavailable.

## What I Learned
This project illustrates how the definition of the target and eligible population changes what a model learns. A strong result for any-giving prediction does not establish performance for major-donor conversion.

It also demonstrates why chronological evaluation matters, why donor ranking should be evaluated at staff review capacity, and why ranking performance and probability calibration require separate checks. More data sources do not automatically improve every model. Finally, a usable analytical deliverable needs its source code, dependencies, data instructions, and complete visual assets.

## Files and Reproduction Status
| Item | Purpose / status |
|---|---|
| `notebooks/modeling_assignment.qmd` | Individual Quarto/R source; HTML resource embedding enabled |
| `reports/modeling_assignment_repaired.html` | Readable individual report; four missing charts explicitly marked |
| `REPRODUCING.md` | Required data, packages, script, and rendering instructions |

The final group findings above come from **Final PBS Presentation.pdf**, supplied separately with the project materials. The presentation PDF, EDA source, raw CSV files, and the notebook's external modeling script are not bundled in this package.

The notebook cannot currently be rerun from this repository alone. See [REPRODUCING.md](REPRODUCING.md) for the missing inputs. Existing reported metrics were transcribed from the supplied outputs; models were not rerun during repository preparation.
