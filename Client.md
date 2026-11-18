# AgentSys Client

The Client is a static browser application for graph editing, execution controls, Server environments and sandboxed plugins. Production hosting needs no Node.js process.

## Local use

From the Client source checkout, run `npm start`. The optional launcher serves the app on `127.0.0.1:8081` by default. Set a default API URL with `--server`:

```sh
agentsys-client --port 8081 --server https://server.example
```

This only fills a new browser profile's first environment. Users can add and switch Servers in the interface. The Client does not proxy API requests; allow the Client's exact origin on the Server.

## Static hosting

Run `npm run build`, then publish `dist/client` using nginx, Caddy or a CDN. Serve files directly and return 404 for missing assets; hash routes need no server-side fallback. Use HTTPS for remote deployments.

An optional public `config.json` can set a default Server:

```json
{"defaultServerURL":"https://server.example"}
```

Never put credentials in this file. Existing browser environments take precedence.

## Browser state

The Client stores environment definitions, session credentials, preferences and plugin packages in browser storage. Projects, workflows, collections, secrets and executions remain on the Server. Credentials are scoped to an environment and exact Server URL.

Switching environments aborts old requests and prevents late responses from updating the selected view. The Client does not automatically replay mutations after network failures.

## Security headers

Configure a restrictive Content Security Policy and standard content-type, referrer and frame protections. The plugin sandbox has additional script and frame requirements; the following host configurations preserve the required policy.


Example nginx configuration (terminate HTTPS for remote deployments):

```nginx
server {
  listen 80;
  root /srv/agentsys-client;
  location / { try_files $uri $uri/ =404; }
  add_header X-Content-Type-Options nosniff always;
  add_header Referrer-Policy no-referrer always;
  add_header X-Frame-Options DENY always;
  add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline' blob:; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self' http: https:; frame-src 'self' blob:; object-src 'none'; base-uri 'none'" always;
}
```

Equivalent Caddy static hosting:

```caddyfile
client.example.com {
  root * /srv/agentsys-client
  file_server
  header {
    X-Content-Type-Options nosniff
    Referrer-Policy no-referrer
    X-Frame-Options DENY
    Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline' blob:; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self' http: https:; frame-src 'self' blob:; object-src 'none'; base-uri 'none'"
  }
}
```

Configure equivalent headers on a CDN. Keep the plugin sandbox and frame CSP;
its script policy matches the existing editor and plugin host requirements.
