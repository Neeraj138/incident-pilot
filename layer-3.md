# Layer 3 — SRE fundamentals

## Conversation log

| Question | Agent | Conversation | Decision | Open question and owner | Section |
|---|---|---|---|---|---|
| Q3.1 | G | This chat, Q3.1 | Trace the request from browser to application and back through rendering. | Neeraj138 to identify the affected request and confirm which intermediaries it crosses using synthetic request records. | 3.2 |
| Q3.2 | G | This chat, Q3.2 | Match concurrency and resource controls to read, write and compute workloads. | Neeraj138 to measure the request mix and identify bottlenecks under synthetic load. | 3.2 |
| Q3.3 | G | This chat, Q3.3 | Trace the failure through request handling, exception handling and the final HTTP response. | Neeraj138 to match the failed request to its exception and confirm the failing step. | 3.2 |
| Q3.4 | G | This chat, Q3.4 | The application exposes HTTP endpoints for external clients to call. | Neeraj138 to identify the affected endpoint from the synthetic request. | 3.2 |
| Q3.5 | G | This chat, Q3.5 | Store customer records in a database backed by persistent storage. | Database selection remains open under Q2.21. | 3.2 |
| Q3.6 | G | This chat, Q3.6 | Trace the release from checks and build through configuration, rollout and verification. | Neeraj138 to identify when the setting changed and compare the first errors with the rollout. | 3.6 |
| Q3.7 | G | This chat, Q3.7 | Compare code and configuration changes, then isolate the setting in a controlled replay. | Neeraj138 to confirm whether the failure follows the setting on the same build. | 3.6 |
| Q3.8 | G | This chat, Q3.8 | Reproduce the regression and change one factor at a time against the last known working release. | Neeraj138 to identify the smallest change that reproduces the failure. | 3.6 |

## Artifact 3 — Incident and Evidence Catalog (in progress)

Built from [Artifact 1](layer-1.md) and [Artifact 2](layer-2.md).

### Reference incident — HTTP 500 errors after a configuration change

#### 3.2 Service context · Q3.1, Q3.2, Q3.3, Q3.4, Q3.5

1. The browser resolves the hostname using DNS if needed, opens or reuses a secure connection and sends the HTTP request.
2. A load balancer or API gateway, if present, forwards the request to the server hosting the Python application.
3. The application matches the route, applies middleware and any required authentication and authorization checks, then runs the handler. It may call other services or read stored data.
4. The server returns an HTTP response. The browser processes the response, loads any required assets and runs scripts to render the page.

**Provisional assumption** — The blank screen is related to the monitored HTTP 500 errors. Neeraj138 will match the browser’s failed page or API request to the application logs by request ID or timestamp. If the expected content arrived successfully, check the browser console and failed asset loads for rendering errors.

**Concurrent requests · Q3.2** — The server accepts connections and assigns requests to available workers. If several application instances exist, a load balancer can distribute traffic among healthy instances. Workers process requests concurrently within resource limits. Bounded queues, connection pools and timeouts protect shared dependencies. When capacity runs out, reject excess work promptly rather than letting requests pile up.

- Reads can use caches or read replicas when the caller can tolerate stale results.
- Writes need a consistent update path. More application instances may still compete for the same database locks or write capacity.
- Expensive computations can move to a bounded pool of background workers if the response can wait.

These are possible responsibilities and techniques. The reference scenario leaves the actual deployment topology and workload mix open. Compare latency, queue depth, CPU usage and database waits before attributing errors to overload.

**Error response · Q3.3** — After the server accepts the request, a failure can occur in middleware, validation, the route handler or a dependency call. A handler can map a known failure to an appropriate response, such as HTTP 400 for invalid input. An unexpected exception that reaches the framework’s default error handler typically results in HTTP 500. A handled server failure can also return 500. The user receives a safe message while internal logs retain the request ID and diagnostic details without secrets.

For the reference incident, correlate a failed request with its error log and the configuration change. The status code alone cannot establish which setting failed or whether the application caught the exception.

**External interface · Q3.4** — The Python application’s API layer defines HTTP endpoints that external clients call. The web server accepts requests and forwards them to the application for routing. If the application calls another system’s API or connects to its MCP server, the application is the client in that separate interaction.

**Persistence · Q3.5** — A database backed by persistent storage keeps customer records available after the application restarts.

#### 3.6 Deployment changes · Q3.6, Q3.7, Q3.8

A push or release typically triggers pipeline checks and a build. If a required check or build fails, the pipeline stops the release and reports the failure. On success, it produces a versioned artifact such as a Docker image. Depending on the workflow, the team tests it in staging or proceeds directly to the target environment. The deployment applies the environment’s configuration and starts the new version. Verify readiness, exercise an affected request and check error rates after rollout.

In the reference incident, compare the deployed version, configuration change and first HTTP 500 responses. A successful build alone cannot establish that the new setting works at runtime.

**Configuration versus code · Q3.7** — Compare deployed revisions, especially the failing request path, and check redacted configuration changes and error logs. Unchanged source narrows the search. Dependencies or external conditions could also have changed. In a disposable test container, hold the build, dependencies and request constant. Reproduce HTTP 500 with the new setting, restore only the old value and retry, then reapply the new value. If the expected response returns with the old value and the error recurs with the new one, the setting is a strong candidate trigger.

**Isolating a regression · Q3.8** — Replay the same request in an isolated environment against the last known working release and the failing one. Check configuration differences first. Test both builds with the same settings, inputs and dependencies, then vary only the suspect setting. If only the new build fails under both configurations, bisect the intervening commits with the same test. If only the new build paired with the new setting fails, investigate their interaction. Confirm the trigger by reverting and reapplying the isolated change.
