# Logstash Configuration Service

## Purpose
Authenticated administrative API for reading and updating supported Logstash pipeline settings. It renders a Logstash configuration file, persists settings in a shared directory, checks Logstash reload statistics, and restores the previous configuration if a reload fails or is not confirmed.

The generated pipeline currently supports a file input and Elasticsearch output. Logstash writes to Elasticsearch; this service does not directly stream logs into the anomaly detector.

## Technology stack
| Technology | Responsibility |
| --- | --- |
| Python | Configuration orchestration |
| FastAPI and Uvicorn | Administrative REST API |
| Pydantic | Validation of supported settings |
| HTTPX | Calls Logstash Node Stats API to check reload status |
| Logstash | Executes generated pipeline |
| Elasticsearch | Destination for processed log events |

Dependencies are in requirements.txt.

## Files and responsibilities
| Path | Responsibility |
| --- | --- |
| main.py | FastAPI app, CORS configuration, and router registration |
| requirements.txt and Dockerfile | Dependencies and container image |
| security.py | Bearer-token authentication using constant-time token comparison |
| apis/configuration.py | Protected GET and PUT endpoints |
| schemas/configuration.py | Request and response validation |
| services/configuration/default_configuration.py | Default settings and pipeline rendering |
| services/configuration/configuration_files.py | Reads/writes settings and pipeline files using atomic replacement |
| services/configuration/get_configuration.py | Builds configuration response |
| services/configuration/apply_configuration.py | Applies settings, waits for reload, and rolls back on failure |
| services/configuration/logstash_reload_status.py | Reads reload success/failure counters |
| errors.py | Configuration service exceptions |

## API reference
Documented Compose port: 8002. Both endpoints require an HTTP Bearer token matching LOGSTASH_CONFIG_TOKEN.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/v1/logstash/config | Read current settings and generated pipeline text |
| PUT | /api/v1/logstash/config | Validate and apply settings, then confirm Logstash reload |

Example:
    curl -H "Authorization: Bearer $LOGSTASH_CONFIG_TOKEN" http://localhost:8002/api/v1/logstash/config

Update request body:
    {"settings":{"input_path":"/var/log/containers/*.log","start_position":"beginning","elasticsearch_index":"logs"}}

Send {"settings": null} to request default settings. A missing or invalid token returns HTTP 401. If LOGSTASH_CONFIG_TOKEN is unset, the API returns HTTP 503 rather than allowing unauthenticated access.

## Configuration
| Variable | Purpose | Default / notes |
| --- | --- | --- |
| LOGSTASH_CONFIG_TOKEN | Required admin bearer token | No default; configure a strong secret |
| LOGSTASH_CONFIG_DIRECTORY | Shared directory containing generated settings and pipeline | /pipeline |
| LOGSTASH_API_URL | Logstash Node Stats API base URL | http://logstash:9600 |

The settings model controls the input file path, start position (beginning or end), and Elasticsearch index name. The generated output currently targets http://elasticsearch:9200. Ensure the input path is mounted and readable by Logstash, and that the management container shares the pipeline directory with Logstash.

## Apply and rollback behavior
1. Validate submitted settings against the Pydantic schema.
2. Render the supported pipeline configuration.
3. Save user-settings.json and logstash.conf with atomic file replacement.
4. Poll Logstash reload statistics for up to 12 seconds.
5. Return success when the reload success counter increases. On failure or timeout, restore the previous settings and return an error.

## Run and operate
Containerized startup documented by the project README:
    docker compose up -d --build logstash-management elasticsearch-logs

API docs: http://localhost:8002/docs. Keep the token in a secret store or local .env excluded from version control. Restrict this API to administrators because it changes the log ingestion pipeline.