# Diabetes Risk Prediction & Population Segmentation

> Predictive ML pipeline on 253,000+ patient records — risk scoring with SHAP interpretability and UMAP clustering to identify distinct high-risk patient subpopulations.

**Stack:** Python · Scikit-learn · SHAP · UMAP · Pandas · Matplotlib  
**Type:** Academic / Personal Project · DePaul University M.S. Data Science

---

## Problem

Predicting individual diabetes risk is useful. But knowing *which type* of high-risk patient someone is — their behavioral profile, comorbidity pattern, demographic cluster — is what enables targeted interventions. This project combines point prediction with population segmentation to answer both questions.

---

## Approach

### 1 — Predictive Modeling

Trained and evaluated two classifiers on patient health records:

| Model | ROC-AUC |
|---|---|
| Logistic Regression | Baseline |
| **Random Forest** | **0.82** ✅ |

Random Forest selected as final model based on AUC and generalization performance.

### 2 — Model Interpretability with SHAP

Applied SHAP (SHapley Additive Explanations) to surface the top clinical risk drivers — answering *why* the model flags a patient as high-risk, not just *that* it does.

This matters in healthcare: a black-box risk score without explanation isn't actionable for clinicians. SHAP makes the model's reasoning transparent and auditable.

### 3 — Population Segmentation with UMAP

Used UMAP (Uniform Manifold Approximation and Projection) to reduce the feature space and cluster patients into distinct subpopulations.

Key findings:
- High-risk patients are **not a homogeneous group** — they cluster into behaviorally distinct subgroups
- Different clusters have different dominant risk factors (identified via SHAP within each cluster)
- Enables targeted intervention design per subpopulation rather than a one-size-fits-all approach

---

## Results

- **ROC-AUC: 0.82** on held-out test set
- SHAP identified top risk drivers including [BMI, glucose levels, age, insulin] as dominant features
- UMAP clustering revealed distinct high-risk subpopulations suitable for differentiated clinical outreach

---

## Project Structure

```
diabetes-risk-prediction/
│
├── diabetes_prediction.ipynb   # Full pipeline notebook
├── README.md
└── data/
    └── README.md               # Dataset source info
```

---

## How to Run

```bash
git clone https://github.com/karthikkonjeti/diabetes-risk-prediction.git
cd diabetes-risk-prediction

pip install pandas numpy scikit-learn shap umap-learn matplotlib seaborn

jupyter notebook diabetes_prediction.ipynb
```

---

## Key Takeaway

Moving from "who is at risk" to "which patients look like each other and why" is what makes predictive analytics operationally useful in healthcare. SHAP + UMAP together answer both questions in a way that a single model score cannot.
