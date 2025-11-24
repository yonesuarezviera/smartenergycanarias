# Changelog

All notable changes to the "Smart Energy Canarias" project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-11
**Milestone:** Public Market Launch
### Added
- **API:** Initial public release of the REST API (v1).
- **AI:** Deployed final LSTM model (`v2.1`) for 7-day energy forecasting.
- **Docs:** Added full technical documentation using Sphinx (HTML output).
- **Integration:** Added Power BI connector for administrative dashboards.
- **Security:** Implemented JWT (JSON Web Token) authentication for all endpoints.

### Changed
- Migrated database from SQLite (dev) to PostgreSQL (production).
- Updated `requirements.txt` to lock TensorFlow version to 2.14.0 for stability.

---

## [0.9.0] - 2025-10-15
**Milestone:** Beta Release & QA
### Added
- **Anomaly Detection:** New background service that alerts users if consumption exceeds 20% of the forecast.
- **IoT:** Support for Zigbee smart meters via the MQTT Gateway.
- **Utils:** Added `scripts/download_weights.py` to fetch large model files.

### Fixed
- Fixed a bug where `user_id` was case-sensitive, causing 404 errors.
- Resolved memory leak issues when retraining the AI model on weekends.
- Corrected timezone handling for Canary Islands (UTC+0/UTC+1).

---

## [0.5.0] - 2025-08-01
**Milestone:** Alpha Release (Internal Testing)
### Added
- Basic project structure and Flask application scaffolding.
- MQTT Data Ingestion service to receive raw sensor data.
- Database schema for `Users`, `Sensors`, and `Readings`.
- `TROUBLESHOOTING.md` guide for developers.

### Known Issues
- The AI prediction endpoint is slow (avg 3s response time) on the first request (Cold Start).
- No graphical interface yet; API only.

---

## [0.1.0] - 2025-06-01
### Added
- Initial git repository initialization.
- Proof of Concept (PoC) scripts for testing TensorFlow on local data.