# 💳 Fraud Detection System

A local machine-learning application for scoring potentially fraudulent financial transactions. The repository combines a scikit-learn preprocessing/model pipeline, FastAPI backend, React/Vite dashboard, and SQLite prediction history.

> **Important:** This is an educational demonstration. Its downsampled evaluation cohort is not representative of real-world fraud prevalence and must not be used for production financial decisions.

## Project overview

| Component | Implementation |
|---|---|
| Dataset | PaySim transaction simulation |
| Training sample | 172,473 rows |
| Target | `isFraud` |
| Model | Class-weighted Logistic Regression |
| Preprocessing | scikit-learn pipeline |
| API | FastAPI |
| UI | React + Vite |
| Prediction storage | SQLite |

## Data preparation and modeling

- The raw source contains 6,362,620 transaction records.
- The documented training sample contains 8,213 fraud and 164,260 non-fraud records.
- `nameOrig`, `nameDest`, and `isFlaggedFraud` are excluded from model features.
- Scaling and one-hot encoding are fitted inside the training pipeline to avoid fitting preprocessing on the holdout set.
- A stratified 80/20 holdout is used.
- The fitted pipeline is saved under `models/production/`.

The precision and average-precision values are affected by the sampled class prevalence. Consult the metrics artifact and its caveats before interpreting results.

## Features

- Transaction scoring API
- Input validation for invalid and out-of-range values
- Dashboard for transactions, analytics, and prediction history
- Signed session-based dashboard authentication
- SQLite storage for newly submitted predictions
- Health and model endpoints
- Automated test and frontend build commands

## Run on Windows

Use Python 3.11 and Node.js 22.12 or newer as documented for the current frontend setup.

```powershell
git clone https://github.com/sahilvaidya150-png/Fraud-Detection-System.git
cd Fraud-Detection-System

py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
python -m ml.models.train
```

Start the API:

```powershell
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```

In a second terminal:

```powershell
Set-Location frontend
npm install
npm run dev
```

Open `http://localhost:5173`. API docs: `http://127.0.0.1:8000/docs`.

## Tests

From the repository root:

```powershell
python -m pytest tests backend\tests
Set-Location frontend
npm run build
```

## Security notes

- Keep `FRAUD_AUTH_PASSWORD` and `FRAUD_AUTH_SECRET` out of source control.
- Use environment variables or a local ignored `.env` file for custom credentials.
- Keep local development bound to `127.0.0.1`.
- Use HTTPS and secure cookies before any non-local deployment.

## Limitations and responsible use

The processed sample is intentionally downsampled. Its metrics do not estimate performance at the original dataset prevalence. Before any real use, the system would need representative temporal validation, calibration, threshold/cost analysis, monitoring, security review, and domain oversight. A model score is not proof that a transaction is fraudulent.

## Suggested improvements

- Add a model-metrics table directly from the checked-in metrics JSON.
- Include a confusion matrix and precision-recall curve.
- Add a reproducible data-splitting/evaluation report.
- Add CI for Python tests and frontend build.
- Add dashboard screenshots and a short demo.

## Author

**Sahil Vaidya** · [GitHub](https://github.com/sahilvaidya150-png)
