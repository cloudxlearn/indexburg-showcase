# Architecture

Indexburg was a modular education operations platform with a web application, a modular backend API and asynchronous workers. The original system is retired. This is a conceptual description grounded in inspected historical implementation, not a disclosure of source code, production configuration or a claim that all later features were active throughout the commercial period.

```mermaid
flowchart TB
  T[Teacher and assistant web app] --> A[NestJS API / identity and entitlement]
  A --> D[(PostgreSQL / Drizzle)]
  A <--> R[(Redis cache and locks)]
  A --> O[Persistent setup and billing outboxes]
  O --> Q[BullMQ job workers]
  G[Google Classroom OAuth and API] <--> S[Classroom sync and roster reconciliation]
  G --> P[Pub/Sub events]
  P --> S
  Q --> S
  S --> D
  S --> C[Cache invalidation and live updates]
  C --> R
  R --> T
  M[Meet / Zoom participant events] --> AT[Attendance ingestion and computation]
  H[In-person QR scans] --> AT
  AT --> D
  D --> N[Analytics / coursework performance]
  N --> T
  D --> RP[Report generation and alert scheduling]
  Q --> RP
  RP --> F[(Private report objects)]
  RP --> L[Messaging delivery interface]
  L <--> W[WhatsApp provider]
  W --> E[Webhook ingestion and reconciliation]
  E --> Q
  Q --> D
```

## 1. Domain model and commercial boundaries

The relational model deliberately separates provider data from application identities and the customer's commercial service scope.

| Domain | Core relationships |
|---|---|
| Identity | Application users, teachers, assistant-teacher links, managed-course permissions |
| Classroom | Teacher/course relationships, courses, students, enrollments, coursework, submissions, teacher-specific student mappings and manual grade records |
| Attendance | Sessions, session-course associations, participant intervals, provider events, unresolved observations, final student attendance records and audit entries |
| Billing and servicing | Billing groups and covered students, invoice lines, receipts, allocations, credit ledger, service intervals and lifecycle/outbox events |
| Reporting | Student reports, scheduled runs, recipient-level run items, generation/export failure records |
| Messaging | Delivery and conversation state, provider events, templates and operational reconciliation |

Application authentication establishes the signed-in user's session and effective actor context. Role and course-level access are evaluated separately from commercial entitlements. Assistants may have managed-course permissions; restricted analytics queries should not reuse a cache containing broader teacher data. Subscription status alone isn't sufficient to establish that a particular course, student or report recipient is in scope.

The billing implementation models group-based student coverage, trial/demo entitlements, receipts and usage accounting. Durable setup and billing outboxes use transactional work claims to separate persisted changes from downstream side effects. Scoped usage controls, transaction locks and idempotency constraints exist for report accounting. These are application-level controls, not a claim of externally audited isolation or security.

## 2. Classroom onboarding and trustworthy synchronization

A teacher connects their existing Google Classroom account through OAuth. The callback validates state and initiating session context, exchanges the authorization code, and handles interrupted or invalid connection attempts. The teacher selects which classrooms to service.

Instead of performing a large import in the browser's request, onboarding persists setup work and queues historical synchronization. A worker claims work, imports course and roster data, coursework and paginated submissions, persists progress and uses batch upserts. A missing upstream course or coursework record is handled as a state change.

```mermaid
sequenceDiagram
 participant Teacher
 participant Web
 participant API
 participant Google
 participant Jobs
 participant DB
 Teacher->>Web: Connect and select classrooms
 Web->>API: Start OAuth
 API->>Google: Request authorization
 Google-->>API: Callback code and state
 API->>DB: Store selected scope and durable setup work
 Jobs->>DB: Claim outstanding setup work
 Jobs->>Google: Retrieve courses, rosters and submissions
 Jobs->>DB: Batch upserts and progress
 Google-->>Jobs: Classroom events via Pub/Sub
 Jobs->>DB: Apply meaningful changes and deduplicate events
 Jobs->>Google: Scheduled incremental and full reconciliation
 DB-->>Web: Scoped analytics and refreshed views
```

The synchronization design has complementary recovery paths:

- Incremental sync and event-driven handling reduce repeated full scans of classrooms.
- Database-backed event deduplication and meaningful-change checks reduce redundant processing.
- Redis ownership locks and queue identities coordinate teacher-scoped work; queued retries, stale-work sweeps and failure replay provide recovery routes.
- Scheduled roster reconciliation and periodic full backfill handle missed, delayed or inconsistent provider data.
- If a submission references a student not yet in the local roster, the worker retains unresolved references, refreshes the roster inside the current job, and retries the unresolved subset rather than restarting the entire teacher import.

Provider data can arrive late or multiple times. This is a recovery- and reconciliation-oriented design, not an exactly-once guarantee.

## 3. Attendance as a reconciled data system

The attendance platform combines Google Meet participant sessions, Zoom provider events and reports, and QR-based in-person attendance.

Online provider observations are persisted independently of final student attendance. Provider timelines can be incomplete; reconciliation and retry handle pending records. Identity resolution maps provider identities to enrolled students, with unresolved observations retained for review. Teachers can correct disputed records.

Recurring schedules establish session occurrences; validation considers overlap and time-zone context. Computation clamps joined intervals to the session, merges overlapping intervals so reconnects or simultaneous devices cannot double-count time, calculates the elapsed-time ratio, applies attendance and lateness rules, and preserves manual overrides during recalculation. Invalid or incomplete observations have review or retry paths. Hybrid and physical attendance are handled in the application model rather than treating every meeting participant as a registered student.

See [an illustrative interval walkthrough](EXAMPLES.md#2-attendance-from-overlapping-intervals).

## 4. Coursework and performance analytics

The application joins enrolled students, coursework, submissions, grade states and attendance records. Teacher-specific settings support grade boundaries, display formats, assignment categorization and descriptive performance indicators. Manual grades are modeled separately from imported provider grades; validation checks grade constraints.

Operationally important distinctions include:

- Missing or ungraded submissions are not necessarily the same as a numeric zero.
- A teacher-entered grade or override must not be silently overwritten by later sync.
- Participation trends and at-risk indicators help prioritize teacher follow-up; they are not independently validated predictions of examination failure.

Teacher-scoped caching, SQL aggregation and in-flight request coordination reduce repeated workload. Meaningful classroom or attendance changes invalidate derived views and can trigger live client refresh events.

## 5. Report generation, delivery and recipient-level recovery

Reports are assembled from scoped student/course data, teacher preferences, grades and attendance. HTML is rendered to PDF using a managed headless-browser lifecycle, bounded worker/page concurrency, reuse and restart policies; recoverable failures are retried and UI failures are visible rather than presented as success.

Generated files are stored privately with durable database records and time-limited access links. Retention and cleanup workflows help handle stale and incomplete output.

Scheduled reports maintain runs and per-recipient work items, track progress and stale executions, and support targeted retries. Report eligibility is evaluated before delivery. A messaging-delivery interface separates the report from the provider; delivery processing tracks idempotency, attempts and status, while verified inbound webhook processing updates provider state, with deduplication, retry, dead-letter review and scheduled reconciliation.

```mermaid
flowchart LR
 A[Schedule or course event] --> B[Report / alert job]
 B --> C[Scoped data and eligibility]
 C --> D[HTML / PDF renderer]
 D --> S[(Private object storage)]
 D --> E[(Durable report record)]
 E --> F[Delivery interface / idempotency]
 F --> W[Messaging provider]
 W --> X[Verified webhook queue]
 X --> Y[(Delivery state)]
 Y --> Z[Monitoring and reconciliation]
 X -->|Failed work| DLQ[Failure review and replay]
 DLQ --> Z
 Z --> B
```

Provider acceptance, final delivery and usage accounting are separate outcomes. Recipient-level run state allows eligible failed items to be retried without indiscriminately regenerating a whole batch.

## 6. Operating and retiring the platform

PostgreSQL stored durable data, workflow state and reconciliation records; Redis supported queues, cache, locks and cross-instance invalidation. Runtime health and worker/scheduler status, provider-event metrics, report-browser health, delivery reconciliation and administrative dashboards were part of the implementation.

The retained application includes Docker/reverse-proxy configuration, migrations, deployment gates, smoke checks, backup/restore tooling and historical workflow definitions. The live application was retired; later work isolated the public static site from the original integration and operational services. This case study does not imply current production availability.

[Back to README](README.md) · [Reliability & testing](RELIABILITY.md) · [Synthetic walkthroughs](EXAMPLES.md)
