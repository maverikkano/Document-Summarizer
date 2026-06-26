# Medical Document Review API

API for uploading medical documents, validating system-generated summaries and categories through auditor review, and serving finalized summaries to downstream consumers (adjusters, payment systems). Design decisions are captured in the [PRD](./PRD.md) and implemented according to the [OpenAPI contract](./contract.yaml).

## Tech Stack

| Layer | Choice |
|---|---|
| **Language** | Python |
| **Framework** | FastAPI |
| **Model generation** | datamodel-code-generator (Pydantic models from `contract.yaml`) |
| **Runtime validation** | FastAPI built-in (via Pydantic) |
| **Auth** | JWT bearer tokens with roles: `dev`, `auditor`, `downstream` |
| **Configuration** | External properties files (not API endpoints) |

## Contract

The API contract lives in [`contract.yaml`](./contract.yaml) — an OpenAPI 3.1 spec defining all endpoints, schemas, and security schemes. Pydantic models can be regenerated via `datamodel-code-generator`:

```bash
datamodel-codegen --input contract.yaml --output models.py
```

## Overview

- Documents uploaded → system auto-generates summary + categories
- Auditors validate the system output (approve or correct)
- Once sufficient reviews are in, summary is finalized for downstream consumers
- All state changes recorded in immutable audit log
