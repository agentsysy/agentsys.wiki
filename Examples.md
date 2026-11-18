# Example plugins

These example plugins are maintained in the Client repository and can be built from a source checkout with `node tools/plugin-pack.js <folder>`.

## Integration Studio

Integration Studio demonstrates the plugin API by deploying six Library stages and two Collections to the active Server. Its page lets an owner configure and check an HTTP connection, then builds an ordinary saved workflow:

`On Run → Read Configuration → HTTP Request → JSON Parse → Response Transform → Store Result → Display Result`

The shipped manifest is for local fixtures. To use another host or Server secret, edit the declared permissions and explicitly approve the new request. Create the secret through the owner's Server UI/API; the plugin stores only its name. The project owner must also approve the graph's runtime policy. The graph continues to run through the Server API after the browser closes. Removing the plugin leaves the workflow and Server resources in place.

[Source and manifest](https://github.com/smoothie-ws/agentsys-client/tree/main/client-plugins/integration-studio).

## Graph Developer Tools

Graph Developer Tools requests `graph.read`. It summarizes workflows, nodes, connections, dangling links, disconnected nodes, Custom Node sources and Server diagnostics. Its Inspector and canvas actions store reports in plugin-private browser storage scoped to the active environment. It does not change workflows.

The plugin uses ordinary `api.workflows` and graph snapshots. It has no host DOM, canvas global, private imports, backend extension or separate interpreter.

[Source and manifest](https://github.com/smoothie-ws/agentsys-client/tree/main/client-plugins/graph-developer-tools).
