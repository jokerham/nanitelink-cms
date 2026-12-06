# Non-Functional Specification

Quality attributes, operational controls and measurable service targets

Project: NaniteLink CMS  |  Version: 1.0  |  Date: 11 November 2026  |  Status: Draft for review

Baseline: NaniteLink CMS BRD v1.3. This specification elaborates the BRD; any implementation assumptions and proposed targets require approval.

## Document control

| Field | Value |
| --- | --- |
| Owner | Product / Project Team |
| Audience | Business owners, developers, QA, security and operations |
| Baseline | NaniteLink CMS BRD v1.3 |
| Change control | Record changes to requirement IDs and seek approval for changed scope |
| Repository | jokerham/nanitelink-cms (public; never store secrets) |

## 1. Classification of targets

The following numeric thresholds are PROPOSED acceptance baselines, not previously approved business decisions. Validate them against expected traffic, budget, hosting architecture and operating model before contractual sign-off. “Shall” requirements without numeric thresholds are mandatory design constraints derived from the BRD.

## 2. Non-functional requirements

| ID | Attribute | Requirement / proposed target | Verification |
| --- | --- | --- | --- |
| NFR-001 | Availability | Production application target ≥99.9% monthly availability excluding approved maintenance (proposed). | Synthetic uptime monitoring and monthly report. |
| NFR-002 | Page responsiveness | p95 page navigation to usable content ≤3 s on typical broadband and mid-range mobile for cached/public pages (proposed). | Synthetic and real-user monitoring under defined network/device profiles. |
| NFR-003 | API latency | p95 ordinary read APIs ≤800 ms and write APIs ≤1.5 s under expected steady-state load, excluding large uploads (proposed). | Load test using representative data volume and concurrency. |
| NFR-004 | Capacity | Initial design baseline 100 concurrent active users and 10,000 posts per board; confirm actual sizing (proposed). | Load test with documented dataset, concurrency and scaling evidence. |
| NFR-005 | Scalability | AppSync/Lambda/DynamoDB/S3 architecture shall support horizontal scaling and rate limiting; avoid unbounded scans. | Architecture review and stress test. |
| NFR-006 | Authentication | Use Cognito, verified email signup, secure token handling, session expiry and recovery; protect privileged APIs. | Security test for unauthenticated/expired-token requests. |
| NFR-007 | Authorization | Deny by default; enforce multi-role and board-scoped permissions server-side on every read/mutation, regardless of hidden UI. | Negative API tests for all role/board combinations. |
| NFR-008 | Guest credentials | Guest passwords shall be salted and hashed using a modern password KDF, never logged or returned; throttle guessing. | Code review, secret scan and brute-force test. |
| NFR-009 | Data protection | TLS in transit; encryption at rest through managed AWS controls; private S3 objects by default; least-privilege IAM. | Configuration audit and penetration test. |
| NFR-010 | Upload safety | Enforce allowed types, max sizes, malware-risk controls and authorization; signed upload URLs expire; no executable template uploads. | Adversarial upload tests. |
| NFR-011 | CSS/template isolation | Template JSON schema and allowlisted component registry; CSS/asset validation; CSP; reject scripts, unsafe URLs and external imports as configured. | Malicious CSS/template test suite. |
| NFR-012 | Secrets and repository | Public GitHub repository shall contain no credentials, private keys, secrets or sensitive configuration; use managed secret storage. | CI secret scanning and repository review. |
| NFR-013 | Auditability | Log administrative role, user, permission, menu, skin, template and publish actions with actor/time/outcome; protect audit integrity. | Audit-event completeness and tamper-access tests. |
| NFR-014 | Observability | Centralize structured logs, metrics, traces and alerts for auth failures, API errors, notification delivery and publishing failures. | Monitoring dashboard and alert exercise. |
| NFR-015 | Error handling | Provide user-readable errors without leaking internal stack traces, secrets or sensitive identifiers. | Negative test suite and log inspection. |
| NFR-016 | Backup and recovery | Enable appropriate DynamoDB point-in-time recovery and versioned/backup assets. Proposed RPO ≤24 h, RTO ≤8 h, subject to cost review. | Documented restore drill and recovery timing. |
| NFR-017 | Rollback safety | Published layout/skin versions shall support rollback to last known-good without frontend deployment. | Publish invalid revision then restore prior state. |
| NFR-018 | Consistency | Publishing configuration and permission changes shall invalidate or bound stale caches; proposed propagation ≤60 s. | Multi-client change propagation test. |
| NFR-019 | PWA compatibility | Support current major desktop browsers and current supported iOS/Android browser/PWA versions; document platform limitations. | Browser/device compatibility matrix and smoke tests. |
| NFR-020 | Push delivery | Web Push is best-effort, never sole record of an event; in-site notification shall persist even if push fails. Proposed enqueue-to-attempt p95 ≤60 s. | Delivery tests including offline/revoked endpoints. |
| NFR-021 | Accessibility | Target WCAG 2.2 AA for public and admin flows, including focus, keyboard, labels, contrast and responsive zoom (proposed standard). | Automated accessibility scan and manual keyboard/screen-reader checks. |
| NFR-022 | Responsive design | Support mobile, tablet and desktop viewports; no essential admin action requires a mouse; layout and skins must not break content. | Viewport regression tests. |
| NFR-023 | Maintainability | Use TypeScript strict checks, modular feature boundaries, linting, code review and automated unit/integration tests. | CI gate and architecture review. |
| NFR-024 | Test coverage | Proposed ≥80% coverage for security/business-rule modules; require critical authorization and publishing paths tested regardless of percentage. | CI coverage report and test inventory. |
| NFR-025 | Deployment | CI/CD shall build, typecheck, test and deploy with environment separation; production publish approval and rollback procedure. | Pipeline demonstration and deployment rehearsal. |
| NFR-026 | Data integrity | Use idempotent notification delivery and like operations, controlled view-count de-duplication and consistent pinned pagination. | Concurrency/retry tests. |
| NFR-027 | Search and pagination | Search and numbered pagination shall not expose unauthorized data; queries must have bounded resource usage and stable sort. | Data-set scale tests and permission filtering tests. |
| NFR-028 | Privacy | Minimize personal data in public profiles, push payloads and logs; document retention/deletion; notification access is recipient-only. | Privacy review and access test. |
| NFR-029 | Retention | Set retention policies for audit logs, notifications, media and backups before launch; periods remain TBD by owner. | Approved retention schedule and expiry test. |
| NFR-030 | Operational costs | Monitor AWS service costs and quotas; budget alarms and limits for uploads, push fanout and search infrastructure. | Cost dashboard and budget alarm test. |
| NFR-031 | Disaster resilience | Document region dependency, service failures, retry/backoff, dead-letter handling for async jobs and incident response. | Failure injection/tabletop exercise. |
| NFR-032 | Internationalization | Externalize UI text and support Unicode content; locale/time-zone formatting should be configurable (proposed). | Korean/English content and date rendering tests. |

## 3. Priority and ownership

| Category | Priority | Suggested owner |
| --- | --- | --- |
| Security, access, secrets, upload isolation, privacy | Critical | Security + backend lead |
| Availability, backup, recoverability, audit | High | Platform/operations lead |
| Performance, scale, consistency, push | High | Engineering lead + QA |
| Accessibility, compatibility, maintainability | High | Frontend lead + QA |
| Cost, retention and internationalization | Medium / sign-off needed | Product owner + operations |

## 4. Performance test profile (proposed)

Test with public homepage, board list/detail, authenticated write, search and admin publish as separate workloads.

Use representative data: 10,000 posts in a busy board, nested comments, custom fields, images and pinned posts.

Measure p50/p95/p99 response times, errors, DynamoDB capacity, Lambda cold starts, client Core Web Vitals and cost.

Repeat with guest, member, moderator and administrator roles to confirm permission filtering does not regress latency.

Treat targets as conditional until expected active users, traffic regions and budget are agreed.

## 5. Security and operational acceptance gates

No critical/high unmitigated security findings before production launch; any exception requires documented risk acceptance.

Unauthorized users cannot read drafts, private notifications, protected media or administrative configurations.

Publishing malicious template/CSS input is rejected; rollback and last-good fallback are demonstrated.

Public repository and built artifacts pass secret scanning.

Backup restore, monitoring alerts and notification failure recovery are rehearsed.

## 6. Dependency and risk register

| Dependency / risk | Required action |
| --- | --- |
| Cognito / AppSync authorization model | Design and test global + board-scoped permission enforcement; avoid UI-only access checks. |
| DynamoDB search / numbered pagination | Select indexing/search approach; measure costs and page-jump behavior. |
| CKEditor licensing | Confirm selected editor plugins and licensing obligations. |
| iOS PWA push restrictions | Document installed-home-screen and OS support requirements; test real devices. |
| User-authored CSS/template safety | Specify approved schema, sanitizer, CSP and safe asset URL policy. |
| AWS cost and quotas | Approve initial capacity, budget and monitoring thresholds. |

## 7. Open decisions for approval

Confirm availability SLO, service hours, maintenance window and incident response owner.

Confirm expected concurrency, posts, uploads, geographic traffic and performance budgets.

Confirm backup RPO/RTO, recovery region and retention periods.

Confirm accessibility compliance target and supported browser/OS versions.

Confirm security testing frequency, audit log retention and notification delivery SLO.

Confirm CI/CD release approvals, environments and AWS monthly budget.

## 8. BRD traceability

| BRD concern | NFR coverage |
| --- | --- |
| RBAC, guest participation and administrative security | NFR-006–015, NFR-028 |
| Layouts, skins, templates and widgets | NFR-010–011, NFR-017–018, NFR-021–023 |
| PWA and notification delivery | NFR-019–020, NFR-028–029 |
| Boards, search, counters and pagination | NFR-002–005, NFR-026–027 |
| Operations and release | NFR-001, NFR-013–016, NFR-023–025, NFR-030–031 |
