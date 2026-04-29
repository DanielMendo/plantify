# Plantify API

REST API for plant disease detection. Accepts plant images, runs inference with a TensorFlow model, stores results in PostgreSQL, and uploads images to ImageKit.

## Tech stack

- **Framework:** FastAPI + Uvicorn
- **Database:** PostgreSQL via Prisma ORM (async client)
- **ML:** TensorFlow / Keras
- **Image storage:** ImageKit
- **Runtime:** Python 3.11

## Setup

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
prisma generate
```

Copy and fill in the environment variables:

```bash
cp .env.example .env
```

Run the development server:

```bash
uvicorn app.main:app --reload
```

API available at `http://localhost:8000` · Swagger docs at `http://localhost:8000/docs`.

> **Model paths:** When running locally from the `api/` directory, set `MODEL_PATH=../models/plant_disease_model.keras` and `CLASS_NAMES_PATH=../models/class_names.json` in your `.env`. See `.env.example` for reference.

## Docker

Build and run from the **monorepo root** (the Dockerfile expects the root as build context):

```bash
docker build -f api/Dockerfile -t plantify-api .
docker run -p 8000:8000 --env-file api/.env plantify-api
```

## Environment variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `IMAGEKIT_PUBLIC_KEY` | ImageKit public key |
| `IMAGEKIT_PRIVATE_KEY` | ImageKit private key |
| `IMAGEKIT_URL_ENDPOINT` | ImageKit URL endpoint |
| `MODEL_PATH` | Path to `.keras` model file (default: `models/plant_disease_model.keras`) |
| `CLASS_NAMES_PATH` | Path to class labels JSON (default: `models/class_names.json`) |

## Endpoints

### `POST /predict`
Classify a plant image and store the detection.

**Form data:**
- `file` — image file (JPEG, PNG, etc.)
- `device_id` — device identifier (default: `"anonymous"`)

**Response:**
```json
{
  "prediction": { "class": "Tomato_Early_blight", "confidence": 0.97, "index": 14 },
  "image_url": "https://ik.imagekit.io/...",
  "disease": {
    "name": "Early Blight",
    "description": "...",
    "treatment": "...",
    "severity": "MEDIUM",
    "plant": { "name": "Tomato", "description": "..." }
  }
}
```

### `GET /detections/{device_id}`
Return the detection history for a device, ordered by most recent.

### `GET /diseases/featured`
Return diseases marked as featured, including plant info.

### `GET /health`
Health check.

## Database schema

```
Plant       — id, name, description
Disease     — id, plantId, classLabel, name, description, imageUrl, treatment, severity, featured
Device      — id, deviceId
Detection   — id, deviceId, diseaseId, imageUrl, confidence, detectedAt
```

Severity values: `LOW` · `MEDIUM` · `HIGH`
