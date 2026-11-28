# knx-logger: permanent KNX bus log in Docker

Runs `ts-knx-relay` (from `deploy/ts-router`) in logger-only mode: it opens its own
KNXnet/IP tunnel to the interface, only listens, and writes every telegram it sees as
JSON lines, one file per UTC day. It never sends a telegram to the bus. The file format
is the same as on the ts-router ("Busmitschnitt im Relay" in `deploy/ts-router/README.md`),
so the same analysis scripts work.

```
KNX interface (e.g. Gira X1) ──tunnel──► knx-logger container (host network) ──► /data/telegrams-YYYY-MM-DD.jsonl
```

## Requirements

- A Docker host in the same LAN as the KNX interface (UDP 3671, multicast for `auto`).
- A **free tunnel** on the interface. The logger holds one tunnel permanently.
  Check the free slots before you start: a Gira X1 has four tunnels, typically one is
  used by Home Assistant. Leave at least one free for ETS or other tools.
- The host clock must be correct (NTP). The container trusts it (`KNX_REQUIRE_TIME_SYNC=no`).

## Setup with Arcane

Git sync of the public repository; the compose file is `deploy/compose.knx-logger.yaml`.
It sits in `deploy/` because Arcane's "Sync Files" only copies the compose file's folder,
and the image needs `knx-logger/` and `ts-router/` from there.

**1. Add the Git repository** (once):

| Field | Value |
|---|---|
| Repository URL | `https://github.com/MultivitaminJuice/knxlens` |
| Authentication | none (public repository, no token) |

**2. Create the Git sync** for this repository:

| Field | Value |
|---|---|
| Name | `knxlog` (becomes the project name) |
| Repository | the repository from step 1 |
| Branch | `main` |
| Compose path | `deploy/compose.knx-logger.yaml` |
| Dateien synchronisieren (Sync Files) | on |
| Nach der Synchronisierung neu bereitstellen (redeploy after sync) | on |
| Auto-Sync | off |
| Environment variables | `KNX_TARGET=<ip of the interface>`, optional the settings below |

The project name `knxlog` makes the volume `knxlog_knx-logger-data`, the same volume the
Portainer stack `knxlog` used, so the existing log files are kept. Do not run the Portainer
stack and the Arcane project at the same time (same container name, same tunnel).

After a change in the repository: sync the project in Arcane (rebuilds the image; the log
files stay in the volume).

Keep the Arcane webhook URL for this project in `local/deploy.env` at the repository root;
`local/` is in `.gitignore`, so it is never committed (the URL is a secret).

## Setup with Portainer (until the move to Arcane)

This setup and `deploy/knx-logger/compose.yaml` will be removed after the move to Arcane.

Stacks → Add stack → **Repository**:

| Field | Value |
|---|---|
| Repository URL | `https://github.com/MultivitaminJuice/knxlens` |
| Repository reference | `refs/heads/main` |
| Compose path | `deploy/knx-logger/compose.yaml` |
| Environment variables | `KNX_TARGET=<ip of the interface>`, optional the settings below |

Deploy the stack. The container log shows `recorder: recording` once the tunnel is open.
After a change in the repository: stack → **Pull and redeploy** (rebuilds the image; the
log files stay in the volume).

## Setup with docker compose

Copy the `deploy/` directory (or clone the repository) to the Docker host, then:

```bash
cd deploy/knx-logger
echo "KNX_TARGET=192.168.158.20" > .env
docker compose up -d --build
docker compose logs -f
```

## Settings (environment)

| Variable | Default | Meaning |
|---|---|---|
| `KNX_TARGET` | `auto` | IP address of the interface; `auto` = multicast search (first answer wins) |
| `KNX_DATA` | `knx-logger-data` | named volume, or a host path for a bind mount (must be writable for uid 10001) |
| `KNX_LOG_KEEP_DAYS` | `730` | delete days older than this |
| `KNX_LOG_MAX_MB` | `5000` | size cap of all log files |
| `KNX_LOG_MIN_FREE_MB` | `2000` | pause the log if less disk space is free |

Set `KNX_TARGET` explicitly if more than one KNXnet/IP device answers in the LAN.

## Files

The files live in the volume `knx-logger-data` (mounted at `/data` in the container). To get
them out, for example:

```bash
docker cp knx-logger:/data ./knx-log
```

Or read them on the host under `docker volume inspect <stack>_knx-logger-data` → `Mountpoint`
(Arcane and Portainer prefix the volume name with the project or stack name).

- `telegrams-YYYY-MM-DD.jsonl`: today (UTC), written every 5 s.
- Older days are compressed to `.jsonl.gz`.
- Lines with `event` mark gaps and states (`recorder_recording`, `recorder_lost`,
  `recorder_busy`, `log_resumed`, `relay_started`, `relay_stopped`).

A tunnel delivers group telegrams and telegrams addressed to the interface, not the
complete bus traffic (for example no programming between other devices).

## Operation

- Update after a change of `ts-knx-relay`: sync the project in Arcane, Portainer "Pull and
  redeploy", or `docker compose up -d --build`.
- Stop: stop the project in Arcane or the container in Portainer, or `docker compose down`
  (the tunnel is closed cleanly).
  Do this when another tool needs the interface's last free tunnel; the gap is marked in the log.
- If the interface has no free tunnel, the logger retries every minute (`recorder_busy`).
