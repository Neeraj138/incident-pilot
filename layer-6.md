# Layer 6 — System architecture

[Requirements](layer-4.md) · [Threat model](layer-5.md) · [Scope](layer-2.md) · [Incident catalog](layer-3.md)

**Progress** — 29 of 39 questions covered. Sections A and B are complete. Physical placement is provisional.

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
| Q6.28, Q6.30–31, Q6.33 | G · Q2.9–14, Q3.28–32, Q5.12 | Reuse adapter, sandbox and observability decisions. Defer unnecessary infrastructure. | 6.4, 6.8 |
| Q6.36–Q6.37, Q6.39 | G · Q5.12–14, Q5.17–20, FR-011–013 | Show provider routing, human control and isolation boundaries | 6.3, 6.7 |

## Artifact 6 — System architecture document (in progress)

### 6.1 Context diagram · Q6.34 open

The pilot investigates synthetic HTTP 500 incidents for one cloud-hosted web application. An engineer or existing monitor submits an incident. Responders receive evidence and recommendations through the ticket. External systems retain deployment authority. Complete the overall view after the remaining boundaries are settled.

### 6.2 Container and process diagram · Q6.1–Q6.4, Q6.8, Q6.21

**Q6.8** — Build once from a shared codebase. Start the intake API and queue consumer using separate entry points under independent supervision. Both import the same domain rules, event schemas and persistence contracts. Pass an investigation ID through the queue and load state from durable storage. Restarting the API need not restart a worker.

**Provisional MVP layout** — One API process and one worker process with two asynchronous investigation slots on the same host. Neeraj138 will test two overlapping investigations and a worker restart while measuring intake latency and checkpoint recovery. A host failure can still stop both. Untrusted code runs in the separate restricted sandbox.

```mermaid
flowchart LR
  C[Engineer or monitor] --> I[Intake]
  I -->|Create or match| R[(Incident records)]
  I -->|New investigation| Q[Work queue]
  I -->|Ticket ID and status| C
  Q --> W[Background workers]
  W <-->|Resume and checkpoint| P[(Workflow progress)]
  W -->|Findings and status| R
  W -->|Sanitized logs, diffs and test reports| A[(Private artifact store)]
  W -->|Artifact references| R
```

**Q6.1–Q6.2** — Authorize, validate, deduplicate and record the submission. Publish new work before acknowledging. A duplicate updates the existing ticket without another job. Return the ticket ID and status without waiting for a worker. Provisional p95 targets are one second for intake and 300 ms for publication within that budget.

**Q6.3–Q6.4** — Workers collect evidence, request analysis, prepare recommendations and update the timeline asynchronously. They checkpoint completed steps, reconcile uncertain writes after failure and respect cancellation. Limit all workers together to two active investigations. Queue the rest. Stop unresolved work after 30 minutes from pickup or earlier when evidence runs out. Preserve findings and escalate. Waiting for approval frees the slot.

### 6.3 Component diagram · Q6.12–Q6.16, Q6.36

```mermaid
flowchart LR
  W[Investigation workflow] --> E[Evidence collection]
  W --> K[Knowledge retrieval]
  E -->|Sanitized observations| D[Diagnosis]
  K -->|Cited procedures and cases| D
  D -->|Scoped request| G[Model gateway]
  G --> P[Primary provider]
  G -->|Bounded fallback| F[Backup provider]
  G -->|Validated response| D
  D -->|Ranked hypotheses| R[Diagnosis reviewer]
  E -->|Source evidence| R
  R -->|Review outcome and reasons| W
```

The gateway normalizes responses and enforces call, time and spend limits. The model has no authority to grant access. The reviewer checks the original evidence independently of the diagnosis generator.

### 6.4 Technology selection · Prior constraints for Q6.28, Q6.30, Q6.31, Q6.33

Sections A and B are complete. The candidate stack review is pending.

- **Q6.28** Expose one inference contract. Provider adapters translate requests, responses, usage and errors while retaining provider identity for audit.
- **Q6.30** Use disposable isolated execution with synthetic data, restricted network access, no production secrets or host mounts, resource limits and cleanup.
- **Q6.31** Evaluate the metric collection, dashboard and distributed tracing candidates discussed in Q3.28–30. Reuse existing monitoring where possible. Prior examples do not establish vendor approval.
- **Q6.33** Defer cluster orchestration, separate services, self-managed accelerators and a bespoke dashboard. See 6.8 for reconsideration criteria.

### 6.5 Architecture decision records · Q6.5–Q6.8, Q6.21

**ADR-001 · Accepted in Q2.10 — Modular monolith.** Keep one application codebase with explicit module interfaces and a common release. This lets a solo developer test and release changes together. Independent scaling is limited. Revisit if measured contention or release dependencies justify extracting a component. The shared codebase does not remove isolation requirements.

**ADR-002 · Q6.8 — Separate runtime roles.** Use independently started processes sharing a release. This avoids tying long jobs to the request process. A worker can move to another host later if contention or availability warrants it.

**ADR-003 · Q6.21 — Private object storage.** Store sanitized large artifacts separately from transactional records. Save the stable artifact ID, incident ID, version and metadata in the database. Link the same artifact from the ticket through an authenticated download route that checks incident permissions on each request. This keeps records small but requires coordinated retention and handling of missing objects. S3 is a candidate. Provider selection remains open.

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

## Remaining work

- **C** — Q6.23–27, Q6.29 and Q6.32. Complete all 14 candidate ADRs after A and B, including the previously discussed candidates.
- **D** — Q6.34, Q6.35 and Q6.38. Complete the architecture views after the remaining decisions.

**Provisional assumption** — The intake and investigation workload fits one release and the current concurrency limit. Neeraj138 will test intake latency, resource contention and queue waits under overlapping synthetic incidents.
