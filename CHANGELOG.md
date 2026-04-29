# Changelog

All notable changes to this project will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-04-28

### Added
- FastAPI backend with `/predict`, `/detections`, `/diseases`, and `/health` endpoints
- TensorFlow/Keras plant disease classifier supporting 23 classes across 5 plant species
- PostgreSQL database with Prisma ORM — models: Plant, Disease, Device, Detection
- ImageKit integration for image upload and CDN delivery
- React Native + Expo mobile app with camera and image picker support
- Welcome, Home, Camera, Scanning, Results, Detection, and Log screens
- Offline detection with no-internet fallback screen
- Per-device detection history
- Shared ML model and class labels in root `models/` directory
- Dockerfile for API with build context at monorepo root
