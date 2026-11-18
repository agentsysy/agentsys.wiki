# Security

## Server

The Server is the authority for authentication, permissions, data access and graph execution. Use a long random token for remote access, protect it with a deployment secret store, and use HTTPS. Bind to loopback for local use. Configure exact Client origins.

Keep data and backup directories private. Use `--allow-net` to restrict Script network access and `--deny-private-net` to refuse private destinations. Set `--trust-proxy` only behind a local trusted reverse proxy.

## Client

The Client is static and public. Never put Server tokens in `config.json`, plugin source or the Client bundle. Browser credentials are scoped to the selected environment.

## Plugins

Plugins run in isolated browser contexts and receive only the host API. Packages declare needed capabilities; the Client checks calls, and Server-issued plugin tokens enforce remote permissions. Server workflow nodes also need grants allowed by project policy.

Review imported source and permission changes. Grant only the capabilities required by the package. Sandboxing limits access but does not make untrusted code harmless.

See [API authentication](API#authentication-and-origins) and the [plugin security reference](Plugin-Security).
