# Set up full observability

This guide connects CinemataCMS to an operator-managed observability platform.
The result covers application metrics, host metrics, centralized logs,
searchable traces, dashboards, and alerts.

Use the [self-hosted observability tutorial](Self-hosted-Observability) if you
only need the single-server Prometheus and Grafana setup.

## Choose the platform

CinemataCMS does not require a specific storage vendor. Your platform must
provide these components:

- a Prometheus-compatible metrics store
- an OTLP HTTP trace receiver
- a centralized log store
- Grafana or another query and dashboard interface
- a host metrics agent
- an alert evaluator and notification router

A complete single-host deployment can use VictoriaMetrics, VictoriaLogs,
VictoriaTraces, the OpenTelemetry Collector, Grafana, node exporter, vmalert,
and Alertmanager. You can replace any component if the replacement supports
the same input and query protocols.

Keep storage APIs, exporters, and OTLP receivers on loopback when every
component runs on one server. For a multi-server deployment, require TLS and
authentication between every host.

## Check the server

Record the current revision and available capacity before you add storage:

```bash
cd /home/cinemata/cinematacms
git status --short
git rev-parse HEAD
df -h /
free -h
sudo du -sh /var/lib /var/log /home/cinemata
```

Reserve at least 20 percent of the filesystem after the estimated telemetry
data is stored. Measure ingestion for several days before you set long
retention periods.

## Configure CinemataCMS

Apply the managed observability mode. Replace the example values with the
hostname and proxy mode used by your installation:

```bash
sudo ./deploy/apply-release-config.sh \
  --domain video.example.org \
  --proxy none \
  --observability managed \
  --no-restart
sudo ./restart_script.sh --no-pull
```

The managed mode enables application traces and expects an OTLP HTTP receiver
at `http://127.0.0.1:4318/v1/traces`. It does not install a second Prometheus
server or OpenTelemetry Collector.

Confirm that the application and its protected metrics endpoint work:

```bash
sudo systemctl is-active mediacms nginx
curl --fail --silent --show-error https://video.example.org/ >/dev/null
curl --fail --silent --show-error http://127.0.0.1/metrics >/dev/null
```

The public `/metrics` URL must remain blocked. Only the local collector or
metrics service needs access.

## Collect application metrics

Configure your metrics agent to scrape `http://127.0.0.1/metrics` every 15
seconds. Set the job name to `cinematacms`.

The metrics store must retain metric names and labels without rewriting them.
The [application observability contract](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/observability-contract.md)
defines the supported metrics, bounded labels, and privacy rules.

Verify the scrape with this PromQL query:

```promql
up{job="cinematacms"}
```

The query must return `1`.

## Collect host and service metrics

Install collectors for the services that your installation runs:

- node exporter for CPU, load, memory, paging, filesystem, disk I/O, network,
  uptime, and process counts
- PostgreSQL exporter for connections, locks, transactions, and database size
- Redis exporter for memory, clients, evictions, and command failures
- Nginx exporter for connections and request handling
- a Celery exporter for queue depth and worker health

Bind exporter listeners to loopback. Scrape them through the same metrics agent
that collects the CinemataCMS application metrics.

## Collect logs

Send these sources to the centralized log store:

- the CinemataCMS structured application log
- `mediacms.service`
- every Celery worker and Celery beat service
- Nginx access and error logs
- PostgreSQL and Redis service journals
- every observability service journal

Attach only bounded labels such as `service`, `unit`, `severity`, `operation`,
`outcome`, and `reason_code`. Keep high-cardinality values in the log body.

Before export, remove authorization headers, cookies, tokens, passwords,
credentialed connection strings, email addresses, and raw user identifiers.
Limit the stored message size to prevent stack traces or request bodies from
consuming unbounded storage.

## Collect traces

Configure the OpenTelemetry Collector to receive OTLP HTTP on
`127.0.0.1:4318`. Export the traces to your trace store.

Retain error traces and incident operations at a higher rate than routine
successful requests. A practical starting policy retains all error traces and
10 percent of ordinary successful traces. Adjust the rate from measured volume
and investigation needs.

Preserve `trace_id` in both the trace store and structured logs. Grafana can
then link a log entry to its trace waterfall.

## Provision dashboards

Create separate dashboards for these tasks:

- application traffic, error ratio, latency, queues, and scheduled jobs
- server CPU, memory, filesystem, disk I/O, network, and uptime
- per-service running logs
- trace search and span waterfalls
- incident search across time, service, operation, outcome, reason code,
  route, HTTP status, task ID, and trace ID

Do not combine every signal into one dashboard. During an incident, operators
need a short overview first and focused views for the next question.

## Configure alerts

Start with alerts for conditions that require action:

- the application metrics target is down
- the HTTP 5xx ratio or p95 latency exceeds its agreed threshold
- a Celery queue grows without recovery
- Celery beat stops reporting freshness
- PostgreSQL, Redis, or Nginx becomes unavailable
- disk space, memory, or load reaches a sustained unsafe level
- an observability backend stops accepting data

Every alert needs an owner, a notification route, a recovery condition, and a
short response procedure. Test the notification path before you depend on it.

## Secure access

Publish only the Grafana HTTPS endpoint. Keep anonymous access and public
account registration disabled. Give Grafana accounts only to authorized
operators.

Do not expose metrics stores, log stores, trace stores, exporters,
Alertmanager, or OTLP receivers to the public internet. If a backend must
accept traffic from another host, restrict the source network and require TLS
with authentication.

## Verify the full path

Complete these checks before you depend on the platform during an incident:

1. Generate a request to the CinemataCMS site.
2. Confirm that the request counter and latency histogram change.
3. Confirm that the application log appears under the correct service.
4. Open a recent trace and inspect its spans.
5. Follow a trace ID from a log entry to the trace view.
6. Confirm that CPU, memory, filesystem, disk I/O, and network panels contain
   recent samples.
7. Stop a test target and confirm that the alert reaches the test receiver.
8. Restore the target and confirm that the alert resolves.
9. Search the stores for passwords, tokens, email addresses, and authorization
   headers. The search must return no telemetry payloads containing those
   values.

Record the deployed revision, component versions, retention periods, disk
usage, service status, dashboard checks, and alert test result. Do not record
credentials or personal data.

## Plan retention and recovery

Set retention from measured daily ingestion and available disk space. Alert on
projected exhaustion before the filesystem reaches 80 percent.

Back up dashboard definitions, alert rules, data source provisioning, and
service configuration. Treat telemetry data as disposable only after your
incident and compliance requirements allow its loss.

To roll back a failed deployment, stop the new collectors and backends, restore
the previous configuration, and restart the earlier telemetry path. Keep the
new data directories until you finish the failure review.
