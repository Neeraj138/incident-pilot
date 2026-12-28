# Layer 6 — System architecture

[Requirements](layer-4.md) · [Threat model](layer-5.md) · [Scope](layer-2.md) · [Incident catalog](layer-3.md)

**Progress** — All 39 questions covered. Physical placement is provisional.

## Conversation log

G = ChatGPT. These are carried-forward answers from the cited discussions. Neeraj138 owns the open decisions listed below.

| Questions | Source | Decision carried forward | Artifact sections |
|---|---|---|---|
| Q6.1–Q6.4 | G · FR-001–004, NFR-002, 004, 005, 007, 013–014 | Short intake request followed by queued investigation | 6.2, 6.6 |
| Q6.5–Q6.7 | G · Q2.9–10 | Modular monolith for a single pilot service | 6.5, 6.8 |
| Q6.8 | G · This chat | Separate API and worker entry points in one release, connected through the queue | 6.2, 6.5 |
| Q6.9–Q6.11 | G · FR-001–003, 014–015, NFR-002–003 | Separate intake, incident history and resumable progress | 6.6 |
| Q6.12–Q6.15 | G · FR-004–008, NFR-012, Q3.32 | Separate inference, knowledge retrieval, evidence gathering and diagnosis | 6.3, 6.6 |
| Q6.16 | G · This chat, FR-006–010 | Review the diagnosis independently before recommending a fix. Test the proposed fix separately by controlled replay. | 6.3, 6.6 |
| Q6.17–Q6.20 | G · FR-010–013, Q5.18–19 | Isolated testing, human approval and deployment, independent verification | 6.6, 6.7 |
| Q6.21 | G · This chat | Keep large artifacts in private object storage and reference them from incident records and tickets. | 6.2, 6.5, 6.6 |
| Q6.22 | G · NFR-011, Q3.28–30 | Measure the platform separately from the monitored service | 6.6 |
| Q6.23 | G · This chat | Accept FastAPI for the backend API based on project lead familiarity. | 6.4, 6.5 |
| Q6.24 | G · This chat | Accept PostgreSQL for structured records and transactional state. Retain the Q2.21 sizing check. | 6.4, 6.5 |
| Q6.25 | G · This chat | Share SQLAlchemy models and track Alembic migrations in Git. Test in staging before CI/CD rollout. | 6.4, 6.5 |
| Q6.26 | G · This chat | Use Temporal for durable investigation workflows and crash recovery. | 6.4, 6.5 |
| Q6.27 | G · This chat | Use OpenAI API first and OpenRouter as fallback through the shared gateway. | 6.3, 6.4, 6.5 |
| Q6.28, Q6.30–31, Q6.33 | G · Q2.9–14, Q3.28–32, Q5.12 | Reuse adapter, sandbox and observability decisions. Defer unnecessary infrastructure. | 6.4, 6.8 |
| Q6.29 | G · This chat | Combine keyword and semantic search for authorized runbooks. | 6.4, 6.5 |
| Q6.32 | G · This chat | Run the local stack with Docker Compose. | 6.4, 6.5 |
| Validation · page 27 | G · This chat | Accept Pydantic for API requests, model outputs and tool arguments. | 6.4, 6.5 |
| Metrics and dashboards · Q6.31 | G · This chat | Accept Prometheus for platform metrics and Grafana for dashboards. | 6.4, 6.5 |
| Tracing · Q6.31 | G · This chat | Use Langfuse for investigation traces with its built-in OpenTelemetry instrumentation. | 6.4, 6.5 |
| Dependency management · page 27 | G · This chat | Accept uv and share the lockfile across development and CI. | 6.4, 6.5 |
| Q6.34 | G · This chat | Use a Mermaid context diagram and an end-to-end incident flow for onboarding. | 6.1 |
| Q6.35 | G · ADR-004, ADR-005, ADR-008 | Show intake, record persistence, workflow start and task polling separately. | 6.2 |
| Q6.38 | G · Q6.8, ADR-002, ADR-011 | Group logical modules inside independently started process boundaries. | 6.2, 6.3 |
| Q6.36–Q6.37, Q6.39 | G · Q5.12–14, Q5.17–20, FR-011–013 | Show provider routing, human control and isolation boundaries | 6.3, 6.7 |

## Artifact 6 — System architecture document (in progress)

### 6.1 Context diagram · Q6.34

Start here to see who interacts with the platform. Arrows show the direction of information or action. The pilot uses a single Python service and synthetic incident data.

```mermaid
flowchart LR
  App[Python application] -->|HTTP 500 signals| Monitor[Existing monitoring]
  Monitor -->|Alert| S[AI SRE]
  Engineer[On-call engineer] -->|Submit or review| S
  Evidence[Logs, traces, releases and runbooks] -->|Scoped read-only evidence| S
  S -->|Redacted context| Model[Approved model providers]
  Model -->|Candidate causes| S
  S -->|Findings and test results| Ticket[Incident ticket]
  Ticket -->|Handover and review| Engineer
  Engineer -->|Approve and trigger| Pipeline[Existing CI/CD pipeline]
  Pipeline -->|Deploy| App
  Pipeline -->|Deployment status| S
```

#### From alert to verified recovery

Follow a configuration regression through the MVP. The pipeline targets a test environment in this scenario. The engineer controls deployment.

```mermaid
flowchart TD
  A[HTTP 500 alert after deployment] --> B[Validate and check for duplicates]
  B -->|Duplicate| C[Update open ticket and acknowledge]
  B -->|New incident| D[Record ticket, queue work and acknowledge]
  D --> E[Worker collects evidence and compares releases]
  E --> F[Generate hypotheses and independently review evidence]
  F --> G{Cause supported?}
  G -->|Need more evidence| E
  G -->|Sources exhausted or timeout| H[Checkpoint and escalate with ticket open]
  G -->|Yes| I[Propose configuration correction]
  I --> J[Engineer tests in disposable sandbox]
  J --> K{Tests pass and human approves?}
  K -->|No| H
  K -->|Yes| L[Engineer deploys via existing pipeline]
  L --> M[Replay request and inspect error rate]
  M --> N{Recovery confirmed by engineer?}
  N -->|Yes| O[Record evidence and close ticket]
  N -->|No| H
```

At most two investigations run at once. The 30-minute limit starts at worker pickup. Each retry must also fit the remaining cost and time limits. See sections 6.2 and 6.3 for internal dependencies and 6.7 for trust boundaries.

### 6.2 Container and process diagram · Q6.1–Q6.4, Q6.8, Q6.21, Q6.35, Q6.38

**Q6.8** — Build once from a shared codebase. Start the intake API and queue consumer using separate entry points under independent supervision. Both import the same domain rules, event schemas and persistence contracts. Pass an investigation ID through the queue and load state from durable storage. Restarting the API need not restart a worker.

**Provisional MVP layout** — One API process and one worker process with two asynchronous investigation slots on the same host. Neeraj138 will test two overlapping investigations and a worker restart while measuring intake latency and checkpoint recovery. A host failure can still stop both. Untrusted code runs in the separate restricted sandbox.

**Reading the diagram** — Each large box is a separately started process built from the same application image. Rectangles inside it are logical modules. PostgreSQL, Temporal and artifact storage are external runtime dependencies. Arrows label requests and data flow.

```mermaid
flowchart TB
  C[Engineer or monitor]
  subgraph API [FastAPI process]
    I[Authorize and validate] --> D[Deduplicate and record]
    D -->|New incident| L[Workflow client]
  end
  subgraph Worker [Worker process]
    P[Task poller] -->|Workflow task| W[Investigation workflow]
    A[Activities for tools and persistence]
  end
  DB[(PostgreSQL application data)]
  T[Temporal service and task queues]
  S[(Private artifact storage)]
  C -->|Submit| I
  D -->|Persist incident and workflow ID| DB
  D -->|Existing ticket| C
  L -->|Start workflow by ID| T
  T -->|Start confirmed| L
  L -->|Ticket ID and status| C
  P -->|Poll for tasks| T
  W -->|Schedule activities| T
  T -->|Workflow and activity tasks| P
  P -->|Activity task| A
  A -->|Return results| T
  A -->|Record findings and references| DB
  A -->|Store redacted files| S
```

**Q6.35** — For an HTTP 500 alert, the API records the incident in PostgreSQL and starts the investigation using its stable workflow ID. Once Temporal confirms acceptance, the API responds without waiting for the investigation. The worker polls Temporal. Workflow code coordinates the steps and activities perform external reads and writes. PostgreSQL holds application records and displayed status. Temporal owns execution history and recovery. Its internal storage configuration remains open.

If recording succeeds but workflow acceptance is uncertain, reconcile the workflow ID with Temporal before retrying. Return a pending status until confirmed. A duplicate must never create a second investigation.

**Q6.38** — The API and worker can restart independently. Modules in section 6.3 describe responsibilities within those runtimes. A new module does not require a new deployment. The sandbox and credential broker retain the isolation rules in section 6.7.

**Q6.1–Q6.2** — Authorize, validate, deduplicate and record the submission. Publish new work before acknowledging. A duplicate updates the existing ticket without another job. Return the ticket ID and status without waiting for a worker. Provisional p95 targets are one second for intake and 300 ms for publication within that budget.

**Q6.3–Q6.4** — Workers collect evidence, request analysis, prepare recommendations and update the timeline asynchronously. They checkpoint completed steps, reconcile uncertain writes after failure and respect cancellation. Limit all workers together to two active investigations. Queue the rest. Stop unresolved work after 30 minutes from pickup or earlier when evidence runs out. Preserve findings and escalate. Waiting for approval frees the slot.

### 6.3 Component diagram · Q6.12–Q6.16, Q6.27, Q6.36, Q6.38

```mermaid
flowchart LR
  W[Investigation workflow] --> E[Evidence collection]
  W --> K[Knowledge retrieval]
  E -->|Sanitized observations| D[Diagnosis]
  K -->|Cited procedures and cases| D
  D -->|Scoped request| G[Model gateway]
  G --> P[OpenAI API]
  G -->|Bounded fallback| F[OpenRouter fallback]
  G -->|Validated response| D
  D -->|Ranked hypotheses| R[Diagnosis reviewer]
  E -->|Source evidence| R
  R -->|Review outcome and reasons| W
```

The gateway normalizes responses and enforces call, time and spend limits. The model has no authority to grant access. The reviewer checks the original evidence independently of the diagnosis generator.

### 6.4 Technology selection · Q6.23, Q6.24, Q6.25, Q6.26, Q6.27, Q6.28, Q6.29, Q6.30, Q6.31, Q6.32, Q6.33

| Responsibility | Decision | Record |
|---|---|---|
| Backend API | Accept FastAPI | ADR-004 |
| Validation | Accept Pydantic | ADR-013 |
| Database | Accept PostgreSQL | ADR-005 |
| ORM | Accept SQLAlchemy | ADR-006 |
| Migrations | Accept Alembic | ADR-007 |
| Workflow engine | Accept Temporal | ADR-008 |
| Model providers | Replace Claude and Tinker with OpenAI API and OpenRouter | ADR-009 |
| Retrieval | Replace BM25 alone with BM25 and embeddings | ADR-010 |
| Execution | Accept restricted sandbox | ADR-012 |
| Metrics | Accept Prometheus | ADR-014 |
| Dashboard | Accept Grafana | ADR-015 |
| Tracing | Accept OpenTelemetry through Langfuse | ADR-016 |
| Development environment | Accept Docker Compose | ADR-011 |
| Dependency management | Accept uv | ADR-017 |

- **Q6.28** Expose one inference contract. Provider adapters translate requests, responses, usage and errors while retaining provider identity for audit.
- **Q6.30** Use disposable isolated execution with synthetic data, restricted network access, no production secrets or host mounts, resource limits and cleanup.
- **Q6.31** Evaluate the metric collection, dashboard and distributed tracing candidates discussed in Q3.28–30. Reuse existing monitoring where possible. Prior examples do not establish vendor approval.
- **Q6.33** Defer cluster orchestration, separate services, self-managed accelerators and a bespoke dashboard. See 6.8 for reconsideration criteria.

### 6.5 Architecture decision records · Q6.5–Q6.8, Q6.21, Q6.23, Q6.24, Q6.25, Q6.26, Q6.27, Q6.29, Q6.30, Q6.31, Q6.32

**ADR-001 · Accepted in Q2.10 — Modular monolith.** Keep one application codebase with explicit module interfaces and a common release. This lets a solo developer test and release changes together. Independent scaling is limited. Revisit if measured contention or release dependencies justify extracting a component. The shared codebase does not remove isolation requirements.

**ADR-002 · Q6.8 — Separate runtime roles.** Use independently started processes sharing a release. This avoids tying long jobs to the request process. A worker can move to another host later if contention or availability warrants it.

**ADR-003 · Q6.21 — Private object storage.** Store sanitized large artifacts separately from transactional records. Save the stable artifact ID, incident ID, version and metadata in the database. Link the same artifact from the ticket through an authenticated download route that checks incident permissions on each request. This keeps records small but requires coordinated retention and handling of missing objects. S3 is a candidate. Provider selection remains open.

**ADR-004 · Q6.23 — FastAPI accepted for the backend API.** The solo project lead already knows the framework, reducing ramp-up time. Use it for HTTP endpoints and request validation. Keep domain rules independent of the framework so workers can reuse them. Verify intake latency under load against NFR-013.

**ADR-005 · Q6.24 — PostgreSQL accepted for the MVP.** Use transactions and relational constraints to keep incident records, approvals, workflow IDs, displayed status and artifact references consistent. Large files stay in private object storage. This resolves the selection deferred in Q2.21. Sizing remains open. Before implementation, Neeraj138 will estimate storage from synthetic incidents and retention periods and check hosting costs against the infrastructure budget.

**ADR-006 · Q6.25 — SQLAlchemy accepted for database access.** Share versioned models and database contracts across the API and worker processes. Each process manages its own sessions.

**ADR-007 · Q6.25 — Alembic accepted for schema migrations.** Commit migration scripts alongside the corresponding model changes in Git. Review the scripts and test the upgrade from the previous schema in staging. Check existing records and exercise both API intake and worker resume. Apply the tested revision through one controlled CI/CD migration step after approval. Stop rollout on failure and document a recovery plan for irreversible changes.

**ADR-008 · Q6.26 — Temporal accepted for durable workflows.** Temporal owns investigation execution history, retry scheduling and recovery. PostgreSQL holds incident records and links them to workflow IDs. Use idempotent external actions and reconcile uncertain writes before retrying. Preserve the two-investigation limit and the 30-minute deadline from first pickup across worker failures. Keep the approval window separate.

**Provisional assumption** — Neeraj138 will compare hosting options against the USD 50 monthly infrastructure budget and verify recovery with a worker crash during a synthetic investigation. Hosting remains open.

**ADR-009 · Q6.27 — Replace Claude and Tinker.** Use the OpenAI API first. Route fallback calls through OpenRouter. Keep both behind the common model gateway with the same redaction, authorization, timeout and cost limits. Model IDs and fallback routing remain open.

**Provisional assumption** — An approved OpenRouter route can operate independently of OpenAI. Neeraj138 will test with OpenAI unavailable, check the upstream provider and validate structured output and cost before enabling failover.

**ADR-010 · Q6.29 — Hybrid runbook retrieval.** Use BM25 to match error codes and configuration keys and embedding search to match paraphrased symptoms. Apply the same service and permission filters to both searches, merge and deduplicate ranked results and preserve citations. Embedding provider, index and ranking method remain open.

**Provisional assumption** — Hybrid search improves retrieval enough to justify embedding cost and index maintenance. Neeraj138 will compare it with BM25 alone on synthetic exact-key and paraphrased queries, measuring correct runbook presence in the top three, latency and cost.

**ADR-011 · Q6.32 — Accept Docker Compose for local development.** Run the API and worker as separate containers using one application image with different startup commands. Start them alongside PostgreSQL, Temporal and the synthetic test application with `docker compose up`. Use local test settings and persistent development volumes. External providers can use test doubles. This decision applies only to local development.

**ADR-012 · Q6.30 — Accept restricted sandbox.** Carry forward Q2.14 and Q5.25. Run generated patches only in a disposable restricted environment without host mounts, management sockets or production credentials. Compose starts the local stack but does not itself enforce the sandbox policy.

**ADR-013 · Q6.23 and page 27 — Accept Pydantic for validation.** Define shared schemas for FastAPI inputs, structured model responses and tool arguments. Reject malformed input before use and apply the existing retry policy to invalid model responses. Schema validation checks structure and constraints. The harness separately enforces permissions and evidence checks.

**ADR-014 · Q6.31 — Accept Prometheus for metrics.** Collect API latency, investigation duration, queue depth, worker health, model latency and token usage for the AI SRE. Use bounded labels and keep incident IDs and customer data out of metric labels. Existing application monitors continue to trigger incidents.

**ADR-015 · Q6.31 — Accept Grafana for dashboards.** Query Prometheus for platform health and performance trends. Reuse existing dashboard capabilities to avoid maintaining a custom MVP dashboard. Restrict access by role.

**ADR-016 · Q6.31 — Accept OpenTelemetry through the Langfuse SDK.** Use Langfuse as the investigation trace backend and viewer. Instrument model and tool calls, retries and evidence retrieval. Propagate trace context across the API and worker boundary and explicitly include required non-model spans. Redact sensitive fields before export. Keep infrastructure metrics in Prometheus and Grafana. Hosting remains open.

**Provisional assumption** — Neeraj138 will replay a synthetic incident with a retry and verify the linked timeline, redaction and cost before enabling exports. See [Langfuse span filtering](https://langfuse.com/faq/all/existing-otel-setup).

**ADR-017 · Page 27 — Accept uv for Python dependency management.** Keep project dependencies in `pyproject.toml` and version `uv.lock` in Git. Use the same lockfile for local development, CI and the shared API and worker image to reduce dependency drift. Review lockfile changes alongside dependency updates.

### 6.6 Component ownership · Q6.1–Q6.4, Q6.9–Q6.22

| Question | Component | Responsibility |
|---|---|---|
| Q6.9 | Intake API | Authenticate the sender, authorize the service, validate context and deduplicate before scheduling. |
| Q6.10 | Incident repository | Persist incident identity, lifecycle, evidence references and audit history across restarts. |
| Q6.11 | Workflow coordinator | Persist checkpoints, ownership, deadlines and retry state. Resume under one worker after interruption. |
| Q6.12 | Model gateway | Route authorized inference calls and enforce provider fallback and budget rules. |
| Q6.13 | Knowledge retrieval | Find relevant runbooks and previous tickets with source references and access checks. |
| Q6.14 | Evidence collector | Coordinate read-only adapters and report missing sources. |
| Q6.15 | Diagnosis module | Compare explanations against supporting and conflicting evidence. Report unknown when warranted. |
| Q6.16 | Diagnosis reviewer | Verify citations against original records, check for contradictions and determine whether the evidence distinguishes competing causes. Permit a recommendation only if supported. Otherwise request a targeted check or escalate if evidence is exhausted. |
| Q6.17 | Isolated test runner | Replay the failure and run regression checks in a disposable sandbox after human authorization. |
| Q6.18 | Approval manager | Verify reviewer scope and bind the decision to the tested revision and target. Expire requests after 24 hours or invalidate on changes. |
| Q6.19 | Authorized external executor | The responsible engineer triggers the existing delivery pipeline. Only a separately scoped ticket adapter writes investigation updates. |
| Q6.20 | Recovery verifier | Check request replay, logs and baseline error rates independently. Require human confirmation before closure. |
| Q6.21 | Artifact store | Preserve large evidence files and resolve versioned references for authorized incident readers. |
| Q6.22 | Platform telemetry collector | Expose queue delays, step spans, retries, provider latency, resource use and failure counters. |

### 6.7 Trust boundaries · Q6.17–Q6.20, Q6.37, Q6.39

```mermaid
flowchart TD
  S[Untrusted sandbox] -->|Test evidence only| V[Independent checks]
  V --> A[Approval manager]
  H[Authorized engineer] -->|Review exact revision| A
  A -->|Decision record| H
  H -->|Manual release| P[Existing delivery pipeline]
  P --> T[Target environment]
  T -->|Read-only evidence| R[Recovery verifier]
```

The existing external pipeline fills the trusted dispatcher role for production. The MVP only observes deployment and verifies recovery. Sandbox output cannot authorize a change. The model and generated code are untrusted. Isolate their execution from the policy checks and credential broker. Only scoped broker operations can access evidence sources. Keep deployment credentials outside the assistant. Use synthetic targets in tests.

### 6.8 Alternatives and trade-offs · Q6.5–Q6.7, Q6.33

Independent services add network failures, version coordination, deployment overhead and distributed debugging. Reconsider when load tests show a specific bottleneck requiring independent scaling. Revisit orchestration if recovery or scaling becomes an operational burden, self-hosted inference if measured cost or data controls justify it, and a custom dashboard if existing views cannot support responders.

## Page 29 acceptance review

**Provisional assumption** — The intake and investigation workload fits one release and the current concurrency limit. Neeraj138 will test intake latency, resource contention and queue waits under overlapping synthetic incidents.

Reviewed by ChatGPT for the solo workflow. All 14 candidate choices have decision records. The design carries forward Artifact 4’s intake and recovery requirements and Artifact 5’s separation of model output, approval and execution. No unresolved disagreement was identified in the solo discussion. Physical deployment, sizing and provider benchmarks remain open.

| Section | Questions | Documented |
|---|---|---|
| 6.1 Context diagram | Q6.34 | Yes |
| 6.2 Container and process diagram | Q6.1–Q6.4, Q6.8, Q6.21, Q6.35, Q6.38 | Yes |
| 6.3 Component diagram | Q6.12–Q6.16, Q6.27, Q6.36, Q6.38 | Yes |
| 6.4 Technology selection | Q6.23, Q6.24, Q6.25, Q6.26, Q6.27, Q6.28, Q6.29, Q6.30, Q6.31, Q6.32, Q6.33 | Yes |
| 6.5 Architecture decision records | Q6.5–Q6.8, Q6.21, Q6.23, Q6.24, Q6.25, Q6.26, Q6.27, Q6.29, Q6.30, Q6.31, Q6.32 | Yes |
| 6.6 Component ownership | Q6.1–Q6.4, Q6.9–Q6.22 | Yes |
| 6.7 Trust boundaries | Q6.17–Q6.20, Q6.37, Q6.39 | Yes |
| 6.8 Alternatives and trade-offs | Q6.5–Q6.7, Q6.33 | Yes |
