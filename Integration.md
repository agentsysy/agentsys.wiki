# Integration workspace

The [agentsys repository](https://github.com/smoothie-ws/agentsys) coordinates the independent Client and Server packages. It contains a local launcher and cross-product tests; it does not contain either product's runtime implementation.

## Why it exists

Unit tests verify each package on its own. Integration checks install the separately built artifacts and test their public boundary together: authenticated HTTP and SSE, CORS, concurrent writes, environment isolation, plugin permissions and resource deployment, plus execution after the browser closes.

Keeping these checks separate lets each product own its source, build and release while tests still catch incompatible API changes.

## Run locally

Build both package artifacts with `npm pack`, then run from this workspace:

```sh
python tools/local.py \
  --server-artifact ../agentsys-server/agentsys-server-0.1.0.tgz \
  --client-artifact ../agentsys-client/agentsys-client-0.1.0.tgz
```

Node.js 22+ and Python are required. Browser scenarios use Playwright 1.57.0:

```sh
pip install playwright==1.57.0
python -m playwright install chromium firefox webkit
node --test tests/integration-boundary.test.js
python tools/artifact-smoke.py
```

Set `AGENTSYS_FULL_UI=1` for editor, UX, plugin security, lifecycle and resource certification scenarios. `AGENTSYS_BROWSER` selects `chromium`, `firefox` or `webkit`. Artifact paths can be overridden with `AGENTSYS_SERVER_ARTIFACT` and `AGENTSYS_CLIENT_ARTIFACT`.

Scenarios use disposable server stores and browser contexts. Plugin fixtures are test inputs, not Client distribution files. CI tests product packages on Node.js 22 and 24 across Linux and Windows, and integration scenarios in Chromium, Firefox and WebKit.
