# ADR 001: Architecture Baseline

## Context
I need a robust, scalable foundation that can simultaneously serve a rich web application and a native mobile application without the overhead of maintaining completely detached frontend and backend codebases.

## Decision
I will build Moments using a **Dual-Client Monolithic Architecture** to strictly adhere to the KISS principle while fully supporting multi-platform scaling.
- The backend will maintain a single source of truth for database models and business logic.
- Web traffic will be served via Inertia.js (Session Auth).
- Mobile traffic will be served via REST API endpoints (Token Auth via Laravel Sanctum).

## Tech Stack
- **Backend Core:** Laravel 13
- **Web Client:** React 19 via Inertia.js 3, Tailwind CSS v4, shadcn/ui
- **Mobile Client:** Native Android
- **Database:** SQLite (Local Development) / PostgreSQL (Production)
