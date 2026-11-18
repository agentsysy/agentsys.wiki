# AgentSys

AgentSys is a graph automation platform split into two independent products. The **Server** owns data and execution. The **Client** is a static browser interface that talks to a Server over HTTP and server-sent events.

## Start here

- [Quick start](Quick-Start) — run a Server and connect a Client.
- [Architecture](Architecture) — understand product boundaries and ownership.
- [Server](Server) — install, configure, back up and operate a Server.
- [Client](Client) — host the browser application and configure its first connection.
- [Web API](API) — authentication, discovery, events and safe writes.
- [Plugins](Plugins) — install and develop sandboxed Client plugins.
- [Integration](Integration) — understand cross-product checks.
- [Development](Development) — build and contribute to a product.
- [Troubleshooting](Troubleshooting) — connection and execution issues.

## Products

| Product | Responsibility | Repository |
| --- | --- | --- |
| AgentSys Server | Projects, workflows, Library, collections, secrets, runtime, REST and SSE | [agentsys-server](https://github.com/smoothie-ws/agentsys-server) |
| AgentSys Client | Static graph editor, environments, execution controls and browser plugins | [agentsys-client](https://github.com/smoothie-ws/agentsys-client) |
| Integration workspace | Local launcher and tests of independent artifacts together | [agentsys](https://github.com/smoothie-ws/agentsys) |

The repositories are independently built and released. JSON over the public Web API is their integration boundary. This Wiki is the central user and developer guide; the Server repository owns the canonical OpenAPI specification.
