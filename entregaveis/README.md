# MLOps Challenge: Neural Machine Translation EN to PT

End-to-end MLOps solution for an English-to-Portuguese neural machine translation service. The project covers the full model lifecycle: dataset preparation, model training, quality validation, artifact publishing, inference serving, observability, and automated orchestration.

---

## Table of Contents

1. [About This Project](#about-this-project)
2. [Architecture](#architecture)
3. [Quick Start](#quick-start)
4. [Prerequisites](#prerequisites)
5. [Running the Services](#running-the-services)
   - [Prepare Dataset](#1-prepare-dataset)
   - [Train Model](#2-train-model)
   - [API and Gateway](#3-api-and-gateway)
   - [Monitoring](#4-monitoring)
   - [n8n Orchestration](#5-n8n-orchestration)
   - [Full Stack](#6-full-stack)
6. [ML Pipeline: Bash Script](#ml-pipeline-bash-script)
7. [ML Pipeline: n8n Workflow](#ml-pipeline-n8n-workflow)
8. [API Reference](#api-reference)
9. [Observability](#observability)
10. [CI/CD](#cicd)
11. [Technical Decisions](#technical-decisions)
12. [Testing Status](#testing-status)
13. [Environment Variables](#environment-variables)
14. [Tech Stack](#tech-stack)

---

## About This Project

This repository began as a take-home technical test for a job selection process. The test supplied the model code (dataset preparation, training, and an inference API) and asked for the automation around it: orchestration with n8n, an API gateway, CI/CD, and observability. It was left unfinished at the time.

It was completed later and is kept as a **portfolio project**. It has not been submitted to anyone, and the original test specification is not part of the repository.

**What was built around the supplied model code**

| Area | Implementation |
|---|---|
| Orchestration | n8n workflow triggered by a webhook, plus an equivalent bash script |
| Pipeline | prepare, train, validate (quality gate), publish (versioned artifacts with provenance), deploy (hot reload) |
| Gateway | NGINX with API key authentication, per-key rate limiting, and JSON access logs |
| CI/CD | GitHub Actions: lint, tests, image build and publish to GHCR, and a manual end-to-end workflow |
| Observability | health checks, Prometheus metrics, a provisioned Grafana dashboard, structured logs |

**What it is not.** It is not a production system and not a good translator: the model is small, trained on a 20,000-pair sample, and the project is about the automation around it. See [Testing Status](#testing-status) for exactly what was verified and what was not.

---

## Architecture

```
GitHub Actions (CI/CD)
  Lint (ruff + black)
  Test (docker compose --profile tests)
  Build & Publish (GHCR, ghcr.io/moaraland/mlops-challenge)
          |
          v
Docker Compose (local / server)
  ┌─────────────────────────────────────────────────────────┐
  │  profile: api                                           │
  │                                                         │
  │   Internet ──► NGINX Gateway :80                        │
  │                  Auth: X-API-Key header                 │
  │                  Rate: 10 req/s per key (burst 20)      │
  │                  Logs: JSON structured                  │
  │                  ↓                                      │
  │               FastAPI / Uvicorn :8000                   │
  │                  GET  /health   (public)                │
  │                  GET  /model                            │
  │                  GET  /metrics      (Prometheus)        │
  │                  GET  /metrics/json (debug)             │
  │                  POST /predict  (EN -> PT)              │
  │                  POST /reload   (hot-reload)            │
  └─────────────────────────────────────────────────────────┘
  ┌──────────────────────────────┐
  │  profile: monitoring         │
  │                              │
  │   Prometheus :9090           │
  │     scrape api:8000/metrics  │
  │     retention: 7 days        │
  │   Grafana    :3000           │
  │     datasource: Prometheus   │
  │     dashboard: mlops-main    │
  └──────────────────────────────┘
  ┌──────────────────────────────┐
  │  profile: n8n                │
  │                              │
  │   n8n :5678                  │
  │     Webhook -> Prepare ->    │
  │     Train -> Validate ->     │
  │     Publish -> Deploy ->     │
  │     Notify                   │
  └──────────────────────────────┘

ML Pipeline (bash or n8n)
  Stage 1 (prepare): docker compose --profile prepare
  Stage 2 (train): docker compose --profile train
  Stage 3 (validate): pipeline/validate.py (val_token_accuracy >= threshold)
  Stage 4 (publish): pipeline/publish.py  (copy + published metadata)
  Stage 5 (deploy): POST /reload (hot-reload, non-fatal if API is offline)

Model: Transformer encoder-decoder (4 layers, d_model=128, 4 heads)
Data:  ParaCrawl EN-PT via TensorFlow Datasets -> TFRecords
Format: TensorFlow SavedModel
```

---

## Quick Start

```bash
# 1. Copy and configure environment variables
cp .env.example .env

# 2. Start the API, gateway, monitoring, and orchestration
docker compose --profile full up -d --build

# 3. Import and activate the n8n workflow (first run only)
docker compose --profile full exec n8n n8n import:workflow --separate --input=/workspace/n8n
docker compose --profile full exec n8n n8n update:workflow --id=mlops-pipeline-001 --active=true
docker compose --profile full restart n8n

# 4. Trigger the whole pipeline (prepare, train, validate, publish, deploy)
curl -X POST http://localhost:5678/webhook/start-pipeline \
  -H "Content-Type: application/json" \
  -d '{"epochs": 20, "threshold": 0.30}'
```

The first run downloads ParaCrawl EN-PT, which takes a long time and several GB of disk. Training 20 epochs on a 4-core CPU takes about two hours. In our runs with 20,000 samples, 10 epochs reached `val_token_accuracy` 0.27 (rejected by the gate) and 20 epochs reached 0.41. Follow the execution at `http://localhost:5678`. Once it finishes, call the API through the gateway:

```bash
curl -X POST http://localhost:80/predict \
  -H "Content-Type: application/json" \
  -H "X-API-Key: changeme-secret-key" \
  -d '{"text": "Hello, how are you?"}'
```

Run these commands from the repository root (Linux, macOS, or WSL2): the n8n container uses `$PWD` to mount the repository into the containers it starts. Set `HOST_PROJECT_DIR` if your shell does not export `PWD`.

### Run it in the cloud instead

If you do not want to run the stack locally, fork the repository, enable GitHub Actions on the fork, and start the **E2E** workflow from the Actions tab (**Run workflow**). It starts the full stack on a GitHub-hosted runner, calls the webhook, waits for the pipeline, and checks the API through the gateway. With the defaults (20 epochs, 20,000 training samples) it takes about two hours on a CPU runner. GitHub stops jobs after six hours, which limits how much data and how many epochs fit.

---

## Prerequisites

| Requirement | Minimum version | Notes |
|---|---|---|
| Docker | 24.x | Required for all container services |
| Docker Compose | 2.x (plugin) | `docker compose` (not `docker-compose`) |
| Python | 3.11+ | Required only for `pipeline/run_pipeline.sh` and direct pipeline script execution |
| bash | 4.x | Required for `pipeline/run_pipeline.sh` |

---

## Running the Services

All services are managed through Docker Compose profiles. Copy `.env.example` to `.env` before starting any service.

```bash
cp .env.example .env
```

### 1. Prepare Dataset

Downloads the ParaCrawl EN-PT dataset, tokenizes it for EN→PT training, and writes TFRecords to `data/processed/`.

```bash
docker compose --profile prepare up --build
```

Validation uses the first 50,000 pairs of the corpus and training skips them, so both splits are disjoint.

Key variables:

| Variable | Default | Description |
|---|---|---|
| `TRAIN_RECORDS` | `20000` | Number of training samples |
| `VAL_RECORDS` | `2000` | Number of validation samples |
| `OUTPUT_DIR` | `data/processed` | Output directory for TFRecords |

For a faster smoke test use smaller record counts:

```bash
TRAIN_RECORDS=1000 VAL_RECORDS=200 docker compose --profile prepare up --build
```

### 2. Train Model

Trains the Transformer and exports a versioned SavedModel to `artifacts/<run_id>/`.

```bash
docker compose --profile train up
```

Key variables:

| Variable | Default | Description |
|---|---|---|
| `EPOCHS` | `10` | Training epochs |
| `BATCH_SIZE` | `32` | Batch size |
| `THRESHOLD` | `0.30` | Minimum val_token_accuracy to pass validation |
| `GIT_SHA` | `unknown` | Commit SHA embedded in artifact metadata |

For a quick test run:

```bash
EPOCHS=1 TRAIN_RECORDS=500 VAL_RECORDS=100 THRESHOLD=0.0 \
  docker compose --profile train up
```

The last stdout line of the train container is a JSON summary containing `run_id`, used by downstream pipeline stages.

### 3. API and Gateway

Starts the FastAPI inference service and the NGINX API gateway.

```bash
docker compose --profile api up
```

| Service | URL | Auth |
|---|---|---|
| API (direct) | `http://localhost:8000` (host only) | None |
| Gateway | `http://localhost:80` | `X-API-Key` header required |

The gateway is the recommended entry point for external clients. The direct API port is available for internal/pipeline use.

To load a specific model on startup:

```bash
DEFAULT_RUN_ID=nmt_20260225T130027Z_ap5vq0 docker compose --profile api up
```

### 4. Monitoring

Starts Prometheus and Grafana.

```bash
docker compose --profile monitoring up -d
```

| Service | URL | Default credentials |
|---|---|---|
| Prometheus | `http://localhost:9090` | None |
| Grafana | `http://localhost:3000` | `admin` / `admin` |

The monitoring stack can run independently or alongside the API. When running together, use the `full` profile.

### 5. n8n Orchestration

Starts the n8n workflow automation service.

```bash
docker compose --profile n8n up -d
```

| Service | URL | Default credentials |
|---|---|---|
| n8n | `http://localhost:5678` (host only) | Owner account created on first access |

The service uses a custom image with `docker`, `docker compose`, `python3`, `git`, `bash`, and `curl`. The repository is mounted read-write and `/var/run/docker.sock` is exposed to the container. This gives n8n control over the host Docker daemon, and the webhook has no authentication, so the port is bound to `127.0.0.1` only. Add webhook authentication before exposing it.

### 6. Full Stack

Starts all services (API, gateway, monitoring, and n8n) together:

```bash
docker compose --profile full up -d
```

Stop everything:

```bash
docker compose --profile full down
```

---

## ML Pipeline: Bash Script

`pipeline/run_pipeline.sh` orchestrates all five stages sequentially. It requires Python 3.11+ and Docker Compose to be available on the host.

```bash
bash pipeline/run_pipeline.sh
```

The script respects environment variables for all configurable parameters:

```bash
EPOCHS=5 \
BATCH_SIZE=32 \
THRESHOLD=0.30 \
TRAIN_RECORDS=20000 \
VAL_RECORDS=2000 \
API_URL=http://localhost:8000 \
  bash pipeline/run_pipeline.sh
```

**Stages:**

| Stage | Description | Failure behaviour |
|---|---|---|
| 1. Prepare | Runs `docker compose --profile prepare` | Fatal: aborts pipeline |
| 2. Train | Runs `docker compose --profile train run`, captures `run_id` from last stdout line | Fatal: aborts pipeline |
| 3. Validate | Runs `pipeline/validate.py`: checks `val_token_accuracy >= threshold` | Fatal: artifacts are preserved |
| 4. Publish | Runs `pipeline/publish.py`: copies artifacts to `artifacts/published/<run_id>/` and consolidates publish metadata | Fatal |
| 5. Deploy | Calls `POST /reload` on the running API, which reloads from the published artifact path | Non-fatal: warns and continues |

On success, the script prints a summary:

```
============================================================
  PIPELINE SUMMARY
============================================================
  run_id        : nmt_20260225T130027Z_ap5vq0
  metric_value  : 0.3512  (val_token_accuracy)
  threshold     : 0.30
  git_sha       : a1b2c3d
  elapsed       : 12m 34s
  artifacts     : artifacts/nmt_20260225T130027Z_ap5vq0/
  published     : artifacts/published/nmt_20260225T130027Z_ap5vq0/
============================================================
```

**Individual pipeline scripts:**

```bash
# Validate a specific run
python3 pipeline/validate.py --run_id <run_id> --threshold 0.30

# Publish a validated run
python3 pipeline/publish.py \
  --run_id <run_id> \
  --git_sha $(git rev-parse --short HEAD) \
  --epochs 10 \
  --threshold 0.30
```

---

## ML Pipeline: n8n Workflow

### Import the workflow

Use the CLI commands from [Quick Start](#quick-start), or the UI:

1. Open n8n at `http://localhost:5678` and create the owner account.
2. Go to **Workflows** > **Import from file** and select `n8n/workflow.json`.
3. Activate the workflow using the toggle in the top-right corner.

### Trigger via webhook

```bash
curl -X POST http://localhost:5678/webhook/start-pipeline \
  -H "Content-Type: application/json" \
  -d '{
    "epochs": 5,
    "batch_size": 32,
    "threshold": 0.30,
    "train_records": 20000,
    "val_records": 2000
  }'
```

All body parameters are optional and numeric.

**Workflow nodes:**

| Node | Type | Description |
|---|---|---|
| Webhook | Trigger | Receives POST on the production URL generated by n8n for the workflow |
| Prepare Dataset | Execute Command | Runs `docker compose --profile prepare` |
| Train Model | Execute Command | Runs `docker compose --profile train` |
| Extract run_id | Code (JS) | Parses the last stdout line JSON to extract `run_id` |
| Validate | Execute Command | Runs `pipeline/validate.py` |
| Publish | Execute Command | Runs `pipeline/publish.py` |
| Deploy | HTTP Request | Calls `POST /reload` on the API |
| Notify Success / Notify Failure | Set | Records the outcome in the execution data |

A failing stage routes to `Notify Failure` and the following stages do not run. n8n still lists such executions as successful because the error is handled, so check the `pipeline_status` field.

---

## API Reference

### Authentication

Requests to the NGINX gateway require the `X-API-Key` header. The `GET /health` endpoint is exempt.

```bash
# Unauthenticated (returns 401)
curl http://localhost:80/predict -d '{"text": "Olá"}'

# Authenticated
curl http://localhost:80/predict \
  -H "X-API-Key: changeme-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"text": "Olá"}'
```

### Endpoints

| Method | Path | Auth required | Description |
|---|---|---|---|
| `GET` | `/health` | No | Health check, returns `status`, `run_id`, `model_loaded` |
| `GET` | `/model` | Yes (gateway) | Returns active model metadata including `run_id`, `git_sha`, `published_at`, and `artifact_path` |
| `GET` | `/metrics` | Yes (gateway) | Returns Prometheus exposition format |
| `GET` | `/metrics/json` | Yes (gateway) | Returns request counters as JSON for debug |
| `POST` | `/predict` | Yes (gateway) | Translates English text to Portuguese |
| `POST` | `/reload` | Yes (gateway) | Hot-reloads the model by `run_id` from the published artifact path |
| `GET` | `/docs` | Yes (gateway) | Interactive Swagger UI |

### GET /health

```bash
curl http://localhost:8000/health
```

```json
{
  "status": "ok",
  "run_id": "nmt_20260225T130027Z_ap5vq0",
  "model_loaded": true
}
```

### GET /metrics

```bash
curl -H "X-API-Key: changeme-secret-key" http://localhost:80/metrics
```

```text
# HELP requests_total Total de requisições recebidas no endpoint /predict.
# TYPE requests_total counter
requests_total 42.0
# HELP errors_total Total de erros retornados pelo endpoint /predict.
# TYPE errors_total counter
errors_total 4.0
# HELP translations_total Total de traduções realizadas com sucesso.
# TYPE translations_total counter
translations_total 38.0
```

### GET /metrics/json

```bash
curl -H "X-API-Key: changeme-secret-key" http://localhost:80/metrics/json
```

```json
{
  "requests_total": 42,
  "errors_total": 4,
  "translations_total": 38
}
```

### POST /predict

```bash
curl -X POST http://localhost:80/predict \
  -H "Content-Type: application/json" \
  -H "X-API-Key: changeme-secret-key" \
  -d '{"text": "Hello, how are you?"}'
```

```json
{
  "translation": "Olá, como vai você?",
  "run_id": "nmt_20260225T130027Z_ap5vq0",
  "latency_ms": 42.5
}
```

Error responses: `422` for empty text or text exceeding 512 characters; `503` when no model is loaded.

### POST /reload

```bash
curl -X POST http://localhost:8000/reload \
  -H "Content-Type: application/json" \
  -d '{"run_id": "nmt_20260225T130027Z_ap5vq0"}'
```

```json
{
  "status": "reloaded",
  "run_id": "nmt_20260225T130027Z_ap5vq0",
  "git_sha": "a1b2c3d",
  "published_at": "2026-03-29T12:00:00+00:00",
  "artifact_path": "/workspace/artifacts/published/nmt_20260225T130027Z_ap5vq0/saved_model"
}
```

### Rate limiting

The gateway enforces a rate limit of 10 requests per second per API key with a burst allowance of 20. Requests exceeding the limit receive HTTP `429`.

---

## Observability

### Grafana dashboard

Open `http://localhost:3000` (credentials: `admin` / `admin`). The provisioned dashboard **MLOps Challenge: Inference API** (`uid: mlops-main`) contains:

| Panel | Type | Metric |
|---|---|---|
| Total Requests | Stat | `requests_total` |
| Total Translations | Stat | `translations_total` |
| Total Errors | Stat | `errors_total` |
| Error Rate | Stat | `errors_total / requests_total` |
| Request rate over time | Time series | Prometheus scrape from `api:8000/metrics` |

The dashboard is intended to use Prometheus as the primary metrics source.

### Prometheus

Access the Prometheus expression browser at `http://localhost:9090`.

Scrape target: `api:8000/metrics`, interval 15s, retention 7 days.

### Structured logs

The NGINX gateway emits JSON access logs with the following fields:

```json
{
  "time": "2026-03-28T12:00:00+00:00",
  "method": "POST",
  "uri": "/predict",
  "status": 200,
  "bytes_sent": 98,
  "api_key": "chan***",
  "upstream_response_time": "0.041",
  "request_id": "a1b2c3d4e5f6..."
}
```

The `X-Request-ID` header is propagated to both the upstream API and the client response.

---

## CI/CD

The GitHub Actions pipeline at `.github/workflows/ci.yml` runs on every push and pull request to `main`.

### Stages

| Stage | Trigger | Description |
|---|---|---|
| Lint | All pushes and PRs | `ruff check .` and `black --check .` |
| Test | After lint passes | `docker compose --profile tests up --abort-on-container-exit` |
| Build & Publish | Push to `main` only | Builds the Docker image and pushes to GHCR |

The separate `.github/workflows/e2e.yml` workflow runs only on demand (`workflow_dispatch`). It is not part of the per-push checks because it takes about two hours.

### Published image

```
ghcr.io/moaraland/mlops-challenge:latest
ghcr.io/moaraland/mlops-challenge:sha-<short-sha>
```

The image is built with Docker Buildx and layer caching via GitHub Actions cache. The `latest` tag is updated on every successful push to `main`.

### Viewing results

Go to the **Actions** tab in the GitHub repository to see workflow runs, logs, and published package versions.

---

## Technical Decisions

| Decision | Why | Trade-off |
|---|---|---|
| n8n runs the pipeline through Execute Command nodes and the host Docker socket | reuses the same Compose profiles as the bash script, so both paths run the same containers | the socket gives n8n control of the host Docker daemon, so n8n must be treated as privileged |
| Webhook and API ports bound to `127.0.0.1` | the n8n webhook has no authentication, and the API has none behind the gateway | remote access needs a reverse proxy or authentication first |
| `HOST_PROJECT_DIR` and a fixed Compose project name | containers started from inside n8n must mount the repository path that exists on the host, and must join the same network | commands must run from the repository root, or the variable must be set |
| `docker compose run` instead of `up` in the pipelines | propagates the container exit code and keeps stdout free of log prefixes, so the last line is the training JSON | the training output is also written to a log file inside the n8n container |
| Quality gate on `val_token_accuracy` | a run below the threshold stays in `artifacts/` and is never published or deployed | token accuracy is a weak proxy for translation quality (see [Testing Status](#testing-status)) |
| `artifacts/published/` as the only serving source | the API cannot load a run that did not pass the gate | published runs are copies, which uses more disk |
| Disjoint training and validation slices | the gate metric would be inflated if validation pairs also appeared in training | the validation set is the first 50,000 pairs of the corpus, not a random sample |
| NGINX as the gateway | API key, per-key rate limiting, and JSON access logs in one small configuration file | a single shared key, no per-client key management |
| Prometheus and Grafana, provisioned from files | the dashboard and data source are reproducible with no manual setup | only three counters are exposed, with no latency histogram |
| Logs through `docker compose logs` | enough for a single-host project | no central log store |
| GitHub-hosted runner for the end-to-end test | the local sandbox used for development had no access to the dataset hosts | CPU only, so training is slow |
| Manual rollback by `run_id` | `POST /reload` with a previous `run_id` restores an older published model | there is no automatic rollback, and the API loses the loaded model on restart unless `DEFAULT_RUN_ID` is set |

---

## Testing Status

### Verified

| What | How |
|---|---|
| Lint and the 12 API contract tests | run by CI on every push and pull request |
| Both Docker images build, and the API image is published to GHCR | CI on `main`; the image can be pulled without logging in |
| Full pipeline through the n8n webhook with the real ParaCrawl data | E2E workflow on a GitHub-hosted runner, with the original Dockerfiles: 20 epochs, 20,000 training and 2,000 validation pairs |
| Quality gate approves a good run | that run reached `val_token_accuracy` 0.414 against a threshold of 0.30, was published, deployed, and answered through the gateway |
| Quality gate rejects a weak run | a 10-epoch run reached 0.270, and no model was deployed |
| Gateway authentication | requests without a key returned 401, with a wrong key 403, with the right key 200 |
| Health checks, Prometheus scraping, Grafana provisioning | all services reported healthy, Prometheus returned the API counters, and Grafana listed the provisioned dashboard |

### Not verified

| What | Notes |
|---|---|
| Rate limiting | the 429 response and the burst limit were never exercised |
| JSON access log contents | the log format is configured but the output was not inspected |
| Grafana panels | the dashboard loads, but the rendered panels were never viewed |
| Failure paths other than the quality gate | a crash during prepare, train, publish, or deploy should route to `Notify Failure`, but none was triggered |
| Concurrent webhook calls | two simultaneous pipelines would write to the same data directory |
| `run_pipeline.sh` with real data | it ran end to end only with synthetic data, for one epoch |
| The live progress output in the E2E workflow | added after the last full run |
| Platforms other than Linux, and GPU training | macOS and Windows were not tried, and training runs on CPU |
| Rollback and restart behaviour | reloading an older `run_id` and restarting the API were not exercised |

### Known limitations

- **Translation quality is low.** The accepted 20-epoch model turned "Hello, how are you?" into "estes sao ?" and translated two other short sentences acceptably. No BLEU score was computed, and `val_token_accuracy` measures next-token prediction, not translation quality.
- **Default credentials are placeholders.** The API key is `changeme-secret-key` and Grafana uses `admin` / `admin`. Change both before exposing anything.
- **The webhook has no authentication**, and n8n has access to the Docker socket.

---

## Environment Variables

Copy `.env.example` to `.env` and adjust values for your environment before running any service.

```bash
cp .env.example .env
```

| Variable | Service | Default | Description |
|---|---|---|---|
| `NGINX_API_KEY` | gateway | `changeme-secret-key` | API key accepted on protected routes |
| `GATEWAY_PORT` | gateway | `80` | Host port mapped to the NGINX gateway |
| `API_PORT` | api | `8000` | Host port mapped to the FastAPI service |
| `ARTIFACTS_DIR` | api | `artifacts` | Root directory for training artifacts |
| `DEFAULT_RUN_ID` | api | *(empty)* | Model run_id loaded at API startup |
| `EPOCHS` | train | `10` | Training epochs |
| `BATCH_SIZE` | train | `32` | Training batch size |
| `THRESHOLD` | train | `0.30` | Minimum val_token_accuracy required to pass validation |
| `TRAIN_RECORDS` | prepare/train | `20000` | Number of training samples |
| `VAL_RECORDS` | prepare/train | `2000` | Number of validation samples |
| `OUTPUT_DIR` | prepare | `data/processed` | Output directory for TFRecords |
| `GIT_SHA` | train | `unknown` | Commit SHA embedded in artifact metadata |
| `PROMETHEUS_PORT` | prometheus | `9090` | Host port for Prometheus |
| `GRAFANA_PORT` | grafana | `3000` | Host port for Grafana |
| `GRAFANA_USER` | grafana | `admin` | Grafana admin username |
| `GRAFANA_PASSWORD` | grafana | `admin` | Grafana admin password |
| `N8N_PORT` | n8n | `5678` | Host port for n8n |
| `HOST_PROJECT_DIR` | n8n | `$PWD` | Absolute path of the repository on the host |
| `WEBHOOK_URL` | n8n | `http://localhost:5678` | Base URL n8n uses to generate webhook URLs |
| `API_URL` | pipeline | `http://localhost:8000` | API URL used by the bash pipeline for the deploy stage |

---

## Tech Stack

| Technology | Version | Role |
|---|---|---|
| Python | 3.11 | Primary language |
| TensorFlow | 2.20 | Model training and serving (SavedModel) |
| TensorFlow Text | 2.20 | Tokenization |
| TensorFlow Datasets | latest | ParaCrawl dataset download |
| FastAPI | latest | Inference REST API |
| Uvicorn | latest | ASGI server |
| NGINX | 1.27-alpine | API gateway (auth, rate limiting, structured logging) |
| Prometheus | 2.51.2 | Metrics collection |
| Grafana | 10.4.2 | Metrics visualization and dashboards |
| n8n | 1.40.0 | Workflow orchestration |
| Docker / Docker Compose | 24.x / 2.x | Containerisation and service profiles |
| GitHub Actions | n/a | CI/CD pipeline |
| GHCR | n/a | Container registry (`ghcr.io/moaraland/mlops-challenge`) |
| ruff | latest | Python linter |
| black | latest | Python formatter |
| Pytest + HTTPX | latest | API contract tests |
