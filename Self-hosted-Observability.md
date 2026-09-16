# Set up observability

This guide covers the starter and full self-hosted observability setups for a
CinemataCMS installation.

The starter setup installs Prometheus, an OpenTelemetry Collector, and Grafana
on one server. The full setup adds centralized logs, searchable traces, host
metrics, dashboards, and alerts.

## Choose your setup

| If you want | Choose | Who installs it |
| --- | --- | --- |
| A dashboard for uptime, traffic, errors, and background jobs | Starter setup | A server administrator |
| Logs, traces, server health, and incident alerts | Full reference stack | A DevOps engineer or experienced server administrator |
| Someone else to manage the servers and monitoring | A managed monitoring provider | The provider or a contracted administrator |

## If you own the site

You do not need to run the commands on this page to use Grafana. Choose the
outcome you need from the table, then send this page to the person who manages
your Linux server.

Ask that person to give you the Grafana address and an account after setup. You
can then use the dashboard to check whether the site is available, whether
visitors receive errors, and whether background work is delayed.

Choose the starter setup when you need basic visibility for one server. Choose
the full reference stack when your team needs to investigate incidents through
logs and traces, receive alerts, or monitor more than one server.

## Technical installation guide

Read the remaining sections only if you administer the server or work with the
person who does.

After installation, use the [Grafana operations manual](Grafana-Operations-Manual)
to investigate production alerts, user reports, media failures, background
tasks, and server resource problems.

## Recommended reference stack

For a complete self-hosted deployment, CinemataCMS recommends this reference
stack:

- [Grafana](https://grafana.com/docs/grafana/latest/) for dashboards,
  data-source access, and incident investigation
- [VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/) for
  Prometheus-compatible metrics storage and queries
- [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) for
  centralized logs
- [VictoriaTraces](https://docs.victoriametrics.com/victoriatraces/) for trace
  storage and search
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) for
  metrics, logs, and traces ingestion
- node exporter plus PostgreSQL, Redis, Nginx, and Celery exporters for host
  and service metrics
- vmalert and Alertmanager for alert evaluation and notification routing

The application remains backend-neutral. You can replace a component when the
replacement accepts the same input and provides the same query capability.
VictoriaTraces is currently a preview product. Review its current support level
before you make it your production trace store.

The starter setup stores metrics on the application server. The Collector
writes trace summaries to the systemd journal. Use an external OTLP backend if
you need searchable traces or centralized logs.

![CinemataCMS overview dashboard](images/self-hosted-observability-dashboard.png)

## Install the starter setup

### Before you start

Complete the standard Ubuntu 22.04 installation first. You also need root
access, an HTTPS hostname for Grafana, and at least 2 GB of free disk space.
Point the Grafana hostname to the server before you begin.

Run each command from the CinemataCMS checkout.

### Install application telemetry

```bash
sudo ./deploy/apply-release-config.sh --observability local
sudo systemctl is-active cinematacms-prometheus cinematacms-otelcol
curl --fail http://127.0.0.1:9090/-/healthy
```

Both services must report `active`. Prometheus listens on `127.0.0.1:9090`.
The Collector accepts OTLP HTTP traces on `127.0.0.1:4318`.

### Create the Grafana password

```bash
sudo install -d -m 0750 /etc/cinematacms
openssl rand -base64 32 | sudo tee \
  /etc/cinematacms/grafana-admin-password >/dev/null
sudo chmod 0600 /etc/cinematacms/grafana-admin-password
```

Store the password in your password manager. The installer does not print it.

### Install Grafana

Replace the example hostname with your Grafana hostname:

```bash
sudo ./deploy/install-local-grafana.sh \
  --public-url https://grafana.video.example.org
```

The installer pins Grafana, disables anonymous access and public sign-up,
binds Grafana to `127.0.0.1:3000`, and provisions the starter dashboard.

### Publish Grafana through nginx

Obtain the certificate before you enable the public Grafana site. Stop any
other service that uses port 80 during the standalone challenge:

```bash
sudo certbot certonly --standalone \
  --domains your-grafana-hostname.example.org
```

Copy the example and replace its hostname:

```bash
sudo cp deploy/grafana/nginx.conf.example \
  /etc/nginx/sites-available/zz-cinematacms-grafana
sudo sed -i 's/grafana.video.example.org/your-grafana-hostname.example.org/g' \
  /etc/nginx/sites-available/zz-cinematacms-grafana
sudo ln -s /etc/nginx/sites-available/zz-cinematacms-grafana \
  /etc/nginx/sites-enabled/zz-cinematacms-grafana
sudo nginx -t
sudo systemctl reload nginx
```

The example redirects HTTP to HTTPS and reads the certificate from
`/etc/letsencrypt/live/grafana.video.example.org/`. Replace the hostname in the
certificate paths when you edit the server name. Do not publish ports `3000`,
`4318`, or `9090` directly.

Keep the `zz-` prefix. Nginx loads enabled sites by filename, and the prefix
prevents the Grafana site from replacing the application site as the default
server for Prometheus's loopback scrape.

### Open the dashboard

Open the Grafana hostname and sign in as `admin`. Retrieve the initial password
from the root-only file:

```bash
sudo cat /etc/cinematacms/grafana-admin-password
```

Open **Dashboards**, **CinemataCMS**, then **CinemataCMS overview**. Generate
application traffic if the request panels are empty.

### Verify the installation

```bash
sudo systemctl is-active \
  cinematacms-prometheus cinematacms-otelcol grafana-server
curl --fail http://127.0.0.1:9090/-/healthy
curl --fail http://127.0.0.1:3000/api/health
sudo ss -lntp | grep -E ':(3000|4318|9090)\b'
```

All services must report `active`. Each listener must use `127.0.0.1`.

## Starter setup limits

This setup suits a small single-server installation. It does not provide
centralized logs, durable trace search, alert routing, or high availability.
The [application observability contract](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/observability-contract.md)
documents the metrics, trace attributes, privacy rules, and OTLP integration
points available to the full setup.

## Build the full reference stack

Use this setup when you need centralized telemetry and incident response beyond
one host. Keep storage APIs, exporters, and OTLP receivers on loopback when the
components share a server. For a multi-server deployment, require TLS and
authentication between every host.

### Check the server

Record the current revision and capacity before you add telemetry storage:

```bash
cd /home/cinemata/cinematacms
git status --short
git rev-parse HEAD
df -h /
free -h
sudo du -sh /var/lib /var/log /home/cinemata
```

Reserve at least 20 percent of the filesystem after the estimated telemetry
data is stored. Measure ingestion for several days before you set retention.

### Configure CinemataCMS

Apply managed observability mode. Replace the example values with the hostname
and proxy mode used by your installation:

```bash
sudo ./deploy/apply-release-config.sh \
  --domain video.example.org \
  --proxy none \
  --observability managed \
  --no-restart
sudo ./restart_script.sh --no-pull
```

Managed mode enables application traces and expects an OTLP HTTP receiver at
`http://127.0.0.1:4318/v1/traces`. It does not install a second Prometheus
server or OpenTelemetry Collector.

### Run the full installer

The bundled installer configures the stores, Collector, exporters, Grafana data
sources and dashboards, alert rules, and loopback-only listeners. Do not
install a second Prometheus or Collector alongside it.

First create the root-only configuration file:

```bash
sudo install -m 0600 deploy/observability/observability.env.example \
  /etc/cinematacms-observability.env
sudoedit /etc/cinematacms-observability.env
```

Set these values before continuing:

| Value | Purpose |
| --- | --- |
| `GRAFANA_API_TOKEN` | A Viewer service-account token used for installer read-back checks. |
| `INCIDENT_REFERENCE_LOOKUP_TOKEN` | The existing CinemataCMS observability reference token. Keep it secret. |
| `POSTGRES_DSN` and `POSTGRES_MONITOR_PASSWORD` | A dedicated PostgreSQL monitoring account. |
| `EXTERNAL_HEALTH_URL` | Your public HTTPS site address. |
| `SMTP_*` | Your alert destination, or leave the safe disabled defaults while testing. |

Run the installer, then run its read-only check:

```bash
sudo deploy/observability/install.sh \
  --env /etc/cinematacms-observability.env
sudo deploy/observability/install.sh \
  --env /etc/cinematacms-observability.env \
  --verify-only
```

The installer validates downloads and configuration, then checks metrics, logs,
traces, alert routing, dashboards, Grafana authentication, and listener scope.
It keeps storage APIs, exporters, Alertmanager, and OTLP on loopback. Publish
only Grafana through HTTPS.

Confirm that the application and protected metrics endpoint work:

```bash
sudo systemctl is-active mediacms nginx
curl --fail --silent --show-error https://video.example.org/ >/dev/null
curl --fail --silent --show-error http://127.0.0.1/metrics >/dev/null
```

The public `/metrics` URL must remain blocked. Only the local collector or
metrics service needs access.

### Collect metrics

The bundled installer configures the metrics collection described in this and
the next sections. Read them to understand the architecture; do not configure
an additional collector when you use the installer.

Configure the OpenTelemetry Collector or a Prometheus-compatible scrape agent
to collect `http://127.0.0.1/metrics` every 15 seconds. Set the job name to
`cinematacms` and store the samples in VictoriaMetrics.

The metrics store must retain names and labels without rewriting them. The
[application observability contract](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/observability-contract.md)
defines the supported metrics, bounded labels, and privacy rules.

Verify the scrape with this PromQL query:

```promql
up{job="cinematacms"}
```

The query must return `1`.

Install exporters for the services that your installation runs:

- node exporter for CPU, load, memory, paging, filesystem, disk I/O, network,
  uptime, and process counts
- PostgreSQL exporter for connections, locks, transactions, and database size
- Redis exporter for memory, clients, evictions, and command failures
- Nginx exporter for connections and request handling
- a Celery exporter for queue depth and worker health

Bind exporter listeners to loopback. Use the same collection path that gathers
the CinemataCMS application metrics.

### Collect logs

Send these sources to VictoriaLogs through the OpenTelemetry Collector:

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

### Collect traces

Configure the OpenTelemetry Collector to receive OTLP HTTP on
`127.0.0.1:4318`. Export traces to VictoriaTraces or another trace backend that
accepts OTLP.

Start by retaining every error trace and 10 percent of routine successful
traces. Adjust the rate from measured volume and investigation needs.

Preserve `trace_id` in both the trace store and structured logs. Grafana can
then link a log entry to its trace waterfall.

### Provision dashboards and alerts

Create separate dashboards for these tasks:

- application traffic, error ratio, latency, queues, and scheduled jobs
- server CPU, memory, filesystem, disk I/O, network, and uptime
- per-service running logs
- trace search and span waterfalls
- incident search across time, service, operation, outcome, reason code,
  route, HTTP status, task ID, and trace ID

Do not combine every signal into one dashboard. During an incident, operators
need an overview first and focused views for the next question.

Use vmalert and Alertmanager for conditions that require action:

- the application metrics target is down
- the HTTP 5xx ratio or p95 latency exceeds its agreed threshold
- a Celery queue grows without recovery
- Celery beat stops reporting freshness
- PostgreSQL, Redis, or Nginx becomes unavailable
- disk space, memory, or load reaches a sustained unsafe level
- an observability backend stops accepting data

Every alert needs an owner, a notification route, a recovery condition, and a
short response procedure. Test the notification path before you depend on it.

### Secure access

Publish only the Grafana HTTPS endpoint. Keep anonymous access and public
account registration disabled. Give Grafana accounts only to authorized
operators.

Do not expose VictoriaMetrics, VictoriaLogs, VictoriaTraces, exporters,
Alertmanager, or OTLP receivers to the public internet. If a backend accepts
traffic from another host, restrict the source network and require TLS with
authentication.

### Verify the full path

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

### Plan retention and recovery

Set retention from measured daily ingestion and available disk space. Alert on
projected exhaustion before the filesystem reaches 80 percent.

Back up dashboard definitions, alert rules, data source provisioning, and
service configuration. Treat telemetry data as disposable only after your
incident and compliance requirements allow its loss.

To roll back a failed deployment, stop the new collectors and backends, restore
the previous configuration, and restart the earlier telemetry path. Keep the
new data directories until you finish the failure review.

## Remove the starter Grafana setup

```bash
sudo systemctl disable --now grafana-server
sudo rm -f /etc/systemd/system/grafana-server.service.d/cinematacms.conf
sudo rm -f /etc/grafana/provisioning/datasources/cinematacms.yml
sudo rm -f /etc/grafana/provisioning/dashboards/cinematacms.yml
sudo rm -rf /var/lib/grafana/dashboards/cinematacms
sudo systemctl daemon-reload
```

These commands keep the Grafana package and database. Remove them only if no
other application uses this Grafana instance.

## Tested starter installation

The maintainers tested these steps on an Ubuntu 22.04 single-server
installation. Grafana `13.2.1`, Prometheus, and the Collector ran on loopback.
The provisioned datasource and six-panel dashboard passed API read-back. The
HTTPS origin returned HTTP 200.
