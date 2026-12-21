# FraudShield · Cost-Sensitive Credit-Card Fraud Detection

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/LAU-COE%20546%20·%20Fall%202026-6366f1?style=flat-square" alt="LAU COE 546">
</p>

<p>
  <a href="https://htmlpreview.github.io/?https://github.com/sara-darwishh/FraudShield-Credit-Card-Fraud-Detection/blob/main/presentation/FraudShield_Show.html"><img src="https://img.shields.io/badge/▶%20Open%20the%20presentation-6366f1?style=for-the-badge" alt="Open the presentation"></a>
  <a href="https://github.com/sara-darwishh/FraudShield-Credit-Card-Fraud-Detection/blob/main/report/FraudShield_Report.pdf"><img src="https://img.shields.io/badge/📄%20Read%20the%20report%20(PDF)-a855f7?style=for-the-badge" alt="Read the report"></a>
  <a href="notebooks/FraudShield.ipynb"><img src="https://img.shields.io/badge/📓%20View%20the%20notebook-22d3ee?style=for-the-badge" alt="View the notebook"></a>
</p>

![The model arena: four classifiers ranked by average precision](assets/fs-arena.jpg)

> **Research question.** Can we reduce the cost of missed fraud and false alerts by changing **only the decision threshold** of an already-trained model?

## Result

On **56,746 unseen test transactions**, with a missed fraud counted as 20 times worse than a false alert:

| | Default threshold (0.50) | Cost-aware threshold (0.0077) |
|---|---:|---:|
| Missed frauds | 57 | **16** |
| False alerts | 1 | 40 |
| Estimated cost (assumed units) | 1,141 | **360 (−68.45%)** |

The 20:1 ratio is an assumption, not a measured bank cost, so the analysis was repeated at 5:1, 10:1 and 50:1.

## How it works

1. **Data checks.** 284,807 transactions, 0.167% fraud after removing 1,081 exact duplicates. No missing or invalid values.
2. **Time-ordered split.** Training, model-validation, threshold-validation and test windows follow the clock, so every model is always tested on the future. Five time-series folds check stability.
3. **Model selection by average precision.** Logistic Regression, Decision Tree, Random Forest and Histogram Gradient Boosting were tuned and compared. Logistic Regression won with **AP 0.847**.
4. **Threshold tuning by cost.** The threshold that minimises `FP + 20 × FN` was chosen on its own window, then frozen and used once on the test set.

<table>
  <tr>
    <td width="50%"><img src="assets/fs-pr.jpg" alt="Precision-recall curves"><br><sub>Precision–recall curves of the four tuned models</sub></td>
    <td width="50%"><img src="assets/fs-cm.jpg" alt="Confusion matrices"><br><sub>Test confusion matrices: default against cost-optimised threshold</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/fs-deploy.jpg" alt="Final test cost"><br><sub>Final test: cost from 1,141 to 360 units</sub></td>
    <td width="50%"><img src="assets/fs-cost.jpg" alt="Cost ratio sensitivity"><br><sub>How the result changes with the assumed cost ratio</sub></td>
  </tr>
</table>

## Repository

```
├── notebooks/FraudShield.ipynb   full pipeline, with all outputs
├── report/FraudShield_Report.pdf six-page project report
├── presentation/FraudShield_Show.html   interactive presentation (use the button above, or open the file in Chrome or Edge)
├── data/                         put creditcard.csv here (see below)
└── assets/                       figures used in this README
```

## Run it

1. Download `creditcard.csv` from the Kaggle dataset [Credit Card Fraud Detection (MLG-ULB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) and place it in `data/`.
2. Install and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/FraudShield.ipynb
```

---

Course project for COE 546 Machine Learning, Lebanese American University · [Sara Darwish](https://github.com/sara-darwishh)
