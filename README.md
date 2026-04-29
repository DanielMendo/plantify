# Plantify

Mobile app for plant disease detection using computer vision. Users photograph a plant and receive an instant diagnosis with the disease name, severity level, and recommended treatment.

## Structure

```
plantify/
├── api/      # REST backend — FastAPI + PostgreSQL + TensorFlow
├── mobile/   # Mobile app — React Native + Expo
└── models/   # Shared ML model (.keras) and class labels
```

## Tech stack

| Layer | Stack |
|---|---|
| Mobile | React Native 0.81 · Expo Router · TypeScript |
| API | FastAPI · Prisma ORM · PostgreSQL |
| ML | TensorFlow/Keras — 23-class disease classifier |
| Image storage | ImageKit |

## Supported plants

Apple · Corn · Bell pepper · Potato · Tomato — 23 classes total (diseases + healthy states).

## Package docs

- [`api/README.md`](api/README.md) — setup, endpoints, and environment variables
- [`mobile/README.md`](mobile/README.md) — setup and screen structure
- [`models/README.md`](models/README.md) — ML model and supported classes
