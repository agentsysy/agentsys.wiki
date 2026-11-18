# Plugin SDK and development

This page covers packaging and the development walkthrough.

## Packaging

A distributable plugin is one JSON file ending in `.agentsys-plugin.json`. It contains the manifest, the JavaScript
modules, images and declared server resources. AgentSys installs it from a local file chosen by the user; it does not
auto-load remote code.

### Source layout

```
my-plugin/
  plugin.json          manifest fields and contributes
  main.js              entry (or the file named by "main")
  lib/
    view.js            required as require('./lib/view')
  assets/
    logo.png           becomes api.asset('logo')
  README.md            not packaged
```

`plugin.json`:

```json
{
  "id": "com.example.notes",
  "name": "Notes",
  "version": "1.0.0",
  "description": "Notes and a custom view.",
  "icon": "database",
  "api": 1,
  "capabilities": ["collections.read", "collections.write"],
  "author": "Example",
  "license": "MIT",
  "main": "main.js",
  "contributes": {
    "collections": [{"name": "notes", "title": "Notes", "schema": {"type": "object"}}]
  }
}
```

### Build

```bash
node tools/plugin-pack.js my-plugin
The command writes `my-plugin/com.example.notes.agentsys-plugin.json`.
```

Options:

| Command | Effect |
|---|---|
| `node tools/plugin-pack.js <dir> [--out <file>]` | Build one package |
| `node tools/plugin-pack.js --check <dir>` | Validate the source without writing |
| `node tools/plugin-pack.js --validate <file>` | Validate a built package and report checksum state |
| `node tools/plugin-pack.js --all <dir>` | Build every directory that has a `plugin.json` |

The builder:

- collects `.js` and `.json` files except `plugin.json` and built packages;
- normalizes text files to LF before computing package contents/checksums, so Windows CRLF and Unix checkouts build identically;
- puts `main` in `files`, so `require('./main')` and a re-export work;
- base64-encodes PNG/JPEG/GIF/WebP files under `assets/`;
- copies `contributes`;
- runs the same `PluginManifest.normalizePackage` validation as the client;
- writes a format 1 package and an FNV-1a checksum.

### Package

```json
{
  "format": 1,
  "manifest": {"id": "...", "name": "...", "version": "...", "api": 1, "...": "..."},
  "main": "main.js",
  "files": {"main.js": "...", "lib/view.js": "..."},
  "assets": {"logo": "data:image/png;base64,..."},
  "contributes": {"collections": [], "library": [], "workflows": []},
  "checksum": "fnv1a-..."
}
```

The checksum detects an accidental local edit. It is **not** a cryptographic signature and does not prove who built
the package. There is no marketplace and no URL installer in this MVP.

### Install and update

1. Open the **Plugins** page and choose **Install plugin…** from its **⋯** menu.
2. Write the form for a first experiment, or choose **Import JSON file…** and pick a `.agentsys-plugin.json`.
3. A package with the same id and new content updates in place from the plugin page
   (**Update from file…**). It keeps the enabled state and private data, runs `onUpdate`, and rolls back on a
   start failure.
4. **Export package** produces the same format with the current modules and contributions, ready to send to another
   user.

Installing never writes to a server. **Deploy resources** on the plugin page is the separate server action.

### Versioning

- Use semantic versions. `1.0.1` may be installed over `1.0.0`; a lower version is refused by the normal path.
- Bump the version whenever behaviour, modules, assets or `contributes` change; the deployment record uses it to decide
  whether its nodes need an update.
- Keep the id stable. A new id is a new plugin with new storage and a new deployment.

### Dependencies

```json
"dependencies": {"core-tools": "^1.0.0"}
```

The dependency must be installed and enabled before this plugin activates. Dependencies are ordering and availability
contracts, not shared memory: a plugin still cannot call another plugin's commands or read its storage. Use a
Generic Collection or Library node to share data through the server.

### Distribution checklist

- [ ] `node tools/plugin-pack.js --validate <package>` reports valid and checksum matches.
- [ ] A fresh browser installs the package without a server write.
- [ ] The manifest lists every capability the code uses, and no more.
- [ ] Secrets are referenced as `{{secret:name}}`, never embedded.
- [ ] `contributes.library` code runs without the plugin after deployment.
- [ ] A second installation on another server creates independent resources.
- [ ] The package contains no absolute paths, external imports or server modules.
- [ ] The README states what the plugin writes and how to remove it.

## Development

This is the complete loop for a third-party developer: an empty folder, a running AgentSys, an installed plugin, an
error to fix, capabilities, Library nodes, a package and an update.

### 1. Start AgentSys

```bash
node cli.js serve --port 8081 --server http://127.0.0.1:8080
```

Start AgentSys Server separately, then open the client address.

### 2. Write the smallest plugin

```
hello/
  plugin.json
  main.js
```

`plugin.json`:

```json
{
  "id": "hello-agent",
  "name": "Hello Agent",
  "version": "1.0.0",
  "description": "A first plugin.",
  "icon": "sparkles",
  "api": 1,
  "capabilities": ["graph.read"],
  "main": "main.js"
}
```

`main.js`:

```js
exports.activate = async api => {
  api.commands.register('hello', () => api.ui.toast('Hello'), {title: 'Say hello'});
  api.ui.addPage({
    id: 'home',
    title: 'Hello',
    render: async () => `<h2>Hello</h2><p>${api.ui.escape(api.id)}</p><button type="button" data-command="hello">Say hello</button>`,
  });
};
```

A standalone quickstart is in the [SDK README](Plugin-SDK).

### 3. Build and install

```bash
node tools/plugin-pack.js hello
```

Open the **Plugins** page, open its **⋯** menu, choose **Install plugin…**, then **Import JSON file…**, choose `hello/hello-agent.agentsys-plugin.json`. The
plugin is stored in this browser only. Open its card to see its state, interface contributions and package.

For a quick experiment without a file, the install form accepts the same fields and source directly.

### 4. See errors

- The plugin card says **Interface failed** and shows the message; `/plugins/<id>` shows the full error and
  **Try again**.
- `api.log(...)` writes to the browser console prefixed with the plugin id.
- A page/card render error is shown in its own region; other cards continue.
- A command error becomes a toast and is thrown to the caller.
- A package validation error is shown in the install form before anything is stored.

### 5. Capabilities

A plugin without `capabilities` is read-only. Add only what the code uses:

```json
"capabilities": ["graph.read", "graph.write", "library.write", "collections.write", "secrets.use:weather", "net.fetch:api.weather.test"]
```

A refused call names the missing capability. The server applies the same rule to the plugin's scoped token. See
[capabilities](Plugin-Security#capabilities).

### 6. Debug the UI

- `api.ui.addPage` gives a real route; open `/ext/<plugin>/<page>`.
- Buttons in passive HTML use `data-command` and optional `data-args` JSON:
  `<button data-command="hello" data-args='[{"name":"Ada"}]'>`.
- Use the application's classes (`page-facts`, `button-row`, `primary`, `muted`, `card`, `empty`, `form-error`,
  `oc-table`) for a native look. `api.ui.addStyles` adds scoped CSS; it cannot load external resources.
- Settings, Library, Inspector and resource-view sections are registered with `addSettingsSection`,
  `addLibrarySection`, `addInspectorSection` and `addResourceView`.
- Dialog input is read from the shared modal and passed to the action command as its first argument.

### 7. Add a Library node

```js
const node = await api.library.ensureNode({
  name: 'Slug',
  code: "node.output.slug = String(node.input.text || '').toLowerCase().replace(/[^a-z0-9]+/g, '-');",
  inputs: ['text'],
  outputs: ['slug'],
  grants: ['graph.read'],
  folder: 'Text',
});
```

The node is saved by the server. Place it on a canvas or declare it in `contributes.library`; it runs after the plugin
is gone. If the node writes a collection or fetches the network, its grants and the project policy must both allow it.
See [Library and collections](Plugin-Reference#library-and-collections).

### 8. Declare server resources

Add `contributes` for collections, Library nodes and a workflow template. The plugin page's **Deploy resources**
button creates them on the active server through the plugin's checked token. It is idempotent per version and per
environment.

A workflow template gets a native Event trigger by default, so it can be run from the canvas or the API with no client:

```bash
curl -X POST http://127.0.0.1:8080/api/projects/<id>/execution?workflow_id=<wf> \
  -H 'X-AgentSys: 1' -H 'Content-Type: application/json' -d '{"wait":true}'
```

### 9. Update the package

1. Change the code; optionally edit its display label.
2. Build again.
3. On the plugin page choose **Update from file…** and pick the new package.

Private data and enabled state are kept. `onUpdate(api, {hook, previousChecksum, checksum})` runs before `activate` when content changes. If replacement content cannot start, the previous package is restored.

### 10. Test it

- `node tools/plugin-pack.js --check .` for the manifest and paths.
- `node tools/plugin-pack.js --validate package.agentsys-plugin.json` for a built file.
- `npm test` for the platform tests.
- For end-to-end behaviour, use the reference tests as a template:
  `tests/browser_plugin_platform.py (integration repository)` installs packages, exercises the UI, switches servers and runs a deployed graph
  with the browser closed.

### Common mistakes

| Symptom | Cause |
|---|---|
| `Module not found in the package` | The path is missing from `files`, is not relative, or has no `.js` |
| `The plugin must export activate(api)` | `main.js` does not assign `exports.activate` |
| `Unknown plugin capability` | A typo or an invented name; the list is closed |
| `Permission denied: graph.write` | The package did not declare it, or the project policy does not allow a node's grant |
| The deployment did nothing | The plugin is disabled, or the package's `contributes` is empty |
| A node shows a permission error | Its `grants` and the project policy must both allow the capability |
| A page is blank | The renderer threw; the error is in the console and the page body |
| An image does not show | Assets must be PNG/JPEG/GIF/WebP and used with `api.asset` in an `<img>` |

Updates adding capabilities require explicit permission approval. The API 1 server issues identity-bound plugin tokens. See the independent [Integration Studio](https://github.com/smoothie-ws/agentsys-client/tree/main/client-plugins/integration-studio)
and [Graph Developer Tools](https://github.com/smoothie-ws/agentsys-client/tree/main/client-plugins/graph-developer-tools) examples.
