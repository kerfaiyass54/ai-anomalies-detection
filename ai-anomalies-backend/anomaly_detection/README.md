# Anomaly Detection Service

## Purpose
Standalone FastAPI service for log-file anomaly detection, single-event scoring, model retraining, and model evaluation. The detection pipeline preprocesses log text, creates TF-IDF features, scores records with scikit-learn Isolation Forest, registers trained models in MLflow, stores detected anomalies in PostgreSQL, and exposes Prometheus metrics.

Important distinction: the evaluation API calculates metrics from caller-supplied true and predicted labels. It does not execute a model or generate predictions.

## Technology stack
| Technology | Responsibility |
| --- | --- |
| Python | Service implementation |
| FastAPI and Uvicorn | REST API and ASGI server |
| Pydantic | Request and response validation |
| scikit-learn | TF-IDF and Isolation Forest |
| MLflow | Model registry and version tracking |
| PostgreSQL, SQLAlchemy, psycopg | Anomaly and evaluation persistence |
| Prometheus client | Metrics exposition |
| python-multipart and python-dotenv | File uploads and environment loading |
| Elasticsearch Python client | Optional anomaly migration utility |

Exact dependency ranges are in requirements.txt.

## Files and responsibilities
| Path | Responsibility |
| --- | --- |
| main.py | Creates the FastAPI application and mounts the API router |
| settings.py | Loads the repository-level .env without overriding existing environment values |
| requirements.txt and Dockerfile | Python dependencies and container image |
| apis/anomalies.py | File detection, single-event ingestion, and metrics endpoints |
| apis/model_retraining.py | Model retraining endpoint |
| apis/evaluations.py, get_evaluation.py, evaluation_series.py | Create, retrieve, list, and chart evaluation runs |
| schemas/ | Pydantic request and response models |
| services/anomaly_pipeline/ | Preprocessing, splitting, training, registration, inference, and orchestration |
| services/model_retraining/ | Retraining workflow |
| services/model_evaluation/ | Precision, recall, F1, and classification report calculation |
| services/anomaly_storage/ | PostgreSQL connection, anomaly persistence, and optional Elasticsearch migration |
| services/evaluation_storage/ | PostgreSQL persistence and retrieval for evaluation metrics |
| services/metrics.py | Prometheus metric definitions and updates |
| errors.py | Domain exceptions mapped to HTTP errors |

## Processing flow
1. Validate the uploaded file and source type.
2. Normalize log lines, including timestamps and variable values such as UUIDs, IP addresses, and numbers.
3. Split processed records and convert text to TF-IDF features.
4. Score records with Isolation Forest and identify anomalous lines.
5. Register the model in MLflow.
6. Persist detected anomalies in PostgreSQL and update Prometheus counters.

The single-event endpoint scores one structured event with the latest registered model. A model must already be registered for this operation.

## API reference
Standalone port documented by the backend README: 8001. FastAPI docs: /docs; OpenAPI: /openapi.json.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/anomalies/detect?source_type=k8s | Upload a .txt file and detect anomalies. Supported source types: k8s, docker, jenkins. |
| POST | /api/v1/anomalies/ingest | Score one structured event. JSON body follows schemas/anomaly.py (LogEvent). |
| GET | /api/v1/anomalies/metrics | Prometheus exposition endpoint; hidden from the interactive OpenAPI schema. |
| POST | /api/v1/models/retrain | Train and register a new model from a .txt file. |
| POST | /api/v1/model-evaluations | Evaluate supplied model_name, model_version, y_true, and y_pred arrays. Labels: 0 normal, 1 anomaly. |
| GET | /api/v1/model-evaluations | List runs; supports page, per_page, model_name, and model_version. |
| GET | /api/v1/model-evaluations/{id} | Retrieve one evaluation run. |
| GET | /api/v1/model-evaluations/series?limit=500 | Retrieve precision, recall, and F1 series for charting. |

Detection and retraining accept UTF-8 .txt files up to 10 MB. At least four non-empty log lines are required. Evaluation arrays must be non-empty, equal length, and contain binary integer labels. See the Pydantic schemas for exact JSON fields.

## Configuration
The service loads the backend-level .env. Configure these values in the process environment or .env:

| Variable | Purpose | Notes |
| --- | --- | --- |
| POSTGRES_HOST | Database host | Use the Compose service hostname in containers |
| POSTGRES_PORT | Database port | Common default: 5432 |
| POSTGRES_DB | Database name | Must exist |
| POSTGRES_USER | Database user | Needs table permissions |
| POSTGRES_PASSWORD | Database password | Keep secret |
| DATABASE_URL | Optional complete database URL | Follow the storage connection implementation |
| MLFLOW_TRACKING_URI | Optional MLflow tracking/registry URI | If omitted, the main README documents a local SQLite-backed registry |

Use the actual values in the repository .env.example and deployment configuration. Never commit credentials.

## Run
From ai-anomalies-backend/:
    python -m pip install -r anomaly_detection/requirements.txt
    python -m uvicorn anomaly_detection.main:app --reload --port 8001

Start PostgreSQL first. Containerized startup from the repository root:
    docker compose up --build anomaly-detection

Interactive API docs: http://127.0.0.1:8001/docs

## Persistence and integrations
- detected_anomalies stores event time, source type, log details, and anomaly score.
- model_evaluation_metrics stores model name/version, sample count, precision, recall, F1, classification report, and SHA-256 fingerprint of submitted labels.
- MLflow stores model artifacts and versions; the PostgreSQL anomaly table does not establish a model-version foreign key.
- Prometheus scrapes the metrics endpoint.
- Anomaly-to-Elasticsearch migration utilities exist, but the normal anomaly write path is PostgreSQL.

## Operational notes
Detection depends on PostgreSQL and MLflow. Single-event ingestion also needs a registered model. Restrict upload and retraining endpoints because log files may contain sensitive operational data. Configure database backup and retention policies at infrastructure level.