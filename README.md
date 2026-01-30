# Cardiovascular Disease Association Rule Mining – Summary

## 1. Dataset Overview

The study uses the **Cardiovascular Disease Dataset** (Kaggle, Sulianova), containing **70,000 patient records** with **13 features** covering demographics, lifestyle, and clinical measurements :contentReference[oaicite:0]{index=0}.

**Key characteristics**
- Age range: ~30–65 years
- Balanced target variable: ~50% with cardiovascular disease
- No missing values
- Real-world clinical relevance

**Feature categories**
- Demographics: age (days), gender
- Physical: height, weight (BMI derived)
- Clinical: systolic & diastolic blood pressure, cholesterol, glucose
- Lifestyle: smoking, alcohol intake, physical activity
- Target: cardiovascular disease (cardio)

This dataset is well-suited for **association rule mining (ARM)** due to its size, balance, and multi-factor structure.

---

## 2. Preprocessing & Feature Engineering

Preprocessing was essential to ensure **medical validity, interpretability, and Apriori compatibility** :contentReference[oaicite:1]{index=1}.

### 2.1 Data Cleaning
Removed physiologically impossible or extreme values:
- Invalid blood pressure (e.g., systolic ≤ diastolic)
- Unrealistic height, weight, and BMI values

**Result**
- Records retained: **68,408 (97.7%)**
- Total data loss: ~2.3%

### 2.2 Feature Engineering
- Age converted from days → years
- BMI computed from height and weight
- Blood pressure categorized using **AHA guidelines**

### 2.3 Discretization
Continuous variables converted into medically meaningful categories:
- Age groups: 30s, 40s, 50s, 60+
- BMI: underweight, normal, overweight, obese
- BP: normal, elevated, stage 1, stage 2 hypertension

### 2.4 Transaction Matrix
- All categorical features one-hot encoded
- Final matrix: **68,408 × 28 binary items**
- Each patient represented as a transaction of health attributes

This produced a **clean, interpretable, and Apriori-ready dataset**.

---

## 3. Apriori Algorithm Setup

The Apriori algorithm was applied to discover frequent itemsets and association rules linking risk-factor combinations to cardiovascular disease :contentReference[oaicite:2]{index=2}.

**Chosen parameters**
- Minimum support: **1.5%** (≥1,026 patients)
- Minimum confidence: **55%**
- Minimum lift: **1.15**
- Maximum itemset size: **4**

These thresholds balance **statistical robustness, interpretability, and clinical relevance**.

---

## 4. Results Summary

### 4.1 Quantitative Outcomes
- Frequent itemsets: **1,547**
- Association rules generated: **8,234**
- High-quality disease rules selected: **20**
- Execution time: ~40 seconds

**Rule strength**
- Confidence: up to **85.6%**
- Lift: up to **4.13×** baseline risk

---

## 5. Key Medical Insights

### 5.1 Dominant Risk Factor
- **Stage 2 hypertension** appears in ~90% of top disease rules
- Most powerful single predictor of cardiovascular disease

### 5.2 High-Risk Combinations
- Smoking + severe hypertension → **4× higher risk**
- Obesity + high cholesterol + hypertension → ~85% disease probability
- Age 60+ amplifies all metabolic risk factors

### 5.3 Protective Patterns
- **Normal blood pressure** is the strongest protective factor
- Normal BMI provides protection even among smokers
- Middle-aged individuals (40s) with normal BP show high likelihood of being disease-free

---

## 6. Clinical Relevance

The discovered rules:
- Are **interpretable and actionable**
- Align with established cardiovascular research
- Support **risk stratification**, **targeted interventions**, and **patient education**

**Primary prevention priority**
1. Blood pressure control  
2. Smoking cessation (especially in hypertensive patients)  
3. Weight management  
4. Cholesterol control in high-BP patients  

---

## 7. Limitations

- Associations indicate correlation, not causation
- Cross-sectional data (no temporal progression)
- Missing factors such as genetics, diet quality, stress, and medication history

---

## 8. Conclusion

Through rigorous preprocessing and Apriori-based association rule mining, this study successfully uncovered **statistically robust and clinically meaningful cardiovascular risk and protective patterns**.  

The results highlight **hypertension as the central driver of cardiovascular disease**, especially when combined with smoking, obesity, and metabolic abnormalities, while reinforcing the protective role of normal blood pressure and healthy weight.

**Status:** Dataset cleaned, transformed, mined, and validated — ready for reporting, visualization, or clinical discussion.
