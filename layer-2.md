# Layer 2 — Scope and constraints

## Conversation log

| Question | Agent | Conversation | Decision | Open question and owner | Sections |
|---|---|---|---|---|---|
| Q2.1 | G | This chat, Q2.1 | Start with one engineering organization and one pilot service. | Solo project lead to confirm which internal teams need access. | 2.1, 2.6 |
| Q2.2 | G | This chat, Q2.2 | Support Python web applications only in the MVP. | Solo project lead to confirm the pilot application’s Python version. | 2.2 |
| Q2.3 | G | This chat, Q2.3 | Support cloud-hosted applications only for the MVP. | Solo project lead to confirm the pilot hosting environment. | 2.1, 2.6 |
| Q2.4 | G | This chat, Q2.4 | Reuse the existing HTTP 500 alert to trigger investigation. | Solo project lead to confirm how the monitor delivers alerts and which fields are available. | 2.1 |
| Q2.5 | G | This chat, Q2.5 | Reuse Layer 1 read-only access for the pilot service’s logs, metrics and traces. | Solo project lead to confirm available sources and access grants. | 2.1 |
| Q2.6 | G | This chat, Q2.6 | Read Git history, CI/CD deployment records and release logs for the pilot application. | Solo project lead to verify whether deployment records identify the deployed commit and configuration changes. | 2.1 |
| Q2.7 | G | This chat, Q2.7 | Use synthetic incidents and evidence only. | Solo project lead to verify that the test case reproduces the full incident and recovery. | 2.1, 2.6 |
| Q2.8 | G | This chat, Q2.8 | Provide a CLI and HTTP API. Add a lightweight activity view if time permits. | Solo project lead to assess UI effort after the core workflow works. | 2.3, 2.6 |
| Q2.9 | G | This chat, Q2.9 | Skip Kubernetes for the MVP. Revisit if scaling or recovery becomes a recurring operational problem. | Solo project lead to measure demand during synthetic incident runs. | 2.3, 2.6, 2.7 |
| Q2.10 | G | This chat, Q2.10 | Build the platform as one deployable application with internal modules. | Solo project lead to check whether any component needs independent scaling during workload tests. | 2.3, 2.6, 2.7 |
| Q2.11 | G | This chat, Q2.11 | Use an existing model. Collect reviewed synthetic investigation traces for evaluation before considering fine-tuning. | Solo project lead to identify recurring capability gaps and assess data quality. | 2.5, 2.6 |
| Q2.12 | G | This chat, Q2.12 | Defer operating GPUs. The MVP uses a hosted model without fine-tuning. | Solo project lead to revisit if usage, cost or control requirements change. | 2.5, 2.6 |
| Q2.13 | G | This chat, Q2.13 | Keep multi-tenancy out of the MVP. Future organizations need isolated data, permissions, credentials, audit trails and usage limits. | Solo project lead to verify isolation before onboarding another organization. | 2.3, 2.6 |
| Q2.14 | G | This chat, Q2.14 | Test proposed fixes in disposable Docker containers in development or staging. | Solo project lead to verify isolation and reproducibility of the HTTP 500 failure. | 2.3 |
| Q2.15 | G | This chat, Q2.15 | Set a provisional $50 monthly infrastructure cap with a $40 alert. Track model API costs separately. | Solo project lead to compare pilot usage with the cap. | 2.4 |
| Q2.16 | G | This chat, Q2.16 | Leave the per-incident model budget open until we measure usage. | Solo project lead to benchmark synthetic incidents and set a model budget. | 2.4, 2.7 |
| Q2.17 | G | This chat, Q2.17 | Run up to two concurrent investigations for the single pilot service and queue the rest. | Solo project lead to test queue delays under burst traffic. | 2.3, 2.7 |
| Q2.18 | G | This chat, Q2.18 | Cap each investigation at 30 minutes from when it starts. | Solo project lead to measure timeouts and queue delays in synthetic tests. | 2.3 |
| Q2.19 | G | This chat, Q2.19 | Fail over to an approved backup model provider. If unavailable, preserve progress and hand off. | Solo project lead to test fallback and total outage behavior. | 2.5 |
| Q2.20 | G | This chat, Q2.20 | Separate fixed scenario facts, chosen MVP limits and provisional assumptions. | Solo project lead to revisit assumptions after pilot tests. | 2.7 |
| Q2.21 | G | This chat, Q2.21 | Keep data volume unknown and defer database selection until validation before implementation. | Solo project lead to estimate retained data from representative synthetic incidents. | 2.7 |
| Q2.22 | G | This chat, Q2.22 | Test all five assumptions. Revisit the architecture when current controls cannot meet the requirement. | Solo project lead to run the checks in section 2.7. | 2.7 |
| Q2.23 | G | This chat, Q2.23 | Keep all open decisions in section 2.7 with rationale and validation criteria. | Neeraj138 owns all open items until reassigned. | 2.7 |

### Solo review

For Q2.22, the project lead considered redesign likely if any major assumption failed. ChatGPT suggested testing whether a smaller adjustment would suffice. Section 2.7 records the conditions that would justify redesign. This review covers the project lead and ChatGPT only.

## Artifact 2 — Scope and Constraints Document

Based on [Artifact 1](layer-1.md) and the worksheet’s page 4 reference scenario.

### 2.1 Supported environments · Q2.1, Q2.3, Q2.4, Q2.5, Q2.6, Q2.7

The MVP serves one engineering organization. Its teams can collaborate on incidents involving the single pilot service, the reference web application. This keeps the initial rollout within one organization’s ownership and approval rules.

The pilot Python web application will run on cloud infrastructure. Choosing one hosting environment keeps the initial rollout manageable. The provider remains open.

For the MVP, all integrations below use only synthetic data in a test environment. Reproduce a Python deployment that changes a setting, triggers HTTP 500 errors and alerts monitoring. Use matching synthetic logs, metrics, traces, release history and tickets so the same investigation and recovery can be repeated.

The existing monitoring system continues to track HTTP 500 errors and apply its alert rules. When it raises an alert for the pilot service, the AI SRE opens or updates the incident ticket and starts a read-only investigation. The MVP does not duplicate detection rules.

Connect to existing log, metric and trace sources with read-only search and retrieval permissions scoped to the pilot service. Report missing evidence or denied access. Ticket updates use separate permissions.

Grant read-only access to the pilot application’s Git commit history, CI/CD deployment records and release logs. Identify the versions actually deployed before and during the incident. Compare their changes, including redacted configuration differences where available, against the timing of HTTP 500 errors. Report any missing link between a release and its commit. The assistant cannot modify code or trigger deployments.

### 2.2 Supported application types · Q2.2

The MVP supports Python web applications only, matching the pilot service in the reference scenario. The choice of language for building the platform remains open.

### 2.3 Deployment boundaries · Q2.8, Q2.9, Q2.10, Q2.13, Q2.14, Q2.17, Q2.18

The first version can operate through a CLI and HTTP API alone. Both should expose a chronological activity log with tool calls, results, evidence, brief explanations of recommendations and approval status. A simple chat-style view can display the same events if time permits.

Kubernetes could scale replicas and replace failed instances. The pilot has no demonstrated need for cluster management.

**Provisional assumption** — One instance can handle the expected investigation workload. The solo project lead will replay overlapping synthetic incidents and check for persistent backlogs or unacceptable response times.

Deploy the AI SRE as one application with separate internal modules for investigation, ticket updates and reporting. Independent services would add network failure modes, deployment work and debugging overhead for a solo developer. No measured workload currently justifies that cost.

#### Disposable repair tests · Q2.14

In development or staging, recreate the affected Python application version and failing configuration in a fresh Docker container using synthetic data and test credentials. Block production connections and exclude production secrets. Reproduce the HTTP 500 response, then have an authorized engineer apply the proposed correction in the container. Replay the request, verify the expected response, save the evidence in the test ticket and discard the container. A passing test does not authorize a production change.

#### Future multi-tenant operation · Q2.13

Before serving multiple organizations, enforce each organization’s access rules on every request, background job and assistant tool call. Isolate incidents, logs, search results, conversation history and cached answers. Use separate integration credentials and audit trails per organization. Limit concurrent investigations and model usage per organization so one alert surge cannot exhaust shared capacity. Test that one organization cannot retrieve another’s evidence or trigger actions on its behalf.

#### Concurrent investigations · Q2.17

The MVP monitors one Python web application. It can investigate up to two distinct incidents affecting that same service at once. Queue additional incidents until a slot opens. This is a design limit, not a forecast of demand.

#### Investigation timeout · Q2.18

Allow up to 30 minutes from the start of an investigation, excluding queue time. At timeout, stop automated work, save findings and evidence gaps to the open ticket, notify the on-call engineer and release the slot.

**Provisional assumption** — The 30-minute limit allows useful investigations without excessive queue delays. The solo project lead will measure completion times, timeouts and queue waits during synthetic tests.

### 2.4 Budget constraints · Q2.15, Q2.16

Cap MVP infrastructure spending at USD 50 per month, excluding model API costs. Alert at USD 40 (80%). Limit concurrent test environments, remove containers after each run and pause new test runs if projected spending would exceed the cap.

**Provisional assumption** — USD 50 covers a month of pilot infrastructure. The solo project lead will compare measured usage and projected monthly costs against the cap after representative synthetic tests.

Measure the total model cost for each synthetic investigation, including retries, using input and output token counts and applicable provider rates. Compare typical and high-cost runs that meet investigation quality requirements. Once monthly incident volume and a separate monthly model budget are known, divide that budget by expected incident count to estimate an affordable average and compare it with the measured costs.

### 2.5 Provider assumptions · Q2.11, Q2.12, Q2.19

Start with an existing model. Across MVP iterations, collect synthetic investigation traces with evidence, tool calls, human corrections and verified outcomes. Evaluate whether the model links configuration changes to HTTP 500 errors and recognizes insufficient evidence. Consider fine-tuning an open-weight model only if a persistent gap emerges and enough reviewed examples exist to test improvement on unseen cases.

**Provisional assumption** — An existing model can handle the pilot workflow. The solo project lead will test it on synthetic incidents with complete and missing evidence.

Use a hosted model for the MVP. Revisit operating GPUs if sustained demand makes self-hosting cheaper after infrastructure and maintenance costs, or if a provider cannot meet required data controls. Workload remains unknown.

#### Model provider outage · Q2.19

If the primary model provider fails, retry through an approved backup provider, directly or through a routing service such as OpenRouter. Provider selection remains open. Keep the original 30-minute deadline and record the switch. If no approved route works, save evidence to the open ticket and notify the on-call engineer. If service returns within the original deadline, resume from the saved checkpoint after confirming the incident still needs investigation.

**Provisional assumption** — A second provider supports the required model capabilities. The solo project lead will simulate a provider outage and a complete routing failure before relying on failover.

### 2.6 Explicit non-goals · Q2.1, Q2.3, Q2.7, Q2.8, Q2.9, Q2.10, Q2.11, Q2.12, Q2.13

The MVP will not serve multiple independent organizations in a shared deployment. Applications hosted on private infrastructure are outside the MVP scope.
Real production incidents, including redacted copies, are outside the MVP scope.
A full dashboard is outside the MVP scope.
Kubernetes deployment is outside the MVP scope.

Splitting the platform into independent microservices is outside the MVP scope.

Operating GPU infrastructure, training from scratch and fine-tuning are outside the MVP scope.

### 2.7 Unresolved dependencies · Q2.9, Q2.10, Q2.16, Q2.17, Q2.20, Q2.21, Q2.22, Q2.23

#### Open decisions · Q2.23

**Current owner for every item and provisional assumption in Layer 2 — Neeraj138 (solo project lead).** All rows below are open. When a decision is resolved, record the date, evidence, outcome and rationale here. Preserve prior decisions and note any ownership changes.

| Decision to resolve | Why it matters | Evidence needed to decide |
|---|---|---|
| Pilot teams and permissions | Responders need scoped access. | Confirm participating teams and test read-only evidence access separately from ticket updates. |
| Cloud provider and runtime | The test environment must reproduce the Python failure within budget. | Confirm the Python version and compare costs for a working pilot deployment. |
| Alert and evidence integrations | Missing fields can prevent diagnosis. | Replay a synthetic alert and trace it to logs, metrics, traces, deployed commit and configuration change. |
| Test environment isolation | A repair test must stay disposable. | Demonstrate failure and recovery without production credentials or connectivity. |
| Optional activity view | UI work competes with investigation features. | Estimate remaining effort after the CLI and API complete the demo. |
| Storage and retention | Volume affects database choice. | Measure retained evidence per incident and project storage at several volumes before implementation. |
| Capacity, queue and timeout limits | Demand is unknown. | Exercise overlapping incidents and evaluate waits, timeouts and resource use against the pilot limits. |
| Infrastructure and model budgets | The infrastructure cap is provisional and model costs are separate. | Project monthly infrastructure costs and benchmark model costs per incident as described in 2.4. |
| Primary and backup model providers | Availability and data controls affect investigation continuity. | Verify permitted data use, quality and cost. Simulate primary and complete provider outages. |
| Future changes to hosting, training or tenancy | These changes add complexity beyond the MVP. | Revisit only if measured constraints justify a change. Verify isolation before adding another organization. |

**Workload is unknown.** One monitored service does not establish the incident rate, peak concurrent investigations or resource demand per investigation. Low demand is provisional. The solo project lead will define representative workloads later, then measure backlog, response times and resource use during synthetic tests before revisiting scaling decisions.
**Model spending per incident is unknown.** The solo project lead will set a target after measuring representative investigations and agreeing on an expected monthly volume and model budget. The USD 50 infrastructure cap excludes model spending.
**Provisional assumption** — Two concurrent investigations are sufficient for the pilot. The solo project lead will simulate three or more simultaneous incidents on that one service, confirm that queued work starts when capacity frees up and measure wait times before revisiting the limit.

#### Requirements and assumptions · Q2.20

- **Fixed by the worksheet.** An engineer deploys a new version of a Python web application. The deployment changes a configuration value, the application returns HTTP 500 errors and monitoring detects the incident. Preserve this sequence across all artifacts.
- **MVP decisions.** Enforce the agreed limits, including two concurrent investigations on one service and a 30-minute timeout. Document any later changes and the reason.
- **Provisional assumptions.** Whether those limits meet demand remains unverified. The solo project lead will review queue delays and timeouts after burst tests. Keep unmeasured demand and costs open until evidence is available.

#### Storage decision · Q2.21

In the worksheet example, choosing PostgreSQL is the architectural decision. The provisional assumption is that it can handle the expected data volume. For our MVP, data volume is unknown and database selection remains open. Before implementation, the solo project lead will measure the records and evidence retained per synthetic incident, estimate total storage across incident rates and retention periods, and check candidate databases against those estimates.

#### Assumptions that could change the architecture · Q2.22

The solo project lead owns these provisional assumptions. First test whether the existing design can accommodate the change.

| Provisional assumption | Validation | When to revisit the design |
|---|---|---|
| Hosted model access meets availability needs. | Simulate failure of both providers. | If investigations must continue without either provider, consider local inference. |
| Approved evidence can be sent to a hosted model. | Check data rules before onboarding a provider or introducing real data. The MVP uses synthetic evidence only. | If even redacted evidence cannot leave the environment, move processing inside it. |
| Two concurrent investigations suffice. | Replay overlapping incidents and measure queue delays. | If increasing the limit on one instance cannot keep up, consider distributing work. |
| USD 50 covers monthly infrastructure. | Project costs from measured pilot usage. | If resource limits and cleanup cannot meet the cap, revise hosting or scope. |
| Investigations fit within 30 minutes. | Measure completion and timeout rates against representative cases. | If longer investigations must survive interruptions, add durable pause and resume support. |


## Page 10 acceptance review

Reviewed by ChatGPT on 16 December 2026. All 23 questions map to the seven sections below. Section 2.7 identifies the owner and validation criteria. The scope follows Artifact 1 and the page 4 scenario. The solo review records the decision discussion. Saved in the local Git repository.

| Section | Questions | Complete |
|---|---|---|
| 2.1 Supported environments | Q2.1, Q2.3, Q2.4, Q2.5, Q2.6, Q2.7 | Yes |
| 2.2 Supported application types | Q2.2 | Yes |
| 2.3 Deployment boundaries | Q2.8, Q2.9, Q2.10, Q2.13, Q2.14, Q2.17, Q2.18 | Yes |
| 2.4 Budget constraints | Q2.15, Q2.16 | Yes |
| 2.5 Provider assumptions | Q2.11, Q2.12, Q2.19 | Yes |
| 2.6 Explicit non-goals | Q2.1, Q2.3, Q2.7, Q2.8, Q2.9, Q2.10, Q2.11, Q2.12, Q2.13 | Yes |
| 2.7 Unresolved dependencies | Q2.9, Q2.10, Q2.16, Q2.17, Q2.20, Q2.21, Q2.22, Q2.23 | Yes |
