# Plugin security

This page explains the permission names, enforcement layers and sandbox limits.

## Capabilities

A capability is a permission a plugin package declares and the host and server enforce. A package that declares
nothing is **read-only**. Writes, runs, secrets and network hosts must each be named.

### The list

| Capability | Allows |
|---|---|
| `graph.read` | Read projects, workflows, graph snapshots, search, project defaults, exchange |
| `graph.write` | Create/change projects, workflows, graph nodes, wires, groups, policies, exchange |
| `library.read` | Read Library nodes, resources, node folders |
| `library.write` | Create/change/delete Library nodes and Script nodes, deploy Custom Nodes |
| `collections.read` | Read collection definitions and records |
| `collections.write` | Define collections and create/change/delete records |
| `run.read` | Inspect a live workflow run and its results |
| `run.start` | Start, stop, pause or resume a run, evaluate a node |
| `notifications.read` | Read notifications |
| `notifications.write` | Post and clear notifications |
| `settings.read` | Read preferences and interface state |
| `settings.write` | Change preferences and interface state |
| `secrets.use:<name>` | Use one named server secret in a request body (no wildcard on the name) |
| `net.fetch:<host>` | Make the server fetch that host. `*` may appear inside the host pattern |

Read-only default: `graph.read`, `library.read`, `collections.read`, `run.read`, `notifications.read`,
`settings.read`.

Everything else is refused, including authentication endpoints, diagnostics, the OpenAPI document, unknown routes,
another plugin's secret and server administration. A plugin cannot mint another plugin token.

### Declaration

```json
{
  "manifest": {
    "id": "my-plugin",
    "capabilities": ["graph.read", "library.write", "collections.write", "secrets.use:weather", "net.fetch:api.weather.test"]
  }
}
```

A declaration is validated at install. A typo is an install error, not a silently ignored permission.

### Two checks

#### Host classification

The host decides what a call needs from its **method, path and body**, not from the plugin's label:

| Call | Needs |
|---|---|
| `GET projects`, `GET projects/…/workflow` | `graph.read` |
| `POST/PUT/DELETE projects`, graph edits | `graph.write` |
| `GET resources`, `GET library/…` | `library.read` |
| `POST/PUT/DELETE resources`, `POST library/script-nodes` | `library.write` |
| `GET collections…` | `collections.read` |
| `PUT collections/…`, record writes | `collections.write` |
| `GET projects/…/execution` | `run.read` |
| `POST projects/…/execution`, pause/resume | `run.start` |
| `GET notifications` | `notifications.read` |
| `POST/DELETE notifications` | `notifications.write` |
| `GET settings`, `GET ui-state` | `settings.read` |
| `PUT settings`, `PUT ui-state` | `settings.write` |
| `GET secrets/<name>` | `secrets.use:<name>` |
| `POST net` | `net.fetch:<host>` plus `secrets.use:<name>` for every `{{secret:name}}` in the body |
| `auth/...` | always refused |

A query string or a body cannot turn a read into a write. A body carrying a secret placeholder is classified with
the secret requirement.

#### Server token

When the server supports it, the host exchanges its own credential for a short-lived token scoped to exactly the
plugin's capabilities (`POST /api/auth/plugin-session`). The plugin's calls carry that token. The server applies the
same capability rules to it, so the boundary does **not** rely on the host page being honest. The token:

- is issued only to an authenticated caller;
- expires after one hour by default (server configurable), and is renewed once after expiry;
- is revoked immediately when the plugin is disabled, removed or the environment changes;
- is never written to plugin storage and never exposed to the sandbox.

Plugin operations require identity-bound scoped tokens from the API 1 server. Issuance errors refuse the operation.

### Secrets

A client plugin never receives a secret value. It can:

- read metadata with `api.secrets.present(name)` (for `secrets.use:<name>`);
- write `{{secret:name}}` into a `net` header/body, which the server substitutes after its checks.

The server replaces a secret in the response text with `[REDACTED]` before returning it. A placeholder in a network
URL is refused, because expanding it could move the checked host. This is tested by
the integration workspace?s `tests/browser_plugin_platform.py (integration repository)` (the local endpoint receives the secret in its
Authorization header; the value is not in the plugin page, the plugin record or the graph result).

### Network

`net.fetch:<host>` names a destination. The value may contain `*`; matching is case-insensitive and ignores a trailing
dot. The server's `AGENTSYS_ALLOW_NET` / `allowedNetHosts`, and a project's net policy, narrow it further. Redirects
are refused (a second redirect target would need its own permission). Private, loopback and link-local destinations
can be refused by server policy (`--deny-private-net`). `tests/security.test.js`
cover the server side.

### Honest limits

- Capabilities bound a plugin inside one browser session. An operator who edits the client or calls the API with the
  owner's token is outside the plugin model.
- Installing an untrusted plugin is a real grant: a write capability is a write, and scoped CSS can restyle the
  application.
- The token is a second layer, not a replacement for the host check: both are required for a robust deployment.

## Security

### Threat model

A plugin is untrusted JavaScript installed by the user. It must not be able to:

- read or change the application DOM, cookies, browser storage or the server token;
- reach the network except through a permitted server call;
- read a secret value;
- call another plugin, read its storage or use its token;
- perform an API operation its package did not declare;
- keep working after it is disabled;
- persist a server-side hook or route.

A plugin **is** allowed to do what it declared: a `graph.write` plugin writes graphs, a `net.fetch:host` plugin makes
the server fetch that host, and a plugin with a page can draw in the application's layout. Installing a plugin is a
real grant.

### Layers

#### Sandbox

Each plugin runs in `<iframe sandbox="allow-scripts">` with an opaque origin, one CSS pixel in size, off-screen. It has
no same-origin access: `parent.document`, `localStorage`, `sessionStorage`, cookies and `fetch` are unavailable.

The sandbox document has a restrictive CSP:

```
default-src 'none'; script-src 'unsafe-inline' 'unsafe-eval'; style-src 'unsafe-inline';
img-src data: blob:; font-src data:; media-src data: blob:; connect-src 'none';
frame-src 'none'; child-src 'none'; worker-src 'none'; form-action 'none'; base-uri 'none'
```

The plugin's own code is plain JavaScript loaded from a blob URL, so `'unsafe-eval'` is needed for modules; the frame
cannot use it to load remote code because `connect-src` is `none` and there is no import/network path.

#### Messages

Host ↔ plugin communication is JSON `postMessage`. The host accepts a message only when:

- `event.source === iframe.contentWindow`;
- `event.origin === 'null'` (the opaque blob origin);
- the payload has the `__agentsys: 'plugin'` marker and a known `kind`.

A frame that navigates to a real page changes its origin and is ignored. A message from the application page itself
has a different `source` and is ignored. The plugin side likewise accepts only messages whose `source === parent`.

Pages, cards, settings, inspector content and dialogs are sanitized before insertion: `<script>`, `<style>`, frames,
forms, objects, event-handler attributes, `javascript:`/`vbscript:`/`file:`/HTML data URLs and remote image `src` are
removed. CSS with `@import` or `url(...)` is refused. `data:` images must be PNG/JPEG/GIF/WebP inside an image element.

#### Capability enforcement

The host classifies every request and refuses undeclared capabilities. The server repeats the check on a short-lived
token scoped to the plugin's exact capabilities. The server also enforces its unrestricted families: a plugin token
cannot read diagnostics, the event stream, the OpenAPI contract or authentication, and cannot mint another token.
See [capabilities](Plugin-Security#capabilities).

#### Tokens

- Issued only to an authenticated caller.
- Held in the host page's memory, never written to storage, never sent to the iframe.
- Bounded in count and lifetime; diagnostics count them but never print a value.
- Revoked at the issuing server on disable/remove and on environment switch. A revoked token returns 401 even when a
  valid session cookie is also present.
- A 401 caused by a stale token is refreshed once, then the call fails with a readable error.

#### Secrets

- A plugin never receives a value. `api.secrets.present` returns metadata only.
- `{{secret:name}}` substitution happens on the server after capability checks.
- A secret in a network URL is refused.
- A response is scrubbed of every stored secret placeholder value before it returns.
- Stored secrets are not listed with values; `GET /api/secrets/<name>` returns `{name, present}`.

#### Isolation between plugins

- One iframe per plugin, one message listener per iframe, one scoped token per plugin.
- Storage is namespaced by plugin and environment; the sandbox cannot name another namespace.
- `api.commands.execute` accepts only this plugin's own command name.
- Resource ownership: a deployed Library node may be updated only by the plugin tag that owns it.
- Host bookkeeping (`__agentsys:` storage keys) is unreachable from `api.storage`.

#### Shutdown

Disabling or removing a plugin:

1. sets the sandbox to stopping, so a request already in flight from `deactivate` is refused;
2. runs `deactivate` (and `onUninstall` on removal) with a 3-second bound;
3. revokes the token;
4. removes the iframe (killing timers, listeners, workers and pending promises), the message listener, the blob URL,
   every UI registration, styles and commands;
5. leaves private data on disable/reload; deletes it on uninstall;
6. never deletes server data implicitly.

A plugin command that never answers is stopped after 20 seconds; a failed activation is reported and other plugins
continue.

### Independent security tests

| Check | Test |
|---|---|
| Iframe sandbox attribute, no same-origin access | `tests/browser_plugin_security.py (integration repository)` |
| CSP blocks direct fetch and image beacons | `tests/browser_plugin_security.py (integration repository)` |
| HTML sanitizer (SVG script, obfuscated `javascript:` link) | `tests/browser_plugin_security.py (integration repository)` |
| Host refuses write/net/secret/auth/foreign command/notification | `tests/browser_plugin_security.py (integration repository)` |
| Scoped token enforcement with the host layer bypassed | `tests/browser_plugin_security.py (integration repository)`, `tests/security.test.js` |
| Token expiry, revocation, bounded count | `tests/security.test.js` |
| Forbidden operations after disable | `tests/browser_plugin_platform.py (integration repository)` |
| Sandbox escape, storage, session, traversal, forged result, popup | `tests/browser_plugin_platform.py (integration repository)` (Plugin E) |
| Secret not in iframe, page, package or result | `tests/browser_plugin_platform.py (integration repository)` (Plugin D) |
| Message from the page is ignored | `tests/browser_plugin_platform.py (integration repository)` |
| Cross-plugin command/data isolation | `tests/browser_plugin_security.py (integration repository)`, Plugin E |
| Network allowlist and private-address policy | `tests/security.test.js` |

### Not guaranteed

- A user who modifies the client, or uses the owner's API token directly, is outside this model.
- Scoped CSS can restyle the application; install trusted packages.
- A plugin page can display anything it likes inside its own region; sanitization prevents script, not misleading text.
- The package checksum is not a signature. There is no marketplace and no remote auto-install in this cycle; packages
  are imported from a local file chosen by the user.
- A remote endpoint that transforms a secret (for example, returns it base64-encoded or split) can defeat the
  literal-value scrubber. The plugin never receives the stored value, but an untrusted endpoint can leak a derived
  value; treat a permitted host as trusted for the secrets you send to it.

### Passive content boundary

Plugin HTML keeps `data-command` and `data-args` for its own command buttons; other `data-*` attributes are
removed before insertion. In particular, a package cannot forge `data-ext-command` or host menu/action attributes.
The host decorates a validated command with the owning plugin id. Templates, active SVG elements, MathML and
media elements are removed. Static SVG shapes and packaged raster images remain supported.

Inline styles and `addStyles` reject CSS escapes, comments and resource-loading constructs (including
`image-set`), in addition to `url`, imports and expressions. This deliberately narrows CSS syntax to prevent
obfuscated network loads. Plugin styles can still affect application presentation; install only trusted UI packages.

### Identity and ownership

Scoped tokens are bound to the host-supplied plugin identity, verified again on the server.
Unsupported or identity-unaware servers fail closed; there is no owner-session fallback.
Library definitions are shared reads, but scoped mutation requires the verified owner.
Collections and ordinary projects remain shared data under their family capabilities.
See [architecture](Plugin-Reference#architecture) and [Library deployment](Plugin-Reference#library-and-collections) for storage URL binding and resource safeguards.
