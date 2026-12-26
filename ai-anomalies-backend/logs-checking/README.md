# Runtime Logs and Resource Inspection

## Purpose
Read-only runtime inspection component for Docker containers and Kubernetes pods. It lists resources and retrieves recent logs by invoking the local Docker CLI or kubectl from the backend process.

This is an operational inspection adapter, not a log collector or anomaly detector. These endpoints do not automatically submit retrieved logs to the anomaly-detection pipeline.

## Technology stack
| Technology | Responsibility |
| --- | --- |
| Python | Command orchestration and response mapping |
| FastAPI | HTTP endpoints |
| Pydantic | Container and pod response models |
| Docker CLI | Container listing and log retrieval |
| kubectl | Kubernetes pod listing and log retrieval |
| subprocess | Executes commands with argument arrays, timeouts, and no shell |

There is no dedicated requirements.txt in this folder; it uses the FastAPI/Pydantic dependencies supplied by the backend environment.

## Files and responsibilities
| Path | Responsibility |
| --- | --- |
| main.py | Creates the runtime inspection FastAPI app and includes its router |
| apis/containers.py | List Docker containers |
| apis/container_logs.py | Retrieve container logs |
| apis/pods.py | List Kubernetes pods |
| apis/pod_logs.py | Retrieve pod logs |
| schemas/container_info.py | Container response model |
| schemas/pod_info.py | Pod response model |
| services/command.py | Locates and executes CLI, enforces timeout, captures output, maps command failures |
| services/list_containers.py | Docker container listing |
| services/get_container_logs.py | Docker log retrieval |
| services/list_pods.py | Kubernetes pod listing |
| services/get_pod_logs.py | Kubernetes log retrieval |
| errors.py | Runtime command exception and status code |

## API reference
All endpoints use the /api/v1/runtime prefix. The backend README documents these routes as part of the backend API. Use the actual host and port configured by the deployment that mounts this router; do not infer a separate port from this folder alone.

| Method | Endpoint | Parameters | Purpose |
| --- | --- | --- | --- |
| GET | /api/v1/runtime/containers | None | List running and stopped Docker containers, including running status |
| GET | /api/v1/runtime/containers/{container_id}/logs | tail (1–10,000, default 200) | Return recent container logs as plain text |
| GET | /api/v1/runtime/pods | Optional namespace | List pods in one namespace or across namespaces |
| GET | /api/v1/runtime/pods/{pod_name}/logs | Required namespace; optional container; tail (1–10,000, default 200) | Return recent pod/container logs as plain text |

Example paths:
- GET /api/v1/runtime/containers
- GET /api/v1/runtime/containers/CONTAINER_ID/logs?tail=200
- GET /api/v1/runtime/pods?namespace=default
- GET /api/v1/runtime/pods/POD_NAME/logs?namespace=default&tail=200

## Configuration and prerequisites
No component-specific environment variables are defined here. The runtime depends on the backend process environment:
- Docker CLI must be on PATH and have permission to access the Docker daemon/socket.
- kubectl must be on PATH and have a valid kubeconfig/current context.
- The command runner uses a 30-second timeout by default, does not invoke a shell, and limits returned error text.
- The API constrains tail to 1–10,000 lines.

## Security
Treat these endpoints as privileged operational functionality. Docker socket access and Kubernetes credentials can grant broad infrastructure visibility or control. Restrict the API to trusted operators, apply authentication/authorization at the backend or gateway, avoid public exposure, and review returned logs for secrets or personal data. Avoid treating the no-shell command execution as a substitute for endpoint authorization.