# Add observability

**Required task** · [Assignment](../../README.md) · [Starter guide](../../docs/local-development.md)

## Goal

Dev and DevOps must see at a glance whether the system is healthy and where resources go, without reading container logs.

## Deliverables

| What | Where |
|---|---|
| Metrics and dashboard services | Your Compose setup |
| Their configuration and dashboard definition | Files in the repository (your choice of directory) |
| Proof that it works | EVIDENCE.md, section "Observability" |

## Requirements

1. The tools are your choice. Use established monitoring tools, not a custom metrics collector.
2. One documented command must start the monitoring together with the application. Monitoring may be off in the default startup (for example behind a Compose profile).
3. You must collect these three groups of metrics:

   | # | Group | Must show |
   |---|---|---|
   | M1 | API | Up/down, and response time of `GET /openapi.json` |
   | M2 | Containers | CPU and memory per container |
   | M3 | Dependencies | Up/down for PostgreSQL, MongoDB and Redis (a TCP probe is enough) |

4. Prefer collecting from outside the application, through probes, exporters and container metrics. If you change application code (Python files) to expose metrics, explain why in ARCHITECTURE_AND_DECISIONS.md.
5. A dashboard with at least three panels, one per group M1–M3, must be defined in a file in the repository. It must appear automatically on startup, with no clicking.
6. Every monitoring image must be pinned to a version. No `latest` tags.

## Done when

- [ ] One command starts the application plus monitoring from a fresh clone.
- [ ] Every metrics source reports as healthy (for example, on a scrape-targets page).
- [ ] The dashboard opens with M1–M3 panels showing data, without any manual setup.
- [ ] No monitoring image in the Compose files uses `latest` or an untagged name.

## Evidence to include in EVIDENCE.md

- The start command.
- The list of metrics sources and their health.
- A screenshot of the dashboard, or its URL plus an API listing that shows it loaded.

## Not required

- Celery queue or worker metrics.
- Sending notifications (email, chat, paging), logs, tracing, or long-term metric storage.
- Alert rules or alerting services.

## Hints (not graded)

- The API deliberately has no metrics endpoint. See what you can measure from outside first.
