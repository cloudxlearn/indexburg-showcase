# Reliability, testing and implementation evidence

This case study reflects work present in the original private source and historical commit records. The original application is retired. This documentation repository does not execute the retired system or expose its source.

## Selected individual contribution evidence

Selected work grouped by month, with author attribution independently verified in the original integrated main-branch history.

| Area | Implementation evidence |
|---|---|
| Classroom event processing (Dec 2025) | Database-backed Pub/Sub deduplication, processing metrics, sync indexes, parallel course processing and student caching. |
| Attendance (Dec 2025 onward) | QR scanning and session/audit workflows, followed by provider reconciliation, mapping and delayed-record handling. |
| Operational health (Jan 2026) | Health and metrics instrumentation, type safety and concurrency end-to-end tests. |
| PDF generation (Feb 2026) | Stabilized browser-based report generation and surfaced generation failures in the frontend. |
| OAuth and onboarding (Mar 2026) | OAuth deploy preflight and smoke checks, callback handling and Classroom onboarding E2E coverage across the web/API flow. |
| Messaging (Mar–Apr 2026) | Webhook ingestion and verification, delivery reconciliation and alerts, retry/job reliability and Redis lock handling. |
| Data readiness (Jun 2026) | Pending Meet attendance ingestion state, with related schema, controller, UI and test changes. |
| Grade and report correctness | Manual grade handling and report rendering, distinguishing posted grades and missing work. |

One incident in a real customer demo sent a teacher's OAuth callback to a development address rather than the deployed product. I corrected the redirect during the demo and reran the flow, after which the teacher became our second paying customer. Later code includes deployment-time checks and regression verification; those later commits are not presented as the exact fix performed in the live demo.

## Test inventory

A read-only audit of the pinned original main tree counted:

| Test category | Files present |
|---|---:|
| Backend source unit/service spec files | 184 |
| Backend E2E spec files | 7 |
| Frontend Playwright spec files | 12 |
| Repository-wide TS/TSX test files matching the test filename convention | 10 |

These are file counts, not test-case counts, percentages of code coverage or a passing build. Tests were not re-executed for this showcase.

Representative scenarios in the original suite include:

- Classroom roster/submission inconsistencies, incremental sync, cache invalidation and onboarding flows.
- Provider ingestion, paginated participant responses, attendance life-cycle transitions and preserving manual corrections.
- Permission and report-operation checks with restricted course scope.
- Report generation, browser error handling, delivery and webhook verification.
- Concurrent persistence and application workflow regression tests, including mocked provider dependencies.
- Load/race and operational scenario definitions, migration checks and deployment smoke workflows.

## Operational decisions and tradeoffs

| Failure mode | Design response |
|---|---|
| Provider events repeated, missing or arriving out of order | Durable records, dedupe, idempotency controls and scheduled reconciliation. |
| Overlapping teacher sync jobs | Queue identities, owner-token locks and bounded retry. |
| Submission references a not-yet-imported student | Targeted roster repair and selective retry. |
| Attendee reconnects or joins from multiple devices | Merge overlapping intervals before calculating presence; unresolved identity review. |
| Long-running or failed PDF generation | Concurrency controls, browser health/recovery, surfaced failures and durable report run state. |
| Unknown final messaging status | Provider webhook and reconciliation paths; recipient-level retry and explicit status handling. |
| Stale views after a provider change | Scoped cache invalidation and refresh events. |

Exactly-once processing and delivery are not proven; there can be failure windows across database and provider boundaries. A reconciliation-oriented system must make those failure modes observable and repairable. The historical implementation merits additional concurrent and failure-injection testing before any production reuse. Name-based attendance matching, inferred session bounds, grade semantics and calculated risk flags also require careful review.

## Deployment and observability

Historical workflow records show actual execution of deployment paths, including test/canary gates, migrations and production deployment steps. Post-deploy verification was not always successful. The remaining public website is isolated from the retired application. The source contains operational workflow definitions and health/metrics tooling, but this does not establish uptime, successful overall CI, security certification, zero-downtime releases or active production service.

[Back to README](README.md) · [Architecture](ARCHITECTURE.md) · [Synthetic walkthroughs](EXAMPLES.md)
