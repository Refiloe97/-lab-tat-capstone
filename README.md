# Exploring factors associated with laboratory sample turnaround time using data science

Capstone project for the Witle Academy Data Science Bootcamp.
**Student:** Nomvula Mabuka

## The problem

Turnaround time (TAT) is the time from when a lab receives a sample to when the result is reported. Late results hold up diagnosis and treatment, especially for STAT and urgent requests. This project looks at which factors are linked to samples taking longer, and whether a model can predict delays.

**Type of problem:** classification. Each result is labelled *delayed* (TAT over 4 hours) or *on time*.

## Dataset

*Clinical Laboratory Orders, Specimens and Results Dataset* (v1), databasesample.com, CC0 licence.
https://databasesample.com/datasets/clinical-laboratory-orders-specimens-and-results-dataset

7 linked tables, 44 columns, 407 test results. The data is **synthetic** (no real patients).

## What's in this repo

| Folder / file | What it is |
|---|---|
| `TAT_analysis.ipynb` | Jupyter notebook with the cleaning, EDA, statistical tests and machine learning models |
| `data/` | The 7 CSV files from the dataset |
| `figures/` | Charts saved from the notebook |
| `report/Lab_TAT_Report.pdf` | Project report |
| `presentation/Lab_TAT_Presentation.pptx` | Presentation slides |

## Key findings

- Median TAT (received to reported) is about **2.7 hours**, and **29%** of results take longer than 4 hours.
- **STAT and urgent samples are not faster than routine ones** (medians of 2.8 h, 3.0 h and 2.7 h).
- Samples collected by **clinic nurses** take longer (median 3.8 h vs 2.7 h, p ≈ 0.007).
- Logistic regression and random forest models **could not predict delays** (ROC-AUC ≈ 0.5). The data is synthetic and small, and likely causes like staffing weren't recorded.

## How to run it

1. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
   ```
2. Open `TAT_analysis.ipynb` in Jupyter and run all cells. The notebook reads the CSV files from the `data/` folder.

## Tools used

Python (pandas, NumPy, matplotlib, seaborn, SciPy, scikit-learn), Jupyter Notebook, PowerPoint. Claude (Anthropic) was used as an AI assistant to help with the code, report and slides.
