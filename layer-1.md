# Layer 1 — Problem discovery

## Conversation log

| Question | Agent | Conversation | Decision | Open questions and owner | PRD |
|---|---|---|---|---|---|
| Q1.1 | G | This chat, Q1.1 | Group alerts by service, link related alerts across services to distinct incidents, then prioritize recurring problems by impact. | Project lead (solo) to determine how often failures recur, who is affected and where responders lose time. | 1.1 |
| Q1.2 | G | This chat, Q1.2 | Route to the affected service’s on-call team first. Use recent changes and past incidents to identify helpers. Retain ownership through verified recovery. | Solo project lead to confirm service owners, escalation contacts and coverage for shared failures. | 1.2 |
| Q1.3 | G | This chat, Q1.3 | Assess impact by service, timing, duration and recurrence. Include lost sales, customer uncertainty and engineering workload. | Solo project lead to check overnight demand, eventual purchase outcomes and responder hours. | 1.1 |
| Q1.4 | G | This chat, Q1.4 | Document the reported path from alert to initial investigation, resolution or handover to service engineers. | Solo project lead to review past handovers for repeated checks and missing context. | 1.3 |
| Q1.5 | G | This chat, Q1.5 | Automate evidence gathering, comparison, impact estimates, ticket updates and handover preparation. | Solo project lead to check whether incident records distinguish retries from distinct users. | 1.4 |
| Q1.6 | G | This chat, Q1.6 | Allow analysis, documentation and suggestions. A human decides and approves every corrective action. | Solo project lead to identify authorized approvers for each service. | 1.5 |
| Q1.7 | G | This chat, Q1.7 | Combine release details, logs, metrics and similar tickets with evidence for likely causes and confidence. | Solo project lead to check whether past incidents identify the active build at failure onset. | 1.4 |
| Q1.8 | G | This chat, Q1.8 | An unnecessary fix can prolong or widen an outage, increasing harm to users, the business and responders. | Solo project lead to review prior incidents for added downtime and newly affected features. | 1.1 |
| Q1.9 | G | This chat, Q1.9 | Give responders an early assessment and update it as evidence arrives. | Solo project lead to confirm severity and urgency criteria with responders. | 1.4 |
| Q1.10 | G | This chat, Q1.10 | Humans execute fixes in the MVP. Future assisted execution requires a permitted simple fix and approval of the exact steps. | Solo project lead to define eligible actions and approvers with each organization. | 1.5 |
| Q1.11 | G | This chat, Q1.11 | On-call engineers own simple fixes they are authorized to perform themselves. For escalated fixes, each responsible team approves its part. | Solo project lead to confirm who can approve for each team. | 1.5 |
| Q1.12 | G | This chat, Q1.12 | The approver verifies recovery and separates persistent failures or regressions from unrelated incidents. | Solo project lead to define normal error levels and observation periods per service. | 1.6 |
| Q1.13 | G | This chat, Q1.13 | State what is missing, keep the cause unknown and continue checking available evidence without guessing. | Solo project lead to identify required evidence for common incidents. | 1.5 |
| Q1.14 | G | This chat, Q1.14 | The platform coordinates incident response through verified recovery. Humans retain decision authority. | Solo project lead to confirm escalation contacts and recovery checks for each service. | 1.4 |
| Q1.15 | G | This chat, Q1.15 | Cite evidence, enforce read-only investigation and require explicit approval for permitted corrective actions. | Solo project lead to confirm allowed evidence sources and ticket permissions. | 1.5 |
| Q1.16 | G | This chat, Q1.16 | Start with an incident ticket, relevant logs, similar past cases and documented guidance. Defer broad correlation and automated fixes. | Solo project lead to test usefulness against past incidents. | 1.4 |
| Q1.17 | G | This chat, Q1.17 | Demonstrate a deployment-related HTTP 500 incident, evidence review, human-led fix and independent recovery check. Show how the investigation proceeds when missing evidence becomes available. | Solo project lead to select a repeatable test case and normal error baseline. | 1.6 |
| Q1.18 | G | This chat, Q1.18 | Compare engineering hours and time to verified recovery, tracking reopened incidents as a quality check. | Solo project lead to establish baselines, targets and a reopening window. | 1.6 |
| Q1.19 | G | This chat, Q1.19 | Prohibit production writes during investigation, unapproved changes and actions outside granted permissions. | Solo project lead to confirm the permitted action list with service owners. | 1.7 |
| Q1.20 | G | This chat, Q1.20 | Trace the HTTP 500 alert to the deployment and verify recovery, escalating unresolved cases. | Solo project lead to confirm escalation contacts and recovery checks. | 1.3 |
| Q1.21 | G | This chat, Q1.21 | Keep a chronological ticket history with evidence, decisions and handover checkpoints. | Solo project lead to confirm evidence retention and access permissions. | 1.4 |
| Q1.22 | G | This chat, Q1.22 | Require human review before a production change, after any plan change and before closure. | Solo project lead to confirm who can authorize irreversible changes. | 1.5 |

### Where the project lead and ChatGPT differed

**Solo review complete.** The project lead and ChatGPT (G) discussed all 22 questions in one conversation. This adapts the comparison on worksheet page 5 to the two participants in this project. No Claude review was conducted.

| Question | Project lead’s starting point | ChatGPT’s concern | Decision recorded in the PRD |
|---|---|---|---|
| Q1.2 · Incident ownership | Identify the likely cause and route the issue to the team behind the latest relevant change. | Waiting for diagnosis can leave the incident unassigned. The latest change may be unrelated. | Assign the service’s on-call responder immediately. Use release history to find collaborators while investigating. |
| Q1.5 · Affected users | Expect to retrieve a count of affected users directly from available records. | One user can generate many failed attempts. The evidence may only support a request count. | Report distinct users when supported. Otherwise report failed attempts and mark the user count unknown. |

### Clarifications and corrections

- **Q1.11 · Approval authority.** ChatGPT’s first summary omitted routine fixes. The project lead clarified that on-call engineers can handle simple fixes within their authority and own the outcome. Escalated changes require approval from the responsible team.
- **Q1.14 · Product responsibilities.** We clarified that the comparison is between two software products. Both participants agreed that humans retain accountability.
- **Q1.17 and Q1.20–Q1.22 · Scenario correction.** The project lead caught ChatGPT’s use of a payment demo and generic workflow. The revised demonstration, incident history and approval steps follow the page 4 scenario.

## Artifact 1 — Product requirements document

### Reference scenario · Worksheet page 4, section D

- An organization operates a Python web application.
- An engineer deploys a new version.
- The deployment changes a configuration value.
- The application starts returning HTTP 500 errors.
- The monitoring system detects the incident.

Every later artifact must remain consistent with this sequence. These facts come from the worksheet. The responder still needs evidence connecting the changed value to the errors. The specific setting, affected request and normal error rate remain open.

### 1.1 Problem statement · Q1.1, Q1.3, Q1.8

Engineers frequently receive failure alerts across several services. Responders must piece together scattered evidence and pass their findings to the next engineer. The goal is to reduce investigation time and effort while keeping responders in control of production changes. We still need to establish what causes the most disruption for users and engineers.

Group alerts by service and compare their timing with incident histories. Count distinct incidents, including those that affected several services. For each recurring pattern, check what users could no longer do, how long the disruption lasted and how much time engineers spent responding. Walk through examples with responders to identify the cause of the most consequential recurring problem.

**Provisional assumption** — The services with the most alerts may have the most recurring failures. The solo project lead will test this by comparing alert counts with confirmed incidents after grouping duplicates and tracing shared causes.

#### Impact of a 2 AM outage · Q1.3

Impact depends on which tasks are blocked, how many people are active, how long the disruption lasts and how often it recurs. In the payment example used for discussion only, customers may be unable to buy or unsure whether they were charged. Some may return later, while others abandon the purchase. Repeated failures can drive customers to competitors. The on-call engineer loses sleep and may need to wake colleagues. A prolonged response can leave the team fatigued and delay planned work the next day.

**Provisional assumption** — Repeated failures contribute to user loss. The solo project lead will compare task completion and return rates for affected customers with those of similar unaffected customers and review customer feedback before drawing conclusions.

#### Consequences of an incorrect diagnosis · Q1.8

An unnecessary fix can leave the original failure unresolved, disrupt working features and delay recovery while engineers undo the change. Depending on the service and the scope of the change, users may abandon tasks or switch providers. The business risks lost revenue and reputational damage, while responders face extra work and stress.

### 1.2 Target users · Q1.2

The first responder is the engineer on call for the affected service. Map each service to its responsible team and backup contact by reviewing past incidents and confirming current responsibilities with team leads. If ownership is unclear or several teams are affected, escalate to a designated coordinator who takes responsibility until a team explicitly accepts the handoff.

Responders use recent releases and similar incidents to find people who can help investigate. The latest contributor does not automatically own the incident. For an external outage, the service team remains responsible for reducing user impact where possible, communicating updates and verifying that affected users can complete their tasks again before closing the incident.

**Provisional assumption** — Each service has an identifiable responder and escalation contact. The solo project lead will validate coverage by walking through a sample alert for each service with team leads and checking who would accept it after hours.

### 1.3 User journey · Q1.4, Q1.20

Current practice as recalled by the project lead at their company

1. The on-call engineer opens an incident ticket and records when the alert fired.
2. They review the service’s standard operating procedure (SOP), technical documentation and recent release notes for similar symptoms or relevant changes.
3. They examine the initial logs around the alert and compare what happened with the documented procedure.
4. If someone missed a required step, the responder flags it to the people involved and asks them to follow the procedure. For a familiar issue they can handle, the responder applies the fix directly.
5. If the cause remains unclear or the issue needs specialist help, the responder escalates, usually to the engineering team responsible for the service. They share the logs reviewed, actions taken and findings so the receiving engineer can continue the investigation.

**Provisional assumption** — Incomplete handovers may lead to repeated investigation. The solo project lead will check past incident tickets and ask receiving engineers which checks they repeated and why.

#### Incident response workflow · Q1.20

1. Receive the monitoring alert for HTTP 500 errors from the web application. Record the alert time, check for related alerts and open or update the incident ticket. Notify the on-call responder.
2. Validate the alert, assess severity and user impact, and record any uncertainty. If the responder confirms a false alarm, document the evidence and close the ticket.
3. Compare the first failed requests with the deployment time. Review the configuration change, relevant logs, error rates, procedures and similar incidents. Check whether the changed value explains the failures. Cite the evidence in the ticket.
4. If evidence is insufficient, identify gaps, request missing information and escalate with a handover when needed. Resume investigation as evidence arrives.
5. If the evidence confirms the changed setting caused the errors, propose restoring the previously working value. Explain the risks and recovery checks. The authorized responder or service team reviews and applies the fix manually in the MVP.
6. Safely repeat the failing request, confirm the expected result and check that HTTP 500 rates return to baseline. If recovery fails, keep the ticket open, update the handover and return to investigation with the service team. Once recovery is verified, record the outcome, notify stakeholders and close the ticket.

### 1.4 Core use cases · Q1.5, Q1.7, Q1.9, Q1.14, Q1.16, Q1.21

- Create or update the incident ticket with the alert time, affected service, symptoms and findings as the investigation progresses.
- Gather relevant logs, metrics and deployment history. Build a timeline showing when unusual behavior began and which changes occurred nearby. Label possible causes as hypotheses.
- Find applicable procedures, internal technical documentation and similar past alerts or incidents. Show which symptoms match and what helped previously.
- Estimate distinct users affected over a stated period. If only failed attempts are observable, report that count and mark the user count unknown.
- Prepare a handover with impact, evidence, checks completed, actions taken, results and open questions.

**Provisional assumption** — Available records can distinguish repeated attempts by one user from failures affecting different people. The solo project lead will test this against a past incident with known retries before relying on user estimates.

#### Investigation summary · Q1.7

Show the latest release tag or build alongside the version running when failures began. Align relevant logs and metrics with release times, explain the likely cause and state how confident the assessment is, citing supporting evidence and gaps. Link similar past tickets and summarize how each was resolved.

#### Immediate response · Q1.9

Open or update the incident ticket. Report whether the alert appears genuine, a likely false alarm or still unconfirmed. Summarize severity, estimated affected users and how urgently responders need to act. Flag unknowns and update the assessment as evidence arrives. Correlate relevant logs, metrics and release changes with similar past tickets and their resolutions. Recommend a possible fix for human review, explaining the supporting evidence and uncertainty.

#### Incident coordination · Q1.14

A debugging assistant explains errors and suggests fixes. The engineering platform also gathers evidence, routes the incident to the responsible team, keeps the ticket and handover current, requests approval and checks whether the affected user task works again. It flags failed recovery checks for further investigation. The authorized human makes the final decision and remains accountable for the outcome.

#### Minimum useful product · Q1.16

For one service, create or update a ticket from an alert. Match relevant log errors to past incidents and documented procedures. Include links to prior resolutions and suggest a documented check the responder can perform. Say when no match is supported. Leave broader cross-service analysis and automated fixes for later.

**Provisional assumption** — This reduces the time needed to find a useful first step. The solo project lead will replay past incidents and compare the time taken with and without the prepared ticket.

#### Incident history and handover · Q1.21

Keep the incident ticket as the shared record. Link the monitoring alert, failed requests, release identifier, redacted configuration change, approval, action and recovery evidence in time order. Timestamp each checkpoint and record who did what. Keep a full history of sources accessed, including log time ranges. Preserve relevant original evidence alongside each finding, using restricted copies when source links may expire. Distinguish assistant recommendations from human decisions. Append corrections with the reason for each change, preserving earlier findings.

Highlight milestones, approvals, actions, results and outstanding questions so the next responder can review the evidence directly or ask the assistant to resume from the latest checkpoint.

### 1.5 Product boundaries · Q1.6, Q1.10, Q1.11, Q1.13, Q1.15, Q1.22

The assistant may investigate, update tickets, prepare handovers and recommend next steps with supporting evidence. An accountable human weighs the risks and makes the final decision. No corrective action, including a rollback, may proceed without explicit human approval, regardless of confidence.

#### Guided recovery · Q1.10

The MVP has no production write access. It explains the proposed fix and gives the responder step-by-step instructions, including how to verify recovery and undo the change if needed. In the MVP, a human applies the fix. In a future version, the responder still carries out the steps unless the organization explicitly allows the assistant to perform that simple fix. Even then, the assistant must ask an authorized person to approve the exact steps before execution. Approval of a diagnosis alone grants no permission to act. If the plan changes, request fresh approval.

#### Production approval · Q1.11

For a simple issue within their authority, such as following a documented procedure or correcting a routine setting, the on-call engineer can decide on the fix, apply it personally and take responsibility for verifying recovery. This does not grant the assistant permission to act. For escalated issues, the team responsible for the fix authorizes the change through an authorized engineer handling the issue, team lead or manager. Being on call alone does not grant approval rights. When several teams share responsibility, each approves its part before the shared change proceeds.

#### Incomplete evidence · Q1.13

When missing telemetry prevents diagnosis, explicitly report “Root cause unknown,” list what is missing and explain what would help confirm the cause. Continue reviewing available evidence, similar tickets, standard procedures and technical documentation. Share verified findings and relevant references with the responder. Never infer a diagnosis or recommend a fix solely from a past match.

#### Trust and access controls · Q1.15

Link each finding to its source so engineers can check the evidence themselves. Investigation uses read-only access to approved sources and cannot modify production systems or databases. Ticket updates require separate permission limited to the ticketing workflow. No corrective action may proceed without explicit human approval and organizational authorization. Keep a reviewable record of evidence, approvals and actions.

#### Human decision points · Q1.22

1. **Before a production change**, the authorized engineer checks the evidence linking the setting to the errors, the proposed correction, affected users and whether the change can be undone. If evidence is incomplete, pause and escalate. Irreversible changes stay with humans because a mistaken action may permanently harm users or data.
2. **When the plan or risk changes**, stop and seek fresh approval. The previous decision covered only the original steps. Record the revised conclusion and its rationale alongside the original.
3. **Before closure**, the responsible engineer verifies the user outcome independently. If recovery fails, keep the incident open and reassess before any further change.

### 1.6 Success definition · Q1.12, Q1.17, Q1.18

The person who approved the fix is accountable for verifying recovery. Independently repeat the failed user task safely, confirm the expected outcome and compare errors before and after the change against normal levels. Check whether remaining errors come from the application or a dependency and whether they match the original failure, arose from the fix or are unrelated.

If the original failure persists or the fix introduced a regression, keep the incident open and have engineers take over the investigation. Track a confirmed unrelated issue separately. Close the original incident only after verifying that the affected task works reliably again.

#### End-to-end demonstration · Q1.17

1. In a test environment, show a successful request to the Python web application. Have an engineer deploy a new version that changes a configuration value. Repeat the request and show the HTTP 500 response.
2. Show monitoring detecting the incident. Use its alert to open or update the ticket and start the investigation.
3. Initially withhold the evidence linking the failure to the changed setting. Show the assistant citing available logs, relevant procedures and any similar tickets, identifying the gap and withholding a diagnosis.
4. Supply the missing evidence. Once the cause is supported, show the assistant recommending restoration of the working value. The authorized engineer reviews, approves and applies the correction manually.
5. Repeat the same request, verify the expected result independently and confirm HTTP 500 rates return to baseline. Attach the results before closing the ticket. If verification fails, leave it open and resume investigation.

#### Measuring effectiveness · Q1.18

Compare similar incidents for the same service and severity before and after adoption.

- Engineering hours saved per incident — subtract average active responder hours after adoption from the baseline. Sum time across everyone involved in each incident.
- Time to verified recovery — compare median elapsed time from the first alert to confirmed recovery.
- Quality check — compare the percentage of closed incidents reopened for the same issue within a consistent follow-up period.

**Provisional assumption** — Faster recovery and lower effort can be achieved without increasing reopenings. The solo project lead will test this against baseline and pilot records once both groups have completed the same follow-up period.

### 1.7 Explicit non-goals · Q1.19

The assistant must never modify production data or settings during investigation, approve its own recommendations, bypass access controls or execute actions beyond the approved steps. The MVP cannot apply production fixes, including rollbacks and deployments. Any future execution requires both organizational permission and explicit approval from an authorized human.

## Page 6 acceptance review

**Reviewed by ChatGPT on 14 December 2026** · Solo project workflow

| Required section | Questions answered | Done |
|---|---|---|
| 1.1 Problem statement | Q1.1, Q1.3, Q1.8 | Yes |
| 1.2 Target users | Q1.2 | Yes |
| 1.3 User journey | Q1.4, Q1.20 | Yes |
| 1.4 Core use cases | Q1.5, Q1.7, Q1.9, Q1.14, Q1.16, Q1.21 | Yes |
| 1.5 Product boundaries | Q1.6, Q1.10, Q1.11, Q1.13, Q1.15, Q1.22 | Yes |
| 1.6 Success definition | Q1.12, Q1.17, Q1.18 | Yes |
| 1.7 Explicit non-goals | Q1.19 | Yes |

- **Sections and coverage** — All seven sections are present. All 22 question mappings match the conversation log.
- **Assumptions** — Neeraj138 (solo project lead, identified by the local Git profile) owns all seven provisional assumptions. Each states how to test it. Validation remains future work.
- **Disagreements** — No Claude review took place. The solo adaptation records differences between the project lead and ChatGPT and their resolutions above.
- **Consistency** — Artifact 1 has no predecessor. The page 4 reference scenario governs the demonstration and workflow. Payment examples illustrate impact only.
- **Authorship and storage** — Prepared with ChatGPT and saved as `layer-1.md` in the shared `ai-sre` project folder. Added to the local Git repository on 16 December 2026.
