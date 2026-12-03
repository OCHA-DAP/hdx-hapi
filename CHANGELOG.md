# Changelog

Short release history of this codebase, one entry per
[GitHub release](https://github.com/OCHA-DAP/hdx-hapi/releases).
User-facing API changes are described in [docs/changelog.md](docs/changelog.md),
which is published on ReadTheDocs. "Schema" is the
[hapi-sqlalchemy-schema](https://github.com/OCHA-DAP/hapi-sqlalchemy-schema) version, listed when it changed.

## Unreleased

- Schema 0.9.19: poverty_rate `mpi_product_constraint` tolerance loosened from 0.0001 to 0.001
- asyncpg 0.32 (Python 3.14 wheels), ua-parser 1.0.2
- fastapi 0.165 (Starlette 1.x), uvicorn 0.55, python-json-logger 4.2, email_validator 2.4, mixpanel 5.6
- NGINX Unit config sets `"home": "/usr/local"`, needed with unit-python3 1.37.1+ (otherwise `No module named 'fastapi'`)

## [0.9.15](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.15) - 2026-10-07

- Removed `is_hxl` from the resource endpoint
- New IOM DTM assessment types
- CI and Docker install `build-base` so psycopg2 compiles; test fixtures updated for Python 3.14
- Schema 0.9.18

## [0.9.14](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.14) - 2026-08-12

- Mixpanel events are only sent for nginx-verified requests
- Base image moved to Python 3.14

## [0.9.13](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.13) - 2025-10-22

- Funding `appeal_code` accepted and returned up to 64 characters
- Schema 0.9.17

## [0.9.12](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.12) - 2025-10-13

- ETT added to the DTM assessment type enum, and to the docs
- Schema 0.9.16

## [0.9.11](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.11) - 2025-09-08

- Base image switched to `python:3.12-stable`
- Rainfall docs cover admin 1; pytest 8.4, uvicorn 0.34.3
- `api_version` was not bumped in this release (still reports 0.9.10)

## [0.9.10](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.10) - 2025-05-29

- Climate docs added to the docs navigation; ruff 0.11.11

## [0.9.9](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.9) - 2025-05-12

- Flow diagram on the docs home page; pytest-cov 6.1, ruff 0.11.8

## [0.9.8](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.8) - 2025-05-05

- ACLED text and rainfall caveats in the docs; mkdocs-material 9.6.12, ruff 0.11.7

## [0.9.7](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.7) - 2025-04-03

- New rainfall endpoint
- Fixed optional fields in funding and WFP market, and failing food prices
- Docs updated for geo changes; Docker installs `wheel` via apk
- fastapi 0.115.12, python-json-logger 3.3, pytest-asyncio 0.26, ruff 0.11
- Schema 0.9.15

## [0.9.6](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.6) - 2025-03-25

- Fixed funding optional fields (pydantic validation)

## [0.9.5](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.5) - 2025-03-03

- Removed `provider_X` and `*_ref` fields; fixed search by provider admin name
- Docs: HAPI error file info
- Schema 0.9.10

## [0.9.4](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.4) - 2025-02-17

- HAPI v2 endpoints
- Fixed `util/version`
- Docs: renamed categories and sub-categories, datagrid alignment
- fastapi 0.115.8, ua-parser 1.0.1, mkdocs-material 9.6
- Schema 0.9.8

## [0.9.3](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.3) - 2025-01-29

- Dependency upgrades; Alembic removed

## [0.9.2](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.2) - 2025-01-28

- `app_identifier` is the first parameter and marked required in the OpenAPI spec and Swagger UI
- Fixed the "Create image" GitHub Action

## [0.9.1](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.1) - 2024-12-30

- Updated `start_date` and `end_date` parameter descriptions

## [0.9.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.9.0) - 2024-12-24

- New `start_date` and `end_date` query parameters
- HNO and 3W docs changes

## [0.8.1](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.8.1) - 2024-11-27

- Filtering by admin level includes entries without p-codes
- Docs: newest endpoints, poverty rate falling back on MPI data, ReadTheDocs changelog added

## [0.8.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.8.0) - 2024-11-11

- Humanitarian needs `category` column
- Docs for the new humanitarian needs source (HPC Tools) and the data availability visual
- Schema 0.9.3

## [0.7.3](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.7.3) - 2024-11-04

- Data availability by admin level
- Docs: provider admin names, parameter order, food security, sandbox note on Terms of Service

## [0.7.2](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.7.2) - 2024-10-22

- Log level set from environment variables
- Deployment process doc

## [0.7.1](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.7.1) - 2024-10-21

- Provider admin1 and admin2 names
- Default Docker image tag is `dev`
- Schema 0.9.0

## [0.6.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.6.0) - 2024-09-30

- New IDPs and returnees endpoints
- Docs: IDPs, returnees, data availability, food security; app identifier no longer hard-coded
- Schema 0.8.17

## [0.5.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.5.0) - 2024-09-11

- New data availability endpoint
- Queries ordered to avoid duplicate rows
- Type annotation updates; Dependabot for pip; docker compose v2 in CI
- Schema 0.8.16

## [0.4.6](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.6) - 2024-07-24

- `has_hrp` and `in_gho` filters and response fields on the relevant endpoints
- Fixed field names in VAT tables; docs coverage table
- Schema 0.8.14

## [0.4.5](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.5) - 2024-06-18

- Endpoints read from either VAT tables or views
- Docs fixes
- Schema 0.8.12

## [0.4.4](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.4) - 2024-06-11

- Configurable max workers for NGINX Unit

## [0.4.3](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.3) - 2024-06-11

- Database pool size limits; fewer NGINX Unit workers

## [0.4.2](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.2) - 2024-06-11

- `location_ref` added on entities that lacked it
- Removed `openapi_examples`; fixed GitHub issues #166, #168 and #169
- Schema 0.8.11

## [0.4.1](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.1) - 2024-06-11

- Mixpanel changes; docs fixes, Humanitarian Needs and Refugees swapped in the docs UI

## [0.4.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.4.0) - 2024-06-10

- Python 3.12 and ARM support
- Missing admin fields added; response labelling fixes
- Mixpanel tracking improvements; docs and Terms of Use updates

## [0.3.1](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.3.1) - 2024-06-06

- New `/verify-request` endpoint for nginx
- Docs: data usage guide, parameter tables

## [0.3.0](https://github.com/OCHA-DAP/hdx-hapi/releases/tag/0.3.0) - 2024-06-05

- API rebuilt on the hapi-sqlalchemy-schema library, with `/v1` URLs and responses under a `data` key
- Endpoints for 3W, funding, conflict events, population, humanitarian needs, refugees, national risk,
  food security, poverty rate, WFP commodities and markets, currencies, food prices and `util/version`
- `app_identifier` (base64 of application and email) replaces `identifier`; Mixpanel tracking added
- Developer docs, ruff in CI, database restore script
- Schema 0.8.9

Tags 0.0.1 and 0.1.0 have no release notes.
