# AgentSys Server

The Server is a headless Node.js service. It owns projects, workflows, the graph runtime, Script workers, Library resources, collections, secrets, permissions and durable storage.

## Install and run

Use Node.js 22 or 24. Build and install a package from the Server source:

```sh
npm pack
npm install -g ./agentsys-server-0.1.0.tgz
agentsys-server start --port 8080 --data ./data
```

From a source checkout, run `node cli.js start --port 8080 --data ./data`. `agentsys-server help` lists all supported options. `agentsys-server status --url http://127.0.0.1:8080` checks availability.

The default host is loopback. For remote access set a token and explicitly allow the Client origin:

```sh
AGENTSYS_TOKEN='secret-from-your-secret-manager' agentsys-server start   --host 0.0.0.0 --port 8080 --data /var/lib/agentsys/data   --allowed-origin https://client.example
```

Keep the token in a protected service environment. Never put it in Client configuration or static files. Use HTTPS directly with `--tls-cert` and `--tls-key`, or terminate TLS at a trusted reverse proxy.

## Data and backups

Use a new, empty, writable directory for the first run. The Server creates `.agentsys-store.json` with its format marker. Nonempty unmarked or unsupported stores are refused without modification. Never expose the data directory through static hosting or run two Servers against one directory.

Stop the Server before backup:

```sh
agentsys-server backup --data /var/lib/agentsys/data --out /var/backups/agentsys
```

Restore only while stopped. Test a backup by restoring into a separate empty directory.

## Network policy

Browser origins must match the allowlist exactly. Authentication, Host validation and origin validation are separate checks. `--allow-net` restricts graph-script network destinations; `--deny-private-net` blocks private, loopback and link-local destinations. DNS pinning prevents rebinding bypass.

With a reverse proxy, preserve `Authorization` and `Origin`, disable SSE buffering, allow streaming, and set `--trust-proxy` only behind a local trusted proxy.

## Deployment

### Docker

```sh
docker build -t agentsys-server .
docker run --rm -p 8080:8080 -v agentsys-data:/data -e AGENTSYS_TOKEN   agentsys-server start --host 0.0.0.0 --port 8080 --data /data   --allowed-origin https://client.example
```

Keep `/data` on persistent storage. Supply secrets through the deployment secret facility.

### systemd

Run as a dedicated unprivileged user. Store `AGENTSYS_TOKEN` in a root-owned environment file with mode `0600`. Adjust `WorkingDirectory`, `--data` and executable paths for the installation.

## Health and diagnostics

- `GET /api/meta` reports API contract and features.
- Authenticated `GET /api/diagnostics` reports operational details.
- Graceful shutdown terminates Script workers. A browser disconnect does not cancel an execution.

See [API](API) and [Security](Security).
