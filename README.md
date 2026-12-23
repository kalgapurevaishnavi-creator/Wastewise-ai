# WasteWise AI

Machine learning project to reduce food waste in perishable inventory.

## Models
| Model | Holdout result |
|---|---|
| Next-day demand forecast | MAE 3.85, R² 0.72 (lag-1 baseline MAE 5.36) |
| Expiry risk classification | Accuracy 0.86, F1 0.88, ROC-AUC 0.94 |
| Next-day food waste | No improvement over median baseline |
| Discount recommendation | Prototype on simulated data |

## Tech Stack
Python, pandas, NumPy, scikit-learn, joblib, React, TypeScript, Vite, SQL Server

## Project Status
- ML training pipeline: complete
- Frontend: UI with demo data
- Database: schema and seed data
- Backend API: in progress

## Train the Models
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r ml/requirements.txt
python -m ml.src.train_all
```

## Run the Frontend
```bash
cd frontend
npm install
npm run dev
