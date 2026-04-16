# Wasel Palestine

## System Overview

Wasel Palestine is an API-centric smart mobility platform designed to support Palestinians in navigating daily mobility challenges through structured, reliable, and up-to-date mobility intelligence. The system focuses on backend engineering only and exposes its functionality through versioned REST APIs that can be consumed by mobile applications, web dashboards, or third-party systems.

The platform aggregates and manages:

- checkpoints and checkpoint status history
- road incidents and incident lifecycle management
- crowdsourced citizen reports with moderation, trust scoring, image analysis, and gamification
- route estimation and mobility intelligence
- alerts and regional notifications
- external routing, geolocation, and weather intelligence

Core stack:

- `NestJS`
- `TypeORM`
- `MySQL`
- `JWT access + refresh authentication`
- `Docker`
- `k6`

## Architecture Diagram

The project follows a `Modular Monolith Architecture` with internal separation by responsibility:

- `application`
- `domain`
- `infrastructure`

Main modules:

- `auth`
- `checkpoints`
- `incidents`
- `reports`
- `alerts`
- `route-estimation`
- `external-intelligence`
- `reference-data`
- `audit-logs`

High-level flow:

```text
Client
  -> Versioned REST API (/api/v1)
  -> Controllers
  -> Application Services
  -> Domain Services / Policies
  -> Infrastructure Repositories / External API Clients
  -> MySQL + External Providers