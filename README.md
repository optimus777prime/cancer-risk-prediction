# Cancer Risk Prediction

A machine learning project that predicts a person's **cancer risk level (Low / Medium / High)** from lifestyle, genetic and environmental factors. The trained model is served through an interactive **Streamlit** web app.

## Overview

The project covers the full workflow: exploring the data, training a multiclass classifier, tuning it, and deploying it as a simple web app.

The dataset is **imbalanced** (most patients are Medium risk, very few are High), so the final model is a **class-weighted XGBoost classifier tuned with Optuna** to give the minority classes proper attention.

## Features

- Predict risk level for a **single patient** by entering values manually
- Predict for **many patients at once** by uploading a CSV file
- See the **probability of each risk class** (Low / Medium / High)
- Warning when the probability of High risk is 0.5 or more
- **Download** batch predictions as a CSV

## Dataset

`cancer-risk-factors.csv` has **2,000 records** with the target column `Risk_Level`:

| Risk level | Records |
|---|---|
| Medium | 1,574 |
| Low | 324 |
| High | 102 |

### Model input features (17)

`Age`, `Gender`, `Smoking`, `Alcohol_Use`, `Obesity`, `Family_History`, `Diet_Red_Meat`, `Diet_Salted_Processed`, `Fruit_Veg_Intake`, `Physical_Activity`, `Air_Pollution`, `Occupational_Hazards`, `BRCA_Mutation`, `H_Pylori_Infection`, `Calcium_Intake`, `BMI`, `Physical_Activity_Level`

## Tech stack

Python, Pandas, NumPy, Scikit-learn, XGBoost, Optuna, Joblib, Streamlit

## Project structure

```
├── app.py                              # Streamlit web app
├── Cancer_Risk_Prediction_(ML).ipynb   # Data analysis, training and tuning
├── cancer-risk-factors.csv             # Dataset
├── final_xgb_class_weighted.pkl        # Trained XGBoost model
├── label_encoder.pkl                   # Encoder for the Risk_Level classes
├── feature_names.pkl                   # Feature columns the model expects
├── requirements.txt                    # Dependencies
└── README.md
```

## Run locally

```bash
git clone https://github.com/optimus777prime/cancer-risk-prediction.git
cd cancer-risk-prediction

python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Mac/Linux

pip install -r requirements.txt
streamlit run app.py
```

The app opens at http://localhost:8501.

## How to use the app

1. **Manual input (single):** enter the 17 feature values in the sidebar and click **Predict**.
2. **Upload CSV (batch):** upload a CSV containing the feature columns listed above. Missing columns are filled with zeros (a warning is shown). Download the results when done.

## Notes

- The model and encoder were saved with scikit-learn 1.6.1, so `requirements.txt` pins that version. Using a different version may show warnings.
- Features are numeric: encode `Gender` the same way as in the dataset.

## Disclaimer

This project is for **educational purposes only**. It is not a medical device and must **not** be used for diagnosis or clinical decisions.

## Author

[optimus777prime](https://github.com/optimus777prime)
