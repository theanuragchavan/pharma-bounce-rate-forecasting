# Pharma Bounce Rate Forecasting + Gradio App

Five drug-specific ARIMA models serialised to pickle, served through a Gradio web interface that lets users select a drug and a forecast date range to generate forward predictions of pharmaceutical bounce rates.

## How It Works

- `Model.ipynb` (in 360 DigitMG training folder) trains one ARIMA model per drug on `Pharma Bounce Rate.csv`
- Models are saved as `drug_1.pkl` – `drug_5.pkl`
- `arima_gradio.py.ipynb` loads each model and exposes a `predict_arima(model_number, start_date, end_date)` function via a Gradio UI

## Setup

```bash
pip install -r requirements.txt
jupyter notebook arima_gradio.py.ipynb
```

## Notes

- Completed as part of 360 DigitMG data science training programme
- Original notebook had a Gradio version conflict (4.1.0 vs 2.x API); requirements.txt updated to `gradio>=3.50`
