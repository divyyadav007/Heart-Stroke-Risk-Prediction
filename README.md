# Heart Stroke Risk Prediction

A small Streamlit app that predicts the risk of heart disease using a pre-trained logistic regression model. The app collects basic health and demographic inputs and returns a risk classification (High / Low).

**Features**
- **Quick prediction:** Simple UI built with Streamlit to gather inputs and show a prediction.
- **Pretrained model:** Uses a saved logistic regression model and scaler for inference.
- **Lightweight:** No database required — model artifacts are loaded from local files.

**Files**
- **Application:** [app.py](app.py)
- **Model artifacts:** [LogisReg_heart.pkl](LogisReg_heart.pkl), [scaler.pkl](scaler.pkl), [columns.pkl](columns.pkl)
- **Dependencies:** [requirements.txt](requirements.txt)

**Prerequisites**
- Python 3.8 or newer
- Install required packages listed in `requirements.txt`.

**Installation**
1. (Optional) Create and activate a virtual environment:

```bash
python -m venv .venv
.
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

**Run the app**

Start the Streamlit app with:

```bash
streamlit run app.py
```

Then open the URL shown in the terminal (usually `http://localhost:8501`).

**Inputs collected by the app**
- **Age:** patient age (18–100)
- **Sex:** `M` or `F` (one-hot encoded)
- **Chest Pain Type:** `ATA`, `NAP`, `TA`, `ASY` (one-hot encoded)
- **RestingBP:** resting blood pressure (mm Hg)
- **Cholesterol:** serum cholesterol (mg/dL)
- **FastingBS:** fasting blood sugar > 120 mg/dL (0 or 1)
- **RestingECG:** `Normal`, `ST`, `LVH` (one-hot encoded)
- **MaxHR:** maximum heart rate achieved
- **ExerciseAngina:** `Y` or `N` (one-hot encoded)
- **Oldpeak:** ST depression induced by exercise
- **ST Slope:** `Up`, `Flat`, `Down` (one-hot encoded)

**Model & preprocessing**
- The app loads three artifacts at startup: a trained logistic regression model (`LogisReg_heart.pkl`), a feature `scaler.pkl`, and the expected feature order (`columns.pkl`). Input values are turned into a single-row DataFrame, missing one-hot columns are filled with zeros, the features are ordered to match `columns.pkl`, then scaled and passed to the model for prediction.

**Output interpretation**
- The app returns either:
  - `⚠️High Risk of Heart Disease` when the model predicts `1`.
  - `✅Low Risk of Heart Disease` when the model predicts `0`.

**Troubleshooting**
- If the app fails to start, ensure `streamlit` is installed and you're running the command from the project directory.
- If model files are missing, place `LogisReg_heart.pkl`, `scaler.pkl`, and `columns.pkl` in the project root.
- If you see shape errors during prediction, confirm `columns.pkl` matches the model's expected features.

**Author**
- Divy

**License**
- MIT (change as needed)
