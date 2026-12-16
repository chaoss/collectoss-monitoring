# CollectOSS Monitoring Grafana Stack
This repo contains a container stack (works with docker/podman compose) which sets up grafana and prometheus to monitor a CollectOSS instance. This helps provide a more time-series look at various CollectOSS parameters and statistics for long-term health monitoring by the system admin.

This includes:
- monitoring the CollectOSS postgres database (requires a user with access)
- monitoring celery tasks through flower (requires the flower interface to be up)


![A screenshot of the dashboard](./docs/screenshot.png)



## Setup:
1. clone the repo
2. create a .env file containing your CollectOSS DB credentials and preferred grafana login. A template is available in `.env.sample`
3.  (optional) for host metrics on debian systems, install the package `prometheus-node-exporter`
4. do `podman compose up -d` or `docker compose up -d` from the root of the repo to start the monitoring stack
   - if you have a .env file with a different name than `.env`, you'll probably want to include `--env-file=<your env file>` in the command.
   - this needs Docker Compose 2.20 or newer, or podman-compose 1.1.0 or newer. See the warning below if you use podman-compose from your distro's packages.

> [!WARNING]
> **Debian 12, Ubuntu 24.04 and RHEL/Rocky/Alma 8 (EPEL) ship podman-compose older than 1.1.0** (1.0.3 or 1.0.6). Those versions ignore `include:`, so `podman-compose up -d` won't start the stack. On those systems, name both files instead:
>
> ```
> podman-compose -f compose.measure.yml -f compose.ui.yml up -d
> ```
>
> Use the same `-f` flags for every other command too (`down`, `logs`, `ps`). Check your version with `podman-compose --version`.

## Viewing the Dashboards:

1. start up the CollectOSS stack
2. navigate to http://localhost:3000 in your browser
3. login with the credentials admin/password
4. navigate to Dashboards in the Web UI and select a dashboard


## Worth Noting

Grafana in particular takes a hot sec to start up (probably about a minute) before its accessible via the web interface (it has db migrations to do apparrently - the logs for this should be hidden by the instruction to only show error logs)

This is intended and designed to run independently of CollectOSS (by relying on the ports that the CollectOSS docker stack exposes). This makes it possible to take CollectOSS down and back up without affecting the monitoring stack other than creating a gap in the graphs where no data could be collected.


## How the stack is split

The stack is in two compose files so the parts can run on different machines:

- `compose.measure.yml`: the exporters that read a CollectOSS database (`postgres-exporter` and `prometheus-sql`). This runs next to each database you want to monitor.
- `compose.ui.yml`: Prometheus, which collects and stores the metrics, and Grafana, which shows them. This runs once.

`docker-compose.yml` just includes both, so on a single machine nothing changes: `docker compose up -d` starts everything, as before.

### Older compose versions

`docker-compose.yml` uses the `include:` key, which needs Docker Compose 2.20+ (mid-2023) or podman-compose 1.1.0+ (April 2024). Debian 12 ships podman-compose 1.0.3 (1.0.6 in backports), and Ubuntu 24.04 and EPEL 8 ship 1.0.6. These releases are still supported, so if you're on one of them, name both files instead, which starts the same stack:

```
podman-compose -f compose.measure.yml -f compose.ui.yml up -d
```

Use the same `-f` flags for `down`, `logs` and other commands. The legacy Python `docker-compose` (v1) does not support `include:` either, so use `docker compose` (v2) or the `-f` form.

## Monitoring more than one machine

Prometheus pulls metrics from each machine (it connects to the exporters, not the other way round).

On each **measurement machine** (one with a CollectOSS database):

1. clone the repo and create a `.env` with that machine's database credentials
2. set `EXPORTER_BIND_ADDR` in `.env` to an address the central machine can reach, such as the machine's private network IP
3. start only the exporters: `docker compose -f compose.measure.yml up -d`

On the **central machine**:

1. for each measurement machine, copy the matching `targets/<job>/example.yml.sample` to a `.yml` file in the same folder and put in that machine's address (see `targets/README.md`)
2. start the UI side: `docker compose -f compose.ui.yml up -d` (or the default `docker compose up -d` if the central machine also has a CollectOSS database to monitor)
3. check http://localhost:9090/targets: each machine shows up as its own target, with its address as the `instance` label

Things to know:

- The exporters' metrics, and the database statistics they reveal, are readable by anyone who can reach those ports, so keep them on a private network or limit access with a firewall. Don't set `EXPORTER_BIND_ADDR=0.0.0.0` on a machine with a public IP unless a firewall blocks those ports.
- Grafana's Postgres data source can only point at one database, so it keeps using the central machine's database (`DB_HOST` in the central `.env`).
- The custom CollectOSS dashboard doesn't have a per-instance filter yet, so with several machines its panels combine their values.

## Dashboards

In addition to some useful off the shelf dashboards for monitoring things like Celery, Postgres, and the system host, there are also some custom dashboards for monitoring CollectOSS itself using custom queries designed to actually look at the CollectOSS database.

This uses https://github.com/albertodonato/query-exporter to make the results of postgres queries available to prometheus, which checks them periodically and stores the data for grafana to visualize.

Grafana also has a built-in postgres module for making queries that do not need time-series data to be stored by Prometheus. This is useful for one-off things that can just be regularly updated, such as a list of repos currently being processed (coming soon).


