# AI SRE worksheet handoff

Read the separately supplied worksheet and [Layer 1 PRD and conversation log](layer-1.md) first. All 22 Layer 1 questions are answered. The solo review is complete. For each layer, record differences between the project lead and ChatGPT that changed a decision, how they were resolved and any corrections. No separate Claude review is planned. [Layer 2](layer-2.md) covers one engineering organization and one cloud-hosted Python web application. All 23 questions are answered. Neeraj138 currently owns all open decisions in section 2.7. [Layer 3](layer-3.md) covers all 37 questions and all three synthetic incidents. [Layer 4](layer-4.md) covers all 34 questions. Two active investigations maximum across all workers. Scaling thresholds remain open. [Layer 5](layer-5.md) covers all 28 questions, including company SSO, IT-approved exceptions and scoped roles. Read Artifacts 4 and 5 and [Layer 6](layer-6.md). Reviewed all 39 questions, carried forward 26 answers. Sections A, B and C complete. API and worker share one codebase and run independently. Large artifacts use private object storage with references in the database and ticket. FastAPI accepted for the backend API. PostgreSQL accepted for structured data. Sizing remains open. SQLAlchemy and Alembic accepted. Version migrations in Git and test in staging before CI/CD rollout. Temporal accepted for durable workflows. Hosting remains open. OpenAI API primary, OpenRouter fallback. Model IDs remain open. Runbooks use hybrid BM25 and embedding retrieval. Docker Compose and restricted sandbox accepted. Pydantic accepted for validation. Prometheus and Grafana accepted. Langfuse for investigation tracing via its OpenTelemetry-based SDK. uv accepted. All 14 candidate decisions recorded. Resume at **Section D, Q6.34 on page 27**. Skip covered questions. Stop unresolved investigations after 30 minutes or earlier when evidence runs out. Keep the ticket open and escalate to the on-call engineer.

## Required reference scenario · Page 4, section D

- An organization operates a Python web application.
- An engineer deploys a new version.
- The deployment changes a configuration value.
- The application starts returning HTTP 500 errors.
- The monitoring system detects the incident.

Keep every later artifact consistent with this sequence. Payments were only a discussion example. Do not assume the exact setting or cause without evidence.

## Decisions to carry forward

- Monitor one service. Deploy the AI SRE as one application with internal modules. Provisional monthly infrastructure cap USD 50, alert at USD 40, model API costs separate. Per-incident model budget unknown pending benchmarks and expected volume. Skip Kubernetes for now. Run up to two concurrent incident investigations for that same single service and queue the rest. Allow 30 minutes per investigation after it starts, then hand off unresolved work. Data volume is unknown. Validate before choosing a database. Workload remains unknown until defined and tested. CLI and HTTP API first, with an optional chat-style activity view. Use only synthetic incidents and evidence. Fail over to an approved backup provider or hand off if both fail. Use a hosted model without managing GPUs and collect reviewed traces for evaluation. Existing monitoring alerts trigger investigation. Update the ticket, correlate logs with recent changes and consult procedures and past incidents. Cite sources, flag missing evidence and preserve earlier conclusions in a chronological history.
- Investigation is read-only, including Git history, CI/CD records and release logs. Ticket updates have separate permissions. Humans approve and perform fixes in disposable Docker containers in dev or staging. Verify recovery by repeating the failed request and checking error rates.

## How we work

The user is working solo. Keep it short, casual and in simple English. Ask **one worksheet question at a time, word for word**. When relevant, add a brief reference scenario reminder separately from the exact question. Wait for their answer, share your take, then record the decision, assumptions and open questions with owners in the layer’s log and artifact. Check each artifact against page 4 and its required inputs before moving on.

## Git workflow

Save each answer as we go. Commit the relevant files locally after each completed worksheet section and make a milestone commit after each layer’s acceptance review. Check the staged changes and verify the commit. Leave unrelated edits alone.
