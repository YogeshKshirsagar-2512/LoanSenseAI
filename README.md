# LoanSense.AI — Loan Approval Prediction System

> **Educational ML Demonstration — Not for Real-World Lending Decisions.**  
> Trained on a 1,000-row dataset exhibiting synthetic signals (uniform 5.0% missingness across all 20 columns). Do not use this tool for actual credit underwriting or financial decisions.

[![Live Demo](https://img.shields.io/badge/Live_Demo-loansenseai.vercel.app-06B6D4?style=flat-square&logo=vercel&logoColor=white)](https://loansenseai.vercel.app)
[![Python](https://img.shields.io/badge/Python-Notebook-2563EB?style=flat-square&logo=python&logoColor=white)](./LoanApprovalSystem.ipynb)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Classification-0F1F3A?style=flat-square&logo=scikitlearn&logoColor=38BDF8)](https://scikit-learn.org/)

## Overview
**LoanSense.AI** is an end-to-end machine learning classification project that predicts loan approval outcomes and runs trained Scikit-learn model parameters directly in the browser using vanilla JavaScript. No applicant inputs leave the user's device during inference.

## Problem Statement
Manual screening of loan applications is time-consuming and inconsistent. This educational project explores how interpretable classical classifiers perform on tabular applicant demographics, income, credit score, and collateral data — while explicitly documenting dataset limitations and fairness risks.

## Live Demo
- **Web App:** [https://loansenseai.vercel.app](https://loansenseai.vercel.app) *(HTTP `200 OK`, client-side inference)*

## Application Screenshots
*Screenshot capture recommended for `assets/loansenseai-dashboard.png` after fixing the 2 SVG path errors and `Loan Term` badge sync noted in Limitations.*

## Key Features
- **Zero-Backend Browser Inference:** Trained weights, `StandardScaler` parameters, and KNN reference data are exported to `model_data.js` / `model_data.json` so inference runs locally (including offline via `file://`).
- **Tri-Model Comparison:** Switch between **Logistic Regression**, **Gaussian Naive Bayes** (default), and **K-Nearest Neighbors (`K=5`)**, plus view a consensus breakdown.
- **Preset Test Scenarios:** Quick-load `Sample Approved` and `Sample Rejected` profiles alongside 18 interactive applicant inputs.
- **Built-in Limitations Panel:** 8 categorized data caveats (class imbalance, uniform missingness, static snapshot, coarse bins) surfaced inside the app UI.

## Technology Stack
- **Modeling & Analysis:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook
- **Frontend & Inference:** Vanilla HTML5, CSS3, ES6 JavaScript, inline SVG icon sprite
- **Hosting:** Vercel (static deployment)

## Dataset
- **File:** `loan_approval_data.csv` (`1,000` rows, `20` columns: `Applicant_ID`, `18` applicant/loan attributes, target `Loan_Approved`)
- **Target Distribution:** `652` `No` (`68.6%` of non-null), `298` `Yes` (`31.4%` of non-null), **`50` missing (`5.0%`)**
- **Missingness:** Every column — including `Applicant_ID` and `Loan_Approved` — has exactly `50` missing entries (`5.0%`), a strong indicator of a synthetic/educational dataset rather than live banking records.
- **Exact Duplicate Rows:** `0`

## Data Preprocessing
Implemented in [`LoanApprovalSystem.ipynb`](./LoanApprovalSystem.ipynb):
1. Imputed numeric features with `SimpleImputer(strategy="mean")` and categorical features with `SimpleImputer(strategy="most_frequent")`.
2. Dropped identifier column `Applicant_ID` (leaving `18` input attributes + target).
3. Encoded `Education_Level` (`Graduate` = `0`, `Not Graduate` = `1`) and one-hot encoded `6` categorical columns (`Employment_Status`, `Marital_Status`, `Loan_Purpose`, `Property_Area`, `Gender`, `Employer_Category`) with `OneHotEncoder(drop="first", handle_unknown="ignore")`.
4. Scaled features with `StandardScaler` fit strictly on `X_train` and applied via `.transform()` to `X_test`.

> **Known Preprocessing Caveat (Planned Fix):** In the current notebook, `SimpleImputer` (Cell 6) runs before `train_test_split`, which also imputes the `50` missing `Loan_Approved` target values to `"No"`. A future PR will drop rows with missing targets first and wrap imputers + encoders inside a leak-free `sklearn.pipeline.Pipeline`.

## Exploratory Data Analysis
- Boxplots comparing `Applicant_Income`, `Credit_Score`, `DTI_Ratio`, and `Savings` across `Loan_Approved`.
- Correlation matrix and target-correlation ranking (`numerical_columns.corr()["Loan_Approved"]`).
- Live app surfaces mean applicant income delta (`₹11,797` approved vs `₹10,406` rejected) and credit score gap (`726.9` vs `651.6`).

## Feature Engineering
Two quadratic non-linear terms replaced raw `Credit_Score` and `DTI_Ratio` in the enhanced experiment (Cell 40), expanding the input matrix to **`27` features**:
- `Enhanced_credit_score = Credit_Score ** 2`
- `Enhanced_DTI_Ratio = DTI_Ratio ** 2`

## Algorithms Used & Model Evaluation
All metrics below come directly from executed outputs in [`LoanApprovalSystem.ipynb`](./LoanApprovalSystem.ipynb) and exported [`model_data.json`](./model_data.json) (`random_state=42`):

### Experiment A — Baseline Features (80/20 Split, `N = 200` Test Samples)
| Classifier | Accuracy | Precision | Recall | F1-Score | Confusion Matrix |
|---|---:|---:|---:|---:|---|
| Logistic Regression (`max_iter=1000`) | 86.5% | 78.3% | 77.0% | 77.7% | `[[126, 13], [14, 47]]` |
| Gaussian Naive Bayes | 86.5% | 80.4% | 73.8% | 76.9% | `[[128, 11], [16, 45]]` |
| K-Nearest Neighbors (`K=5`) | 76.0% | 62.7% | 52.5% | 57.1% | `[[120, 19], [29, 32]]` |

### Experiment B — Quadratic Features (70/30 Split, `N = 300` Test Samples — Deployed Weights)
| Classifier | Accuracy | Precision | Recall | F1-Score | Confusion Matrix |
|---|---:|---:|---:|---:|---|
| **Gaussian Naive Bayes (Default)** | **88.0%** | **86.9%** | **74.5%** | **80.2%** | `[[191, 11], [25, 73]]` |
| Logistic Regression (`max_iter=1000`) | 87.0% | 83.2% | 75.5% | 79.1% | `[[187, 15], [24, 74]]` |
| K-Nearest Neighbors (`K=5`) | 75.0% | 66.7% | 46.9% | 55.1% | `[[179, 23], [52, 46]]` |

*(Note: Baseline and enhanced experiments used different train/test ratios — 80/20 vs. 70/30 — so cross-experiment gains should be re-verified with a fixed split and stratified k-fold cross-validation.)*

## Project Architecture
```mermaid
flowchart LR
    CSV["loan_approval_data.csv<br/>(1,000 rows, 20 cols)"] --> NB["LoanApprovalSystem.ipynb<br/>(Impute, OHE, Scale, Train)"]
    NB --> Export["model_data.json / .js<br/>(Weights, Scaler, Priors, KNN)"]
    Export --> UI["index.html + script.js<br/>(Client-Side JS Inference)"]
    UI --> Vercel["Vercel Static Hosting<br/>loansenseai.vercel.app"]
```

## Repository Structure
```text
LoanSenseAI/
├── LoanApprovalSystem.ipynb   # EDA, preprocessing, model training & evaluation (45 cells)
├── loan_approval_data.csv     # Dataset (1,000 records, 20 columns)
├── model_data.json            # Exported model weights, scaler stats & metrics (N=300)
├── model_data.js              # Browser-ready JS wrapper for offline file:// loading
├── index.html                 # Dashboard UI (18 input fields, limitations panel)
├── styles.css                 # Responsive light-mode styling
├── script.js                  # Client-side inference & UI interactivity
├── DESIGN.md                  # Design tokens & layout spec
├── CHANGELOG-UI.md            # UI revision notes
└── README.md
```

## Installation & Usage
**Option 1 — Run the Dashboard Directly (No Python Required):**
```bash
git clone https://github.com/YogeshKshirsagar-2512/LoanSenseAI.git
cd LoanSenseAI
# Open index.html directly in your browser (Windows: start index.html | macOS: open index.html)
```
*(Live sample outputs verified on `loansenseai.vercel.app`: `Sample Rejected` → `0.0%` approval probability across all 3 models; `Sample Approved` → `98.0%` Gaussian NB, `95.4%` LogReg, `100.0%` KNN.)*

**Option 2 — Re-run the Training Notebook:**
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook LoanApprovalSystem.ipynb
```
*(Note: Installing in a fresh venv was not executed during this audit; add pinned versions via `requirements.txt` once exported.)*

## Deployment
Deployed as a static site on Vercel at [https://loansenseai.vercel.app](https://loansenseai.vercel.app). No build step or backend server is required.

## Testing
No automated test suite exists yet. Manual browser smoke tests confirmed page load (`200 OK`) and both preset predictions (`Sample Approved` and `Sample Rejected`).

## Limitations
- **Educational / Synthetic Signals:** Uniform 5% missingness across all 20 columns indicates this dataset does not represent real-world bank underwriting data.
- **Fairness & Protected Attributes:** `Gender` and `Marital_Status` are included as model features; real lending systems must remove or rigorously audit protected attributes for discriminatory bias.
- **Target Imputation & Split Consistency:** Missing target rows (`50`) were imputed to `"No"` prior to splitting, and the live app UI currently displays `"N = 200 Holdout"` even though the exported confusion matrices reflect `N = 300`.
- **No Probability Calibration:** Outputs reflect uncalibrated model scores, not true default probabilities.
- **Known UI Polish Items:** 2 malformed SVG `<path>` console errors, `Loan Term` button/badge mismatch after preset selection, and double native/custom arrows on select inputs.

## Future Improvements
1. Drop missing `Loan_Approved` rows before splitting and refactor preprocessing into `sklearn.pipeline.Pipeline` with 5-fold stratified CV.
2. Add a Decision Tree / Random Forest baseline + ROC-AUC / PR-AUC curves + fairness parity checks.
3. Fix the 2 SVG console errors, `N = 300` holdout label, `Loan Term` sync, and select CSS arrows.
4. Add `requirements.txt`, `.gitignore`, `LICENSE`, and lightweight unit tests verifying JS vs. Python prediction parity.

## Author
**Yogesh Kshirsagar** — B.Tech CSE (AI/ML) '29, MIT Academy of Engineering, Pune  
[GitHub](https://github.com/YogeshKshirsagar-2512) · [LinkedIn](https://www.linkedin.com/in/yogesh-kshirsagar-5a612a3b1)

## License
No license file currently selected. *(Add MIT License if you intend open-source reuse.)*
