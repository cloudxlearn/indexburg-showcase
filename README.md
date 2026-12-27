# Indexburg | Education SaaS engineering case study

**Omar Gizaz** · Co-founder, primary technical contributor and product operator · 2025–2026

Indexburg consolidated classroom data, attendance, student performance, automated progress reports and parent communication for independent teachers in Egypt. The initial product explored AI-assisted assignment marking; we pivoted toward a shorter path to customer value through classroom analytics and automated reporting.

This is a **documentation-only showcase** of the actual integrated application and historical engineering work. The original service has been retired. Its proprietary code, configuration, customer and student data are private.

## Ownership and results

I led customer discovery, commercial strategy, sales demonstrations, requirements, onboarding, support and the majority of the integrated platform's subsequent technical development. Other engineers helped build the initial MVP. After the reporting pivot, I became the primary hands-on implementer, using AI-assisted development together with documentation, debugging, tests and customer feedback.

| Evidence | Result |
|---|---:|
| Non-merge commits authored by my GitHub account on the integrated main branch | 812 / 916 (88.6%) |
| Non-merge commits authored from December 2025 onward | 800 / 819 (97.7%) |
| Teachers served at peak | Approximately 25 |
| Students served | 4,000+ |
| Reports sent, late June 2026 product snapshot | 36,000+ |
| Alerts sent, late June 2026 product snapshot | 24,500+ |

Commit counts were independently checked against the original main-branch history through November 2026. They measure commit authorship, not the percentage of all labor or lines of code. Operational counts are Indexburg's own figures, not audited financial or educational-outcome metrics.

## What I implemented and operated

- **Classroom integration:** OAuth, selected-course onboarding, historical imports, incremental synchronization, Pub/Sub event processing and reconciliation.
- **Attendance:** Meet/Zoom provider data and physical QR sessions; participant identity resolution, interval reconciliation, configured attendance rules and review paths.
- **Data and analytics:** relational student/course/submission/attendance model, scoped teacher and assistant access, grade states and course-level performance indicators.
- **Reporting and communication:** background jobs, HTML/PDF generation, private storage, automated reports and alerts, messaging delivery status and recovery.
- **Reliability:** persistent setup and billing outboxes, Redis/BullMQ coordination, retry and dead-letter handling, health/operational metrics, regression and end-to-end test coverage.

## Stack

TypeScript · Next.js / React · NestJS · PostgreSQL / Drizzle · Redis / BullMQ · Google Cloud Pub/Sub · Google Classroom / Meet / Zoom APIs · WhatsApp messaging APIs · Puppeteer · private object storage · Docker · deployment/health tooling

## Engineering documentation

| Document | What it covers |
|---|---|
| [Architecture](ARCHITECTURE.md) | System boundaries, data model, authorization, ingestion, attendance, analytics, reports and delivery |
| [Reliability & testing](RELIABILITY.md) | Verified implementation work, background processing, tests, deployment and limitations |
| [Synthetic walkthroughs](EXAMPLES.md) | Concrete, invented examples of roster recovery, interval-based attendance and recipient-level report retries |

I built this as a product operator who needed software to work for paying customers, not just as a technical exercise. The most useful customer-facing outcome was connecting a teacher's existing class and delivering a real report to their phone; every integration and operational failure along that path mattered.

[LinkedIn](https://www.linkedin.com/in/omar-gizaz-b9aa30397/) · [GitHub profile](https://github.com/season6123) · [Other engineering case study: AI Apartment Observer](https://github.com/Ai-Apartment-Observor/ai-apartment-observer-showcase)
