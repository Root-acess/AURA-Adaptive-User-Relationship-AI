# AURA --- Adaptive User Relationship AI

## requirements.md

## 1. Project Overview

**Project Name:** AURA --- Adaptive User Relationship AI\
**Description:** A privacy-first AI companion that learns from user
behavior (with consent) to provide emotional support, productivity
insights, and lifestyle suggestions.

## 2. Goals

-   Solve loneliness and decision fatigue.
-   Improve productivity habits.
-   Ensure privacy-first architecture.
-   Provide local-first AI processing.

## 3. Scope (MVP)

-   Consent-based data collection (metadata only).
-   Behavioral pattern recognition.
-   Text-based conversational assistant.
-   Habit suggestions and reminders.
-   Data export & deletion controls.

## 4. Functional Requirements

-   User onboarding with explicit consent toggles.
-   Metadata collection (timestamps, app categories, summary signals).
-   On-device personalization model.
-   Optional encrypted cloud sync.
-   Chat interface for suggestions and reminders.
-   Data export and full deletion option.
-   Safety mode for high-risk emotional detection.

## 5. Non-Functional Requirements

-   Response latency \< 2s (local).
-   AES-256 encryption at rest.
-   99.5% cloud uptime.
-   GDPR-ready consent logging.
-   Scalable to 100k users.

## 6. User Stories

-   As a user, I want to control data permissions.
-   As a user, I want personalized daily suggestions.
-   As a user, I want to delete my data anytime.
-   As a user, I want emotional support suggestions when low mood is
    detected.

## 7. Privacy Model

-   Data minimization (no raw browsing content by default).
-   Local-first storage.
-   End-to-end encrypted sync.
-   Transparent data usage logs.
-   One-click delete and export.

## 8. KPIs

-   7-day retention ≥ 25%
-   DAU/MAU ≥ 20%
-   NPS ≥ 40
