# Development

The products have separate repositories, package builds and test suites. Use Node.js 22 or 24.

## Server

```sh
cd agentsys-server
npm test
npm pack
```

The Server has no npm runtime dependencies. Its package contains the CLI, API server, runtime and OpenAPI specification. Use an empty temporary directory for tests that start a Server.

## Client

```sh
cd agentsys-client
npm test
npm run build
npm pack
```

The static output is `dist/client`. The optional npm package includes the local static-file CLI. Browser checks use Playwright and run in Chromium, Firefox and WebKit in CI.

## Cross-product integration

Use the [integration workspace](Integration) to install and exercise exact Server and Client artifacts together. This verifies behavior that spans both products.

## Ownership rules

- Keep Server data, authentication, permissions and execution in the Server repository.
- Keep browser UI, environment state and plugin hosting in the Client repository.
- Communicate between products through the public Web API and documented data formats.
- Avoid shared executable runtime packages; conformance fixtures can validate behavior without coupling implementations.
- Keep generated packages, build output, local data and test reports out of commits.
