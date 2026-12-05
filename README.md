# CollectOSS Monitoring Grafana Stack
This repo contains a container stack (works with docker/podman compose) which sets up grafana and prometheus to monitor a CollectOSS instance. This helps provide a more time-series look at various CollectOSS parameters and statistics for long-term health monitoring by the system admin.

This includes:
- monitoring the CollectOSS postgres database (requires a user with access)
- monitoring celery tasks through flower (requires the flower interface to be up)
- monitoring 8Knot query metrics (requires 8Knot's `/metrics` endpoint and `QUERY_METRICS_TOKEN`)


![A screenshot of the dashboard](./docs/screenshot.png)



## Setup:
1. clone the repo
2. create a .env file containing your CollectOSS DB credentials and preferred grafana login. A template is available in `.env.sample`
3. (optional) to scrape 8Knot query metrics, create a local `eightknot_metrics_token` file (gitignored) containing the bearer token matching 8Knot's `QUERY_METRICS_TOKEN` and set `EIGHTKNOT_METRICS_TOKEN_FILE=./eightknot_metrics_token` in `.env`. By default, Prometheus mounts the checked-in `eightknot_metrics_token.example` placeholder read-only at `/etc/prometheus/eightknot_metrics_token`, so existing setups not monitoring 8Knot work without creating a token file. Until a real token file is configured, the `eightknot` scrape target will show as DOWN in Prometheus.
4. (optional) for host metrics on debian systems, install the package `prometheus-node-exporter`
5. do `podman compose up -d` or `docker compose up -d` from the root of the repo to start the monitoring stack
   - if you have a .env file with a different name than `.env`, you'll probably want to include `--env-file=<your env file>` in the command.

## Viewing the Dashboards:

1. start up the CollectOSS stack
2. navigate to http://localhost:3000 in your browser
3. login with the credentials admin/password
4. navigate to Dashboards in the Web UI and select a dashboard


## Worth Noting

Grafana in particular takes a hot sec to start up (probably about a minute) before its accessible via the web interface (it has db migrations to do apparrently - the logs for this should be hidden by the instruction to only show error logs)

This is intended and designed to run independently of CollectOSS (by relying on the ports that the CollectOSS docker stack exposes). This makes it possible to take CollectOSS down and back up without affecting the monitoring stack other than creating a gap in the graphs where no data could be collected.

Prometheus keeps 15 days of data by default, so the 8Knot dashboard's "Last 30 Days" panels only show the last 15 days. For the full 30 days, set retention to at least `31d` in `prometheus.yml`:

```yaml
storage:
  tsdb:
    retention:
      time: 31d
```

Retention applies to every scrape job, so 31 days roughly doubles Prometheus storage compared to the default.


## Dashboards

In addition to some useful off the shelf dashboards for monitoring things like Celery, Postgres, and the system host, there are also some custom dashboards for monitoring CollectOSS itself using custom queries designed to actually look at the CollectOSS database.

This uses https://github.com/albertodonato/query-exporter to make the results of postgres queries available to prometheus, which checks them periodically and stores the data for grafana to visualize.

Grafana also has a built-in postgres module for making queries that do not need time-series data to be stored by Prometheus. This is useful for one-off things that can just be regularly updated, such as a list of repos currently being processed (coming soon).

The **8Knot Query Metrics** dashboard visualizes per-stage query latencies, query throughput, and the most-searched repositories and organizations scraped from 8Knot's `/metrics` endpoint (`host.containers.internal:8080` by default in `prometheus.yml`).


