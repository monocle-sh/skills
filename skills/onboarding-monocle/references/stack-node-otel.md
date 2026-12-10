# Configure Node.js with `@monocle.sh/node`

Use `@monocle.sh/node` for Node.js 20+ servers without a framework-specific Monocle agent, including NestJS, Express, Fastify, Hono, and Next.js (Node.js runtime). Use `@monocle.sh/adonisjs-agent` for AdonisJS, and keep an existing `@monocle.sh/effect-agent` integration when the application uses Effect.

`@monocle.sh/node` requires a Node.js runtime running OpenTelemetry `NodeSDK`. Non-Node runtimes such as Next.js Edge Runtime, Cloudflare Workers, and native Bun or Deno runtimes are not supported.

## Set up the SDK

1. Install `@monocle.sh/node` with the project's package manager. Install `@opentelemetry/sdk-node` as well when the app does not already depend on it (it is an optional peer dependency). `@monocle.sh/node` loads exporters, processors, and resources from the installed `@opentelemetry/sdk-node`, so both OTel `0.2xx/2.x` (`@opentelemetry/api` `1.9.x`) and OTel `0.300+/3.x` (`@opentelemetry/api` `1.10+`) work without package-manager overrides.
2. Add the OpenTelemetry instrumentations the application uses (such as `@opentelemetry/instrumentation-http` or `@opentelemetry/auto-instrumentations-node`), keeping them on the same OTel major line as `@opentelemetry/sdk-node` so logger and trace correlation share one `@opentelemetry/api` version. For `@opentelemetry/instrumentation-pg`, set `ignoreConnectSpans: true`, or Monocle lists connection spans as queries. For Monocle ecosystem packages (`@monocle.sh/instrumentation-mastra/integration`, `bullmq`, `vercel-ai`, `clickhouse`, `bentocache`), pass them via `integrations`.
3. Choose one initialization mode and load it before application code (for example `node --import ./instrumentation.mjs app.mjs`). Under strict ESM loaders, register `@opentelemetry/instrumentation/hook.mjs` with `node:module`'s `register()` before importing application modules.

### New OpenTelemetry setup (`Monocle.init`)

`await Monocle.init(...)` starts a Monocle-configured `NodeSDK` (with gzip-compressed OTLP HTTP exporters outside `dev` mode), enables Monocle integrations, starts host metrics (`hostMetrics: false` to disable), registers `uncaughtException` and `unhandledRejection` handlers (`captureUnhandledErrors: false` to disable), and flushes telemetry on `SIGTERM`, `SIGINT`, and `beforeExit`. Do not add duplicate `SIGTERM` or `SIGINT` shutdown handlers when using `Monocle.init()`.

- Pass `dsn: process.env.MONOCLE_DSN` (or rely on the `MONOCLE_DSN` fallback) and `environment`.
- For local Monocle Studio without a DSN, pass `dev: true` or set `MONOCLE_DEV=true` (uncompressed OTLP to `http://localhost:4200`, 100ms batch delay, 1s timeout).
- When all configuration lives in environment variables, preload directly with `node --import @monocle.sh/node/register app.mjs`.
- Pass `sampling(ctx)` using `Monocle.Sample.always()`, `Monocle.Sample.never()`, `Monocle.Sample.rate(n)`, and `.keepErrors()` when trace sampling is requested.

### Existing OpenTelemetry setup (`@monocle.sh/node/otel`)

When the application already constructs a `NodeSDK`, import `otelOptions` from `@monocle.sh/node/otel` and pass the existing options as the second argument: `otelOptions(monocleOptions, existingSdkOptions)`. This merges `resource`, `spanProcessors` (keeping `SamplingSpanProcessor` last and preserving an existing `traceExporter`), `logRecordProcessors`, and `metricReaders` without overwriting existing pipelines.

- For Monocle integrations in this mode, call `const integrations = await startIntegrations([...], { sampling })` from `@monocle.sh/node/otel` before `new NodeSDK(...)`, pass `integrations` into `otelOptions(...)`, and call `await integrations.stop()` during shutdown.
- Call `startHostMetrics()` and `registerProcessErrorHandlers()` from `@monocle.sh/node/otel` after `sdk.start()` when needed.
- For pipelines that do not construct a `NodeSDK` (such as `@vercel/otel` or a standalone `NodeTracerProvider`), import `resolveOtlpConfig()`, `UserContextProcessor`, and `ExceptionDebugIdsProcessor` from `@monocle.sh/node/otel`.

## Attribute users

Call `Monocle.setUser({ id, email, name })` after authentication resolves. It writes `user.*` attributes onto the active span, the local root span, and the enclosing `SERVER` span. `UserContextProcessor` copies the request user onto failing child spans and exception reporter logs without leaking across concurrent requests.

## Report errors and messages

Report unexpected 5xx failures once from the framework's error boundary (such as an Express error middleware, Fastify `setErrorHandler`, Hono `app.onError`, or a NestJS filter extending `BaseExceptionFilter`) with `await Monocle.captureException(err, ctx)`. Use `await Monocle.captureMessage(message, levelOrContext)` for explicit messages, and call `await Monocle.flush()` in serverless handlers before the runtime freezes. Do not report expected 4xx errors.

`@monocle.sh/node` emits reporter logs (`monocle.log.source=exception_reporter`) through whichever global log registry the running SDK populated (`@opentelemetry/api` >= 1.10 or `@opentelemetry/api-logs`) and attaches `monocle.exception.debug_ids` when source maps are injected via `@monocle.sh/sourcemaps` or `@monocle.sh/cli`.

## Server analytics

When the user enables Analytics, offer server-side `track({ name, site, properties })` from `@monocle.sh/node/analytics` for backend operations that have no browser session. Pass the monitored hostname as `site` (lowercase hostname without scheme, port, or path) and keep `properties` flat and non-identifying.

## Keep logs

Use the existing logger's OpenTelemetry instrumentation (such as `@opentelemetry/instrumentation-pino` or `@opentelemetry/instrumentation-winston`). `NodeSDK` does not forward `console.*`. Keep console, file, and remote destinations intact.

## Sources

- [Monocle Node.js SDK](https://monocle.sh/docs/sdks/nodejs)
- [OpenTelemetry Node.js](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/)
- [OpenTelemetry JavaScript exporters](https://opentelemetry.io/docs/languages/js/exporters/)
- [HTTP instrumentation options](https://github.com/open-telemetry/opentelemetry-js/tree/main/experimental/packages/opentelemetry-instrumentation-http)
