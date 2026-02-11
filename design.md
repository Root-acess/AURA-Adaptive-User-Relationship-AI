# AURA --- Adaptive User Relationship AI

## design.md

## 1. Architecture Overview

-   Mobile App (Primary Client)
-   Local On-Device ML Engine
-   Optional Backend (Auth, Sync, Analytics)
-   Admin Dashboard

Design Principles: - Privacy-first - Modular AI - Offline-first
capability

## 2. System Components

### Client

-   UI Layer (Chat, Settings, Privacy Center)
-   Data Collector (Consent-driven)
-   Local ML Runner (TFLite/ONNX)
-   Encrypted Local Storage

### Backend (Optional)

-   Authentication Service (JWT)
-   Encrypted Sync Service
-   Analytics Service (Aggregated)
-   Notification Service

## 3. Data Flow

1.  User grants consent.
2.  Client collects derived behavioral signals.
3.  Local model generates suggestions.
4.  Optional encrypted sync to cloud.

## 4. ML Design

-   Behavioral Clustering (routine detection).
-   Mood Prediction Model.
-   Contextual Recommendation Engine.

## 5. Security Design

-   Encrypted database (SQLCipher).
-   Secure key storage (OS-level keystore).
-   Differential privacy for analytics.

## 6. UX Design

-   Simple onboarding.
-   Privacy center dashboard.
-   Explainable suggestions ("Why this suggestion?").
-   Personality tone selector.

## 7. Deployment

-   Containerized backend.
-   CI/CD with GitHub Actions.
-   Monitoring via Prometheus + Grafana.

## 8. Roadmap

Phase 1: Local model + Chat UI.\
Phase 2: Encrypted sync + Dashboard.\
Phase 3: Federated learning + Voice integration.
