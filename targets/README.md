# Extra scrape targets

Only needed when you monitor more than one machine. Prometheus reads every
`*.yml` file in these folders and scrapes the addresses listed in it, in
addition to the single-machine targets in `prometheus.yml`:

| Folder | Scrape job | Default port on the measurement machine |
|---|---|---|
| `postgres/` | postgres (postgres-exporter) | 9187 |
| `prometheus-sql/` | Prometheus SQL (query-exporter) | 9560 |
| `flower/` | flower (Celery) | 5555 |
| `host/` | host (node exporter) | 9100 |

Each folder has an `example.yml.sample` to copy. Files ending in `.sample`
are ignored, and an empty folder simply adds no targets.
