# Troubleshooting

## Client cannot connect

1. Open `GET https://server.example/api/meta` and confirm the Server responds.
2. Confirm the browser origin exactly matches `--allowed-origin`, including scheme and port.
3. Check that the Client uses the intended base URL and a current token.
4. For cross-origin requests, use `Authorization: Bearer ...`; do not rely on third-party cookies.
5. Check the reverse proxy preserves `Authorization` and `Origin` and does not buffer SSE.

## API returns 401 or 403

- `401`: credentials are absent, invalid or expired. Renew the session or update the environment token.
- `403`: origin, capability or permission policy refused the operation. Check the exact Client origin and required plugin or graph grants.

## Events stop updating

SSE connections can drop and events are not replayed. Reconnect and reload affected resources. A disconnected browser does not stop execution.

## A workflow reports a permission error

Check both the node grants and the active project's runtime policy. For plugin requests, also check the package capability declaration and scoped plugin session.

## Server refuses its data directory

The first run needs an empty directory. The Server refuses a nonempty directory without a valid `.agentsys-store.json` marker, or with an unsupported marker. Point it to the intended store; do not remove the marker or mix unrelated files into the directory.

## A write reports a conflict

A workflow cursor or collection revision changed since it was read. Reload the resource and apply the change against the new revision. After an ambiguous network failure, inspect the resource before retrying a mutation.
