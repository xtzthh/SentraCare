# SentraCare

SentraCare is a patient monitoring prototype that analyzes vital sign trends to flag possible deterioration within 12 hours. It combines machine learning with a FastAPI backend, web dashboards, and a Flutter mobile app, providing risk explanations based on patient-specific baselines.

## Why SentraCare

Hospital wards generate continuous vital-sign data, but early signs of patient deterioration are easy to miss between manual rounds. SentraCare turns raw vital-sign trends into an early-warning risk score with a plain-language explanation, so care teams can review at-risk patients sooner.

## What it does

- Ingests patient vital signs (heart rate, SpO2, blood pressure, temperature, respiratory rate)
- Builds a patient-specific baseline instead of relying only on fixed thresholds
- Predicts deterioration risk over the next 12 hours using a trained ML model
- Explains which vital signs are driving the risk score
- Serves predictions through a FastAPI backend with web dashboards for staff
- Includes a Flutter mobile app for bedside / on-the-go review

## Tech stack

- **ML:** Python, scikit-learn, pandas
- **Backend:** FastAPI
- **Web:** HTML/CSS/JavaScript dashboards
- **Mobile:** Flutter (Dart)
- **Data:** Supabase (via environment variables; no keys in code)

## Project structure

- `ml/` — model training, evaluation and artifacts
- `backend/` — FastAPI service and prediction API
- `sentracare_app/` — Flutter mobile application
- `data/` — sample / processed datasets used by the prototype

## Getting started

```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Mobile app
cd sentracare_app
flutter pub get
flutter run
```

Set your Supabase credentials as environment variables before running the backend. Never commit real patient data or API keys.

## Status

Active prototype, maintained by Yash Patil. Built for hackathon and research demonstration; not a certified medical device and not for clinical use.

## Maintainer

Yash Patil ([@xtzthh](https://github.com/xtzthh)) — primary maintainer. Issues and pull requests are welcome; please open an issue first for larger changes.

## License

MIT — see [LICENSE](LICENSE).
