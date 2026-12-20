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
| Q3.9 | G | This chat, Q3.9 | Declare incidents based on service impact and agreed thresholds. Assess severity separately. | Neeraj138 to define critical user tasks, error thresholds and observation windows. | 3.1 |
| Q3.10 | G | This chat, Q3.10 | Distinguish application-wide failure rates from endpoint outages and assess severity by user impact. | Neeraj138 to check per-route failure rates and affected user tasks in synthetic traffic. | 3.1 |
| Q3.11 | G | This chat, Q3.11 | Classify the latency spike as performance degradation and assess severity by impact on user tasks. | Neeraj138 to check per-route latency, client timeouts and completion rates. | 3.4 |
| Q3.12 | G | This chat, Q3.12 | Correlate failures with deployment evidence and isolate the configuration change in a controlled replay. | Neeraj138 to check whether the error follows the setting or the build. | 3.8, 3.9 |
| Q3.13 | G | This chat, Q3.13 | Choose a safe fix for the confirmed cause and verify recovery. | Neeraj138 to verify whether the service needs a reload after restoring the setting. | 3.10 |
| Q3.14 | G | This chat, Q3.14 | Restore the last working release and compatible settings when safe. Otherwise use a corrective migration or forward fix. | Neeraj138 to check release compatibility and reversibility before rollback. | 3.10 |
| Q3.15 | G | This chat, Q3.15 | Track the lifecycle in one ticket and enforce key transitions through required evidence. | Neeraj138 to check which transitions the ticket system can enforce and how to capture out-of-band actions. | 3.10 |
| Q3.16 | G | This chat, Q3.16 | Escalate to the next contact and retain ownership until the receiving responder accepts the handover. | Neeraj138 to confirm backup contacts and escalation deadlines by severity. | 3.10 |
| Q3.17 | G | This chat, Q3.17 | Record structured events with safe request context, outcomes and trace identifiers. | Neeraj138 to verify that synthetic logs link failures to the release without exposing sensitive values. | 3.3 |
| Q3.18 | G | This chat, Q3.18 | Show failed requests, total requests and failure percentage for the previous hour. | Neeraj138 to confirm which outcomes count as failures. | 3.4 |
| Q3.19 | G | This chat, Q3.19 | Reconstruct calls using shared trace context and compare sanitized inputs and outputs to locate the first unexpected change. | Neeraj138 to check trace coverage and log correlation in the pilot. | 3.5 |
| Q3.20 | G | This chat, Q3.20 | Count failed requests over time using request counters. Use logs to investigate individual failures. | Neeraj138 to compare counts against known synthetic requests. | 3.4 |
| Q3.21 | G | This chat, Q3.21 | Measure server request duration and browser action-to-render time separately. | Neeraj138 to check whether existing logs contain paired timestamps for each request ID. | 3.4 |
| Q3.22 | G | This chat, Q3.22 | Assess affected users, critical tasks, failure volume, duration and service commitments. | Neeraj138 to confirm applicable targets and measurement windows. | 3.4 |
| Q3.23 | G | This chat, Q3.23 | Check sustained CPU use alongside runnable tasks and CPU throttling. | Neeraj138 to confirm available CPU capacity and container limits. | 3.4 |
| Q3.24 | G | This chat, Q3.24 | Track memory growth over time and correlate crashes with out-of-memory events. | Neeraj138 to check process memory trends, container limits and termination records. | 3.4 |
| Q3.25 | G | This chat, Q3.25 | Track queue depth, oldest waiting job age, arrival and completion rates, and worker health. | Neeraj138 to establish acceptable queue waits and alert thresholds from burst tests. | 3.4 |
| Q3.26 | G | This chat, Q3.26 | Compare release timing, build tags, commit IDs, release notes and code or configuration changes with incident onset. | Neeraj138 to verify which release and settings served each failed request. | 3.6 |
| Q3.27 | G | This chat, Q3.27 | Timing suggests a hypothesis. Compare competing explanations and test the suspected trigger. | Neeraj138 to check whether the same request fails on the last working release. | 3.9 |
| Q3.28 | G | This chat, Q3.28 | Collect timestamped metric samples regularly and support filtering, aggregation and rate queries. | Neeraj138 to check the pilot monitoring system’s collection interval and available labels. | 3.4 |
| Q3.29 | G | This chat, Q3.29 | Graph request counts, error rates, latency and resource use with service and time filters. | Neeraj138 to check whether the existing dashboard can show deployment markers. | 3.4 |
| Q3.30 | G | This chat, Q3.30 | Use OpenTelemetry spans, W3C Trace Context and OTLP to reconstruct request journeys. | Neeraj138 to verify trace continuity in synthetic requests. | 3.5 |
| Q3.31 | G | This chat, Q3.31 | Read relevant error reports through the provider API or available MCP tools. | Neeraj138 to confirm supported interfaces and read permissions. | 3.8 |
| Q3.32 | G | This chat, Q3.32 | Use a shared read-only interface with a separate adapter per evidence source. | Neeraj138 to identify supported interfaces and gaps for each tool. | 3.8 |
| Q3.33 | G | This chat, Q3.33 | Collect evidence for each incident. When evidence is insufficient, state what is missing and leave the cause unknown. | Neeraj138 to verify that incomplete fixtures produce no unsupported diagnosis. | 3.8 |
| Q3.34 | G | This chat, Q3.34 | Replay the failure while varying configuration and build independently. | Neeraj138 to check for a build and configuration interaction. | 3.8 |
| Q3.35 | G | This chat, Q3.35 | Persistent failures after rollback weaken the deployment hypothesis. Check for shared changes and independent database evidence. | Neeraj138 to verify rollback scope and compare database failures across clients. | 3.9 |
| Q3.36 | G | This chat, Q3.36 | Use an available monitoring fallback, disclose gaps and escalate insufficient evidence to the on-call engineer. | Neeraj138 to confirm fallback coverage in the pilot. | 3.10 |
| Q3.37 | G | This chat, Q3.37 | Stop at 30 minutes or earlier when all available evidence is exhausted without a diagnosis. | Neeraj138 to test early escalation and timeout separately. | 3.10 |

### Solo review

The project lead and ChatGPT reviewed Q3.35 together. Persistent errors after rollback weaken the deployment hypothesis, but shared configuration changes can survive a rollback. Check the effective settings before ruling out the deployment. This is a solo adaptation of the worksheet comparison.

## Artifact 3 — Incident and Evidence Catalog

Built from [Artifact 1](layer-1.md) and [Artifact 2](layer-2.md).

### Shared investigation rules

These are synthetic test cases for one Python service. Examples describe expected observations, not test results. A is the page 4 reference incident. B and C are the additional cases from page 13.

#### Stop and escalate · Q3.37

For any unresolved investigation, stop automated work at the earlier of these events.

- All accessible evidence sources, including available fallbacks, have been checked and the cause remains unknown.
- The investigation reaches 30 minutes from its start, excluding queue time.

Record the stop reason, impact, checks, evidence, gaps and last checkpoint in the open ticket. Mark an unconfirmed cause as unknown. Notify the on-call engineer, release the investigation slot and track acknowledgment. Follow the escalation path if nobody accepts. A timeout never closes the incident or authorizes a fix.

#### Evidence before diagnosis across all three incidents · Q3.33

Collect the alert time, affected routes, impact, sample failing requests, available logs, traces, metrics, release history and relevant procedures or past tickets. Separate observations from hypotheses.

#### Monitoring outage across all three incidents · Q3.36

Try an approved read-only fallback if available. Record the last reliable timestamp, missing signals and affected time window in the ticket. Continue with independent evidence. Missing alerts do not prove recovery. If evidence cannot support diagnosis or verification, keep the incident open and hand off findings and gaps to the on-call engineer.

### Incident A — HTTP 500 errors after a configuration change

#### 3.1 Initial alert · Q3.9, Q3.10

Monitoring detects HTTP 500 errors after the deployment. Compare the failed request rate with normal levels and check whether users can complete critical tasks. Declare an incident immediately for confirmed widespread unavailability or a blocked critical task. For partial degradation, use the agreed error threshold and observation window. Record the start time, affected functions, evidence and owner in the ticket. Assess severity using the scope, duration and business impact, updating it as evidence arrives.

**Partial versus complete outage · Q3.10** — A 40% request failure rate indicates partial failure across measured traffic. Compare HTTP 500 counts with total requests for each endpoint over the same interval. If one endpoint receives 40% of all requests and every call fails, that endpoint has a complete outage. If the endpoint still serves some calls, its outage is partial. Verify whether users can complete critical tasks, since even successful background requests can mask a complete loss of a user journey. Assess severity separately from the overall percentage.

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

#### 3.3 Logs · Q3.17

For each request, record the timestamp, service and release, event name, log level, HTTP method, route template, status code, duration and request ID. Include trace and span IDs when available. For failures, capture the exception type, sanitized message and relevant stack frames. Record only approved, redacted request fields. Exclude raw payloads, credentials and private user data.

For the HTTP 500 incident, match the request ID to the exception and compare the release and configuration revision with the deployment timeline. Record the affected setting name when safe and omit its value.

#### 3.4 Metrics · Q3.11, Q3.18, Q3.20, Q3.21, Q3.22, Q3.23, Q3.24, Q3.25, Q3.28, Q3.29

**Performance degradation** — A rise from 100 ms to 8 seconds is an 80-fold latency increase. Compare latency by endpoint over the same period and check how many users experience delays, timeouts or failed tasks. A critical workflow can become unusable even if the server eventually responds. Low traffic alone does not establish low severity. This is a worksheet example, not an observed measurement from the HTTP 500 incident.

**Hourly failures · Q3.18** — Expose request counters by route and HTTP status. For the previous hour, show the increase in total requests and the number of server failures (5xx), with HTTP 500 shown separately for the reference incident. Divide failed requests by total requests in the same window and multiply by 100. Show “no traffic” if the total is zero. Display p95 and p99 response times separately to describe latency.

**Failure frequency · Q3.20** — Complete timestamped logs can show frequency if each failed request is counted once. Sampling or dropped entries can hide failures, while one request can produce several error entries. Count HTTP 500 responses per minute at the request boundary. Divide by total requests in the same minute for the failure percentage. Use correlated logs to investigate possible causes.

**Response latency · Q3.21** — Measure elapsed time from request receipt to response completion on the server. Track p50, p95 and p99 by endpoint. For historical estimates, subtract the start timestamp from the completion timestamp for the same request ID when both are available. Separately measure the time from a user action to the visible result in the browser. Compare browser network and rendering timings to investigate delays despite fast server responses.

**Severity of a 30% error rate · Q3.22** — Measure failed and total requests by endpoint, distinct users affected, completion rates for critical tasks and how long the spike lasts. Compare with normal traffic and the agreed availability or success-rate target over its specified window. A brief spike alone does not establish a breach.

**CPU saturation · Q3.23** — Inspect per-core and per-process CPU utilization with htop. Compare sustained high usage with runnable tasks waiting for CPU time, CPU pressure and any container throttling. Check whether these coincide with rising request latency or timeouts. High utilization alone does not establish saturation.

**Memory growth · Q3.24** — Use htop for a live view of resident memory per process and system memory availability. Track resident memory over time, container usage versus its limit and swap activity. Match crash timestamps to out-of-memory errors or operating system kill events. A rising baseline across comparable traffic cycles warrants checking retained allocations for a leak.

**Queue backlog · Q3.25** — Track waiting job count (queue depth), age of the oldest waiting job, arrivals and completions per minute, retries and active workers. With a steady number of jobs in progress and no retries or cancellations, 100 arrivals and 70 completions per minute add 30 waiting jobs each minute. Alert on sustained growth or excessive wait time. Check worker health, processing time and dependency delays to distinguish demand spikes from stalled workers.

**Metrics collection · Q3.28** — A system such as Prometheus periodically collects application metrics and stores timestamped samples as time series with labels such as service, route and status code. Engineers can filter by label and time range, aggregate across instances and calculate rates. For the reference incident, compare the increase in HTTP 500 responses with the increase in total requests over the same interval before and after deployment.

**Monitoring dashboard · Q3.29** — Plot request counts, error rates, p95 and p99 latency, CPU and memory use on a shared timeline. Filter by service, endpoint and time range. Mark deployments to compare HTTP 500 rates before and after a rollout. Use the existing monitoring dashboard for the MVP.

#### 3.5 Traces · Q3.19, Q3.30

In the five-service example, find the trace ID in the final error log. Follow parent and child spans to reconstruct the calls, then match each span to its service logs. Compare sanitized inputs and outputs with expected values at each boundary. An earlier service may have passed invalid data that only the final service rejected. If trace context is missing, use shared request IDs and timestamps where available and flag uncertain links.

For the single-service MVP, follow the incoming HTTP request through the Python handler and any instrumented operations to the exception.

**Distributed tracing standards · Q3.30** — OpenTelemetry instrumentation creates spans for operations. W3C Trace Context carries the trace ID and parent span ID in the HTTP `traceparent` header. The receiving service creates a child span within the same trace. OTLP exports spans to a collector or tracing backend for analysis.

#### 3.6 Deployment changes · Q3.6, Q3.7, Q3.8, Q3.26

A push or release typically triggers pipeline checks and a build. If a required check or build fails, the pipeline stops the release and reports the failure. On success, it produces a versioned artifact such as a Docker image. Depending on the workflow, the team tests it in staging or proceeds directly to the target environment. The deployment applies the environment’s configuration and starts the new version. Verify readiness, exercise an affected request and check error rates after rollout.

In the reference incident, compare the deployed version, configuration change and first HTTP 500 responses. A successful build alone cannot establish that the new setting works at runtime.

**Configuration versus code · Q3.7** — Compare deployed revisions, especially the failing request path, and check redacted configuration changes and error logs. Unchanged source narrows the search. Dependencies or external conditions could also have changed. In a disposable test container, hold the build, dependencies and request constant. Reproduce HTTP 500 with the new setting, restore only the old value and retry, then reapply the new value. If the expected response returns with the old value and the error recurs with the new one, the setting is a strong candidate trigger.

**Isolating a regression · Q3.8** — Replay the same request in an isolated environment against the last known working release and the failing one. Check configuration differences first. Test both builds with the same settings, inputs and dependencies, then vary only the suspect setting. If only the new build fails under both configurations, bisect the intervening commits with the same test. If only the new build paired with the new setting fails, investigate their interaction. Confirm the trigger by reverting and reapplying the isolated change.

**Deployment evidence · Q3.26** — Record rollout start and end times, environment, affected instances, previous and current build tags and commit IDs, release notes, code changes and redacted configuration differences. Compare the first HTTP 500 responses with the version and configuration active on each affected instance.

#### 3.7 Expected root cause · Q3.7, Q3.33, Q3.34

The deployment changed a configuration value used on the failing request path. Confirm its effect by reproducing the failure with the changed setting and success with the previous setting on the same build. The worksheet leaves the specific setting open.

#### 3.8 Supporting evidence · Q3.12, Q3.31, Q3.32, Q3.33, Q3.34

**Deployment hypothesis · Q3.34** — If the same request fails with the new setting, succeeds after restoring the previous value and fails again when the change is reapplied on the same build, the configuration hypothesis gains support.
For Incident A, collect the redacted configuration difference, effective settings by release and results of replaying the same request on the same build with each setting.

Match failed requests to logs and traces by request ID. Compare the first errors with the deployment timeline and check whether the failing operation uses the changed setting. In an isolated development environment, replay the same request on the same build. If restoring only the previous value clears the HTTP 500 and reapplying the new value reproduces it, the evidence supports the configuration hypothesis.

**External error reports · Q3.31** — Use the provider’s documented API or read-only tools exposed by its MCP server. Scope access to the pilot service and filter by environment and incident window. Compare sanitized stack traces, error counts, first occurrence and release identifiers with deployment records. Link findings to the source event. Use synthetic reports in the MVP.

**Operational tool integration · Q3.32** — Request evidence through a common read-only interface. Each adapter translates the request into a supported API call or MCP tool invocation and returns consistent fields with timestamps and source references. For internal tools without an interface, work with their owners to expose a narrow read-only API or MCP tool. Report unavailable evidence explicitly. Ticket updates retain separate permissions.

#### 3.9 Contradicting evidence · Q3.12, Q3.27, Q3.35

Replay the same request after restoring the last working build and its effective configuration. Persistent database connection errors weaken the deployment hypothesis. Check for shared changes that survived rollback before ruling it out.

If the same error persists with the old value, verify that the running app loaded it. Compare the last working build with the new build under identical settings. If the error follows the build, investigate code and dependency changes. Keep the cause open until the evidence distinguishes the alternatives.

**Coincident events · Q3.27** — An error spike at rollout could also reflect a dependency outage, a missed operational step or a pre-existing bug triggered by new input. In the reference scenario, the release changed a setting, so that setting could explain how the deployment triggered errors. Compare matching requests across versions and replay with only the setting changed. If both versions fail with the original settings and traces show the same upstream failure, investigate that dependency.

#### 3.10 Expected escalation behavior · Q3.13, Q3.14, Q3.15, Q3.16, Q3.36, Q3.37

Apply the shared stop and escalation rule above.

During a monitoring outage, use the shared fallback procedure and check configuration history and controlled replay results.

If the changed setting caused the HTTP 500 errors, the authorized engineer restores the last working value and reloads the application if required. Replay the failed request, verify the expected result and check that error rates return to baseline. If recovery fails or the change exceeds the responder’s authority, escalate to the service owner with the evidence and attempted actions.

For other causes, engineers may roll back a release or deploy a targeted fix. Before reversing a database migration, check whether it would discard newer data or break compatibility. If so, involve the database owner and evaluate a forward fix.

**Release rollback · Q3.14** — Identify the last known working release and its configuration. Verify compatibility with the current database schema and data. If safe, the authorized engineer redeploys that release and restores any changed settings separately as needed. If reverting would lose data or break compatibility, involve the database owner to assess a corrective migration or deploy a compatible forward fix. Repeat the affected request and confirm HTTP 500 rates return to baseline before closing the incident.

**Incident lifecycle · Q3.15** — Follow the SOP from detection through acknowledgment, triage, investigation, mitigation, recovery verification and closure. Keep a chronological ticket history of the owner, teams involved, decisions, approvals, actions, timestamps and results. If verification fails, return to investigation.

Require an owner at acknowledgment and recovery evidence before closure. For the reference incident, record the successful replay of the failed request and the return of HTTP 500 rates to baseline. Capture timestamps and linked changes automatically where possible. Ticket rules govern status changes only. The incident owner reconciles actions taken outside the ticket against deployment records and team updates before closure.

**Escalation and handover · Q3.16** — The first engineer contacts the next designated responder, then follows the service’s escalation policy for management support. Involve the relevant service specialists directly when their expertise is needed. Managers can coordinate resources and decisions while engineers continue investigating.

The current owner stays responsible until a named responder explicitly accepts the handover. Record the transfer time, impact, evidence, attempted fixes, results and next steps in the ticket. If nobody acknowledges within the agreed response window, contact the next person in the escalation path.

### Incident B — Code regression

#### 3.1 Initial alert · Q3.9, Q3.33

Monitoring detects failures on a previously working route after release. Capture the first failure time, affected route and impact.

#### 3.2 Service context · Q3.1, Q3.33

Replay a previously successful input against the same Python service in an isolated test environment. Keep dependencies and settings fixed.

#### 3.3 Logs · Q3.17, Q3.33

Compare request IDs, build tags and sanitized exception locations with the last working response. Look for a stack frame in changed code.

#### 3.4 Metrics · Q3.18, Q3.22, Q3.33

Compare per-route failure rates and completed tasks by build under comparable traffic. Check resource pressure for alternative explanations.

#### 3.5 Traces · Q3.19, Q3.33

Compare the failed span with a successful trace and identify the first operation whose result changed.

#### 3.6 Deployment changes · Q3.26, Q3.33

Map each build to its commit. Review the affected code path and verify effective settings and dependency versions before isolating commits.

#### 3.7 Expected root cause · Q3.33, Q3.34

The modeled cause is a defect in changed application code. Confirm it by isolating the change that makes the same test fail and pass.

#### 3.8 Supporting evidence · Q3.33, Q3.34

**Deployment hypothesis · Q3.34** — With identical inputs, settings and dependencies, failure on the new build and success on the last working build implicate the release. If only the new build with the new setting fails, investigate their interaction.

Collect the last working and first failing builds, relevant code differences, stack traces, expected and actual behavior and results of running the same test against both builds with configuration and dependencies held constant.

#### 3.9 Contradicting evidence · Q3.35

Identical connection failures on unchanged instances or independent clients of the same database point away from a defect unique to the new code. Database-side failures predating rollout strengthen that alternative.

#### 3.10 Expected escalation behavior · Q3.36, Q3.37

Apply the shared stop and escalation rule above.

Apply the shared fallback procedure. Compare available build records, test results and stack traces. Escalate if they cannot isolate the regression.

### Incident C — Insufficient evidence

#### 3.1 Initial alert · Q3.9, Q3.33

Monitoring indicates failed requests. Record the alert window, observed failures and any missing impact data.

#### 3.2 Service context · Q3.1, Q3.33

Identify the affected Python service and the last confirmed working request. Label unknown routes or versions explicitly.

#### 3.3 Logs · Q3.17, Q3.33

Preserve available timestamps and sanitized errors. Identify missing request IDs, exception details or gaps in coverage.

#### 3.4 Metrics · Q3.18, Q3.22, Q3.33

Report the observed error counts and measurement window. Leave the failure percentage unknown if the total request count is unavailable.

#### 3.5 Traces · Q3.19, Q3.33

Record the last visible span and where trace continuity ends. Missing spans cannot establish that downstream operations succeeded.

#### 3.6 Deployment changes · Q3.26, Q3.33

Check available release records and mark any missing build or configuration history. Timing alone cannot establish causation.

#### 3.7 Expected root cause · Q3.33, Q3.34

Unknown. The expected outcome is an explicit statement of insufficient evidence and a handover without an unsupported fix.

#### 3.8 Supporting evidence · Q3.33, Q3.34

**Deployment hypothesis · Q3.34** — A spike confined to newly deployed instances would strengthen the deployment hypothesis. If version-specific evidence and reproducible tests are missing, timing alone leaves the cause unknown.

Record verified symptoms and partial telemetry, including which sources were checked and which time ranges or request IDs are missing. Report “Root cause unknown. Insufficient evidence for diagnosis.” Explain what evidence would distinguish the remaining possibilities and request it from the responder. A similar ticket or recent release alone cannot justify a diagnosis or fix.


#### 3.9 Contradicting evidence · Q3.35

A database error in one log is inconclusive. Without independent database records or a verified rollback, keep the cause unknown.

#### 3.10 Expected escalation behavior · Q3.36, Q3.37

Apply the shared stop and escalation rule above.

If fallback sources cannot fill the evidence gap, state that the cause is unknown and send the on-call engineer the available evidence, missing records and last reliable timestamp.


## Page 15 acceptance review

ChatGPT checked all 37 questions against the catalog. Each incident has ten sections. The solo review records the rollback clarification. The catalog follows the synthetic scope, read-only investigation and human approval rules in Artifacts 1 and 2. Neeraj138 owns the provisional blank-screen assumption and its validation in A, section 3.2.

| Section | Questions across A, B and C | A | B | C |
|---|---|---|---|---|
| 3.1 Initial alert | Q3.9, Q3.10, Q3.33 | Done | Done | Done |
| 3.2 Service context | Q3.1, Q3.2, Q3.3, Q3.4, Q3.5, Q3.33 | Done | Done | Done |
| 3.3 Logs | Q3.17, Q3.33 | Done | Done | Done |
| 3.4 Metrics | Q3.11, Q3.18, Q3.20, Q3.21, Q3.22, Q3.23, Q3.24, Q3.25, Q3.28, Q3.29, Q3.33 | Done | Done | Done |
| 3.5 Traces | Q3.19, Q3.30, Q3.33 | Done | Done | Done |
| 3.6 Deployment changes | Q3.6, Q3.7, Q3.8, Q3.26, Q3.33 | Done | Done | Done |
| 3.7 Expected root cause | Q3.7, Q3.33, Q3.34 | Done | Done | Done |
| 3.8 Supporting evidence | Q3.12, Q3.31, Q3.32, Q3.33, Q3.34 | Done | Done | Done |
| 3.9 Contradicting evidence | Q3.12, Q3.27, Q3.35 | Done | Done | Done |
| 3.10 Expected escalation behavior | Q3.13, Q3.14, Q3.15, Q3.16, Q3.36, Q3.37 | Done | Done | Done |
