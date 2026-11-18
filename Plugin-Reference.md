# Client plugins

Plugin API 1 and package format 1. The public TypeScript contract is [agentsys-plugin.d.ts](https://github.com/smoothie-ws/agentsys-client/blob/main/sdk/agentsys-plugin.d.ts).

- [Architecture](#architecture)
- [API](#api)
- [Manifest](#manifest)
- [Lifecycle](#lifecycle)
- [UI](#ui)
- [Library and collections](#library-and-collections)

For permissions and capability enforcement, see [Plugin security](Plugin-Security). For building and publishing, see [Plugin SDK](Plugin-SDK).

## Architecture

### The boundary

```
Browser (client)                                     Server
┌──────────────────────────────────────────┐         ┌─────────────────────────────┐
│ Plugins page / plugin store               │         │ API routes                  │
│  localStorage: packages, enabled state    │         │  capabilities on every call │
│  per-environment private storage          │         │  short-lived plugin tokens  │
│              │                            │         │  secrets, net egress policy │
│              ▼                            │  HTTPS  │              │              │
│ Extension host                            │ ──────► │              ▼              │
│  manifest/dependency checks               │         │ JSON data: projects,        │
│  one sandboxed iframe per plugin          │         │ workflows, Library nodes,   │
│   opaque origin, CSP, no DOM/token        │         │ collections, notifications  │
│  postMessage bridge ── capability layer   │         │                             │
│  scoped token per plugin                  │         │ Graph runtime executes      │
│  UI registries, lifecycle hooks           │         │ saved Script nodes          │
└──────────────────────────────────────────┘         └─────────────────────────────┘
```

The client is a static application. Plugins are data in `localStorage`, not files served by the server. The server
sees only the ordinary API calls a plugin makes. A package cannot install a server route, hook or background process.

### Parts

#### Package store — `js/plugin-store.js`

- Keeps at most 50 packages, validates every field and replaces matching IDs and refuses unsafe paths.
- Keeps the enabled state, the installed and updated timestamps, the activated content checksum.
- Provides private storage scoped by plugin **and active environment**. Host bookkeeping uses a reserved key a
  sandbox cannot read or write.
- Exports a package in the distributable format. It never executes code.

#### Manifest contract — `js/plugins.js`

Pure validation shared by the browser, the pack tool and the tests:

- display metadata and dependency IDs;
- package format 1, safe relative module paths and size limits;
- dependency IDs and dependency cycles;
- deterministic checksums and export/import round trips.

#### Extension host — `js/plugin-host.js`

- Starts every enabled plugin in its own `<iframe sandbox="allow-scripts">` with an opaque origin and a restrictive
  CSP. The frame is one CSS pixel and off-screen.
- Dispatches checked host calls from the public `api`: requests, storage, settings, commands, UI contributions,
  Library/collection/workflow helpers, network and secret metadata.
- Owns lifecycle: activation context (`install`, `update`, `activate`), `deactivate`, `onUninstall`, cleanup and
  failure recovery.
- Owns live sandboxes and one error map. Commands, explicit links and styles are removed with their owner.

#### Isolated SDK program — `js/plugin-host.js`

Builds the opaque iframe document from serialized package/lifecycle configuration. Module loading, SDK helpers
and plugin-side invocation handlers run inside that document. They cannot close over host state. The host-facing
interface is only `PluginFrame.document(plugin, context)`; the public plugin SDK remains unchanged.

#### Rendered contributions — `js/plugin-host.js`

One registration list owns pages, Library sections, resource views, home cards, settings and Inspector sections.
Page/navigation/section lists are derived rather than independently synchronized. Each record uses only its
owner's `invoke` and `checkedRequest` capabilities. Resource views cannot fetch records through an operator
credential. Cleanup removes all projections by removing the owner's records.

#### Passive content ? `js/plugin-host.js`

HTML/CSS sanitization and own-command decoration are separate from lifecycle/RPC. Packages cannot provide host
action attributes. See [UI](Plugin-Reference#ui) for the supported passive syntax.

#### Capability layer — `js/plugins.js`

Classifies each API call from its method, path and body (not from the plugin's label) and rejects one the package did
not declare. The server repeats the check on a scoped token.

#### Scoped plugin tokens

The host exchanges its own credential for a short-lived token limited to the plugin's capabilities
(`POST /api/auth/plugin-session`). Requests made with it are enforced by the server. Disabling or removing a plugin
revokes its token immediately; a server switch revokes tokens at the server that issued them and never sends them to
the next environment. See [capabilities](Plugin-Security#capabilities) and [security](Plugin-Security#security).

#### Resource deployment — `js/plugins.js`

Turns a package's `contributes` section into ordinary server data, idempotently and per environment:

- collection definitions (records are never rewritten or deleted);
- Script-backed Library nodes owned by the plugin, updated in place when content changes;
- a workflow project, a workflow and its Library nodes, usually with a native Event trigger.

The deployed graph is saved by the server. Running it needs no client, plugin host or plugin token.

### Dependency direction

- A plugin never imports application internals. It receives `api` and uses `api.request` or the helpers built on it.
- The application never imports plugin code. It starts a sandbox and exchanges JSON messages.
- The server does not know that a Library node came from a plugin. It validates and runs it like any other node.
- The shared rules live in `js/model.js` and `js/plugins.js`; the
  server and the client use the same capability grammar.

### State ownership

| State | Owner | Scope |
|---|---|---|
| Package source, modules, assets | Browser (`localStorage`) | Client |
| Enabled state, dependency decisions | Browser | Client |
| Plugin private values (`api.storage`) | Browser | Client **and** environment |
| Deployment record | Browser (host key) | Client **and** environment |
| Collections, Library nodes, workflows, records | Server | Server |
| Secrets | Server | Server |
| Scoped token | Browser memory | One plugin, one server, minutes |

This split is why two servers can hold different deployments of the same plugin and why a browser can hold a package
that no server has ever seen.

## API

The SDK is the object passed to `activate(api)`. There is no package to import at runtime: AgentSys injects `api` into
the sandbox. TypeScript declarations live in [`agentsys-plugin.d.ts`](https://github.com/smoothie-ws/agentsys-client/blob/main/sdk/agentsys-plugin.d.ts); plain
JavaScript is supported without a build step.

### Module shape

```js
exports.activate = async api => {
  // registrations, commands, requests
};

exports.deactivate = async api => {};
exports.onInstall = async (api, context) => {};
exports.onUpdate = async (api, context) => {};
exports.onUninstall = async (api, context) => {};
```

A package's main file may use `require('./relative')`. Only `.js` and `.json` files from the same package are
available; there is no `node_modules`, no network `require` and no external module. `module.exports` works as in
CommonJS.

`activate` may also return a cleanup function. It runs on disable, reload and uninstall, after `deactivate` when both
exist.

`activate` throwing rejects the activation. The plugin is marked failed, the rest of the client keeps working, and the
Plugins page offers **Try again**. An update that fails is rolled back to the previous package.

### `api` members

| Member | Returns | Purpose |
|---|---|---|
| `api.id`, `title`, `description`, `icon`, `version`, `api` | values | Package metadata |
| `api.capabilities` | `string[]` | The capabilities granted to this plugin |
| `api.manifest` | object | The safe subset of the manifest (`id`, `name`, `version`, `api`, `capabilities`, `icon`) |
| `api.signal` | `AbortSignal` | Aborted when the plugin stops; observe it in long work |
| `api.log(...args)` | — | Host console, prefixed with the plugin id |
| `api.asset(name)` | data URI | An image bundled in `assets` |
| `api.assets()` | object | All bundled images |
| `api.request(method, path, body?, query?)` | JSON | One checked API call; `path` is relative to `/api` |
| `api.storage.get/set/remove` | JSON | Private values, scoped by plugin and active server |
| `api.settings.get/set` | JSON | A settings object in the same private storage |
| `api.commands.register(id, handler, meta?)` | promise | A command callable from UI and `execute` |
| `api.commands.execute(id, ...args)` | any | Only this plugin's own commands |
| `api.ui.*` | promises | Interface contributions, dialogs, toasts, navigation |
| `api.library.*` | JSON | List, create, ensure and update Script-backed Library nodes |
| `api.collections.*` | JSON | Generic Collections CRUD with versions |
| `api.workflows.*` | JSON | Projects, workflows and node placement |
| `api.net.fetch(spec)` | `{status, text}` | A checked server-side HTTP request |
| `api.secrets.present(name)` | `{name, present}` | Secret **metadata**; never the value |
| `api.env.info()` | `{id,name,url,status,protocol}` | The active environment |
| `api.onDidChange(listener)` / `api.on('change', listener)` | unsubscribe | Server change keys |

### Requests

```js
const projects = await api.request('GET', 'projects');
const made = await api.request('POST', 'projects', {name: 'From a plugin'});
const page = await api.request('GET', 'collections/notes/records', undefined, {limit: 20});
```

`api.request` is capability checked twice:

1. the host classifies the call as a read or write in one family and refuses it with a message naming the missing
   capability;
2. the host attaches the plugin's scoped token; the server applies the same capability rules to that token.

Authentication endpoints (`auth/...`) are always refused. Redirects, private addresses, secrets and network hosts
follow the server's own policies.

Errors reject with a message that can be shown to a person. Do not catch and ignore a capability error: fix the
manifest or the call.

### Storage and settings

```js
const count = (await api.storage.get('count', 0)) + 1;
await api.storage.set('count', count);
const settings = await api.settings.get();
await api.settings.set({...settings, colour: 'blue'});
```

Values are JSON, at most 100 KB each. A key beginning `__agentsys:` is reserved for the host. Storage is separated by
plugin **and by server**: switching environments does not show values from the previous one.

### Commands

```js
api.commands.register('say', async (name = 'there') => {
  api.ui.toast(`Hello, ${name}`);
  return {name};
}, {title: 'Say hello', icon: 'sparkles', order: 10});
```

A command may be called from a toolbar button, a menu item, a page button (`data-command="say"`) or
`api.commands.execute('say', 'Ada')`. A foreign command (`other-plugin:say`) is refused.

Command return values are sent back as JSON. Page/card/inspector renderers return HTML strings instead.

### UI in passive HTML

A renderer returns a string. The host sanitizes it and inserts it into its own DOM. Scripts, frames, forms, event
handler attributes, external images and `javascript:` URLs are removed. The page cannot reach the application DOM.

Buttons may call a command:

```html
<button type="button" data-command="say" data-args='["Ada"]'>Say hello</button>
```

Use the application's classes (`page-facts`, `button-row`, `primary`, `muted`, `card`, `empty`, `form-error`,
`oc-table`) so a plugin looks native. Add scoped CSS with `api.ui.addStyles`; `@import` and `url(...)` are refused.

### Helpers as the stable contract

Prefer the helpers over raw paths:

```js
const node = await api.library.ensureNode({name: 'Slug', code: '...', outputs: ['slug']});
const records = await api.collections.records('notes', {limit: 50});
const made = await api.collections.create('notes', {title: 'First'});
await api.collections.update('notes', made.id, {...made.data, title: 'Second'}, made.version);
```

They compose the same public API and inherit the same capability checks. A plugin never needs an internal module of
the application.

### Contract

`api.api` is **1**. Packages use format **1**. Unsupported contracts are refused before activation. Dependencies name plugin IDs; content checksums select lifecycle hooks.

## Manifest

Plugin API `1` and package format `1` are the initial contracts. A distributable JSON package has this shape:

```json
{
  "format": 1,
  "manifest": {
    "id": "com.example.notes",
    "name": "Notes",
    "version": "0.1.0",
    "api": 1,
    "capabilities": ["collections.read", "collections.write"],
    "dependencies": ["core-tools"]
  },
  "main": "main.js",
  "files": {"main.js": "exports.activate = api => {};"},
  "assets": {},
  "contributes": {"collections": [], "library": [], "workflows": []}
}
```

`id` is stable and matches `[A-Za-z0-9][A-Za-z0-9._-]{0,79}`. `name` is a display name up to 120 characters. `version` is a display label, default `0.1.0`; it does not select code, order updates or restrict dependencies. `api` is exactly `1`. Dependencies are a list of at most 20 plugin IDs; missing, disabled or cyclic dependencies block activation. Optional metadata includes description, icon, author, license and homepage.

Capabilities name every allowed operation. Omitting them gives read-only access. See [capabilities](Plugin-Security#capabilities).

`main` defaults to `main.js` and must exist in `files`. Files are package-local JavaScript or JSON: relative `/` paths with no dot segments, drive letters or backslashes. A file is at most 400 KB, the package 900 KB. Modules use package-local `require('./relative')`.

Assets accept PNG, JPEG, GIF and WebP as base64 data, up to 24 images and 200 KB each. `api.asset(id)` returns the image. Contributions declare collections, Library nodes and workflow templates; they deploy only when requested. See [Library deployment](Plugin-Reference#library-and-collections).

The packer exports an FNV-1a checksum for content identity and accidental-edit detection. It is not a signature. Browser records use normalized `formatVersion: 1`; unsupported package or API contracts are refused.

## Lifecycle

Install validates the first package/API contract, capabilities and dependency IDs, then stores the package in this browser. Installing the same ID replaces its content, preserving private data and enabled state. Expanded permissions require approval.

Activation uses package checksums. First activation runs `onInstall`, then `activate`. Replacing content runs `onUpdate`, then `activate`, even when its version label is unchanged. Unchanged content runs `activate` alone. A failed replacement restores the previous package.

```js
exports.onInstall = async (api, context) => {};
exports.onUpdate = async (api, context) => {};
exports.activate = async api => {};
exports.deactivate = async api => {};
exports.onUninstall = async (api, context) => {};
```

The lifecycle context is `{hook, previousChecksum, checksum}`. Hooks may perform private data operations; they return no persisted version counter. `activate` may return a cleanup function.

Disable runs cleanup and `deactivate`, removes registrations and the sandbox, aborts work and revokes scoped authority. Reload stops the sandbox and activates the same package. Uninstall runs `onUninstall` and cleanup, then removes the package and its environment-scoped private storage; ordinary server resources remain. Recovery retries a failed activation.

Dependencies activate first. Missing, disabled or cyclic dependencies block activation. Disabling a dependency stops its dependants. Dependencies provide ordering and availability; they do not grant access to another plugin's storage or commands.

Lifecycle hooks have bounded deadlines. A hanging or throwing plugin is stopped; unrelated plugins and the editor continue. Each plugin owns its commands, pages, styles and registrations. Private storage is scoped to plugin ID, saved environment ID and exact server URL.

## UI

A plugin extends the interface through declarations, not by editing the application DOM. Each registration belongs to
one sandbox and is removed when the plugin stops. Renderers return passive HTML; the host sanitizes it and inserts it
into its own layout, so the application's design system (classes, colours, spacing, focus states) applies.

### Pages and navigation

```js
api.ui.addPage({
  id: 'overview',
  title: 'Overview',
  description: 'What this plugin shows',
  icon: 'chart',
  order: 10,
  nav: true,
  render: async context => `<h2>Overview</h2><p>${api.ui.escape(api.id)}</p>`,
});
```

- The page is at `/ext/<plugin>/<page>`.
- `nav: false` hides the sidebar entry; `addSidebarItem` adds a separate link.
- `render` may return HTML, an element, or a promise of either. It receives the route context as plain JSON.
- `api.ui.pageHref(id)` returns the path for a link.

`addSidebarItem({id, title, icon, href?, page?, order?})` accepts either a client path (`/library`) or a registered
page id. External and `javascript:` URLs are refused at registration.

### Toolbar, menus and commands

```js
api.commands.register('hello', name => api.ui.toast(`Hello ${name}`), {title: 'Say hello', icon: 'sparkles'});
api.ui.addToolbarButton({id: 'hello', command: 'hello', title: 'Say hello', icon: 'sparkles'});
api.ui.addMenuItem('section:plugins', {label: 'Say hello', command: 'hello', icon: 'sparkles'});
api.ui.addContextMenu({label: 'Greet the selection', command: 'hello', args: [{name: 'selection'}], order: 40});
```

Known menus:

| Menu | Appears on |
|---|---|
| `canvas:add` | The canvas Add menu |
| `canvas:selection` | The canvas selection/context menu |
| `library:resource` | A Library node's “⋯” menu |
| `nodes:` / `folder:<path>` | Library nodes and group menus |
| `resource:<id>` | One Library node |
| `section:library`, `section:projects`, `section:plugins`, `section:settings` | Section menus |
| `plugin:<id>` | A plugin card/page menu |
| `ext:<plugin>:<page>` | A plugin page menu |

A menu command receives the menu's context as its first argument: `{type, id, resource?, project?, workflow?,
folder?, section?, plugin?, selection?}`. `canvas:add` receives `{project, workflow, point}`; `canvas:selection`
receives `{project, workflow, selected}`.

The same command can be a button in passive HTML:

```html
<button type="button" data-command="hello" data-args='[{"name":"Ada"}]'>Say hello</button>
```

Only this plugin's commands are accepted; `other-plugin:hello` is refused.

### Dashboard cards

```js
api.ui.addHomeCard({id: 'stats', title: 'Stats', icon: 'chart', render: async () => '<p class="muted">3 items</p>'});
```

Cards are drawn in the dashboard's grid with the application card styles. A failing card shows an error in its own
body; other cards and the page continue.

### Settings

```js
api.ui.addSettingsSection({
  id: 'preferences',
  title: 'My plugin',
  description: 'Settings stored by the plugin',
  render: async () => '<button type="button" data-command="reset">Reset</button>',
});
```

Sections are appended to the application Settings page, outside the application's own autosaving form. Use
`api.settings` for values and commands for changes.

### Inspector

```js
api.ui.addInspectorSection({
  id: 'node-info',
  title: 'Node info',
  when: 'any', // or "node" or "complex"
  render: ({node, selection, project, workflow}) => `<p>${api.ui.escape(node?.name || 'nothing')}</p>`,
});
```

Sections appear in the Inspector of the selected node, after the application's own properties. `when: "node"` limits
the section to ordinary nodes; `"complex"` to Complex Nodes.

### Library sections and custom resource views

```js
api.ui.addLibrarySection({
  id: 'notes',
  title: 'Notes',
  icon: 'database',
  render: async () => '<h2>Notes</h2>',
});
```

A Library section is a normal plugin page shown in the Library overview and in the Library navigation. Use
`api.library.list()` and `api.collections.*` for its content.

```js
api.ui.addResourceView({
  id: 'note-table',
  title: 'Note table',
  collection: 'notes',
  sidebar: true,
  render: ({records, total}) => `<table>...</table>`,
});
```

A resource view is a page at `/ext/<plugin>/view-<id>` that the host fills with the collection's records (up to 200)
before calling `render`. This is the supported way to give a collection a custom UI without direct DOM access.

### Dialogs

```js
const answer = await api.ui.showDialog({
  title: 'Endpoint',
  body: '<label class="field"><span>URL</span><input name="url" value="http://127.0.0.1:8791"></label>',
  actions: [{label: 'Save', id: 'save', command: 'save-url', variant: 'primary'}],
});
// answer = {action: "save", values: {url: "..."}, result: <command result>}
```

The dialog's form values are passed as the first command argument. `api.ui.closeDialog()` closes it. The dialog is the
application's modal, so focus, Escape and the close button behave natively.

### Notifications, toasts and navigation

```js
await api.ui.notify({title: 'Done', body: 'The import finished', level: 'success'}); // needs notifications.write
api.ui.toast('Saved');
api.ui.navigate('/plugins');
api.ui.refresh();
```

`notify` is a server write. `toast` is local. `refresh` redraws the current page.

### Styles

`api.ui.addStyles(css)` appends scoped CSS to the page. `@import`, `url(...)`, `expression(...)` and `javascript:` are
refused, so a plugin cannot load a remote resource through CSS. The style node is removed with the plugin.

### What a plugin cannot do

- It cannot access the application DOM, `document`, `window.parent.document`, `localStorage`, `sessionStorage`,
  cookies or the server token.
- It cannot inject scripts, frames, forms, event-handler attributes, external images or unsafe URLs; the host
  sanitizer removes them.
- It cannot register a server route.
- It cannot use another plugin's command, storage or token.

See [security](Plugin-Security#security) and the integration test fixture `reference-ui-showcase`, which registers every
extension point.

### Passive content boundary

Plugin HTML keeps `data-command` and `data-args` for its own command buttons; other `data-*` attributes are
removed before insertion. In particular, a package cannot forge `data-ext-command` or host menu/action attributes.
The host decorates a validated command with the owning plugin id. Templates, active SVG elements, MathML and
media elements are removed. Static SVG shapes and packaged raster images remain supported.

Inline styles and `addStyles` reject CSS escapes, comments and resource-loading constructs (including
`image-set`), in addition to `url`, imports and expressions. This deliberately narrows CSS syntax to prevent
obfuscated network loads. Plugin styles can still affect application presentation; install only trusted UI packages.

## Library and collections

A client plugin can add a Library section, create reusable Custom Nodes, define collections and compose a workflow
template. The server stores and runs all of it without the plugin.

### Library sections

```js
api.ui.addLibrarySection({
  id: 'pack',
  title: 'Library Pack',
  description: 'Nodes and a workflow template',
  icon: 'library',
  render: async () => {
    const nodes = (await api.library.list()).filter(item => item.payload.plugin?.id === api.id);
    return `<h2>Library Pack</h2><ul>${nodes.map(node => `<li>${api.ui.escape(node.name)}</li>`).join('')}</ul>`;
  },
});
```

The section appears in the Library overview and in the Library navigation. Its content is drawn by the plugin's
renderer; the nodes it lists are ordinary server resources.

### Creating a Custom Node

```js
const node = await api.library.createNode({
  name: 'Slug',
  code: "node.output.slug = String(node.input.text || '').toLowerCase().replace(/[^a-z0-9]+/g, '-');",
  inputs: ['text'],
  outputs: ['slug'],
  grants: ['graph.read'],
  folder: 'Text',
  description: 'A reusable slug node.',
});
```

`createNode` calls `POST /api/library/script-nodes`, which builds a normal Script-backed Custom Node. Its id is
returned. `ensureNode` returns a node with the same name when one exists, so installing twice does not duplicate it.
`updateNode(id, spec)` replaces a node **only when this plugin owns it**; a user's node is refused by the server.

Nodes are owned through a `plugin` tag in their payload: `{id, name, version, checksum}`. The tag is not a security
boundary; the server also requires the caller's `library.write` capability and, for an update, that the tag's id
matches.

A node created this way is a graph with a Script. It is saved and versioned by the server and has no dependency on the
plugin after the call.

### Custom Node code

The code of a Script runs inside the server's graph runtime. It can use the ordinary Script API:

```js
// Read data; every call is checked against the node's grants and the project policy.
const notes = await agentsys('GET', 'collections/notes/records');
const made = await agentsys('POST', 'collections/notes/records', {data: {text: 'from a node'}});
const response = await agentsys('POST', 'net', {url: 'https://example.test/', headers: {Authorization: '{{secret:api-key}}'}});
node.output.id = made.id;
node.display('stored ' + made.id);
```

The `grants` list on the node is its request budget. The enclosing project policy must also allow a capability; a new
project starts with `graph.read` only, so a node that writes collections needs a project that allows
`collections.write`. Deployment never changes a project's security policy.

### Workflow templates

A package can declare a template instead of (or in addition to) creating nodes at runtime:

```json
"contributes": {
  "library": [{"name": "Greeting", "code": "node.display('Hello');"}],
  "workflows": [{"name": "Demo flow", "project": "My pack", "nodes": [{"library": "Greeting"}]}]
}
```

**Deploy resources** creates the project if needed, creates the workflow, places each named Library node and adds a
native Event trigger wired to the placed nodes (`run: false` skips the trigger). Redeploying the same content is
idempotent; new content updates the plugin's own nodes in place. The deployment record remembers project, workflow,
node and event ids per environment.

The template is ordinary graph data. When saved, the server can run it from its own runtime with no client and no
plugin, which is the required boundary. the integration workspace?s `tests/browser_plugin_platform.py (integration repository)` prove it:
the browser is closed and the plugin uninstalled, then a plain HTTP request starts the workflow.

### Generic Collections

The server has a generic JSON collection API; it gives no meaning to the fields.

```js
await api.collections.define('notes', {
  title: 'Notes',
  schema: {type: 'object', properties: {title: {type: 'string'}}, required: ['title']},
});
const list = await api.collections.records('notes', {limit: 20});
const made = await api.collections.create('notes', {title: 'First'});
const updated = await api.collections.update('notes', made.id, {title: 'Second'}, made.version);
await api.collections.remove('notes', made.id);
```

- Names are lower-case letters, digits and `-`.
- Records are JSON objects, at most 1 MB, 10,000 per collection.
- The definition schema supports `type`, `properties`, `required`, `enum`, `items`, `maxLength` and
  `additionalProperties`.
- Each write returns a version. Send the version read with the record as `if_version` to make the next write
  conditional; a stale version is `409 conflict`.
- A schema update keeps records. A collection delete needs `?force=1` when records exist.
- Concurrent writes from two tabs are resolved by the version, not last-write-wins silently.

A resource view can render records:

```js
api.ui.addResourceView({
  id: 'notes',
  title: 'Notes',
  collection: 'notes',
  sidebar: true,
  render: ({records, total}) => `<h2>${total} notes</h2>`,
});
```

### Deploying declared resources

The plugin page's **Deploy resources** button runs `plugin-deploy.js` through the plugin's checked token:

| Contribution | Operation | User data |
|---|---|---|
| Collection | `PUT /api/collections/<name>` | Existing records are never rewritten; `strategy: "update"` changes the definition only |
| Library node | create, or update its own node in place | Other nodes and copies already placed on canvases are untouched |
| Workflow | create project/workflow, place nodes, add trigger | Existing project/workflow names are adopted with a warning; graphs are not deleted |

Deployment is per environment. The record is `{environment, plugin, version, collections, library, workflows}` in a
host-only storage key. Switching servers and deploying again creates new ids on the other server; forgetting the
record does not delete server data.

### Uninstall

Removing the plugin deletes the package and its browser values. It does **not** delete collections, Library nodes,
workflow templates or records. They are ordinary data, shared with the rest of the application, and the plugin page
says so before removal.
