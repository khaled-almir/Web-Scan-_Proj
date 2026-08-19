# 🧠 Phishing Website Detection Using Machine Learning

A machine learning pipeline that classifies websites as **phishing** or **legitimate** based on URL and content features, comparing a linear baseline (Logistic Regression) against an ensemble model (Random Forest).

**Result: 96.2% accuracy / 0.96 F1-score** with Random Forest — a +15.6 point improvement over the linear baseline.

## 📊 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression (baseline) | 80.6% | 0.91 | 0.68 | 0.78 |
| **Random Forest** | **96.2%** | **0.95** | **0.98** | **0.96** |

Random Forest confusion matrix (test set, n = 2,000): only 52 false positives and 25 false negatives. Both models were also evaluated with ROC curves and AUC on training vs. test sets to check for overfitting.

## 📋 Dataset

- `Phishing_Legitimate_full.csv` — 10,000 labeled samples (5,000 phishing / 5,000 legitimate)
- 50 numerical features extracted from website URLs and page content, including:
  - Domain name mismatches
  - Hyperlink patterns (external/null/self-redirect ratios)
  - Insecure form indicators
  - URL structure (dots, dashes, subdomain levels, length)

## 🔬 Methodology

1. **Exploratory Data Analysis** — dataset inspection, class balance check, null-value validation
2. **Feature-correlation study** — identified the strongest phishing indicators; top features include `FrequentDomainNameMismatch` (0.5 correlation), `PctNullSelfRedirectHyperlinks`, `InsecureForms`, and `NumSensitiveWords`
3. **Preprocessing** — train/test split, MinMax feature scaling
4. **Baseline model** — Logistic Regression as a linear reference point
5. **Ensemble model** — Random Forest (200 estimators, balanced class weights)
6. **Evaluation** — accuracy, precision, recall, F1, confusion matrices, ROC/AUC (train vs. test)

## 🛠️ Tech Stack

Python · scikit-learn · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/khaled-almir/web-scan-project.git
cd web-scan-project

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn plotly jupyter

# Launch the notebook
jupyter notebook web_scan.ipynb
```

Run all cells top to bottom — the dataset is included in the repository.

## 🔮 Future Work

- Hyperparameter tuning (GridSearchCV) for Random Forest
- Gradient boosting comparison (XGBoost / LightGBM)
- Real-time URL feature extraction for live classification
- Deployment as a browser extension or API endpoint

## 👤 Author

**Khaled Al Mir** — Cybersecurity & AI Security
[LinkedIn](https://www.linkedin.com/in/khaled-elmir/) · [GitHub](https://github.com/khaled-almir)
