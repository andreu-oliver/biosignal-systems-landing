# Multimodal Sensor Platform

> Wearable health data Multi-study research Clinical compliance

## The platform

This project provides a self-hosted platform for collecting continuous health data from research participants via Fitbit wearable devices. It handles the full lifecycle: enrolling participants through OAuth, syncing daily health metrics, and visualising the data in Grafana dashboards—built specifically for researchers running wearable device studies.

Participants connect their Fitbit accounts through a secure enrollment page. The system then automatically collects steps, heart rate, sleep, and activity data on a daily basis, storing everything in an encrypted local database. When the same Fitbit device is handed to a new participant, the system cleanly revokes the previous user's tokens and transitions the enrollment.
The platform is designed for clinical research workflows: compliance-grade audit logging, automatic data quality detection, and a zero-open-ports deployment model accessible only through a Cloudflare tunnel.

## Why it matters

Wearable devices generate rich longitudinal health data, but collecting it for research is cumbersome. Fitbit's consumer APIs weren't designed for multi-participant studies, and managing OAuth tokens, rate limits, and data gaps at scale becomes a significant burden for research teams.

This platform abstracts that complexity. A clinician enrolls participants in minutes, daily syncing runs unattended, and dashboards give researchers real-time visibility into study progress. The system handles the messy realities of real-world data collection—devices that don't sync, tokens that expire, participants who share devices so researchers can focus on analysis rather than infrastructure.

## Technical setup

The system is built around four components, deployed on a single server with Docker and systemd.

- **Enrollment server**: Flask web app with Fitbit OAuth, Fernet-encrypted token storage, CSRF protection, and per-endpoint rate limiting
- **Sync engine**: CLI module with configurable data streams (steps, heart rate, sleep, activity summary), 0.5s API pacing, and two-timestamp data quality tracking
- **API client**: Structured error hierarchy (FitbitUnauthorizedError, FitbitRateLimitError, etc.) with thread-safe per-user token refresh via RLock closures
- **Grafana dashboards**: Dockerised Grafana with SQLite datasource plugin, auto-provisioned dashboards for per-participant and study-wide views
- **Audit logging**: Structured JSONL logs covering enrollment, sync, token refresh, device handoff, and auth failures—designed for 5+ year clinical compliance retention
- **Security**: Fernet token encryption (AES-128-CBC + HMAC-SHA256), Cloudflare tunnel access, localhost-only port binding, Flask-Talisman security headers
- **Data quality**: Automatic detection of unsynced devices vs. genuinely empty days, with intelligent re-fetching on subsequent sync runs
- **Deployment**: Two-command server bootstrap (initialise-server.sh + configure-services.sh), daily systemd timers for sync and backup