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

## Artifact 4 — Requirements specification (in progress)

Based on the [PRD](layer-1.md), [scope](layer-2.md) and [incident catalog](layer-3.md).

### FR-001 · Incident submission and investigation · Q4.1

**Priority** — Must have. **Related milestone** — End-to-end MVP demonstration (provisional milestone name).

**Description**

1. Acknowledge a valid submission, timestamp it, create or update the incident ticket and return its ID. Notify the on-call responder.
2. Start the investigation if a slot is free. Otherwise queue it. Track status, ownership and actions chronologically in the ticket.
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
