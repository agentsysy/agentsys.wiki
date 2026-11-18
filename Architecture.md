# Architecture

## Product boundary

```mermaid
flowchart LR
  Browser[Browser] -->|Static files| Client[AgentSys Client]
  Client -->|JSON over HTTP + SSE| API[Public Web API]
  API --> Server[AgentSys Server]
  Server --> Data[(Server-owned data)]
  Server --> Worker[Isolated Script workers]
```

The Client edits and observes data owned by a Server. It does not run workflows, store server projects or access the server filesystem. The Server has no browser UI and does not install Client plugins.

## Ownership

| Concern | Owner |
| --- | --- |
| Projects, workflows and graph execution | Server |
| Library nodes, collections, secrets and runtime state | Server |
| Authentication, permissions and network policy | Server |
| Canvas editing, browser preferences and environment list | Client |
| Plugin packages and private browser storage | Client |
| Cross-product communication | HTTP JSON API and SSE |

Persisted graph changes go through the API. Plugins can deploy ordinary Server resources; those resources remain on the Server and work without the plugin.

## Repositories

- [Server source](https://github.com/smoothie-ws/agentsys-server)
- [Client source](https://github.com/smoothie-ws/agentsys-client)
- [Integration workspace](https://github.com/smoothie-ws/agentsys)

The integration workspace packages each product separately and checks the public boundary. It is not a shared runtime or source dependency.
