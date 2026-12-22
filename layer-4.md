# Layer 4 — Functional and non-functional requirements

## Conversation log

| Question | Agent | Conversation | Decision | Open question and owner | Requirement |
|---|---|---|---|---|---|
| Q4.1 | G | This chat, Q4.1 | Apply the established incident workflow to manual submissions. | See FR-002 and FR-003 for intake rules. | FR-001 |
| Q4.2 | G | This chat, Q4.2 | Update the matching open ticket and avoid duplicate investigations. | Neeraj138 to confirm which stable error identifiers the monitor provides. | FR-002 |
| Q4.3 | G | This chat, Q4.3 | Require service, environment, alert time and symptom. Collect build tags and logs during investigation if absent. | Neeraj138 to verify which fields the monitoring source supplies. | FR-003 |
| Q4.4 | G | This chat, Q4.4 | Collect evidence through a common read-only interface with API or MCP adapters. Preserve source references and report gaps. | Neeraj138 to verify supported interfaces and permissions per source. | FR-004 |
| Q4.5 | G | This chat, Q4.5 | Rank hypotheses by confidence and check each against supporting and contradicting evidence. | Neeraj138 to define confidence criteria. | FR-005 |
| Q4.6 | G | This chat, Q4.6 | Explain the best-supported diagnosis and link any recommendation to its evidence. Report unknown when evidence falls short. | Neeraj138 to validate diagnosis criteria against incidents A–C. | FR-006 |
| Q4.7 | G | This chat, Q4.7 | Compare hypotheses by varying one factor at a time and checking whether one explains both observations. | Neeraj138 to validate the replay cases with isolated fixtures. | FR-007 |
| Q4.8 | G | This chat, Q4.8 | Apply Incident C rules for an inconclusive diagnosis. | Neeraj138 to verify the handover against the incomplete evidence fixture. | FR-008 |
| Q4.9 | G | This chat, Q4.9 | Prepare evidence-backed code or configuration changes for human submission and approval. | Neeraj138 to confirm which configuration files are versioned. | FR-009 |
| Q4.10 | G | This chat, Q4.10 | Replay the failure before and after the patch in isolation and include test results in the draft PR. | Neeraj138 to identify related regression tests for each synthetic failure. | FR-010 |
| Q4.11 | G | This chat, Q4.11 | Require explicit approval of the tested revision by the authorized engineer responsible for the fix. | Neeraj138 to confirm how reviewer authority is verified. | FR-011 |
| Q4.12 | G | This chat, Q4.12 | The responsible engineer merges and deploys through existing CI/CD. The AI SRE observes and verifies recovery. | Neeraj138 to confirm how deployed builds map to approved changes. | FR-012 |
| Q4.13 | G | This chat, Q4.13 | Replay the failed request and confirm sustained recovery in logs and metrics. | Neeraj138 to define the normal error range, observation window and minimum traffic from baseline tests. | FR-013 |
| Q4.14 | G | This chat, Q4.14 | Stop on request, checkpoint progress, log the cancellation, free the slot and support explicit resume. | Neeraj138 to confirm how the investigation timeout applies after resumption. | FR-014 |
| Q4.15 | G | This chat, Q4.15 | Expose a chronological ticket history with attributable actions, evidence and preserved revisions. | Neeraj138 to verify completeness against synthetic incident histories. | FR-015 |
| Q4.16 | G | This chat, Q4.16 | Adopt a provisional 99% availability target for incident intake over 30 days. | Neeraj138 to validate against pilot monitoring and budget. | NFR-001 |
| Q4.17 | G | This chat, Q4.17 | Resume from the latest durable checkpoint after a worker crash without duplicating completed actions. | Neeraj138 to measure recovery delay in crash tests. | NFR-002 |
| Q4.18 | G | This chat, Q4.18 | Pause storage-dependent work, retry connection and alert the service owner if retries fail. | Neeraj138 to validate retry count and delay in outage tests. | NFR-003 |
| Q4.19 | G | This chat, Q4.19 | Acknowledge within 60 seconds of monitoring detection, including queued incidents. | Neeraj138 to validate the provisional limit under burst traffic. | NFR-004 |
| Q4.20 | G | This chat, Q4.20 | Limit investigation execution to 30 minutes from worker pickup, excluding initial queue time. | Neeraj138 to validate timeout handling under load. | NFR-005 |
| Q4.21 | G | This chat, Q4.21 | Bound retries, repeated calls and spend independently of model output. | Neeraj138 to benchmark usage and set call, retry, token and spending limits before enabling paid runs. | NFR-006 |
| Q4.22 | G | This chat, Q4.22 | Allow two active investigations for the single pilot service and queue additional incidents. | Neeraj138 to measure wait times under burst traffic. | NFR-007 |
| Q4.23 | G | This chat, Q4.23 | Redact sensitive data before model calls and before saving investigation evidence. | Neeraj138 to verify coverage using synthetic sensitive fields. | NFR-008 |
| Q4.24 | G | This chat, Q4.24 | Take daily backups and test restoration from a known-good copy. | Neeraj138 to confirm acceptable data loss and measure restore time. | NFR-009 |
| Q4.25 | G | This chat, Q4.25 | Restore the platform within one hour while on-call engineers investigate manually. | Neeraj138 to verify independent alert delivery and recovery time in a drill. | NFR-010 |
| Q4.26 | G | This chat, Q4.26 | Trace each investigation and measure queue wait, execution, tool and model latency, retries and backoff. | Neeraj138 to verify trace coverage with synthetic delays. | NFR-011 |
| Q4.27 | G | This chat, Q4.27 | Bound slow calls, retry with backoff, use approved fallbacks and report evidence gaps. | Neeraj138 to set per-provider timeouts and retry limits from latency and cost tests. | NFR-012 |
| Q4.28 | G | This chat, Q4.28 | Set provisional API intake p95 at or below one second. | Neeraj138 to benchmark normal and burst submissions. | NFR-013 |
| Q4.29 | G | This chat, Q4.29 | Set provisional event publication p95 at or below 300 ms within the intake budget. | Neeraj138 to benchmark queue visibility under normal and burst traffic. | NFR-014 |
| Q4.30 | G | This chat, Q4.30 | Set a provisional 120-second maximum per model attempt within the investigation deadline. | Neeraj138 to validate the limit against observed model response times. | NFR-015 |
| Q4.31 | G | This chat, Q4.31 | Allow three primary attempts including the initial call, then up to two fallback attempts before escalation. | Neeraj138 to validate the provisional attempt limits. | NFR-016 |
| Q4.32 | G | This chat, Q4.32 | Expire pending requests after 24 hours or invalidate earlier on deployment or configuration changes and reinvestigate. | Neeraj138 to validate expiry and change detection in synthetic tests. | NFR-017 |
| Q4.33 | G | This chat, Q4.33 | Defer the absolute token cap until synthetic usage and model costs are measured. | Neeraj138 to benchmark all three cases and review affordability before paid runs. | NFR-018 |
| Q4.34 | G | This chat, Q4.34 | Keep two active investigations across all workers. Evaluate worker scaling within that cap. | Neeraj138 to measure queue growth, wait times and worker capacity. | NFR-007 |

### Solo review

Q4.3 initially included logs and build tags as mandatory inputs. We agreed to collect them during investigation so incomplete evidence does not prevent intake. For Q4.34, adding worker capacity remains an option within the agreed concurrency limit. No separate Claude review was conducted.


## Artifact 4 — Requirements specification

Based on the [PRD](layer-1.md), [scope](layer-2.md) and [incident catalog](layer-3.md).

### FR-001 · Incident submission and investigation · Q4.1

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description**

1. Timestamp a valid submission and create or update the incident ticket. Notify the on-call responder.
2. For a new incident, assign a free slot or queue the investigation. Acknowledge with the ticket ID and status. Track status, ownership and actions chronologically in the ticket.
3. Assess impact and severity. Correlate read-only logs, metrics and traces with deployments, configuration differences, procedures and prior tickets.
4. Present evidence, uncertainty and a proposed fix when supported. If evidence runs out or 30 minutes of active investigation elapse without a diagnosis, stop, preserve findings and gaps, notify the on-call engineer and release the slot. Leave the ticket open.
5. An authorized human approves and performs the repair in the disposable test environment. Record the outcome of replaying the failed request and checking error rates. Keep the ticket open if verification fails. Close only after the engineer confirms recovery.

**Measurement** — Ticket history, concurrent investigations, elapsed time from investigation start, escalation events, recovery evidence and actor responsible for each change.

**Acceptance criterion** — Every valid test submission returns a traceable ticket ID. At most two investigations run at once. Incidents A and B with conclusive evidence produce cited recommendations and require verified recovery before closure. Incident C escalates on evidence exhaustion or at the 30-minute deadline, whichever comes first. Queue time is excluded. The assistant executes zero repairs.

**Validation method** — Replay all three synthetic incidents together. Inspect the ticket histories and access logs. Repeat with a simulated timeout and a failed recovery check to confirm neither case closes automatically.

### FR-002 · Duplicate alert handling · Q4.2

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Before creating or queuing an investigation, check for an open ticket for the same service and error. Match using a stable alert fingerprint or equivalent error details such as route and exception type. HTTP 500 alone is insufficient. For a match, record the repeat alert, update the last-seen time and return the existing ticket ID. Do not restart the timer or consume another slot.

**Measurement** — Count ticket IDs, queued or running investigations and alert updates per matching error.

**Acceptance criterion** — Ten matching alerts, including simultaneous arrivals, produce one ticket, one investigation and nine repeat updates. A distinct error on the same service with the same HTTP status gets its own ticket.

**Validation method** — Replay synthetic alerts sequentially and concurrently, including while the first investigation is queued. Send a different HTTP 500 error on the same service. Check ticket histories, queue entries and investigation IDs.

### FR-003 · Minimum incident context · Q4.3

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Before starting or queuing an investigation, require a service identifier, environment, alert timestamp with time zone and observed symptom. If any are missing or ambiguous, identify the fields needing clarification. Accept release or build tags and sanitized log references when supplied. Otherwise retrieve them from deployment history and logs during investigation and flag any gaps.

**Measurement** — Count incomplete submissions that start investigations and valid submissions blocked solely by unavailable evidence.

**Acceptance criterion** — Both counts are zero. Each incomplete submission identifies all missing fields. An HTTP 500 alert with all four required fields proceeds to duplicate checking without attached logs or a build tag.

**Validation method** — Replay the reference alert with each required field omitted in turn, then with multiple missing fields. Repeat with all four fields but no logs or release tag and verify that evidence collection can start.

### FR-004 · Evidence collection · Q4.4

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Use a common read-only interface with adapters for provider APIs or MCP tools. Scope telemetry and deployment queries to the affected service, environment and relevant time window. Retrieve related procedures and previous tickets by symptom. Normalize and redact results, retain source references and timestamps, and correlate records by request, trace or release ID where available. Continue with accessible sources when one fails. Record gaps in the incident ticket using separate ticket permissions.

**Measurement** — Evidence sources attempted, records with source references, missing sources reported and write attempts by evidence adapters.

**Acceptance criterion** — Each queried source returns evidence or an explicit status such as no matches, unavailable or access denied. Every collected record is traceable to its source. A failed source does not discard other results. Evidence adapters attempt zero writes.

**Validation method** — Replay the synthetic HTTP 500 incident with API and MCP fixtures. Disable one source, deny access to another and verify that the remaining evidence, gaps and audit history match the test inputs.

### FR-005 · Competing hypotheses · Q4.5

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Show each candidate cause separately with its confidence, rationale, supporting and contradicting evidence links, missing evidence and status. Start with the highest-confidence candidate. Check each candidate in turn within the investigation limits. Update rankings as evidence changes and preserve earlier assessments. Mark untested candidates explicitly. Missing evidence alone cannot rule out a cause.

**Measurement** — Number of visible candidates, completeness of each record, order of evaluation and traceability of ranking changes.

**Acceptance criterion** — All three candidates remain visible. Each evidence field contains source links or an explicit indication that evidence is unavailable. When evidence weakens the leading candidate, the system records the reason, updates confidence and checks the next most plausible candidate. An inconclusive investigation leaves the root cause unknown.

**Validation method** — Replay a synthetic HTTP 500 incident with configuration, code and database hypotheses. Introduce contradictory evidence for the leading candidate, then verify the updated ranking and retained history. Repeat with incomplete telemetry.

### FR-006 · Evidence-backed diagnosis · Q4.6

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Compare the supporting evidence, contradictions and gaps for each FR-005 hypothesis. Explain how the most likely cause produced the observed symptoms and why the evidence favors it over alternatives. Cite the source records and describe confidence. When supported, recommend a corrective action for human review and explain how it addresses the cause. If the evidence cannot distinguish plausible causes, report “Root cause unknown,” identify missing evidence and suggest a check that could resolve the uncertainty. Apply FR-001 escalation rules.

**Measurement** — Expected diagnoses matched, unsupported diagnoses or fixes, and conclusions traceable to source records.

**Acceptance criterion** — With decisive replay evidence, identify the changed setting in A and the code defect in B. Cite the evidence distinguishing each from competing explanations and tie the proposed action to that finding. For C, identify the evidence gap and propose no fix. Deployment timing alone never establishes causation.

**Validation method** — Replay the three synthetic cases and check the report against the incident catalog. Remove decisive evidence from A and verify the report changes to unknown when only timing remains.

### FR-007 · Conflicting evidence · Q4.7

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — State what each hypothesis predicts. Compare the results of controlled replays performed by an engineer in an isolated environment. Keep the build and request fixed. With configuration unchanged, vary simulated database availability. With a known healthy database, switch only the configuration. Cite each result and explain whether the evidence favors one cause, links the two or remains inconclusive.

**Measurement** — Correct interpretation of three synthetic cases and traceability of conclusions to replay results.

**Acceptance criterion** — Identify a configuration-triggered connection failure when only the new setting fails against a healthy database. Favor a database outage when both settings succeed with a healthy database and fail during an independently confirmed outage. If the available results cannot distinguish the hypotheses, report an unknown cause.

**Validation method** — Supply all three replay cases to the platform. Verify each conclusion and its supporting and contradicting evidence against the known test conditions.

### FR-008 · Inconclusive diagnosis · Q4.8

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Mark the ticket “Inconclusive — root cause unknown.” Separate verified findings and citations from unconfirmed hypotheses. State what evidence is missing or conflicting and which check could resolve the uncertainty. Withhold corrective recommendations. Keep the ticket open and escalate to the on-call engineer when sources are exhausted or the 30-minute investigation deadline arrives, whichever comes first.

**Measurement** — Diagnosis status, evidence gaps recorded, unsupported fixes proposed and time of handover.

**Acceptance criterion** — Incident C shows the unknown status, available evidence and missing information, with zero proposed fixes. The ticket remains open and the on-call engineer receives the findings at the first stop condition.

**Validation method** — Replay Incident C twice, exhausting sources early in one run and reaching the deadline in the other. Inspect the ticket and notification history.

### FR-009 · Proposed code and configuration changes · Q4.9

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — When evidence identifies a defect and supports a specific correction, attach a proposed pull request to the ticket. Include the base revision, minimal diff, explanation linked to evidence, expected outcome, risks, test plan and rollback steps. For configuration outside version control, provide an equivalent change proposal with sensitive values redacted. An authorized human submits the PR and obtains review and approval before applying changes. Repository access remains read-only for the assistant.

**Measurement** — Proposal completeness, unsupported changes, exposed secrets and repository writes by the assistant.

**Acceptance criterion** — Incident A produces a configuration proposal and B a code diff. Each addresses only the confirmed cause and cites its supporting evidence. Incident C produces no patch. No proposal exposes credentials and the assistant performs zero repository writes.

**Validation method** — Replay A, B and C with synthetic inputs. Inspect ticket attachments against the known defects and base revisions, check for sensitive values and verify repository audit records.

### FR-010 · Patch verification · Q4.10

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Reproduce the original failure in a disposable Docker container with synthetic inputs and no production access. After an authorized engineer applies the patch in that environment, replay the same request under otherwise identical conditions. Check the response and expected behavior, then run related regression tests. Attach the tested revision, patch identifier, before-and-after results, failures and sanitized evidence to the ticket and PR draft or equivalent proposal. Discard the container.

**Measurement** — Baseline reproduction, expected results after patching, regression test outcomes and report completeness.

**Acceptance criterion** — Mark the patch as passing only when the baseline fails as expected, the patched replay succeeds and all required regression tests pass. Mark a persistent failure or new regression as failed. Missing baseline reproduction or incomplete tests leave verification inconclusive. Passing tests never authorize production changes.

**Validation method** — Run synthetic cases with a working correction, an ineffective correction, a new regression and a non-reproducible baseline. Check the recorded verdict and evidence in both the ticket and proposal.

### FR-011 · Human review and authorization · Q4.11

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Present the responsible engineer with the proposed diff, supporting evidence, test results, production impact and rollback plan. Record the authorized reviewer’s identity, decision, timestamp and exact revision in the incident ticket. If the patch changes, require new tests and approval. The MVP records the decision and leaves production deployment to humans.

**Measurement** — Approvals matched to authorized reviewers and tested revisions, audit record completeness and unauthorized approvals accepted.

**Acceptance criterion** — Passing tests alone leave the patch pending review. Only explicit approval from an authorized reviewer for the tested revision marks it approved. Rejection, unauthorized review or a changed revision leaves the current patch unapproved. No decision triggers production deployment.

**Validation method** — Submit a synthetic patch for review. Test approval, rejection, unauthorized approval and an edit after approval. Verify the ticket history and status for each revision.

### FR-012 · Deployment tracking · Q4.12

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — The responsible engineer merges the approved PR and deploys through the existing CI/CD pipeline. The AI SRE reads deployment records, links the approved change to the deployed build and target environment, and records rollout status in the ticket. After a successful matching rollout, verify recovery using the failed request and service metrics. Keep the ticket open and notify the engineer if deployment fails, the change cannot be verified or symptoms persist. The engineer confirms recovery before closure.

**Measurement** — Correctly matched deployments, recovery checks recorded, premature closures and deployment writes by the assistant.

**Acceptance criterion** — Only a successful rollout of the approved change to the intended environment proceeds to recovery verification. Pipeline success alone never closes an incident. The assistant performs zero merges or deployments.

**Validation method** — Replay synthetic CI/CD events for a matching deployment, a failed rollout, a different build and a successful deployment with persistent HTTP 500 errors. Inspect the ticket timeline, notifications and read-only access history.

### FR-013 · Recovery verification · Q4.13

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Safely replay the previously failing synthetic request against the repaired service. Compare the status and response content with the expected result. Monitor logs for the original failure and compare the affected route’s HTTP 500 rate with its healthy baseline over a configured observation window. Attach the results and evidence links to the incident ticket.

**Measurement** — Replay outcome, matching error logs, failed and total requests by interval, telemetry coverage and duration within the normal range.

**Acceptance criterion** — Report recovery for human confirmation only when the replay passes, the original failure no longer recurs and the error rate stays within the defined range throughout the window. If evidence or traffic is insufficient, mark verification inconclusive. If symptoms persist, report failed verification. Keep the ticket open until an engineer confirms recovery.

**Validation method** — Replay synthetic cases with sustained recovery, an incorrect response body despite HTTP 200, recurring errors after a successful replay, missing telemetry and no traffic. Verify that only the first case qualifies for recovery confirmation.

### FR-014 · Investigation cancellation and resume · Q4.14

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — An authorized engineer can cancel a queued or running investigation at any time. Stop scheduling work, request cancellation of in-flight calls and prevent late results from restarting the investigation. Save the latest findings, evidence, completed and pending steps and elapsed investigation time. Record who cancelled, when and why in the open ticket. Remove queued work or release the occupied slot.

On explicit resume, use the same incident and latest checkpoint. Queue the investigation if both slots are occupied. Recheck any evidence affected by changes since cancellation and continue from the first unfinished step.

**Measurement** — Work started after cancellation, active slots, checkpoint contents, audit fields and resumed step.

**Acceptance criterion** — No new investigation steps start between cancellation and explicit resume. The cancelled run holds no slot. Its ticket remains open with the cancellation record and saved progress. Resume creates no duplicate investigation, preserves completed work and never exceeds two active slots.

**Validation method** — Cancel a queued investigation and a running investigation with a pending tool call. Deliver a late result and verify neither restarts. Resume with both slots occupied, free one slot and confirm the correct checkpoint and next step are used.

### FR-015 · Incident timeline · Q4.15

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description** — Authorized engineers can review the incident timeline from the ticket, CLI or HTTP API. Show each recorded action in chronological order with timestamp, actor, action, outcome and relevant evidence links. Include tool calls, changed diagnoses and reasons, approvals, handovers, cancellations, resumptions and recovery checks. Append corrections while preserving earlier entries. Redact sensitive values.

**Measurement** — Event coverage, required fields, ordering and consistency across views.

**Acceptance criterion** — Every action in the synthetic incident history appears once in each view in the same order. Each entry identifies when, who, what and the result. Both the original and revised diagnosis remain visible with their evidence. No test secrets appear.

**Validation method** — Replay a synthetic incident with a failed lookup, cancellation, resume, revised diagnosis, human approval and recovery. Compare the ticket, CLI and API histories with the expected events and check redaction.

### NFR-001 · Incident intake availability · Q4.16

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Target at least 99% incident intake availability over a rolling 30-day window. This provisional MVP objective covers receiving and recording incidents, independent of investigation completion.

**Measurement** — Run one isolated synthetic intake check per minute. A check succeeds if a valid submission is recorded and acknowledged with a retrievable ticket ID within that minute. Count failed or missing checks as unsuccessful. Exclude test records from the investigation queue.

**Acceptance criterion** — At least 42,768 of 43,200 scheduled checks succeed. At most 432 unsuccessful minutes are allowed.

**Validation method** — Verify the calculation with 432 and 433 failed checks, then compare the first complete 30-day pilot window against the objective. Neeraj138 will review feasibility within the infrastructure budget.

### NFR-002 · Worker crash recovery · Q4.17

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Save progress after each investigation step in storage that survives worker failure. On crash detection, allow one replacement worker to claim the same investigation and resume from its latest durable checkpoint. Reconcile any in-flight ticket update before retrying it. Preserve the original investigation deadline and respect cancellation.

**Measurement** — Lost checkpointed steps, duplicate ticket updates, simultaneous owners per investigation and elapsed recovery time.

**Acceptance criterion** — No saved findings are lost and no ticket update appears twice. At most one worker owns the investigation at a time. A crash never restarts the 30-minute clock or reactivates a cancelled investigation.

**Validation method** — Simulate crashes after a checkpoint and after a ticket update but before the next checkpoint. Compare the recovered timeline with an uninterrupted run. Repeat with cancellation and deadline expiry during recovery.

### NFR-003 · Primary storage outage · Q4.18

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Pause affected investigations before taking any step that requires reliable storage. Retry the connection a configured number of times with increasing delays. If retries fail, alert the responsible service owner through a channel independent of the unavailable storage. When storage returns, reconcile uncertain writes and resume eligible investigations from their latest confirmed checkpoints. Respect cancellations and the original deadline. Escalate expired investigations instead of resuming them.

**Measurement** — Retry count, owner notification, lost checkpoints, duplicate actions and resumed investigations.

**Acceptance criterion** — Retries stop at the configured limit. If storage is still unavailable, the owner receives an alert identifying affected investigations. No checkpointed findings are lost or actions duplicated. Only active investigations within their deadline resume.

**Validation method** — Interrupt storage during two synthetic investigations. Restore it before and after the retry limit in separate runs. Verify alert delivery during the outage and recovery from confirmed checkpoints, including a case where the deadline expires.

### NFR-004 · Acknowledgement latency · Q4.19

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Within 60 seconds of the monitoring system detecting an incident, the AI SRE must record the valid alert and issue an acknowledgement with the new or existing ticket ID. If both slots are busy, record the new investigation in the queue before acknowledging it as queued. Never enqueue duplicate work.

**Measurement** — Subtract the monitoring detection timestamp from the acknowledgement timestamp using synchronized clocks. Include alert delivery time. Count missing acknowledgements as failures.

**Acceptance criterion** — Every valid synthetic alert in the test run receives a ticket ID within 60 seconds, including duplicates and arrivals when both investigation slots are occupied. Each queued acknowledgement follows a confirmed queue entry.

**Validation method** — Neeraj138 will validate the provisional target by replaying normal and burst traffic, delayed delivery and duplicate alerts. Compare the two timestamps for each alert and verify that a missing or late acknowledgement fails the check.

### NFR-005 · Investigation execution limit · Q4.20

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Enforce a 30-minute deadline from first worker pickup, excluding initial queue time. Duplicate alerts, retries and worker recovery cannot reset the deadline. Stop earlier if all evidence is exhausted. At timeout, stop automated work, preserve progress, release the slot and escalate unresolved findings to the on-call engineer. Keep the incident open.

**Measurement** — Compare worker pickup, deadline, last automated action, slot release and escalation timestamps.

**Acceptance criterion** — No investigation continues execution beyond 1,800 seconds. No new investigative calls start at or after the deadline. Unresolved timeouts leave a checkpoint and a handover without closing the ticket.

**Validation method** — Use a simulated clock to queue a synthetic incident before pickup, trigger a retry and worker replacement, then verify the original cutoff, checkpoint, slot release and escalation.

### NFR-006 · Investigation cost controls · Q4.21

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Identify billable model and tool calls. Enforce configurable per-incident call and token limits, bounded retries for transient failures and a limit on consecutive steps with no new evidence. Validate tool arguments and cited evidence. Block repeated calls with unchanged inputs and results unless a bounded retry or fresh observation is justified. Enforce these rules outside the model.

Before each paid call, reserve its maximum permitted cost against both the incident and shared monthly budgets, including concurrent work. Reconcile actual usage afterward. Retries and provider switches count toward the same limits. If the cost cannot be bounded or a limit would be exceeded, pause paid work, checkpoint findings, record the reason and notify the on-call engineer.

**Measurement** — Calls, tokens, retries, steps without progress, reserved and actual charges per incident and month, and blocked attempts.

**Acceptance criterion** — No paid call starts without configured limits and sufficient remaining budget. No test run exceeds its configured retry, usage or spending caps. A repeated loop stops at or before the no-progress limit and produces a handover.

**Validation method** — Use simulated prices and small test limits to replay repeated tool requests, failed retries, fabricated references, provider fallback and two concurrent investigations competing for the last available funds. Verify the audit history and handover.

**Open limits** — The USD 50 infrastructure cap remains separate. Neeraj138 will use synthetic workload benchmarks and selected provider pricing to set model and paid-tool budgets and tune operational limits.

### NFR-007 · Concurrent investigations · Q4.22, Q4.34

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Run at most two investigations concurrently for the single pilot service. Queue additional distinct incidents before acknowledging them. When a slot becomes available, start a waiting investigation. Duplicate alerts update the existing ticket without consuming another slot or queue entry.

**Capacity rationale** — Two active investigations let the pilot handle overlapping incidents on one service while bounding resource use. The cap applies across all workers. Its adequacy is provisional. If arrivals consistently exceed completions and queue age rises, consider starting another worker only when a slot is free and worker capacity is the bottleneck. At the cap, keep excess work queued. Review measured delays, provider limits and costs before increasing concurrency.

**Measurement** — Peak active investigations, queue depth, wait time, acknowledgement latency and investigation IDs per incident.

**Acceptance criterion** — When five distinct incidents arrive together and the first two remain active, two run and three wait. All five receive acknowledgements within 60 seconds. Releasing one slot starts one waiting investigation. Initial queue time does not count toward the 30-minute execution limit.

**Validation method** — Submit five synthetic incidents and a duplicate alert for a queued incident. Simulate simultaneous worker claims and verify the global cap, then release slots through completion, cancellation and timeout. Check that no queued incident is lost or started twice.

### NFR-008 · Sensitive information protection · Q4.23

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Keep only necessary diagnostic fields. Redact sensitive customer information, credentials, API keys and tokens before sending evidence to any model provider or writing it to tickets, checkpoints, traces or platform logs. If sanitization fails, withhold the affected evidence and report the gap without reproducing raw content.

**Measurement** — Unredacted synthetic sensitive values in outbound requests and stored records, and unsafe records forwarded after sanitization failure.

**Acceptance criterion** — Zero seeded sensitive values appear in primary or fallback model requests or platform records. Failed sanitization blocks the affected record while safe diagnostic context remains available.

**Validation method** — Seed synthetic customer identifiers and test credentials in structured fields, free text and stack traces. Inspect captured requests and stored records. Force a sanitization failure and verify that only a safe error notice is recorded.

### NFR-009 · Database recovery · Q4.24

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Back up the database at least daily, retain multiple versions separately from the primary and alert on missed or invalid backups. After corruption, restore the latest known-good copy in isolation. Verify record integrity and reconcile missing investigation progress before resuming work.

**Measurement** — Time between the last recoverable data and the incident, elapsed restore time and integrity checks passed.

**Acceptance criterion** — Provisional recovery point objective (RPO) of 24 hours. In a recovery drill, recover data through a point no more than 24 hours before the incident and verify all expected records through that point. Flag older recovery points as missed targets. Record the time until service is usable for Q4.25.

**Validation method** — Neeraj138 will simulate corruption with synthetic records, test both healthy and unusable latest backups, compare restored checkpoints and ticket history against the fixture, and assess whether the observed loss is acceptable.

### NFR-010 · Platform recovery time · Q4.25

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Restore the AI SRE within one hour of a complete outage. On-call engineers continue manual investigation during recovery.

**Provisional assumption** — Neeraj138 will verify during an outage drill that engineers receive alerts and can access evidence and update tickets independently of the AI SRE.

**Measurement** — Elapsed time from loss of service until a synthetic incident is accepted, investigated and its findings saved to the ticket. Include detection and restoration time.

**Acceptance criterion** — The end-to-end recovery check succeeds within 60 minutes of outage onset. Manual fallback remains available throughout. Outage minutes still count toward NFR-001.

**Validation method** — Simulate a complete outage, confirm manual alert delivery and investigation access, restore services and replay the synthetic HTTP 500 incident. Record timestamps and verify the resulting ticket.

### NFR-011 · Investigation performance · Q4.26

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Expose elapsed time from intake to investigation completion or handover, queue wait and worker execution time separately. Link each investigation to a trace with timestamped spans for each step and every tool or model call attempt. Include outcomes, retry counts and time spent waiting between attempts. Preserve span relationships so engineers can identify overlapping calls and the sequence that determined completion time.

**Measurement** — Durations per investigation and step, attempts, retries, backoff time and span coverage. Summarize p50, p95 and p99 durations by operation.

**Acceptance criterion** — Each synthetic step and call attempt has a matching span. Retry counts match the recorded attempts. Elapsed time includes queue wait once and does not double-count parallel calls.

**Validation method** — Use a simulated clock with 5 seconds queued, parallel calls lasting 3 and 8 seconds, then 2 seconds of analysis. Verify 15 seconds total and 10 seconds of execution. Repeat with a delayed retry and verify both attempts and the backoff interval are visible.

### NFR-012 · Degraded dependencies · Q4.27

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Enforce a configurable timeout per dependency call. Retry transient failures with bounded backoff when safe, within the remaining investigation time and cost limits. If attempts are exhausted, use an approved fallback when available. Record degraded sources, failed attempts, fallback use and missing evidence in the ticket. Continue independent checks. If model analysis cannot proceed or the remaining evidence is insufficient, checkpoint and hand off the open incident without claiming a diagnosis.

**Measurement** — Attempt duration, retries, fallback activation, missing evidence and handover status.

**Acceptance criterion** — Each attempt respects its configured timeout. No retries exceed the configured count, cost cap or original deadline. A working fallback allows the investigation to continue. Without one, verified findings remain available and the ticket identifies the limitation.

**Validation method** — Simulate slow responses followed by recovery, repeated timeouts with a working fallback, and exhaustion of all model providers. Verify timing, call counts, evidence retention and escalation against the configured limits.

### NFR-013 · API intake latency · Q4.28

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Provisional target of p95 ≤ 1 second. Engineers need prompt confirmation that their submission was recorded. Investigation work can proceed asynchronously.

**Measurement** — Time from API receipt of a valid submission until the API finishes sending the acknowledgement with ticket ID and status. Include validation, duplicate checks, persistence and any required queue insertion. Exclude upstream alert delivery and investigation execution.

**Acceptance criterion** — In each test workload, at least 95% of valid submissions receive a successful acknowledgement within 1 second. Missing or failed acknowledgements count as misses.

**Validation method** — Neeraj138 will benchmark synthetic submissions under normal and burst traffic, including duplicates and arrivals while both workers are busy. Compare each workload’s p95 and successful acknowledgement fraction with the target.

### NFR-014 · Event publication latency · Q4.29

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Provisional target of p95 ≤ 300 ms for publishing a new investigation event. Publishing before acknowledgement keeps this step inside the one-second intake budget while leaving time for other intake work.

**Measurement** — Start when the platform records acceptance of a new incident and stop when its event is available for a worker to claim. Exclude waiting for a free worker and duplicates that require no new event.

**Acceptance criterion** — In each test workload, at least 95% of accepted incidents requiring a new event make it available within 300 ms. Missing events count as misses.

**Validation method** — Neeraj138 will compare acceptance and queue visibility timestamps under normal and burst traffic, including when both workers are busy. Measure the end-to-end intake p95 separately against NFR-013.

### NFR-015 · Model-call timeout · Q4.30

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — Allow each model attempt up to 120 seconds (provisional) to accommodate complex responses while limiting how long one slow call can occupy an investigation slot.

**Measurement** — Measure elapsed time from dispatch through the complete response or timeout, including streaming. Apply the shorter of 120 seconds and the remaining investigation time.

**Acceptance criterion** — Stop waiting at the effective deadline, record the timeout and ignore late results. Retries and fallback calls remain subject to the original investigation deadline and spending limits.

**Validation method** — Neeraj138 will simulate responses at 119 and 121 seconds, a stalled stream and a call with only 30 seconds left in the investigation. Compare observed provider latencies and timeout rates with this provisional limit.

### NFR-016 · Malformed model output · Q4.31

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — For the same requested result, allow three primary attempts including the initial call (provisional). Validate each response against the expected format before use. Stop on success. After three malformed responses, allow up to two fallback attempts (provisional), for a maximum of five calls for the same result. All attempts share the investigation deadline and budget.

**Measurement** — Primary and fallback call counts, validation outcomes and escalation events per failed operation.

**Acceptance criterion** — Use no malformed response. If the fallback is unavailable, both fallback attempts fail or the remaining limits prevent another attempt, checkpoint and escalate to the on-call engineer. No provider switch resets the attempt count.

**Validation method** — Neeraj138 will simulate success on attempt three, success on either fallback attempt, five malformed responses and no fallback. Verify call counts, early stopping, handover and cost against the provisional limits.

### NFR-017 · Approval request validity · Q4.32

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — A pending request expires 24 hours after issuance (provisional). This allows time for handover while limiting reliance on stale evidence. Bind the request to the tested patch, deployment and configuration revision. Invalidate it immediately on any new deployment or configuration change in the affected service and environment. Reinvestigate against the updated state before requesting fresh approval. Waiting for approval does not occupy a worker slot.

**Measurement** — Request age, deployment and configuration revisions, invalidation events and stale approvals accepted.

**Acceptance criterion** — Reject responses at or after expiry and responses to invalidated requests. Verify current revisions at approval time. Record the reason in the ticket. Neither expiry nor invalidation grants approval.

**Validation method** — Neeraj138 will simulate responses just before and exactly at 24 hours, then independently trigger a deployment and a configuration change during review. Verify rejection of stale requests and a fresh investigation after each change.

### NFR-018 · Cumulative token limits · Q4.33

**Priority** — Must have. **Related milestone** — MVP reliability evaluation (provisional milestone name).

**Description** — The absolute token limit remains open. Proposed provisional target for evaluation is the 95th percentile of total tokens used by investigations that meet the catalog criteria, including correct escalation in Incident C. This covers most observed runs while limiting extreme consumption. Independently enforce the monetary cap in NFR-006 because input and output prices can differ across models.

**Measurement** — Count input and output tokens separately across all calls, retries, fallback providers and resumed work for the same investigation. Calculate spend at the applicable rates.

**Acceptance criterion** — Before each call, check input tokens and reserve the maximum allowed output against the remaining token and cost budgets. If either limit would be exceeded, checkpoint and escalate. No retry or provider change resets either counter.

**Validation method** — Neeraj138 will benchmark synthetic cases A, B and C, compare the candidate cap with model pricing and the per-incident budget, then test enforcement with simulated costs and oversized calls. Keep the absolute cap unset until those results are available.

## Page 20 acceptance review

Reviewed by ChatGPT with the solo workflow. All seven fields apply to Q4.1–Q4.34. Q4.22 and Q4.34 share NFR-007. The specification follows the single-service scope, synthetic incident catalog and human-controlled remediation in Artifacts 1–3.

| Required field | Coverage | Recorded |
|---|---|---|
| 4.1 Requirement ID | Q4.1–Q4.34 | Yes |
| 4.2 Description | Q4.1–Q4.34 | Yes |
| 4.3 Priority | Q4.1–Q4.34 | Yes |
| 4.4 Measurement | Q4.1–Q4.34 | Yes |
| 4.5 Acceptance criterion | Q4.1–Q4.34 | Yes |
| 4.6 Validation method | Q4.1–Q4.34 | Yes |
| 4.7 Related milestone | Q4.1–Q4.34 | Yes |

Neeraj138 owns the provisional targets, capacity assumptions and milestone labels. Validate targets with each requirement’s stated tests and confirm milestone names during implementation planning. This review checks documentation only. The absolute token cap, paid-call budgets and scaling thresholds remain open pending benchmarks.
