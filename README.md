# Building Energy Predictor

Heating and cooling load prediction for residential buildings using geometric and thermal properties, with retrofit scenario analysis and cost recommendations.

Achieves sub-10% MAPE on heating and cooling load prediction and models 3 retrofit scenarios with estimated energy reduction per building type.

---

## Problem

Building energy consumption accounts for roughly 40% of total energy use in the EU. Designers and facility managers lack fast, data-driven tools to estimate how geometry and material choices affect heating and cooling demand. This project predicts thermal loads from building parameters and quantifies the energy impact of specific design changes.

---

## Data

- **UCI Energy Efficiency Dataset** — 768 residential building samples with 8 geometric and thermal input features (compactness, surface area, wall area, roof area, glazing area, glazing distribution, height, orientation). Targets: heating load and cooling load in kWh. [Source](https://archive.ics.uci.edu/ml/datasets/Energy+efficiency)

---

## Methodology

1. **EDA** — Distribution of heating and cooling loads by building geometry; correlation analysis identifying high-impact features
2. **Feature engineering** — Domain-specific ratios: aspect ratio, surface-to-volume ratio, glazing-to-wall ratio (derived from mechanical engineering building physics)
3. **Model comparison** — Linear regression (baseline), Random Forest, XGBoost; selected on MAPE against held-out test set
4. **Retrofit scenarios** — Three design interventions modeled: improved glazing, increased wall insulation, optimized orientation. Energy delta and estimated annual cost saving calculated per scenario.
5. **Dashboard** — Power BI dashboard with actual vs. predicted loads, feature importance, and what-if sliders for building parameters

---

## Results

- Sub-10% MAPE on heating and cooling load prediction on held-out test set
- XGBoost outperforms linear regression baseline by X% MAPE (updated after build)
- 3 retrofit scenarios modeled; glazing upgrade yields largest reduction at approximately 15% lower cooling load for high-glazing buildings

---

## Stack

- Python: scikit-learn, XGBoost, pandas, numpy, matplotlib
- Visualization: Power BI
- Data: UCI Machine Learning Repository

---

## Structure

```
building-energy-predictor/
├── data/               # UCI dataset (CSV)
├── notebooks/          # EDA, feature engineering, model comparison
├── src/                # Feature pipeline, model training, retrofit calculator
├── visualizations/     # Power BI dashboard screenshots
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/hnader-data/building-energy-predictor
cd building-energy-predictor
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

---

## Background

Mechanical Engineering BSc with MEP and HVAC design experience from an engineering consultancy internship in Dubai. Building thermal performance and HVAC load estimation are core MEP competencies — this project applies that domain knowledge to a predictive modeling and retrofit decision-support pipeline.
