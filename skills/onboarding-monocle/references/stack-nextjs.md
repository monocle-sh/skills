# Configure Next.js

Use `@monocle.sh/node` for the Next.js Node.js runtime (started from `instrumentation.ts`) as described in [stack-node-otel.md](stack-node-otel.md), and `@monocle.sh/browser-sdk` for the client as described in [stack-browser.md](stack-browser.md). Next.js Edge Runtime routes are not supported by `@monocle.sh/node`.

- Add `serverExternalPackages: ['@monocle.sh/node', '@opentelemetry/sdk-node', '@opentelemetry/api']` to `next.config.*` so Next.js does not bundle OpenTelemetry or `@monocle.sh/node`.
- In `instrumentation.ts`, guard `register()` with `if (process.env.NEXT_RUNTIME === 'nodejs')` and call `await Monocle.init({ dsn: process.env.MONOCLE_DSN, environment: process.env.NODE_ENV, instrumentations: [...] })`. Use `otelOptions(monocleOptions, existingSdkOptions)` from `@monocle.sh/node/otel` only when the app already constructs its own `NodeSDK`.
- Next.js creates the request `SERVER` span itself (`BaseServer.handleRequest`) with HTTP attributes that Monocle normalizes. Disable incoming request spans on `@opentelemetry/instrumentation-http` (`disableIncomingRequestInstrumentation: true`) when adding it for outgoing HTTP, so Next.js and HTTP instrumentation do not emit duplicate server spans.
- In `onRequestError`, preserve existing hooks such as Sentry's `captureRequestError`. Load the Node SDK only in the Node runtime. Call `await Monocle.captureException(err)` and flush before a serverless runtime freezes.
- Call `Monocle.setUser({ id, email, name })` inside Route Handlers, Server Actions, or Server Components once authentication resolves. `UserContextProcessor` attributes `user.*` onto both the enclosing Next.js `SERVER` span and `onRequestError` logs (verified in default and `NEXT_OTEL_VERBOSE=1` modes). Do not import Next.js internal tracer modules.
- When Analytics is enabled, server Route Handlers and Actions can also call `track({ name, site, properties })` from `@monocle.sh/node/analytics` alongside browser analytics.
- For self-hosted Next.js versions that exit before the SDK can flush, set `NEXT_MANUAL_SIG_HANDLE=true` at runtime and verify termination. `Monocle.init()` installs signal handlers. With `otelOptions`, the application owns `sdk.shutdown()`.
- Keep application code clean: do not wrap database/ORM queries or add custom span processors unless a verified telemetry leak cannot be prevented through existing SDK or logger configuration.
- Initialize `@monocle.sh/browser-sdk` in `instrumentation-client.ts`.

## Prepare source maps

Check `.next/static` and `.next/server` separately. When the bundler or Sentry already writes matching debug IDs to the shipped JavaScript and maps, verify the SDK reports those IDs and upload the existing pairs. Otherwise inject before upload as described in [javascript-source-maps.md](javascript-source-maps.md). Finish both vendors' uploads before deleting maps. For standalone output, compare the shipped files with the uploaded build and start the standalone server, not just `next dev`. Remove maps from publicly served assets.

## Sources

- [Monocle Node.js SDK](https://monocle.sh/docs/sdks/nodejs)
- [Next.js OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)
- [Next.js `instrumentation.ts` and `onRequestError`](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation)
