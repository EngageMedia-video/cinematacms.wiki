# Self-hosted observability

CinemataCMS includes a single-server observability profile for adopters who
want local metrics and application traces without depending on a hosted
monitoring service.

The public installation path provides:

- Prometheus on `127.0.0.1:9090`
- an OpenTelemetry Collector on `127.0.0.1:4318`
- Grafana on `127.0.0.1:3000`
- a provisioned Prometheus datasource
- a starter dashboard for HTTP traffic, errors, latency, Celery queue depth,
  and Celery beat freshness

Follow the canonical
[self-hosted observability tutorial](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/self-hosted-observability.md).
The repository owns the commands and configuration files so the instructions
stay aligned with each release.

## Security model

Prometheus, the Collector, and Grafana bind to loopback. Publish Grafana only
through an HTTPS reverse proxy. The installer disables anonymous access and
public account registration. Store the administrator password in the
root-readable file described by the tutorial.

Do not expose ports `3000`, `4318`, or `9090` to the public internet.

## Limits

The starter profile does not include centralized logs, durable trace search,
alert routing, or high availability. Connect the public
[application observability contract](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/observability-contract.md)
to your chosen external platform when you need those capabilities.

## Tested installation

The maintainers tested the tutorial on an Ubuntu 22.04 single-server
installation. Grafana `13.2.1`, Prometheus, and the Collector ran together on
loopback. The provisioned datasource and six-panel dashboard passed API
read-back, and the HTTPS origin returned HTTP 200.
