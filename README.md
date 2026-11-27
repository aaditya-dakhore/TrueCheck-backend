# TrueCheck Backend

![TrueCheck product analysis workflow](docs/truecheck-workflow.svg)

TrueCheck is a Flask API for looking up packaged food by barcode and returning product details, ingredients, nutrition, estimated ingredient percentages, and an overall score. It caches product and ingredient data in Firebase Firestore and can score products with a local machine-learning model or an optional Groq-powered analysis mode.

## How it works

1. A client requests a product using its barcode.
2. TrueCheck checks Firestore, then resolves uncached products using Open Food Facts and, when needed, product-name lookup and grocery catalog sources.
3. It enriches the product with ingredient profiles and nutrition data.
4. The selected scoring mode returns an overall rating and explanation, which are cached for later requests.

The score is an informational estimate based on the data available for a product; it is not medical or dietary advice.

## Features

- Barcode lookup with Firestore caching and product resolution fallbacks.
- Product ingredients and per-100 g nutrition data.
- Ingredient profiles, estimated ingredient percentages, and an overall score.
- Local ML scoring with a rule-based fallback when no trained model is present.
- Optional Groq analysis mode.
- Product discovery feed, model metadata, health check, and ML retraining endpoints.

## Requirements

- Python 3.10 or newer.
- A Firebase service account with access to Cloud Firestore.
- Optional: a Groq API key when using Groq analysis mode.

## Run locally

```bash
git clone https://github.com/rookie17/TrueCheck-backend.git
cd TrueCheck-backend
python -m venv .venv
```

Activate the virtual environment, then install dependencies:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
```

Create a `.env` file in the project root. Configure Firebase with **one** of these options:

```dotenv
# Option A: path to a Firebase service-account JSON file
FIREBASE_CREDENTIALS_PATH=serviceAccountKey.json

# Option B: the complete service-account JSON as a string (use this for hosted deployments)
# FIREBASE_CREDENTIALS={...}
```

Keep service-account credentials and API keys private; do not commit them. The service initializes Firestore when it starts, so one Firebase credential option is required in both ML and Groq modes.

The default analysis mode is `ml`. To enable Groq-backed ingredient profiles and ratings, configure:

```dotenv
ANALYSIS_MODE=groq
GROQ_API_KEY=your-groq-api-key
```

Start the development server:

```bash
python main.py
```

The API will be available at `http://127.0.0.1:5000`. For a WSGI server, the Flask application is exposed as `main:app` (for example, `gunicorn main:app`).

## API

All routes are defined in `main.py`. Barcode parameters are passed as query parameters.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Returns service status and active analysis mode. |
| `GET` | `/get-complete-product-info?barcode=<barcode>` | Resolves or loads a product and returns ingredients, nutrition, percentage estimates, and rating. |
| `GET` | `/get-product-details?barcode=<barcode>` | Returns product name, ingredients, and nutrition. |
| `GET` | `/get-ingredients?barcode=<barcode>` | Returns product name and ingredient names. |
| `GET` | `/get-overall-product-rating?barcode=<barcode>` | Recalculates and returns a product rating for a product already in Firestore. |
| `GET` | `/explore?sort=recent&limit=20` | Lists products. Sort options: `recent`, `most_scanned`, `highly_rated`. |
| `GET` | `/model-info` | Returns ML model metadata when available and ML mode is active. |
| `POST` | `/retrain` | Trains and reloads the model in ML mode. |

Example:

```bash
curl "http://127.0.0.1:5000/health"
curl "http://127.0.0.1:5000/get-complete-product-info?barcode=8901030895842"
```

`/get-complete-product-info` responds with `product_name`, `ingredients_profile`, `nutrients`, `percent_estimate`, `overall_rating`, `cached`, and `analysis_mode`. Unknown products return `404`; requests without a barcode return `400`.

## Scoring modes

### ML (default)

The local model is loaded from `model/truecheck_model.joblib`. If the model file is missing, TrueCheck falls back to its rule-based scorer. Train a model with:

```bash
python -m ml.train
```

Training combines a generated bootstrap dataset with eligible product ratings from Firestore. The model and metadata are written under `model/`; these generated artifacts are ignored by Git.

### Groq

Set `ANALYSIS_MODE=groq` and `GROQ_API_KEY` to use the Groq LLM for ingredient profiles and product ratings. If ingredient profile generation fails, the API uses a rule-based fallback profile. ML-only endpoints report that they are unavailable in this mode.

## Data and storage

Products and ingredient profiles are stored in Firestore collections named `products` and `ingredients`. Product resolution uses Open Food Facts first, then attempts name resolution and catalog lookups (including BigBasket and Blinkit) when needed. Coverage depends on the barcode, source catalogs, and network availability.

## Project layout

```text
main.py                 Flask routes and analysis-mode orchestration
firestore.py            Firebase Admin and Firestore access
services/               Product resolution, nutrition, OCR, and catalog integrations
ml/                     Feature engineering, scoring, prediction, and training
utils/                  Ingredient helpers and optional LLM prompts/client
scripts/                Firestore maintenance/backfill scripts
tests/                  OCR, image feature, and scraper tests
model/                  Generated model and metadata artifacts (git-ignored)
```

## Development

Run the test suite with:

```bash
python -m pytest
```

## License

No license file is currently included. Contact the repository owner before redistributing this project.
