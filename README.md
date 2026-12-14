# Food App Funnel & A/A/B Experiment Analysis

![SQL](https://img.shields.io/badge/SQL-Analysis-orange)
![Python](https://img.shields.io/badge/Python-EDA-blue)
![Statistics](https://img.shields.io/badge/Statistics-A%2FA%2FB%20Testing-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project analyses user behaviour in a food-products company's mobile application. It combines SQL querying and Python exploratory data analysis to understand the purchase journey and evaluate an A/A/B experiment designed to test whether changing the app's fonts affected user behaviour.

The analysis focuses on two product analytics tasks: identifying friction in the conversion funnel and assessing the experiment results using statistical hypothesis testing.

## Business Problem

The product team wants to understand where users leave the purchase journey. At the same time, designers are considering a new font for the app, while managers want evidence that the change will not negatively affect user behaviour.

The analysis therefore examines the conversion funnel and tests whether the new-font group behaved differently from the control groups.

## Key Business Questions

- Which events are most common in the app?
- How many users reach each stage of the purchase journey?
- At which stage is the largest drop-off?
- Do the two control groups behave similarly?
- Is there statistical evidence that the new font changes user behaviour?

## Tools & Technologies

- **Querying:** SQL
- **Programming and analysis:** Python, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistical analysis:** SciPy, Statsmodels
- **Experiment testing:** two-proportion z-tests and Bonferroni correction
- **Environment:** Jupyter Notebook

## Dataset

The event log contains one row per user event. The main fields are:

| Field | Description |
|---|---|
| EventName | Event performed in the app |
| DeviceIDHash | Unique user identifier |
| EventTimestamp | Date and time of the event |
| ExpId | Experiment group assigned to the user |

The experiment groups are:

| Group | Type | Font |
|---|---|---|
| 246 | Control A1 | Existing font |
| 247 | Control A2 | Existing font |
| 248 | Test B | New font |

The original event log covers **25 July to 7 August 2019**. The analysis focuses on **1–7 August 2019**, because event activity becomes more complete and consistent from 1 August. The earlier period accounts for 1.16% of events and was excluded. During data validation, **413 duplicate records** were identified and removed.

The source dataset is not included in the repository. The notebook reads a local tab-separated file named logs_exp_us.csv from the data directory.

## Methodology

1. **SQL querying** — use the SQL script to explore and query the event data.
2. **Data preparation** — load the event log, standardise column names, inspect data types, and identify duplicate records.
3. **Data validation** — review event and user counts, time coverage, and experiment-group distribution.
4. **Conversion funnel analysis** — calculate unique users at each stage of the journey: MainScreenAppear → OffersScreenAppear → CartScreenAppear → PaymentScreenSuccessful.
5. **A/A validation** — compare control groups 246 and 247 to assess whether their behaviour is statistically similar.
6. **A/B comparison** — compare test group 248 with each control group and with the combined control groups using two-proportion z-tests.
7. **Multiple-testing adjustment** — apply the Bonferroni correction across the 16 statistical tests.

## Key Findings

### Conversion funnel

| Funnel transition | User conversion |
|---|---:|
| Main screen → Offers screen | 61.91% |
| Offers screen → Cart | 81.30% |
| Cart → Successful payment | 94.78% |

The largest loss occurs between the **main screen and the offers screen**. This transition is the clearest area for further product investigation.

### A/A/B experiment

- The comparison between control groups 246 and 247 found no statistically significant differences for the events analysed. This supports treating the two control groups as behaviourally similar in this experiment.
- The analysis performed **16 statistical tests** at a 0.05 significance level.
- After Bonferroni correction, **none of the comparisons between the new-font group and the control groups were statistically significant**.

The experiment therefore provides insufficient statistical evidence that changing the app's fonts affected user behaviour or conversion.

## Business Recommendations

- Investigate the transition from the main screen to the offers screen to understand why users do not progress.
- Use product analytics to explore whether navigation, content visibility, or other experience factors may contribute to this drop-off.
- Do not use this experiment as evidence that the new font improves conversion; the analysis did not identify a statistically significant effect.
- For future design decisions, run further experiments with clearly defined success metrics and sufficient observation periods.

## Visual Analysis

The funnel charts, event analysis, and experiment comparisons are available in the Jupyter notebook.

## Repository Structure

- notebooks/EDA.ipynb — main analysis notebook
- sql/analysis.sql — SQL queries
- requirements.txt — project dependency file
- .gitignore
- README.md

## How to Run

1. Clone the repository.
2. Place the source event file at data/logs_exp_us.csv locally. The data folder and source file are not committed to this repository.
3. Install the project dependencies from the repository root:

   ```bash
   pip install -r requirements.txt
   ```
4. Open notebooks/EDA.ipynb in Jupyter Notebook or JupyterLab.
5. Run the notebook cells from top to bottom. If your local data location differs, update the pandas read_csv path.
6. Review sql/analysis.sql for the SQL queries used in the project.

## Limitations

- The analysis covers a short observation period: 1–7 August 2019.
- The event data represents one app and one experiment; findings should not automatically be generalised to other products or periods.
- The absence of statistically significant results does not prove that the font change has exactly zero effect.
- The source dataset is not stored in this repository, so reproduction requires access to the original project data.

## Author

**Thais Cristina da Costa**

[LinkedIn](https://www.linkedin.com/in/th%C3%A1is-cristina-6a3a4b212/) · [GitHub](https://github.com/thaisCrtn)
