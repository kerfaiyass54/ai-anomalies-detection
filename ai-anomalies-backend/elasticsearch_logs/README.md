# Elasticsearch Logs Service

## Purpose
Read-only FastAPI service that retrieves log documents from Elasticsearch for backend clients and dashboards. It uses Elasticsearch Point in Time (PIT) plus search_after for consistent cursor-based pagination. It does not create, update, or delete log documents.

## Technology stack
| Technology | Responsibility |
| --- | --- |
| Python | Service implementation |
| FastAPI and Uvicorn | REST API and ASGI server |
| Pydantic | Log-entry and page response validation |
| Elasticsearch Python client | PIT lifecycle and search requests |

Dependencies are defined in requirements.txt.

## Files and responsibilities
| Path | Responsibility |
| --- | --- |
| main.py | FastAPI app, CORS policy, and router registration |
| requirements.txt and Dockerfile | Dependencies and container image |
| apis/logs.py | GET /api/v1/logs endpoint and query validation |
| schemas/log_entry.py | Individual log response model |
| schemas/log_search_page.py | Page response with total and next cursor |
| services/elasticsearch_client.py | Cached Elasticsearch client construction |
| services/search_logs.py | Index search, PIT creation/closing, cursor encoding/decoding, and result mapping |
| errors.py | Search exceptions and HTTP status mapping |

## API reference
Documented Compose port: 8003. FastAPI docs: /docs; OpenAPI: /openapi.json.

| Method | Endpoint | Parameters | Purpose |
| --- | --- | --- | --- |
| GET | /api/v1/logs | size (1–1000, default 100); cursor (optional) | Retrieve a page of logs, newest first |

Example first page: GET http://localhost:8003/api/v1/logs?size=100

The response contains total, logs, and next_cursor. Each log includes its Elasticsearch document ID, index, and _source. Pass next_cursor unchanged to the next request. Cursors are opaque and can expire; the service uses a one-minute PIT keep-alive. A malformed or expired cursor returns HTTP 400. The final page closes the PIT and returns a null cursor.

## Configuration
| Variable | Purpose | Default |
| --- | --- | --- |
| ELASTICSEARCH_URL | Elasticsearch HTTP endpoint | http://localhost:9200 |
| ELASTICSEARCH_LOGS_INDEX | Index containing log documents | logs |

In Compose, use the Elasticsearch service hostname and internal port. Match the endpoint and authentication setup to the actual Elasticsearch deployment.

## Run
From ai-anomalies-backend/:
    python -m pip install -r elasticsearch_logs/requirements.txt
    python -m uvicorn elasticsearch_logs.main:app --reload --port 8003

Start Elasticsearch first. A missing index returns an empty page; connection and search failures are mapped to service errors.

## Communication and security
Logstash writes log events to Elasticsearch; this API reads them through the Elasticsearch HTTP API. The current cached client configures a URL but no credentials. If Elasticsearch security is enabled, extend the client to use deployment secrets. CORS currently allows GET from localhost:4200 and 127.0.0.1:4200; update this allowlist for the deployed frontend. Restrict access because logs may contain secrets or personal data.