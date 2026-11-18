# Web API

The Web API is the only runtime link between Client and Server. The canonical OpenAPI 3.1 specification is [openapi.json](https://github.com/smoothie-ws/agentsys-server/blob/main/api/openapi.json); the Server also serves it at `GET /api/openapi.json`.

## Discovery

Start with `GET /api/meta`. It reports `api_version: "1.0"`, `protocol: 1`, request limits and optional features. Application build versions are informational. Requests include `X-AgentSys: 1` where required by the contract.

## Authentication and origins

Use `Authorization: Bearer <token>` for cross-origin requests and fetch-based SSE. Exchange a token at `POST /api/auth/session` for an HttpOnly cookie; repeat to renew and use logout to revoke it. Cookie-authenticated writes require `X-AgentSys` for CSRF protection.

The Server applies exact browser-origin allowlists. `401` means credentials are missing, expired or invalid; `403` means an origin or permission check refused the request. Scoped plugin tokens are short-lived and limited to declared capabilities. Never embed Server credentials in static Client configuration.

## Events

`GET /api/events` sends `ready`, `change` and `hook` events. Heartbeats are comments every 20 seconds. Events are live and ordered within one connection, but have no durable IDs or replay guarantee. On reconnect, reload affected resources; do not replay a mutation because the event stream disconnected.

Disconnecting the Client does not stop execution. Use the documented execution stop endpoint to cancel a run; aborting its HTTP request only stops waiting for the response.

## Safe writes

Workflow cursors and collection revisions support conditional updates. Send the current value with `If-Match` or the documented `if_cursor` / `if_version` query parameters. A stale value returns `409` without applying the change.

There is no global idempotency key. After an ambiguous network error, read the resource before trying again.

## Errors and limits

Errors use `{ "error": { "code": "...", "message": "..." } }`. Depend on stable error codes, not server exception text. Application JSON bodies are limited to 20,000,000 bytes; session and plugin-session bodies are limited to 65,536 bytes.
