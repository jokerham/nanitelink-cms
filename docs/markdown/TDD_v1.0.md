# NaniteLink CMS

Technical Design Document (TDD) — Version 1.0

11 November 2026  |  Draft for architecture review  |  Public repository: jokerham/nanitelink-cms

Source baselines: BRD v1.3; Functional Specification v1.0; Non-Functional Specification v1.0. This is a proposed implementation design, not a claim that the system has been built.

## 1. Document purpose and decision status

Defines a deployable architecture, logical schema, authorization approach, dynamic appearance engine, notifications, interfaces, operational controls and phased delivery for NaniteLink CMS. Architectural choices marked “proposed” require validation against AWS quotas, cost, legal/privacy requirements and target traffic.

| Design decision | Choice | Status |
| --- | --- | --- |
| Frontend | React + TypeScript + Vite; React Router; TanStack Query; accessible component library | Agreed stack / proposed libraries |
| Cloud | AWS Amplify Gen 2, Cognito, AppSync, DynamoDB, S3, Lambda, Amplify Hosting | Agreed direction |
| PWA | Manifest, service worker, Web Push, notification center; no email notifications | Agreed |
| Dynamic appearance | CSS skins + versioned declarative JSON layout templates + widget registry | Agreed capability; JSON format proposed |
| Authorization | Multi-role RBAC with optional board scope; server enforced; no user overrides | Agreed |
| Search | Phase 1 bounded indexed search; dedicated full-text engine when needed | Proposed / decision pending |
| Repository | Public GitHub repository; secrets never committed | Agreed |

## 2. Architecture overview

Browser / installed PWA

  React SPA + router + widget registry + CSS skin loader

  Service worker (cache + push notifications)

            |

      Amplify Hosting / CDN

            |

       AWS Cognito ---- authenticated session

            |

       AppSync GraphQL ---- DynamoDB (content, RBAC, layout, notification)

            |                   |

        Lambda handlers         +---- DynamoDB Streams (optional events)

            |                                |

            +---- S3 presigned uploads       +---- event worker

            |                                          |

            +---- protected guest actions               +---- Web Push

            |

       S3: media, CSS skins, template asset manifests

### 2.1 Deployment boundaries

Frontend deployed from GitHub via Amplify Hosting; environment-specific outputs generated at build/deployment time, not committed secrets.

Amplify Gen 2 backend resources defined as TypeScript infrastructure; dev/staging/prod isolated by AWS environments and IAM policies.

AppSync handles typed GraphQL operations and authorization; Lambda used for operations needing credential hashing, cross-entity authorization, counters, publishing transactions and push delivery.

S3 buckets are private by default. Browser access uses short-lived signed upload/download URLs or approved CDN access patterns.

## 3. Proposed repository structure

nanitelink-cms/

  amplify/

    auth/resource.ts

    data/resource.ts

    storage/resource.ts

    functions/{permission-check,guest-write,publish-layout,push-dispatch}/

    backend.ts

  src/

    app/{router,providers,auth}/

    features/{boards,posts,comments,search,profile,notifications}/

    admin/{users,roles,menus,boards,appearance,widgets,audit}/

    appearance/{skin-loader,template-renderer,widget-registry}/

    components/{layout,editor,common}/

    services/{graphql,storage,permissions}/

    pwa/

    types/

  public/manifest.webmanifest

  tests/{unit,integration,e2e}

  .github/workflows/

  README.md

## 4. Identity and authorization design

Cognito authenticates users and issues identity claims. The application RBAC model is authoritative for permissions. Cognito group membership may be used for bootstrap administration but must not be the only mechanism for board-scoped rights.

| Entity | Core attributes | Notes |
| --- | --- | --- |
| UserProfile | userId (Cognito sub), nickname, bio, avatarKey, status, createdAt | Email not exposed in public API |
| Role | roleId, name, status, systemRole | Seed Guest (implicit), Member, Admin |
| Permission | code, description, resourceType | Catalog e.g. board.post.create, layout.publish |
| RoleGrant | roleId, permissionCode, scopeType, scopeId | scopeType GLOBAL or BOARD; scopeId for BOARD |
| UserRole | userId, roleId | Many-to-many; no direct user grant |
| AuditEvent | eventId, actorId, action, targetType, targetId, revision, timestamp | Append-only access via privileged API |

### 4.1 Authorization algorithm

authorize(principal, action, resource):

  if resource.isPublicRead && action == "read": return ALLOW

  if principal.isSuspended: return DENY

  if principal.isGuest:

    return guestPolicyAllows(action, resource.boardId)

  roles = loadActiveRoles(principal.userId)

  grants = loadActiveGrants(roles)

  return any(grant.permission == action

    && (grant.scope == GLOBAL

        || (grant.scope == BOARD && grant.scopeId == resource.boardId)))

Ownership is a separate constraint: editing an authored post/comment requires the relevant role permission AND matching author ID (unless an explicit moderation permission exists). Guest edit/delete requires a server-side password check; never expose hashes to AppSync clients. Every query that returns protected data must filter before serialization, including search, media links and notification deep links.

### 4.2 Frontend permission visibility

Fetch a permission summary for the current user and current board, cache with short TTL, invalidate on role/permission changes. Render authorized actions only; do not render disabled or login-request alternatives for unauthorized actions. Server must independently deny forged API calls.

## 5. Content, boards and menu data design

| Entity | Key fields / indexes | Behavior |
| --- | --- | --- |
| Menu | id, parentId, sortOrder, label, targetType, targetId, externalUrl, slug, visible | Tree; targetType PAGE/POST/BOARD/EXTERNAL; reject cycles |
| Page | id, slug, title, richContent, status, authorId, layoutAssignmentId | Single-content WYSIWYG page |
| Board | id, slug, title, permissions, pageSize, categoryEnabled, tagEnabled, customFieldSchema | Board-specific config |
| Post | id, boardId, postIndex, authorId?, guestCredentialId?, title, body, status, tags, customValues, createdAt | GSI boardId+postIndex, status/visibility considerations |
| PinnedPost | boardId, postId, order | Separate ordered list on first page |
| Comment | id, postId, parentId, threadPath, depth, authorId?, guestCredentialId?, body, status | Depth 1–5; GSI postId+threadPath |
| PostLike | postId, userId, createdAt | Unique compound key; transactional toggle |
| Media | id, ownerId, s3Key, mimeType, size, visibility, relatedType, relatedId | Authorized asset access |

### 5.1 Numbered pagination and search

DynamoDB uses cursor pagination, not SQL OFFSET. Proposed approach: per-board monotonically assigned postIndex, stable sort, page boundary tokens or an indexed materialized page map. Filter pinned posts separately and exclude them from ordinary counts. If arbitrary page jumps and multi-field sorts are required at scale, add a purpose-built search/index service. Full-text title/body/author search is NOT a native DynamoDB capability; evaluate OpenSearch or another index before committing to performance targets.

### 5.2 Content editor and uploads

CKEditor 5 adapter produces sanitized HTML or an approved structured document representation. Validate on server; enforce upload limits, MIME sniffing, authorized presigned URLs, safe embed providers and private media access. Confirm license eligibility for advanced CKEditor features before enabling them.

### 5.3 Guest contributions and comments

Guest author provides nickname/password only on boards permitting guest writes. Lambda hashes password with a vetted password KDF and stores a separate credential record. Apply rate limits to verification and mutation attempts. Depth is derived from trusted parent record and rejected when >5; preserve thread structure on soft deletion.

## 6. Dynamic skins, templates and widgets

Appearance is separated into (1) skin CSS and assets, (2) structural template definition, and (3) widget placements/settings. Admin changes to these approved data artifacts do not require frontend redeployment; introducing a new React widget type DOES require code deployment.

| Entity | Core attributes | Lifecycle |
| --- | --- | --- |
| Skin | id, name, version, cssS3Key, assetManifest, status, checksum | DRAFT → VALIDATED → PUBLISHED → ARCHIVED |
| LayoutTemplate | id, name, version, schemaVersion, definitionJson, status | Versioned declarative schema |
| LayoutAssignment | scopeType, scopeId, templateId, skinId?, priority | PAGE > BOARD > PAGE_TYPE > SITE default (proposed) |
| WidgetDefinition | type, componentKey, configSchema, supportedRegions | Developer-registered allowlist |
| WidgetPlacement | templateId, regionId, widgetType, order, size, settings | Admin-managed |
| AppearanceRevision | entityId, version, actorId, publishedAt, checksum | Rollback history |

### 6.1 Declarative template example

{

  "schemaVersion": 1,

  "name": "Two Column",

  "regions": [

    {"id": "main", "width": "2fr"},

    {"id": "sidebar", "width": "1fr"}

  ],

  "placements": [

    {"region": "main", "widget": "content", "order": 1},

    {"region": "sidebar", "widget": "recent-posts", "order": 1,

     "settings": {"limit": 5}}

  ]

}

### 6.2 Rendering and publishing flow

Admin edits/upload CSS or JSON; server validates schema, file size, allowed widget types, asset URLs and role permissions. Arbitrary uploaded JS/JSX, executable HTML and server-side code are not supported.

Draft preview resolves an unpublished revision only for authorized users. Public page resolves last published revision by assignment precedence.

Publish writes a new immutable revision, updates the active pointer atomically, invalidates caches and emits audit event. Rollback repoints to known-good revision.

Skin CSS uses namespaced classes/design tokens where practical to avoid overriding admin/security controls. Enforce CSP and prohibit unsafe imports and script-capable content.

Rendering must fail safely: invalid template or missing widget falls back to published default, with operational alert. Responsive and accessible layouts are required.

## 7. Notifications and PWA architecture

| Entity | Fields | Purpose |
| --- | --- | --- |
| Notification | id, recipientId, eventType, actorId, postId, commentId, createdAt, readAt, deletedAt | Private durable in-site record |
| PushSubscription | id, userId, endpoint, keysEncrypted, deviceLabel, enabled, updatedAt | Per-device subscription; opt-in only |
| NotificationPreference | userId, eventType, inSiteEnabled, pushEnabled | User controls |
| DeliveryAttempt | notificationId, subscriptionId, attempt, result, nextRetryAt | Retry and observability |

### 7.1 Event processing

Comment created -> authorize write -> persist comment

  -> emit COMMENT_ON_POST or REPLY_TO_COMMENT event

  -> resolve recipient(s), suppress duplicates/self-notification (proposed)

  -> create durable Notification

  -> enqueue Web Push for opted-in devices

  -> retry transient failures; remove invalid subscriptions

  -> click push -> route to post/comment -> reauthorize read

No email channel. In-site notification persists even when push delivery fails. PWA Web Push requires user permission and device/browser support; on iOS, installed-home-screen support requirements must be documented and verified on real devices. Push payloads should not include confidential comment text.

## 8. API and service contracts

| Operation (illustrative) | Auth / inputs | Output / safeguards |
| --- | --- | --- |
| getNavigation / getPage / listBoardPosts | Guest or authenticated; menuId/slug, boardId, page cursor | Only visible resources; stable pagination |
| createPost / updatePost / deletePost | Member/guest policy; boardId, content, custom fields | Server checks scope/ownership; sanitize content |
| createComment / editComment / deleteComment | Post, parentId, body; guest password where applicable | Depth validation and password KDF verification |
| getMyPermissions | Authenticated user; optional boardId | Effective grants; no raw admin secrets |
| adminSetRoleGrants / adminAssignRoles | Delegated role-admin permission | Audit, validate scope, prevent privilege escalation |
| adminSaveTemplateDraft / adminPublishTemplate | Appearance edit/publish grants; JSON, version | Validate schema; atomic revision; rollback |
| registerPushSubscription / markNotificationRead | Authenticated owner; endpoint or notificationId | Recipient-only; idempotent operations |
| requestMediaUpload | Authorized owner; filename, type, size | Short-lived presigned upload URL |

### 8.1 Concurrency, idempotency and errors

Use conditional writes for likes, pinned ordering and revision publish pointers.

Use idempotency keys for notification fanout and guest submissions where retries could duplicate records.

GraphQL errors use stable codes: UNAUTHENTICATED, FORBIDDEN, VALIDATION_ERROR, CONFLICT, NOT_FOUND, RATE_LIMITED.

No client-supplied actorId/roleId should be trusted for self-service mutations.

## 9. Security and threat model

| Threat | Mitigation |
| --- | --- |
| Forged role/board access | Backend checks on every operation; least-privilege IAM; negative authorization tests |
| Stored XSS via editor/CSS/templates | Sanitization, schema allowlists, CSP, safe asset URL policy |
| Guest password guessing | Strong password KDF, rate limiting, lockout/backoff, no secret logs |
| Malicious uploads | File limits, MIME verification, private storage, scanning as appropriate |
| Privilege escalation in admin | Separate manage/publish permissions, role-grant constraints, audit |
| Cross-user notification leakage | Recipient-scoped query/auth; re-check deep-link content access |
| Public repository secret leak | No .env secrets, CI scanning, AWS secret manager, credential rotation playbook |

## 10. Reliability, performance and operations

| Area | Proposed implementation | Validation |
| --- | --- | --- |
| Availability | Amplify Hosting + managed AWS services; proposed 99.9% monthly target | Uptime monitor and incident log |
| Latency | Cache public page/template metadata; avoid unbounded DynamoDB scans | Load test against proposed p95 API targets |
| Backup | DynamoDB PITR, S3 versioning/backup where required | Restore drill; RPO/RTO approval |
| Logging | Structured Lambda/AppSync logs, correlation IDs, CloudWatch alarms | Error, auth, publish and push dashboards |
| Delivery | GitHub Actions/Amplify CI with lint, typecheck, unit, integration and E2E gates | Build and deployment checks |
| Recovery | Revert code deployment separately from appearance revision rollback | Failure/rollback exercise |
| Accessibility | WCAG 2.2 AA proposed; keyboard/screen reader and mobile viewport tests | Accessibility regression suite |

## 11. Implementation phases and dependencies

| Phase | Deliverables | Exit criteria |
| --- | --- | --- |
| 1 — Foundation | Repo, Vite app, Amplify Gen 2, Cognito, routing, design system, schema seeds, CI | App deploys; signup/login; authorized sample query |
| 2 — Core CMS | RBAC, admin users/roles/permissions, menus, boards, posts, CKEditor, media, comments | Board-level negative tests, CRUD and guest flows pass |
| 3 — Appearance | Widget registry, admin layout editor, skins CSS, template upload/validation, assignments, publish/rollback | Two templates + two skins work without redeployment |
| 4 — Engagement | Likes/views, search/indexing, notification center, PWA/Web Push, operational hardening | Cross-device push and recipient security tests pass |
| 5 — Production readiness | Load/security/accessibility testing, monitoring, backup restore, cost and release review | NFS sign-off and UAT approval |

## 12. Key technical decisions awaiting approval

Confirm CSS skin scoping (site-wide only vs per-page/per-board) and whether administrators may use sanitized custom HTML blocks.

Confirm template schema and supported widget region model, plus whether layout publishing needs a second approver or scheduling.

Confirm search engine and random-page navigation strategy for expected data volume.

Confirm exact AWS environment/account setup, DNS, CI/CD, cost limits and retention.

Confirm CKEditor licensing, guest attachment policy, deleted-comment semantics and notification retention.

Confirm performance/availability targets in NFS before using them as contractual release gates.

## 13. Requirements traceability

| Source | Design sections |
| --- | --- |
| BRD v1.3: users, roles, permissions, menus, boards | 4, 5, 8, 9 |
| BRD v1.3: skins, templates, widgets, appearance administration | 6, 8, 9 |
| BRD v1.3: notification center, PWA push; no email | 7, 8, 10 |
| FSD v1.0: behaviors, validation and UAT | 4–8, 11 |
| NFS v1.0: security, performance, availability, recovery | 9–11 |
