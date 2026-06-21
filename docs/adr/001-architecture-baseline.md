
# ADR 001: Architecture Baseline

## Context
We need a robust, scalable foundation that maintains developer velocity without introducing unnecessary API complexity.

## Decision
We will build Moments using a monolithic architecture to minimize deployment overhead and strictly adhere to the KISS principle.

## Tech Stack
- **Backend:** Laravel 13
- **Frontend:** React 19 via Inertia.js 3
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **Database:** SQLite (Local Development) / PostgreSQL (Production)
