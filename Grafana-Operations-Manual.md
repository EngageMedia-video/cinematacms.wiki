# Troubleshoot production with Grafana

Use this manual after you install the [full observability stack](Self-hosted-Observability#build-the-full-reference-stack). It covers the Grafana dashboards that the installer provisions for metrics, logs, traces, alerts, and server health.

This manual assumes that you have a Grafana account and permission to view production telemetry. You do not need server access for the first investigation.

![Cinemata production overview with active alerts, scrape health, HTTP errors, latency, and queue depth](images/grafana-operations-overview.png)

## Start an incident investigation

1. Open your production Grafana URL and sign in.
2. Set the time range to cover ten minutes before the reported problem through the current time.
3. Open **Dashboards**, then open the **Cinemata** folder.
4. Open **Cinemata Production Observability**.
5. Check **Active alerts** before you inspect individual services.
6. Record the incident start time, the affected action, and any known user, media, task, delivery, or trace reference.

Use the browser timezone when you compare Grafana with a report from the same timezone. Use UTC when you compare Grafana with server journals or another system that records UTC.

Do not start with a six-hour window if the incident happened five minutes ago. A narrow window removes routine traffic and makes the failure easier to see.

## Pick the dashboard that answers the next question

| Question | Dashboard |
| --- | --- |
| Is the site unhealthy now? | **Cinemata Production Observability** |
| Is the server short on CPU, memory, disk, or I/O capacity? | **Cinemata Server Health** |
| What did one service report? | **Cinemata Running Logs** |
| Which spans failed or took too long? | **Cinemata Incident Traces** |
| What happened to one user, media item, task, delivery, or request? | **Cinemata Incident Search** |

Keep the overview open in one tab. Open focused dashboards in another tab so you do not lose the incident time range.

## Triage an alert

1. Open **Cinemata Production Observability**.
2. Read the alert name, severity, start time, and summary.
3. Check whether other alerts started at the same time.
4. Open the panel for the affected service or resource.
5. Change the time range to show at least ten minutes before the first alert.
6. Open **Cinemata Running Logs** and select the affected service.
7. Search for `ERROR` and `WARN` records during the same period.
8. If a log has a `trace_id`, open the trace before you restart anything.

An alert describes a condition. It does not prove the cause. A disk alert can explain database errors, but an application error that happens at the same time might have a different cause.

## Investigate a user report

Use this workflow when a person reports a problem and gives you an email address.

![Incident Search filters for user, media, task, delivery, HTTP, and service investigations](images/grafana-incident-search.png)

1. Open **Cinemata Incident Search**.
2. Set **Reported object** to `actor`.
3. Enter the email address in **Email or public media token**.
4. Set the time range around the reported action.
5. Inspect **Resolved user, recipient, or media activity**.
6. Note any `task_id`, `delivery_uuid`, `media_ref`, or `trace_id` in the matching log.
7. Paste the strongest known identifier into its matching dashboard field.
8. Open **Trace waterfall** when a matching trace exists.

Grafana sends the email to the protected reference lookup endpoint. The endpoint returns a pseudonymous `actor_ref`. The stored logs and traces do not contain the raw email address.

Do not copy a dashboard URL while the email input contains a real address. Share the `actor_ref`, task ID, delivery UUID, or trace ID instead.

## Investigate a media problem

Use this workflow for an upload, processing, playback, thumbnail, subtitle, or transcription problem.

1. Open **Cinemata Incident Search**.
2. Set **Reported object** to `media`.
3. Enter the public media token in **Email or public media token**.
4. Set the time range around the failed action.
5. Check the resolved activity for `media_ref`, `task_id`, `operation`, `outcome`, and `reason_code`.
6. Filter **Operation** to the affected work, such as `encoding`, `hls`, `sprites`, or `transcription`.
7. Set **Outcome** to `failed` if the result list contains routine successful work.
8. Open the matching trace and expand its failed span.
9. Expand **Events** to read `exception.type`, `exception.message`, and `exception.stacktrace`.
10. Open **Related logs** to see the log records for that trace.

For a stuck job, check the queue and worker before you retry the task. A retry does not help when the worker is down or the queue continues to grow.

## Investigate a background task

1. Open **Cinemata Incident Search**.
2. Paste the Celery task ID into **Task ID**.
3. Set the time range to include the time when the application created the task.
4. Check the log record for `queue`, `operation`, `outcome`, and `reason_code`.
5. Open **Cinemata Running Logs**.
6. Select the worker that consumes the recorded queue.
7. Check **Cinemata Production Observability** for queue depth and worker freshness.
8. Follow the `trace_id` to **Cinemata Incident Traces** when the task emitted one.

Use these common queue mappings:

| Queue | Service log view |
| --- | --- |
| `long_tasks` | Celery long worker logs |
| `short_tasks` | Celery short worker logs |
| `whisper_tasks` | Celery Whisper worker logs |
| Email queue | Celery email worker logs |
| Scheduled work | Celery beat logs and the worker for the target queue |

If Celery beat is fresh but no worker consumes the target queue, the scheduler is not the cause.

## Investigate an email delivery failure

1. Open **Cinemata Incident Search**.
2. Paste the known delivery UUID into **Delivery UUID**.
3. If you do not have the UUID, enter the recipient email through the actor lookup.
4. Set **Operation** to `email_delivery`.
5. Set **Outcome** to `failed`.
6. Read the `reason_code` and the sanitized SMTP response.
7. Open the trace and expand **Events**.
8. Open **Related logs** to confirm the worker message for the same `trace_id`.

The log can contain an SMTP status such as `550 mailbox unavailable`. It must not contain the raw recipient address, SMTP password, or API token.

## Investigate an HTTP error

1. Open **Cinemata Production Observability**.
2. Check the HTTP 5xx ratio and request latency at the reported time.
3. Open **Cinemata Incident Search**.
4. Select the HTTP method and status code when you know them.
5. Select the route group or enter the bounded route when you know it.
6. Inspect the matching Nginx and application logs.
7. Open a matching trace to compare the web span with database, cache, and background work.

The pipeline stores normalized routes, such as `/api/v1/media/{id}`. It removes query values because they can contain search terms, tokens, or personal data.

If Nginx reports a 502, check the application service state and restart duration. If Nginx reports a 504, check application latency, database activity, and server saturation before you increase a timeout.

## Investigate a slow site

![Server Health dashboard with CPU, memory, filesystem, disk, network, and process panels](images/grafana-server-health.png)

1. Open **Cinemata Production Observability**.
2. Compare request rate, p95 latency, and the HTTP error ratio.
3. Open **Cinemata Server Health**.
4. Check CPU saturation, load, available memory, swap, filesystem space, disk I/O latency, and network traffic.
5. Check PostgreSQL connections, locks, and transaction activity.
6. Check Redis memory, clients, evictions, and command failures.
7. Open **Cinemata Incident Traces**.
8. Search the affected service and time range.
9. Open the slow trace and find the span that consumes most of the duration.

High CPU with low request volume points away from traffic. High disk latency with growing database response time points toward storage pressure. Treat those as leads and confirm them with logs and traces.

## Follow a log into a trace

1. Open **Explore**.
2. Select **VictoriaLogs**.
3. Run a LogsQL query that returns the incident log.
4. Expand the log row.
5. Find **TraceID** under **Links**.
6. Click **View trace**.
7. Expand the failed span.
8. Expand **Events** to read the exception and source location.

Grafana opens VictoriaTraces beside the log query. The original log stays visible, which helps when you compare the application message with the failing span.

## Follow a trace into its logs

![Grafana Explore showing a VictoriaTraces trace beside its correlated VictoriaLogs record](images/grafana-explore-correlation.png)

1. Open a trace in **Explore** with the VictoriaTraces data source.
2. Expand the relevant span.
3. Click **Related logs**.
4. Confirm that Grafana opens VictoriaLogs with `trace_id:"<trace-id>"`.
5. Check that the returned log uses the same service, operation, and time.

If **Related logs** returns nothing, widen the time range by one minute on each side. Then confirm that the application emitted a log with the same `trace_id`.

## Search logs directly

Open **Cinemata Running Logs** for routine service views. Use **Explore** with VictoriaLogs when you need a query that the dashboard does not expose.

Useful LogsQL filters include:

```text
trace_id:"<trace-id>"
task_id:"<task-id>"
delivery_uuid:"<delivery-uuid>"
media_ref:"<media-ref>"
operation:"transcription" AND outcome:"failed"
systemd.unit:"nginx.service" AND status_code:"502"
level:"ERROR" AND service.name:"CinemataCMS/web"
```

Start with one identifier. Add service, severity, or outcome only when the first query returns too many records.

## Handle an empty panel

`No data` does not always mean that the service failed.

1. Check the dashboard time range.
2. Clear filters that contain `__none__` or an old identifier.
3. Click **Refresh**.
4. Confirm that you selected the expected service.
5. Check **Cinemata Production Observability** for failed scrape or telemetry backend alerts.
6. Check another signal for the same service. Compare its metrics, logs, and traces.

A healthy service can have no error logs. Routine successful traces are sampled, so a missing success trace does not prove that a request never ran. The collector retains error and incident-operation traces at a higher rate.

## Use Grafana Drilldown correctly

Use **Drilldown**, then **Metrics**, to browse VictoriaMetrics without writing PromQL. VictoriaMetrics exposes a Prometheus-compatible API, so Metrics Drilldown works.

Do not use Grafana's **Logs Drilldown** or **Traces Drilldown** with this reference stack. Logs Drilldown requires Loki. Traces Drilldown requires Tempo with TraceQL metrics. Use **Cinemata Running Logs**, **Cinemata Incident Traces**, and **Explore** instead.

The **Profiles** Drilldown remains empty unless your installation adds a Pyroscope data source.

## Record the incident evidence

Before you restart a service or retry a task, record these facts:

- incident start and end time in UTC
- affected user reference, media reference, task ID, delivery UUID, or trace ID
- alert names and start times
- affected service and operation
- HTTP route, method, and status when relevant
- error message and `reason_code`
- resource pressure visible in the server dashboard
- action taken and the time of the action

Do not copy passwords, tokens, cookies, authorization headers, raw email addresses, or database connection strings into an incident note.

## Confirm recovery

1. Repeat the action that failed, or run the smallest safe equivalent.
2. Confirm that the new request, task, or delivery succeeds.
3. Check that the error ratio and queue depth return to their normal range.
4. Confirm that the alert resolves.
5. Search for a new log and trace for the successful action.
6. Keep the incident open if telemetry only shows that the symptom stopped. Confirm the user-visible result too.

If Grafana itself has no current data, use the server verification commands in [Set up observability](Self-hosted-Observability#verify-the-full-path). A Grafana outage must not become proof that the application is healthy.
