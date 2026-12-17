# Monitoring notes

Spring Boot Actuator exposes health and metrics. Micrometer writes those metrics in Prometheus format at `/actuator/prometheus`. Prometheus scrapes that endpoint and stores the time series. Grafana reads Prometheus and draws the dashboard.

`/actuator/health` and `/actuator/prometheus` are permitted without authentication so the scrape does not receive 401 or 403. Detailed health is enabled for this lab. It should not be exposed this way in production.

## Panels

The dashboard is named **AutoLoc — Application Monitoring**. Prometheus is the data source, at `http://prometheus:9090` from inside Docker.

| Panel | PromQL | Result on this machine |
| --- | --- | --- |
| JVM memory used | `jvm_memory_used_bytes` | Series for heap and non-heap pools |
| CPU usage | `process_cpu_usage` | CPU usage of the Spring Boot process |
| HTTP request rate | `sum(rate(http_server_requests_seconds_count[1m]))` | Requests per second after calls to `/api/public/ping` and `/api/hello` |
| Live threads | `jvm_threads_live_threads` | Current live JVM threads |

`http_server_requests_seconds_bucket` is not published, so the lab's p95 query has no series. That panel was not added. The four panels above are the ones with data.

## Issue resolved

Prometheus showed the `autoloc-api` target as down when the scrape address was `host.docker.internal:8080`. Port 8080 is already taken on this computer by Jenkins, and another Java process was also bound there. The API is configured with `server.port=8081`, and `monitoring/prometheus.yml` targets `host.docker.internal:8081`. After that change the target is UP.

Grafana was opened at `http://localhost:3000` with `admin` / `admin`. The password change screen was left unchanged, so that classroom login is still `admin` / `admin`. Change it before using this Grafana outside the lab.
