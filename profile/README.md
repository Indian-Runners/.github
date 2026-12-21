# NYX

**A self-hosted data platform for organizations that collect data in the field.**

NYX bundles the whole chain — data capture, ingestion, storage, analytics and paper
reporting — into one Docker Compose stack you run on-premise or in your own cloud account.
The infrastructure (message broker, databases, reverse proxy, pipelines) is already wired
together, so you work on functionality instead of plumbing.

[![Elasticsearch](https://img.shields.io/badge/elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)](https://www.elastic.co/)
[![PostgreSQL](https://img.shields.io/badge/postgresql-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker Compose](https://img.shields.io/badge/docker%20compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Vue.js](https://img.shields.io/badge/vue.js-42b883?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)

![NYX overview](https://raw.githubusercontent.com/Indian-Runners/nyx/master/medias/overview.gif)

## What NYX does

- **Normalize incoming data.** Apache Camel workers clean, reshape and load data
  automatically, so what lands in the database is ready to query.
- **Answer questions without building infrastructure.** Kibana, Grafana, Jupyter notebooks
  and Vega visualizations all read the same data.
- **Ship paper reports on a schedule.** Jasper-based runners generate PDF/XLS reports on a
  timer and store them for download.
- **Know when something breaks.** Container monitoring, metrics and centralized logs keep
  watch over the platform.
- **Everything talks through a broker.** ActiveMQ carries ingestion, report and status
  messages between components, so pieces can be replaced independently.

## Analytics, on the data you already have

![Jupyter notebooks querying the NYX data](https://raw.githubusercontent.com/Indian-Runners/nyx/master/medias/overview-apps.gif)

Kibana and Grafana dashboards, Jupyter notebooks and Vega specs are all first-class clients
of the same Elasticsearch and PostgreSQL stores — no extract, no second copy of the data.

## What NYX connects to

| Family | What it ships |
| --- | --- |
| **Integrations** | REST API · ActiveMQ (OpenWire, STOMP, MQTT) · Apache Camel routes · Node-RED · Python lambda workers · file and spreadsheet upload · WebSocket push |
| **Databases** | Elasticsearch 9 (documents and the platform's own metadata) · PostgreSQL 18 · Microsoft SQL Server · Redis (sessions) · generated reports and logs on disk |
| **Dashboards and reports** | Kibana · Grafana · Vega / Vega-Lite · JupyterLab · JasperReports · Python and notebook report builders · CSV / XLSX / DOCX / PDF exports · scheduler with mail delivery |
| **Sign-in** | Password with optional SMS second factor · Active Directory / LDAP · GitHub · Microsoft Entra ID · Google · administrator impersonation |

Each of them is wired in the stack today, with the routes, queues and environment variables it needs:
[NYX in one page](https://github.com/Indian-Runners/nyx/blob/master/docs/product.md) — with
screenshots of a production instance.

![A Grafana dashboard embedded as a console screen](https://raw.githubusercontent.com/Indian-Runners/nyx/master/docs/images/product/grafana-monitoring.jpg)

## Components hosted here

| Repository | Role | Stack |
| --- | --- | --- |
| [nyx](https://github.com/Indian-Runners/nyx) | The platform itself: Docker Compose stack, OpenResty routing, service configuration, backup scripts | Compose, OpenResty |
| [nyx_rest](https://github.com/Indian-Runners/nyx_rest) | REST API behind the console and the integrations, Swagger UI at `/api/doc/` | Python, gunicorn |
| [nyx_ui](https://github.com/Indian-Runners/nyx_ui) | Web interface, served by OpenResty at `/` — screens, panels, query builder | Vue 3, Element Plus |
| [nyx_containers](https://github.com/Indian-Runners/nyx_containers) | Container definitions used to ship, clean and process data: JupyterLab, Lambda workers, report runner | Python, Docker |
| [nyx_ws_server](https://github.com/Indian-Runners/nyx_ws_server) | WebSocket server bridged to ActiveMQ, pushes live module status to the UI | Node.js |
| [nyx_logs](https://github.com/Indian-Runners/nyx_logs) | Log and file browser of the console: directory listing, filtering, in-place file reading | Vue 3, TypeScript, Vite |
| [nyx_jasper_creator](https://github.com/Indian-Runners/nyx_jasper_creator) | Scheduled PDF/XLS report generation driven by ActiveMQ messages, with a REST API for template upload | Java, JasperReports |
| [nyx_ansible](https://github.com/Indian-Runners/nyx_ansible) | Automated installer and lifecycle manager for a NYX instance: host preparation, Docker Compose rendering, secrets, application seeding and verification | Ansible |

The platform is not a monorepo: each component is released, tested and versioned on its own, and
the stack pins the image tags. That is what lets one worker be replaced without rebuilding the
whole platform.

## Getting started

```shell
git clone https://github.com/Indian-Runners/nyx.git
cd nyx/nyx/docker-compose
cp .env.example .env          # set PG_PASSWORD and AMQC_PASSWORD
docker compose up -d
```

Full prerequisites and the host directories are documented in the
[main README](https://github.com/Indian-Runners/nyx#getting-started). The TLS pair is generated on
the first start — the package ships no certificate.

To provision a fresh Ubuntu host and seed the platform automatically, use
[nyx_ansible](https://github.com/Indian-Runners/nyx_ansible): one playbook installs Docker,
renders the Compose stack, manages secrets, seeds the applications and verifies the result. Its
README includes a copy-paste step-by-step AWS deployment guide.

## Documentation

| Start here | What it answers |
| --- | --- |
| [NYX in one page](https://github.com/Indian-Runners/nyx/blob/master/docs/product.md) | integrations, databases, dashboards and reports, sign-in — with screenshots of a production instance |
| [Architecture](https://github.com/Indian-Runners/nyx/blob/master/docs/architecture.md) | services, ports, routes, volumes, and the request flows |
| [REST API](https://github.com/Indian-Runners/nyx/blob/master/docs/api.md) | endpoints, tokens, exports, error codes |
| [Operations](https://github.com/Indian-Runners/nyx/blob/master/docs/operations.md) | health checks, upgrades, backups, how a release is tagged |
| [What an instance adds](https://github.com/Indian-Runners/nyx/blob/master/docs/instance.md) | the services a real deployment runs on top of this template |
| [Documentation index](https://github.com/Indian-Runners/nyx/blob/master/docs/README.md) | every page, and which one to read when |
| [Ansible deployment](https://github.com/Indian-Runners/nyx_ansible/blob/main/docs/aws-deployment.md) | step-by-step commands to install a NYX instance on AWS with Ansible |

## Releases

The stack is tagged on what it deploys: each release names the pinned image versions, the behaviour
changes an operator has to know, and what did *not* move. NYX runs in production — the
[release list](https://github.com/Indian-Runners/nyx/releases) is the deployment history, the only
one that exists.

## Licence

BSD 2-Clause. Self-host it, modify it, ship it inside your organization; the licence asks for the
copyright notice and carries no warranty.

## Contributing and reporting

[CONTRIBUTING](https://github.com/Indian-Runners/.github/blob/main/CONTRIBUTING.md) has the review
rule — a pull request, one approval, no force-push — and the commit convention the image
workflows actually read. Security problems go through a **private advisory**, never a public
issue: see [SECURITY](https://github.com/Indian-Runners/.github/blob/main/SECURITY.md).
