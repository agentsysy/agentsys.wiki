# Quick start

Run a local Server, serve the Client, and connect them. Use Node.js 22 or 24.

## 1. Build and start the Server

```sh
cd agentsys-server
npm pack
npm install -g ./agentsys-server-0.1.0.tgz
agentsys-server start --port 8080 --data ./agentsys-data
```

From a source checkout, run `node cli.js start --port 8080 --data ./agentsys-data`. The default host is `127.0.0.1`. The first run initializes an empty data directory.

## 2. Serve the Client

In another terminal:

```sh
cd agentsys-client
npm start
```

This serves the static application at `http://127.0.0.1:8081`. Or use the installed launcher:

```sh
agentsys-client --port 8081 --server http://127.0.0.1:8080
```

Production hosting uses the built `dist/client` files and needs no Node.js process.

## 3. Connect

Open `http://127.0.0.1:8081`. In the Servers panel, add `http://127.0.0.1:8080`, enter a token if required, test the connection, then select that environment.

For remote access, configure a Server token and the Client's exact origin with `--allowed-origin`. Serve both Client and API over HTTPS.

## 4. Check the API

Open `http://127.0.0.1:8080/api/meta`. A ready Server reports its API contract and supported features. See [Server](Server), [Client](Client) and [API](API) for details.
