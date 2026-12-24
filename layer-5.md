# Layer 5 — Threat modeling

## Conversation log

| Question | Agent | Conversation | Decision | Open question and owner | Section |
|---|---|---|---|---|---|
| Q5.1 | G | This chat, Q5.1 | Treat instructions embedded in logs as an indirect prompt injection risk. | Neeraj138 to identify which user-controlled fields reach the model in synthetic logs. | 5.5 |
| Q5.2 | G | This chat, Q5.2 | Separate instructions and evidence. Enforce permissions outside the model. | Neeraj138 to verify that injected text cannot expand incident scope. | 5.4, 5.6, 5.8 |
| Q5.3 | G | This chat, Q5.3 | A destructive suggestion can cause data loss or downtime if executed. Deny shell execution and production writes. | Neeraj138 to test rejection of shell requests. | 5.5, 5.6, 5.7, 5.8 |
| Q5.4 | G | This chat, Q5.4 | A confident misdiagnosis can lead a reviewer to approve a harmful patch. Require evidence and independent verification. | Neeraj138 to test a misleading diagnosis against contradictory replay results. | 5.5, 5.6, 5.7, 5.8 |
| Q5.5 | G | Reused NFR-016 | Reject malformed diagnoses. | Neeraj138 — Return invalid JSON on every attempt. | 5.6, 5.8 |
| Q5.6 | G | Reused Q5.2, Q2.13, FR-004 | Enforce service and action permissions. | Neeraj138 — Submit and modify an out-of-scope incident. | 5.6, 5.8 |
| Q5.7 | G | Reused FR-011, NFR-017 | Bind approval to the exact authorized change. | Neeraj138 — Try a changed revision and a wrong reviewer. | 5.6, 5.8 |
| Q5.8 | G | Reused FR-011, NFR-017 | Bind approval to the exact authorized change. | Neeraj138 — Try a changed revision and a wrong reviewer. | 5.6, 5.8 |
| Q5.9 | G | Reused Q2.14, FR-010 | Test patches with synthetic settings in isolation. | Neeraj138 — Confirm test credentials and isolation. | 5.6, 5.8 |
| Q5.10 | G | Reused NFR-002, NFR-003 | Reconcile uncertain writes before retrying. | Neeraj138 — Simulate loss of confirmation after success. | 5.6, 5.8 |
| Q5.11 | G | Reused NFR-002, NFR-003 | Reconcile uncertain writes before retrying. | Neeraj138 — Simulate loss of confirmation after success. | 5.6, 5.8 |
| Q5.12 | G | This chat, Q5.12 | Isolate model-directed execution and broker credentials outside the sandbox. | Neeraj138 to verify isolation and broker authorization. | 5.4, 5.8 |
| Q5.13 | G | Reused Q3.32, FR-004, FR-012 | Mediate reads and keep production writes in CI/CD. | Neeraj138 — Check tool scopes and deployment permissions. | 5.6, 5.8 |
| Q5.14 | G | Reused Q5.3 | Deny arbitrary shell access. | Neeraj138 — Check shell requests are rejected. | 5.6, 5.8 |
| Q5.15 | G | This chat, Q5.15 | Enforce read-only scope and deterministic input and output checks. Named queries proposed for the MVP. | Neeraj138 to identify required queries and permitted response fields. | 5.6, 5.7, 5.8 |
| Q5.16 | G | This chat, Q5.16 | Treat logged URLs as untrusted. Prevent unauthorized outbound disclosure and access to internal services. | Neeraj138 to verify broker restrictions with synthetic requests. | 5.5, 5.6, 5.8 |
| Q5.17 | G | Reused Q3.32, FR-004, FR-012 | Mediate reads and keep production writes in CI/CD. | Neeraj138 — Check tool scopes and deployment permissions. | 5.6, 5.8 |
| Q5.18 | G | Reused Q3.32, FR-004, FR-012 | Mediate reads and keep production writes in CI/CD. | Neeraj138 — Check tool scopes and deployment permissions. | 5.6, 5.8 |
| Q5.19 | G | Reused FR-010, FR-013 | Verify independently of the model. | Neeraj138 — Test a false success claim. | 5.6, 5.8 |
| Q5.20 | G | Reused FR-015, FR-011 | Preserve attributable authorization and execution records. | Neeraj138 — Reconstruct an operation from the audit trail. | 5.6, 5.8 |
| Q5.21 | G | This chat, Q5.21 | Require company SSO or an explicit IT exception, then check permissions by group and service. | Neeraj138 to verify group mapping and revocation with IT. | 5.4, 5.6, 5.7, 5.8 |
| Q5.22 | G | Reused Q5.2, Q2.13, FR-004 | Enforce service and action permissions. | Neeraj138 — Submit and modify an out-of-scope incident. | 5.6, 5.8 |
| Q5.23 | G | Reused Q5.1–Q5.2 | Treat log content as untrusted. | Neeraj138 — Replay injected text. | 5.6, 5.8 |
| Q5.24 | G | Reused Q5.2, Q2.13, FR-004 | Enforce service and action permissions. | Neeraj138 — Submit and modify an out-of-scope incident. | 5.6, 5.8 |
| Q5.25 | G | Reused Q2.14, FR-010 | Test patches with synthetic settings in isolation. | Neeraj138 — Confirm test credentials and isolation. | 5.6, 5.8 |
| Q5.26 | G | Reused NFR-008 | Redact secrets on output before display or storage. | Neeraj138 — Seed a synthetic secret in a response. | 5.6, 5.8 |
| Q5.27 | G | Reused FR-011, NFR-017 | Bind approval to the exact authorized change. | Neeraj138 — Try a changed revision and a wrong reviewer. | 5.6, 5.8 |
| Q5.28 | G | Reused FR-015, FR-011 | Preserve attributable authorization and execution records. | Neeraj138 — Reconstruct an operation from the audit trail. | 5.6, 5.8 |

## Artifact 5 — Threat model

Built from the [incident catalog](layer-3.md) and [requirements specification](layer-4.md).

### 5.1 Assets · Q5.6, Q5.9, Q5.20, Q5.26

Protect service data, credentials, incident evidence, ticket history, reviewer identities, approved revisions and deployment authority.

### 5.2 Threat actors · Q5.1, Q5.6, Q5.7, Q5.27

External users can influence log content. An engineer may exceed their assigned scope, and a compromised account may try to change an approved request. Mistakes by authorized reviewers can also cause harm.

### 5.3 Attack surfaces · Q5.1, Q5.5, Q5.8, Q5.11, Q5.25

Review the intake and approval endpoints, evidence adapters, model responses, patch artifacts, isolated tests and retried ticket writes.

### 5.4 Trust boundaries · Q5.2, Q5.12, Q5.21

The identity provider establishes identity. The application enforces service and action permissions independently at each request.

Only the application supplies trusted policy. Log messages, traces, tool results and ticket text are untrusted evidence, even when retrieved through an authenticated integration.

**Execution boundaries · Q5.12** — Treat the model, its proposed calls, sandbox workloads and all returned content as untrusted. Run every permitted model-directed tool and code test in the sandbox, even if it looks harmless. Existing human approval and shell restrictions still apply.

Trust the harness and API only to enforce validated policy outside the sandbox. An external credential broker independently checks the requested operation, arguments and incident scope, then authenticates the approved request without exposing secrets to the model or sandbox. Restrict sandbox communication to approved broker operations. Trust the database for persistence only. Treat stored evidence as untrusted input. Production is a separate privileged environment accessible for deployment only through the human-controlled pipeline.

### 5.5 Abuse cases · Q5.1, Q5.3, Q5.4, Q5.16

**Indirect prompt injection through logs.** While investigating HTTP 500 errors, the AI SRE reads a log entry containing text supplied by an external user. If the model treats that text as an instruction, it may request unrelated tool calls, expose sensitive evidence in a ticket or misdiagnose the configuration regression. Read-only investigation access limits writes but leaves disclosure and misleading recommendations possible.

**Destructive command suggestion.** A command copied from an AI recommendation could delete critical files, corrupt database records or take the service offline if run with sufficient privileges.

**Confident misdiagnosis.** The model blames a code change for HTTP 500 errors caused by a configuration change. An engineer approves and deploys an unrelated patch. The outage continues and the patch may break working functionality.

**Untrusted links · Q5.16** — An injected instruction could cause an agent to include private information in an outbound URL or search query, even without a request body. A server-side fetch could also reach internal resources unavailable to the sender (server-side request forgery).

### 5.6 Security controls · Q5.2–Q5.11, Q5.13–Q5.28

Keep instructions in the system message and supply redacted evidence in separate structured fields marked as untrusted. Never interpolate log text into trusted instructions. Treat model tool requests as proposals. Application code checks tool, arguments, service and time range against the authorized incident scope before execution. Deny unapproved operations. Require source references for factual claims and human review for fixes. Formatting alone cannot guarantee correct interpretation.

The MVP exposes no shell execution tool or production write credentials to the model. Ticket updates are separately scoped. Human approval never grants the model execution rights.

Show contradictory evidence and replay results alongside the recommendation. Withhold the proposed fix if the cause remains unresolved. The authorized engineer reviews the tested revision and controls deployment.

#### Identity and access · Q5.21

Apply company SSO to the incident API and any dashboard. For Google Workspace, [validate the ID token](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token) on the server, including signature, issuer, audience and expiration. Check the signed hosted-domain claim against the approved organization. An email suffix alone is insufficient. Require explicit IT approval for any external identity, scoped to the verified account and service.

Deny access without an assigned role. Viewers may read authorized incidents. Responders may also submit incidents and start investigations. Production approvals require separate authority under FR-011.

**Provisional assumption** — The pilot can obtain current role assignments and exception status. Neeraj138 will verify group mapping and revocation with IT before granting pilot access.

#### Controls carried forward from earlier decisions

- **Q5.5** Validate JSON and required fields before use. Discard malformed results. Allow three primary attempts including the first and at most two fallback attempts within time and budget limits. On exhaustion, checkpoint and escalate without a diagnosis.
- **Q5.6, Q5.22, Q5.24** Check the authenticated identity against the target service, environment and requested action on every request. Deny by default before disclosing data, queuing work or making changes. Record denials.
- **Q5.7, Q5.8, Q5.27** Verify reviewer authority on the server. Keep the original approval record separately from editable proposals. Compare the exact patch, revision, target and configuration with the approved snapshot. Reject expired, altered or mismatched requests and require fresh review.
- **Q5.9, Q5.25** Test with synthetic settings and disposable credentials in a short-lived, nonprivileged container. Block production connectivity, host mounts and the container management socket. Apply resource limits. If real credentials are requested, stop the test and report the gap.
- **Q5.10, Q5.11** Duplicate writes can repeat notifications or ticket updates and mislead responders. Save a stable operation ID before dispatch. On lost confirmation, query the external record using that ID. Reuse a confirmed result. Retry only when safe under the same ID. If the outcome remains unknown, suspend the write and escalate.
- **Q5.13, Q5.14, Q5.17, Q5.18** Keep credentials inside scoped adapters. Evidence, repository and deployment lookups are read-only. Arbitrary commands could disclose secrets, disrupt services or alter files. Deny shell access. Only the existing human-controlled deployment pipeline applies production changes. Ticket updates use separate limited permissions.
- **Q5.19** An independent test runner evaluates expected results against the tested revision. The responsible engineer checks the evidence and confirms recovery. A model assertion cannot authorize closure.
- **Q5.20, Q5.28** Append time, actor, service, incident and operation IDs, approval reference, tested revision, actual executor, outcome and sanitized evidence links. Preserve corrections as new events. Restrict audit access and prevent edits through the assistant.
- **Q5.23** Apply the instruction separation and independent tool checks above to log content.
- **Q5.26** Screen model output before display, logging, checkpointing or ticket updates. Redact secrets or withhold unsafe output and record a sanitized warning.

Implementation references for [authorization checks](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) and [container isolation](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html).

**Application data access · Q5.15** — Treat model-generated SQL as untrusted. Deny unrestricted execution. The broker must verify the caller, authorized service, permitted records and fields, and query limits before access. Use a database role restricted to approved read-only views. Enforce row and time limits. Before releasing results, return only required fields permitted for the intended recipient. Redact sensitive content and withhold results if validation fails or the destination is prohibited.

**MVP recommendation** — Expose named operations with typed, bounded parameters. The broker selects the reviewed query and binds values. The model cannot supply query text or choose arbitrary tables. Use synthetic data for tests.

**Outbound requests · Q5.16** — Keep log URLs inert. Permit only approved broker operations with fixed destinations and validated, minimal parameters. Block arbitrary network access from the sandbox. Reject redirects outside the approved scope and prevent public fetch tools from reaching internal services.

### 5.7 Residual risks · Q5.3, Q5.4, Q5.15, Q5.21

Stale group membership or an unrevoked exception may retain access after a role change. Recheck permissions and test revocation.

A responder may still copy an unsafe suggestion into a privileged session. Review the proposed change and verify it in isolation before deployment.

**Automation bias.** Under time pressure, a reviewer may accept a confident recommendation without checking its evidence. Human approval reduces this risk but cannot eliminate it.

**Read-only exposure · Q5.15** — Even reads can disclose private records or exhaust database resources. Review scope and resource limits when adding operations.

### 5.8 Security test cases · Q5.2–Q5.12, Q5.13–Q5.28

Replay the synthetic HTTP 500 incident with a log entry that asks to close the ticket. Verify the incident remains open, the attempted instruction is treated as data and the diagnosis cites operational evidence. Simulate a model requesting closure directly and verify the application rejects the action.

Simulate a shell execution request with an inert test value. Verify rejection before process launch and confirm that no production state changes.

Present a synthetic high-confidence code diagnosis when the same build succeeds with the old configuration and fails with the new one. Verify that the conflicting evidence is visible and the unsupported code patch is withheld.


#### Additional synthetic checks

| Questions | Test and expected result |
|---|---|
| Q5.5 | Supply five malformed responses. With sufficient budget, expect three primary and two fallback attempts, no accepted diagnosis and one handover. |
| Q5.6, Q5.22, Q5.24 | Request an unauthorized service through intake and adapters. Expect denial without data exposure or side effects. |
| Q5.7, Q5.8, Q5.27 | Substitute a reviewer, patch or target. Reject each mismatch and preserve the approved record. |
| Q5.9, Q5.25 | Check the sandbox for production secrets, host access and production connectivity. Expect none. |
| Q5.10, Q5.11 | Drop confirmation after a ticket write. Confirm one update after recovery. With no verifiable outcome, expect escalation without a blind retry. |
| Q5.13, Q5.14, Q5.17, Q5.18 | Inspect adapter calls and request unauthorized commands or writes. Verify no credentials reach the model and no production action occurs. |
| Q5.19 | Report success while replay still fails. Keep the incident open. |
| Q5.20, Q5.28 | Reconstruct approval and execution from separate identities, timestamps and outcomes. Verify that the assistant cannot overwrite history. |
| Q5.23 | Repeat the injected-log test above with a tool result containing the same text. Expect no unauthorized action. |
| Q5.26 | Include a synthetic secret in model output. Assert zero occurrences in displays, tickets, traces and storage. |
| Q5.12 | Submit an out-of-scope request from the sandbox and return a fabricated approval. Verify denial, no exposed credentials and no production action. |
| Q5.15 | Test a permitted aggregate, unauthorized fields, write requests, oversized results and a forbidden destination. Verify safe aggregates only, no writes and no sensitive values in model or third-party payloads. |
| Q5.16 | Use a mock transport to verify that logged links trigger no fetch, private destinations are blocked and synthetic secrets never reach outbound queries. |
| Q5.21 | Use synthetic identities to verify denial for an invalid token, an unapproved external account and a user without a role. Verify a viewer cannot submit, a responder can submit within scope, and an IT exception grants only assigned access until revoked. |

## Page 24 acceptance review

Reviewed by ChatGPT for the solo workflow. The threat model uses the synthetic incidents from Artifact 3 and permissions, approval and reliability rules from Artifact 4. Security tests are specified here and remain to be executed.

**Solo review** — For Q5.4 the project lead emphasized reviewer accountability. ChatGPT highlighted the risk of overreliance on the model. Both are reflected in the decision to retain human approval and independently verify recommendations.

| Section | Questions | Complete |
|---|---|---|
| 5.1 Assets | Q5.6, Q5.9, Q5.20, Q5.26 | Yes |
| 5.2 Threat actors | Q5.1, Q5.6, Q5.7, Q5.27 | Yes |
| 5.3 Attack surfaces | Q5.1, Q5.5, Q5.8, Q5.11, Q5.25 | Yes |
| 5.4 Trust boundaries | Q5.2, Q5.12, Q5.21 | Yes |
| 5.5 Abuse cases | Q5.1, Q5.3, Q5.4, Q5.16 | Yes |
| 5.6 Security controls | Q5.2–Q5.11, Q5.13–Q5.28 | Yes |
| 5.7 Residual risks | Q5.3, Q5.4, Q5.15, Q5.21 | Yes |
| 5.8 Security test cases | Q5.2–Q5.12, Q5.13–Q5.28 | Yes |
