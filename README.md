# Incident Pilot

Incident Pilot is a design for an AI assistant that helps on-call engineers investigate failures in a Python web service. It gathers evidence, suggests a fix and records how the team verified recovery. Engineers control every production change.

**Project status** — The first six design layers are complete. This repository contains the requirements, threat model and architecture. The application has yet to be implemented.

## Walk through an incident

A release changes a configuration value. HTTP 500 errors rise and the existing monitor alerts the team. How can the engineer tell whether the setting, the new code or a dependency caused the failure?

1. Link the alert to an open incident or create a ticket. Record the affected route, release and time window.
2. Compare sanitized logs, metrics and traces with the deployment timeline. Check runbooks and similar tickets. Cite the evidence for and against each explanation.
3. Replay the failing request in an isolated environment. Keep the build fixed and vary the setting to test whether it explains the failure.
4. Attach the proposed change and test results to the ticket. The responsible engineer reviews and deploys through the existing pipeline.
5. Replay a safe request and check that error rates return to baseline. Keep the incident open if recovery is uncertain.

If evidence runs out or an investigation reaches 30 minutes, the assistant hands the ticket to the on-call engineer with the remaining questions.

## MVP scope

The pilot covers one service with synthetic incidents. A FastAPI intake process and separate Temporal workers share one Python codebase. Two investigations can run at once. Additional incidents wait in the queue. Production integrations are read-only, with separate permissions for ticket updates.

## Design documents

| Layer | What it covers |
| --- | --- |
| [1 · Product requirements](layer-1.md) | Who owns an incident and how to measure time saved |
| [2 · Scope and constraints](layer-2.md) | Pilot limits, assumptions and open decisions |
| [3 · SRE fundamentals](layer-3.md) | Incident scenarios, telemetry and escalation |
| [4 · Requirements](layer-4.md) | Workflow, recovery and performance targets |
| [5 · Threat model](layer-5.md) | Untrusted inputs, sandboxing and access controls |
| [6 · Architecture](layer-6.md) | Component diagrams, process boundaries and technology choices |

The [handoff](HANDOFF.md) records project progress. The source worksheet is distributed separately and is excluded from this repository.

## License

The original project files are available under the [MIT License](LICENSE).
