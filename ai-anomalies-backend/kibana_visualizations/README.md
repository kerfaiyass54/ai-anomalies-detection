# Kibana Visualizations Service

## Purpose
Read-only FastAPI service that retrieves classic Kibana saved visualization objects from a configured Kibana space through the Saved Objects API. It lists visualizations and retrieves one by ID. It does not create, update, delete, or render charts; rendering remains the responsibility of Kibana or the frontend.

## Technology stack
| Technology | Responsibility |
| --- | --- |
| Python | Service implementation |
| FastAPI and Uvicorn | REST API and ASGI server |
| Pydantic | Visualization response models |
| HTTPX | HTTP communication with Kibana |
| Kibana Saved Objects API | Source of visualization definitions |

Dependencies are in requirements.txt.

## Files and responsibilities
| Path | Responsibility |
| --- | --- |
| main.py | Creates FastAPI app and mounts router |
| requirements.txt and Dockerfile | Dependencies and container image |
| apis/list_visualizations.py | Paginated list/search endpoint |
| apis/get_visualization.py | Single visualization endpoint |
| schemas/visualization.py | Visualization response schema |
| schemas/visualization_page.py | Paginated list schema |
| services/kibana_saved_objects.py | URL construction, authentication, timeout, and Saved Objects HTTP requests |
| services/list_visualizations.py | Maps saved objects to response models |
| services/get_visualization.py | Retrieves and validates one visualization |
| errors.py | Kibana service exceptions |

## API reference
Documented Compose port: 8004. FastAPI docs: /docs; OpenAPI: /openapi.json.

| Method | Endpoint | Parameters | Purpose |
| --- | --- | --- | --- |
| GET | /api/v1/kibana/visualizations | page (minimum 1, default 1), per_page (1–100, default 100), optional search | List visualizations; search filters title |
| GET | /api/v1/kibana/visualizations/{visualization_id} | visualization_id path parameter | Retrieve one visualization |

Examples:
- GET http://localhost:8004/api/v1/kibana/visualizations?page=1&per_page=50
- GET http://localhost:8004/api/v1/kibana/visualizations?search=anomaly
- GET http://localhost:8004/api/v1/kibana/visualizations/VISUALIZATION_ID

## Configuration
| Variable | Purpose | Default |
| --- | --- | --- |
| KIBANA_URL | Kibana base URL | http://kibana:5601 |
| KIBANA_SPACE | Kibana space identifier | default |
| KIBANA_API_KEY | Optional API key, sent as Authorization: ApiKey | Unset |
| KIBANA_USERNAME | Optional basic-auth username | Unset |
| KIBANA_PASSWORD | Optional basic-auth password | Unset |
| KIBANA_REQUEST_TIMEOUT_SECONDS | HTTP timeout | 10 |

An API key is used when configured; otherwise basic authentication is used if a username or password is supplied. Configure credentials as deployment secrets and grant read access to saved objects in the selected space.

## Run
From ai-anomalies-backend/:
    python -m pip install -r kibana_visualizations/requirements.txt
    python -m uvicorn kibana_visualizations.main:app --reload --port 8004

Kibana must be reachable at KIBANA_URL. Compose startup documented by the existing project README:
    docker compose up -d --build kibana kibana-visualizations

## Compatibility notes
The implementation queries saved objects of type visualization through the generic Saved Objects find endpoint. This covers classic saved visualizations; do not assume it lists every Lens visualization. If the project standardizes on Lens, migrate to the appropriate Kibana Visualizations API and update the response schema. The service is read-only and depends on Kibana permissions and API compatibility.