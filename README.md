# AI Anomalies Detection — Observability Environment

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-9-005571?logo=elasticsearch&logoColor=white)](https://www.elastic.co/elasticsearch)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)](https://grafana.com/)

[![My Skills](https://skillicons.dev/icons?i=angular,ts,elasticsearch,kibana,logstash,prometheus,grafana,docker,postgres,git,github)](https://skillicons.dev)

This repository branch currently provides an **observability and data-infrastructure foundation** for a future AI anomaly-detection platform. It contains an Angular 21 frontend shell and a Docker Compose stack with Elasticsearch, Kibana, Logstash, PostgreSQL, Prometheus, Alertmanager and Grafana.

> **Implementation status:** no anomaly-detection model, feature pipeline, ingestion API, training code or detection backend is present in the current branch. The current Angular route list is empty. The README documents what is actually in the repository and identifies the next implementation steps rather than presenting planned AI features as completed.

---

## 🧱 Current Components

| Component | Responsibility in this branch |
|---|---|
| Angular UI | Angular 21 application scaffold; no feature routes or detection screens implemented yet |
| Elasticsearch | Local single-node search/log data store |
| Kibana | Elasticsearch exploration and operational UI |
| Logstash | Receives Beats events on port 5044 and indexes them into daily `logs-YYYY.MM.dd` indices |
| PostgreSQL | Persistent relational infrastructure reserved for future application data |
| Prometheus | Metrics collection; currently scrapes Prometheus and Alertmanager |
| Alertmanager | Alert routing configuration with a default receiver |
| Grafana | Dashboards with provisioned Prometheus and Elasticsearch data sources |

## 🏗️ Infrastructure Architecture

```mermaid
flowchart TD
  Producers[Future application / system event producers] --> Beats[Beats input :5044]
  Beats --> Logstash[Logstash pipeline]
  Logstash --> ES[(Elasticsearch)]
  Kibana[Kibana] --> ES
  Prometheus[Prometheus] -->|scrape| Prometheus
  Prometheus -->|alert routing| Alertmanager[Alertmanager]
  Grafana[Grafana] --> Prometheus
  Grafana --> ES
  PostgreSQL[(PostgreSQL)] -. future application persistence .- UI[Angular UI shell]
```

The Prometheus configuration currently scrapes only Prometheus and Alertmanager. It does not yet scrape an anomaly-detection API or model-serving process.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 21, TypeScript 5.9, RxJS |
| Search / log analytics | Elasticsearch 9.5.x, Kibana, Logstash |
| Metrics | Prometheus 3.15.x |
| Alerting | Alertmanager 0.34.x |
| Dashboards | Grafana 12.3.x |
| Database | PostgreSQL 18.x |
| Infrastructure | Docker Compose, named volumes, health checks |

Versions are parameterized in `.env.example`. The Elastic components share the same `ELASTIC_VERSION` variable so Elasticsearch, Kibana and Logstash can be upgraded together.

## 📁 Repository Structure

```text
ai-anomalies-detection/
├── .env.example
├── compose.yaml
├── alertmanager/
│   └── alertmanager.yml
├── grafana/
│   └── provisioning/datasources/datasources.yml
├── logstash/
│   └── pipeline/logstash.conf
├── prometheus/
│   └── prometheus.yml
└── ai-anomalies-ui/
    ├── src/app/
    │   ├── app.config.ts
    │   ├── app.routes.ts
    │   └── app.ts
    ├── angular.json
    └── package.json
```

## 🚀 Getting Started

### Prerequisites

- Docker Desktop / Docker Engine with Compose
- Node.js 22 and npm
- Git
- At least several GB of available RAM for the Elastic and observability containers

### 1. Configure environment

Copy the sample file:

```bash
cp .env.example .env
```

On PowerShell:

```powershell
Copy-Item .env.example .env
```

Replace the PostgreSQL and Grafana passwords. The sample values are placeholders. Keep `.env` out of source control.

Important variables include:

- `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
- `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`
- `ELASTIC_VERSION`, `POSTGRES_VERSION`
- `PROMETHEUS_VERSION`, `ALERTMANAGER_VERSION`, `GRAFANA_VERSION`
- Host port overrides for Elasticsearch, Kibana, Logstash, PostgreSQL, Prometheus, Alertmanager and Grafana.
- JVM heap settings and Prometheus retention period.

### 2. Start the observability stack

```bash
docker compose up -d
docker compose ps
```

Check service logs:

```bash
docker compose logs -f elasticsearch logstash prometheus grafana
```

Stop the stack:

```bash
docker compose down
```

Remove persistent data only when intentionally resetting the local environment:

```bash
docker compose down -v
```

### 3. Run the Angular UI

```bash
cd ai-anomalies-ui
npm ci
npm start
```

Angular normally serves at [http://localhost:4200](http://localhost:4200).

Build and test:

```bash
npm run build
npm test
```

## 🌐 Local Service URLs

With the default values from `.env.example`:

| Service | URL |
|---|---|
| Elasticsearch | [http://localhost:9200](http://localhost:9200) |
| Kibana | [http://localhost:5601](http://localhost:5601) |
| Logstash Beats input | `localhost:5044` |
| PostgreSQL | `localhost:5432` |
| Prometheus | [http://localhost:9090](http://localhost:9090) |
| Alertmanager | [http://localhost:9093](http://localhost:9093) |
| Grafana | [http://localhost:3000](http://localhost:3000) |
| Angular UI | [http://localhost:4200](http://localhost:4200) |

Grafana is provisioned with Prometheus and Elasticsearch data sources. The Logstash pipeline currently accepts Beats input and writes daily indices to Elasticsearch.

## 🧭 Planned AI Detection Workflow

The infrastructure can support a future anomaly-detection lifecycle:

1. Define the event schema and ingestion API.
2. Validate and normalize incoming events.
3. Persist raw and processed records with traceable identifiers.
4. Build feature extraction and data-quality checks.
5. Train and evaluate an anomaly-detection model.
6. Version model artifacts and expose a prediction API.
7. Publish detections and confidence/score metadata to Elasticsearch.
8. Add Prometheus metrics, alert rules and Grafana dashboards.
9. Build Angular screens for events, anomalies, investigations and model status.

These are next steps, not implemented capabilities in the current branch.

## 🔐 Security & Operations

- The Compose stack binds exposed ports to loopback by default.
- Elasticsearch security is disabled in this local-development configuration. Do not expose it on a shared or public network.
- Use strong unique passwords in `.env`.
- Restrict Grafana access and disable public sign-up (already configured).
- Configure authenticated ingestion and TLS before accepting production events.
- Apply retention and privacy policies to raw events and anomaly records.
- Add authentication and authorization to the future detection API and Angular UI.

## 🧪 Validation

Useful checks:

```bash
docker compose config
docker compose ps
docker compose logs --tail=100
```

For the Angular app:

```bash
cd ai-anomalies-ui
npm ci
npm run build
npm test
```

The current branch has no model-training or inference tests because the detection implementation is not present yet.

## 🤝 Contributing

1. Keep infrastructure changes in the relevant Compose/configuration files.
2. Version event schemas and document producer/consumer contracts.
3. Add model evaluation and drift checks with any detection implementation.
4. Add alert rules and dashboards alongside new metrics.
5. Update this README as the AI pipeline and UI become functional.

---

**An observability foundation for a future end-to-end anomaly-detection system.**
