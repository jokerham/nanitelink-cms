# NaniteLink CMS Data Structure Design Document

AWS Amplify Gen 2  •  Version 1.0  •  Architecture review

15 November 2026

NaniteLink uses Amplify Gen 2 and AppSync as the API boundary, DynamoDB for operational records, and S3 for files and immutable appearance assets. Server-side commands apply site and board permissions, validate relationships, and preserve consistency when an operation changes several records.

## 1 Scope and conventions

| Baseline | Design coverage |
| --- | --- |
| BRD v1.3 | Multi-role permissions, guest contributions, configurable appearance, and in-site plus PWA push notifications. Email delivery is out of scope. |
| FSD v1.0 | Menus, pages, boards, CKEditor content, custom fields, attachments, pagination, search, and appearance administration. |
| TDD v1.0 | React and TypeScript frontend, Cognito, AppSync, DynamoDB, Lambda and S3. Publishing, rollback and operational controls. |

Each model maps to a DynamoDB table in the proposed baseline. A key written A / B means partition key A and sort key B. GSI entries use the same notation. IDs are opaque strings. New entity IDs use UUIDs unless a deterministic or natural key is specified. Codes and slugs are normalized before persistence. Fields are required unless marked optional.

All Amplify models include createdAt and updatedAt UTC timestamps. Functions writing directly to DynamoDB must populate them and preserve the synthesized table’s physical key encoding. DateTime means ISO 8601 UTC with fixed millisecond precision. Epoch means numeric Unix seconds. Order keys combine a fixed-width rank or UTC timestamp with a unique ID to break ties. Logical foreign keys are validated on writes. Explicit join rows represent many-to-many relationships.

Sections 2 through 7 define the model dictionaries. Sections 8 through 13 cover access patterns, RBAC, schema implementation, storage, migration and design decisions.

## 2 Identity and permissions

### MemberProfile

PK userId. GSI directoryKey / nameKey for administrator directory browsing.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| userId | ID | Cognito user-pool subject. Server binds on provisioning. |
| displayName | String | Public display name. Trim and enforce length. |
| status | Enum | ACTIVE, SUSPENDED or DELETED. Checked on privileged requests. |
| avatarMediaId | ID optional | References ready Media owned by the member or approved by staff. |
| directoryKey | String | Server-set directory partition. Remove on erasure. |
| nameKey | String | Normalized display name plus userId for stable ordering. |

### Role

PK roleId. GSI catalogKey / code for administration.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| roleId | ID | Stable identifier across migrations. |
| code | String | Immutable unique role code, reserved with UniqueClaim. |
| label | String | Human-readable role name. |
| status | Enum | ACTIVE or RETIRED. Retired roles grant nothing. |
| catalogKey | String | Constant ROLE for small administrator catalog. |

### Permission

PK code. GSI catalogKey / code for administration.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| code | String | Stable action such as post.publish or board.manage. |
| scopeType | Enum | SITE or BOARD. Validated when assigning permissions. |
| label | String | Administrator-facing meaning. |
| catalogKey | String | Constant PERMISSION for the seeded catalog. |

### RolePermission

PK roleId / permissionCode. Reverse lookup via GSI permissionCode / roleId.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| roleId | ID | Refs Role. Each pair occurs once. |
| permissionCode | String | Refs Permission.code. Catalog entries seeded by deployment. |

### MemberRole

PK userId / assignmentKey. GSI roleId / memberScopeKey for revocation and reporting.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| userId | ID | Refs MemberProfile. |
| assignmentKey | String | SITE#roleId or BOARD#boardId#roleId. |
| roleId | ID | Refs Role. |
| boardId | ID optional | Absent for site scope. Present for board scope. |
| memberScopeKey | String | userId plus assignmentKey for reverse queries. |
| grantedBy | ID | Cognito subject of authorized grantor. |
| expiresAt | Epoch optional | Checked synchronously during permission evaluation. |

## 3 Navigation and boards

### Menu

PK menuId. GSI parentKey / orderKey for ordered siblings.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| menuId | ID | Stable navigation item identifier. |
| parentId | ID optional | Refs Menu. Validate acyclic tree on move. |
| parentKey | String | Parent ID or ROOT sentinel. |
| sortOrder | Int | Nonnegative sibling rank. |
| orderKey | String | Padded sortOrder plus menuId. |
| label | String | Visible navigation label. |
| targetType | Enum | PAGE, POST, BOARD or EXTERNAL. |
| targetId | ID optional | Exactly one internal target when applicable. |
| externalUrl | String optional | HTTPS URL required for EXTERNAL. Validate on write. |
| enabled | Boolean | Public rendering also checks target visibility. |
| revision | Int | Optimistic concurrency guard. |

### Page

PK pageId. Lookup by slug uses UniqueClaim. GSI status / updateKey for admin views.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| pageId | ID | Stable page identifier. |
| slug | String | Normalized route segment. Reserved transactionally. |
| title | String | Display title. |
| bodyHtml | String | Sanitized CKEditor HTML subject to byte budget. |
| status | Enum | DRAFT, PUBLISHED or ARCHIVED. |
| publishedAt | DateTime optional | Set on transition to PUBLISHED. |
| updateKey | String | updatedAt plus pageId. |
| revision | Int | Increment on each successful update. |

### Board

PK boardId. Lookup by slug uses UniqueClaim. GSI catalogKey / slug.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| boardId | ID | Parent for categories, field definitions and posts. |
| slug | String | Unique normalized route segment. |
| title | String | Display name. |
| status | Enum | ACTIVE or ARCHIVED. |
| visibility | Enum | PUBLIC or RESTRICTED. Evaluated before content projection. |
| guestPolicy | Enum | DISABLED, COMMENT or POST_AND_COMMENT. |
| schemaVersion | Int | Version of custom field definitions currently in use. |
| catalogKey | String | Constant BOARD for bounded board directory. |
| revision | Int | Concurrency guard for policy and configuration changes. |

### BoardCategory

PK categoryId. GSI boardId / orderKey.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| categoryId | ID | Stable category identifier. |
| boardId | ID | Refs Board. Immutable. |
| name | String | Display label. |
| orderKey | String | Padded rank plus categoryId. |
| active | Boolean | Retired categories remain resolvable on legacy posts. |

### BoardCustomField

PK boardId / definitionKey. Query base table by board and version prefix.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| boardId | ID | Refs Board. |
| definitionKey | String | Padded schemaVersion plus fieldKey. |
| fieldKey | String | Stable name used in Post.customValues. |
| schemaVersion | Int | Immutable version once activated. |
| label | String | Editor label. |
| valueType | Enum | TEXT, NUMBER, BOOLEAN, DATE or SELECT. |
| required | Boolean | Enforced at publish against selected version. |
| constraints | JSON optional | Typed bounds or enumerated option codes. |
| orderKey | String | Padded editor rank plus fieldKey. |

## 4 Posts and engagement

### Post

PK postId. GSIs boardId / updateKey, publishedBoardKey / publishKey, publishedCategoryKey / publishKey and authorUserId / updateKey.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| postId | ID | Stable content identifier. |
| boardId | ID | Refs Board. Board moves use a privileged migration workflow. |
| categoryId | ID optional | Refs category in the same Board. |
| authorUserId | ID optional | Member subject. Absent for guest contributions. |
| guestDisplayName | String optional | Sanitized public label for a guest contribution. |
| title | String | Required even for guest posts. |
| bodyHtml | String | Sanitized CKEditor HTML. |
| status | Enum | DRAFT, PENDING, PUBLISHED, HIDDEN or DELETED. |
| publishedAt | DateTime optional | Publication timestamp used for ordering. |
| publishedBoardKey | ID optional | Set to boardId only when published. |
| publishedCategoryKey | ID optional | Set to categoryId only when published and categorized. |
| publishKey | String optional | publishedAt plus postId. Removed on hide/delete. |
| updateKey | String | updatedAt plus postId. |
| fieldSchemaVersion | Int | References the board field definition set. |
| customValues | JSON optional | Bounded typed map keyed by fieldKey. |
| revision | Int | Compare-and-set counter for updates. |

### PostTag

PK postId / tagKey. GSI boardTagKey / postId for board-scoped exact tag lookup.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| postId | ID | Refs Post. |
| tagKey | String | Normalized tag. Unique per post. |
| boardTagKey | String | boardId plus tagKey. Server-derived. |
| label | String | Display spelling. |

### Comment

PK commentId. GSI postId / threadPath for depth-first threads.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| commentId | ID | Stable identifier. |
| postId | ID | Refs Post. Parent must belong to this post. |
| parentId | ID optional | Refs Comment. Immutable after create. |
| threadPath | String | Parent path plus UTC timestamp and commentId segment. |
| depth | Int | Root depth 1. Maximum depth 5. |
| authorUserId | ID optional | Member subject. Absent for guest contributions. |
| guestDisplayName | String optional | Sanitized public guest label. |
| bodyHtml | String | Sanitized bounded content. Cleared on tombstoning. |
| status | Enum | PENDING, VISIBLE, HIDDEN or DELETED. |
| revision | Int | Compare-and-set counter. |

### PostLike

PK postId / userId. GSI userId / postId only if liked-post history ships.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| postId | ID | Refs Post. |
| userId | ID | Cognito subject of member. Conditional create makes a repeated like idempotent. |

### PostView

PK postId / bucketShard. Read a bounded window by sort-key range.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| postId | ID | Refs Post. |
| bucketShard | String | UTC date plus padded shard. Server-generated. |
| count | Number | Nonnegative aggregate view count. |
| expiresAt | Epoch optional | Optional analytics retention boundary. |

### GuestCredential

PK targetKey. Exact get only. Restricted to guest verification service.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| targetKey | String | POST#id or COMMENT#id. Unique per contribution. |
| secretHash | String | Encoded salted memory-hard password verifier. |
| pepperVersion | Int optional | Version of separately held pepper if enabled. |
| credentialVersion | Int | Optimistic guard for credential rotation. |
| revokedAt | DateTime optional | Immediate verification denial when set. |

### UniqueClaim

PK claimKey. Exact get only. Conditional put reserves a normalized identifier.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| claimKey | String | Namespace plus value, such as PAGE_SLUG#about. |
| entityId | ID | Owning record identifier. |

## 5 Media and appearance

### Media

PK mediaId. GSIs ownerKey / uploadKey and entityKey / uploadKey.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| mediaId | ID | References one immutable uploaded object. |
| ownerKey | String | Server-derived member subject or scoped guest upload session. |
| entityKey | String optional | PAGE#id, POST#id or PROFILE#id. One binding per upload. |
| uploadKey | String | Upload request time plus mediaId. |
| objectKey | String | Assigned final S3 key. Unique by mediaId. |
| objectVersionId | String optional | Version ID when bucket versioning is enabled. |
| originalName | String | Sanitized display filename. |
| mimeType | String | Verified content type. |
| sizeBytes | Number | Verified object length. |
| checksum | String | Verified SHA-256 digest. |
| status | Enum | PENDING, SCANNING, READY, REJECTED or DELETED. |

### Skin

PK skinId / version. GSI catalogKey / catalogOrder for admin catalog.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| skinId | ID | Stable skin family identifier. |
| version | Int | Positive integer. Conditional reservation prevents reuse. |
| label | String | Display name. |
| cssObjectKey | String | Immutable validated CSS object. |
| manifestObjectKey | String optional | Immutable assets manifest for the version. |
| checksum | String | SHA-256 of validated CSS. |
| status | Enum | DRAFT, READY or RETIRED. |
| catalogKey | String | Constant SKIN for administrator catalog. |
| catalogOrder | String | skinId plus padded version. |

### LayoutTemplate

PK templateId / version. GSI catalogKey / catalogOrder.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| templateId | ID | Stable template family identifier. |
| version | Int | Positive integer. Frozen when validated. |
| label | String | Display name. |
| formatVersion | Int | Version of supported JSON grammar. |
| definition | JSON | Bounded regions, slots and layout settings. |
| checksum | String | SHA-256 of canonical validated definition. |
| status | Enum | DRAFT, READY or RETIRED. |
| catalogKey | String | Constant TEMPLATE for administration. |
| catalogOrder | String | templateId plus padded version. |

### LayoutAssignment

PK scopeKey. Read by exact key in precedence order.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| scopeKey | String | SITE, BOARD#id or PAGE#id. |
| activeRevisionId | ID optional | Refs an AppearanceRevision for this scope. Absent means inherit. |
| revision | Int | Compare-and-set pointer version. |

### AppearanceRevision

PK appearanceRevisionId. GSI scopeKey / historyKey for history.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| appearanceRevisionId | ID | Immutable snapshot ID once ready. |
| scopeKey | String | Same scope as LayoutAssignment. |
| historyKey | String | createdAt plus appearanceRevisionId. |
| skinId | ID | Refs Skin family. |
| skinVersion | Int | Pinned Skin version. |
| templateId | ID | Refs LayoutTemplate family. |
| templateVersion | Int | Pinned LayoutTemplate version. |
| placementCount | Int | Expected number of frozen widget placements. |
| manifestHash | String | Digest of canonical skin/template pins and placements. |
| status | Enum | DRAFT, READY or RETIRED. |
| createdBy | ID | Actor subject. |
| rollbackOf | ID optional | Prior revision used to construct a rollback snapshot. |

### WidgetPlacement

PK appearanceRevisionId / placementKey. Query by revision and optional slot prefix.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| appearanceRevisionId | ID | Refs AppearanceRevision. |
| placementKey | String | slot plus padded rank plus widgetId. |
| widgetId | ID | Stable placement identifier within snapshot. |
| slot | String | Must exist in the pinned template version. |
| widgetType | String | Allowlisted React widget registry code. |
| configVersion | Int | Registered config schema version. |
| config | JSON | Validated size-bounded widget configuration. |

Preview is staff-only and resolves a draft revision explicitly. Publishing validates assets and placements, then advances the pointer and records an audit event in one transaction. Resolve PAGE, then BOARD when an applicable context exists, then SITE. Rollback creates a new history entry with historical pins and copies the frozen placements before switching the pointer. Retention must preserve all assets referenced by retained revisions. Configuration changes require no frontend deployment. New widget types require application code and deployment.

## 6 Notifications

### Notification

PK recipientUserId / inboxKey. Sparse GSI unreadKey / inboxKey supports unread listing.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| recipientUserId | ID | Server-derived intended recipient. |
| inboxKey | String | Source event time plus stable event ID for idempotency. |
| eventType | Enum | POST_COMMENT or COMMENT_REPLY. |
| actorUserId | ID optional | Member actor if present. Guest identity omitted from push. |
| postId | ID | Target reference. Recheck visibility at read and navigation. |
| commentId | ID | Triggering comment reference. |
| readAt | DateTime optional | Conditional mark-read operation. |
| unreadKey | ID optional | recipientUserId while unread and retained. |
| expiresAt | Epoch optional | Retention cleanup hint. Enforce before serving. |

### PushSubscription

PK recipientUserId / subscriptionId. Query base table for device list.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| recipientUserId | ID | Authenticated owner. |
| subscriptionId | String | Digest of normalized HTTPS endpoint. |
| endpoint | String | Sensitive push endpoint, accessible to delivery worker. |
| p256dh | String | Validated Web Push public key. |
| authSecret | String | Sensitive subscription authentication secret. |
| status | Enum | ACTIVE or REVOKED. |
| lastSuccessAt | DateTime optional | Operational freshness. |
| expiresAt | Epoch optional | Provider-declared expiration. |

### NotificationPreference

PK userId. Exact get. Missing record means push disabled.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| userId | ID | Authenticated member subject. |
| pushEnabled | Boolean | Requires explicit opt-in. |
| postCommentPush | Boolean | Per-event push choice. |
| commentReplyPush | Boolean | Per-event push choice. |
| revision | Int | Compare-and-set guard for settings updates. |

### NotificationState

PK userId. Exact strongly consistent get for bell counter.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| userId | ID | Inbox owner. |
| unreadCount | Int | Transactional count of retained unread inbox entries. |

### OutboxEvent

PK eventId. Sparse GSI workBucket / nextAttemptKey for retry recovery.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| eventId | ID | Stable command-derived ID. |
| eventType | Enum | Visible comment or reply event. |
| postId | ID | Source post. |
| commentId | ID | Source comment. |
| occurredAt | DateTime | Immutable event timestamp. |
| workBucket | String optional | Shard for unfinished work. Remove on completion. |
| nextAttemptKey | String optional | Next eligible attempt time plus event ID or lease expiry plus ID. |
| leaseUntil | Epoch optional | Conditional worker lease. |
| attempts | Int | Increment on lease acquisition. |
| status | Enum | PENDING, RUNNING, DONE or DEAD. |

Create the outbox event in the same transaction that makes a comment visible. Resolve post owner and parent-comment owner, suppress self-notifications and deduplicate per recipient, preferring reply when both triggers apply. Condition notification insertion on absence and increment its counter in the same transaction. Mark read, delete and expire with a conditional notification update and counter adjustment. Use a scheduled expiration worker before TTL cleanup, or omit notification TTL until reconciliation exists. Counter counts inbox entries, so reconcile revoked targets by removing inaccessible entries in a background job.

Push delivery rechecks target access, opt-in and device state. Send minimal wake-up data and use a stable notification tag to reduce duplicate display on retry. Record per-device outcomes in the delivery queue or a delivery ledger keyed by event and device. Retire subscriptions on definitive provider expiry and retry transient errors with bounded backoff. At-least-once processing permits duplicate push delivery. In-site inbox inserts are idempotent. Recheck recipient authorization before returning inbox content.

## 7 Administration

### AuditEvent

PK eventId. GSIs targetKey / eventKey and actorKey / eventKey.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| eventId | ID | Stable identifier, unique per audited operation. |
| targetKey | String | Entity type plus ID. |
| actorKey | String | Member subject or service principal identifier. |
| eventKey | String | UTC timestamp plus eventId. |
| action | String | Stable command code. |
| requestId | String | Request or job correlation ID. |
| outcome | Enum | SUCCEEDED or DENIED. |
| summary | JSON optional | Allowlisted changes with sensitive fields removed. |

### SiteSetting

PK settingKey. Lookup explicit keys from an application registry.

| Field | Type | Meaning and constraints |
| --- | --- | --- |
| settingKey | String | Allowlisted stable key. |
| value | JSON | Validated per setting schema. Secret values reside in Secrets Manager. |
| schemaVersion | Int | Value format version. |
| revision | Int | Compare-and-set guard. |
| updatedBy | ID | Administrator subject. |

## 8 DynamoDB access patterns

| Operation | Key path and consistency |
| --- | --- |
| Resolve public route | Strongly get UniqueClaim then strongly get the entity and verify its current route and state. |
| Browse board or category | Query sparse publication GSI in descending publishKey order. Re-read candidates and board policy before exposure. |
| Moderation and author history | Query Post by boardId or authorUserId and updateKey. Apply scoped permissions before projection. |
| Render comment tree | Query Comment by postId and ordered threadPath. Preserve deleted-parent placeholders as needed and suppress pending or hidden content. |
| List menus and fields | Query menu siblings via parentKey. Load a bounded tree; query custom field definitions by boardId and version prefix. |
| Toggle likes and count views | Use conditional like put/delete. Query count only for low-volume reconciliation; if exact counts are required, transact a separate aggregate. Increment sharded time-bucket view counters. |
| Read inbox and unread count | Query recipient partition in descending order. Get NotificationState strongly. The unread GSI supports browsing, not immediate counts. |
| Publish or rollback appearance | Get active pointer strongly. Query placements from the base table. Use conditional pointer update plus audit write. |
| Recover outbox work | Query due keys in each work shard. Claim with a conditional lease and recheck status on the base table. |
| Search posts | Use exact tag query initially. Full-text can use an external index fed from content events after engine selection. Re-authorize hits on the source of truth. |

Use DynamoDB Query with partition equality and bounded key ranges. Return opaque, signed cursors tied to principal, filters and direction, wrapping LastEvaluatedKey. Continue bounded reads when revalidation removes candidates. Never return a raw cross-scope cursor. Use strongly consistent reads on base tables for immediate decisions. GSIs converge asynchronously. Use bounded retries for throttling and conflicts, with conditional writes for races. Budget serialized HTML and JSON well below DynamoDB’s 400 KB item limit. Move oversized payloads to approved immutable S3 objects if product requirements justify it.

## 9 Authorization and guest access

| Principal | Allowed path | Enforcement |
| --- | --- | --- |
| Anonymous reader | Public view queries | Cognito identity pool unauthenticated IAM role limited to named AppSync operations. Handler returns published DTOs. |
| Guest contributor | Scoped post/comment commands | Board guest policy, visibility, rate limits, moderation rules and proof of contribution secret for edits or deletion. |
| Member | Own profile, inbox, likes and eligible content | Cognito user-pool subject from verified request context. Server derives ownership and checks current target access. |
| Board staff | Board-scoped moderation/configuration | Effective role permissions intersect with requested action and scope. |
| Site administrator | Site settings, role assignments and global operations | Live site-level grants. Prevent self-escalation and loss of the last administrator. |
| Service worker | Named background jobs | Dedicated IAM execution role scoped to required tables, indexes and S3 prefixes. |

Require active membership for staff operations. Query MemberRole by verified subject using strongly consistent reads, exclude expired grants, and load active roles and permissions. Board actions accept matching board grants or a site assignment with the board permission. Site actions require a site assignment and site permission. Apply the union of eligible grants. Site-wide Cognito groups are only coarse gates. A caller cannot supply the effective subject, roles or board context. Resolve the board from the stored target.

Mutations compare expected revisions and validate parent state and ownership. Serialize permission changes against high-impact writes with an authorization epoch condition updated by policy changes, so a stale decision cannot commit after revocation. Restrict grant administration through a server-side delegation policy. Disable broad generated client CRUD for protected models through authorization and operation controls. Scope resource IAM permissions and verify the synthesized GraphQL and IAM policies.

A guest AWS identity grants temporary access to named operations. A contribution secret independently proves control of one post or comment. Require a strong secret over TLS, store an Argon2id verifier with a unique salt, and keep any optional pepper in Secrets Manager. Verify server-side with rate limits per target and requester, generic errors and no secret logging. A public response, stream consumer, or search feed must never include verifier material. Rotate through the same authorized path and revoke on removal. Never treat DynamoDB TTL or an identity pool ID as proof of authorship.

## 10 Amplify Gen 2 patterns

The example shows a server-owned model and one custom public query. Expand it model by model, with a separate handler boundary for privileged commands. The two imported functions must be registered in defineBackend. This pattern uses the handler’s DynamoDB role for persistence and the AppSync authorization rule for API entry.


```typescript
import { a, defineData, type ClientSchema } from '@aws-amplify/backend'
import { routeReader } from '../functions/route-reader/resource'
import { contentWriter } from '../functions/content-writer/resource'
 
const schema = a.schema({
  Board: a.model({
    boardId: a.id().required(),
    slug: a.string().required(),
    title: a.string().required(),
    status: a.enum(['ACTIVE', 'ARCHIVED']),
    visibility: a.enum(['PUBLIC', 'RESTRICTED']),
    guestPolicy: a.enum(['DISABLED', 'COMMENT', 'POST_AND_COMMENT']),
    schemaVersion: a.integer().required(),
    catalogKey: a.string().required(),
    revision: a.integer().required(),
    categories: a.hasMany('BoardCategory', 'boardId'),
  }).identifier(['boardId'])
    .secondaryIndexes(index => [index('catalogKey').sortKeys(['slug'])])
    .authorization(allow => [allow.groups(['BreakGlass'])]),
  BoardCategory: a.model({
    categoryId: a.id().required(),
    boardId: a.id().required(),
    board: a.belongsTo('Board', 'boardId'),
    name: a.string().required(),
    orderKey: a.string().required(),
    active: a.boolean().required(),
  }).identifier(['categoryId'])
    .secondaryIndexes(index => [
      index('boardId').sortKeys(['orderKey']),
    ]).authorization(allow => [allow.groups(['BreakGlass'])]),
  PublicBoard: a.customType({ boardId: a.id(), title: a.string() }),
  resolvePublicBoard: a.query()
    .arguments({ slug: a.string().required() })
    .returns(a.ref('PublicBoard'))
    .authorization(allow => [allow.guest(), allow.authenticated()])
    .handler(a.handler.function(routeReader)),
  renameBoard: a.mutation()
    .arguments({
      boardId: a.id().required(),
      title: a.string().required(),
      expectedRevision: a.integer().required(),
    })
    .returns(a.integer())
    .authorization(allow => [allow.authenticated()])
    .handler(a.handler.function(contentWriter)),
})
export type Schema = ClientSchema<typeof schema>
export const data = defineData({
  schema, authorizationModes: { defaultAuthorizationMode: 'userPool' },
})
```

Leave the illustrative BreakGlass group unassigned. Disable generated operations wherever the installed Amplify version supports the intended combination and inspect index queries, subscriptions and relationship resolvers after synthesis. Enforce enum presence in command validation. Grant each function only the required data actions via backend infrastructure. Verify the deployed guest role invokes only approved operations and authenticated calls use userPool mode. For composite references, the reference fields must match identifier field types and order. Conditional integrity and orphan cleanup remain service responsibilities.

## 11 S3 structure and security

| Object key pattern | Lifecycle and access |
| --- | --- |
| quarantine/{uploadId}/original | Short-lived upload URL restricted to one key. Enforce size and checksum. No public reads. |
| media/{mediaId}/{digest} | Validated media. Serve through access-checked short-lived URLs or an authorized CDN path. |
| skins/{skinId}/{version}/skin.css | Immutable scanned and validated stylesheet. Serve only approved versions. |
| skins/{skinId}/{version}/assets/{digest} | Content-addressed assets scoped to skin manifest. |
| templates/{templateId}/{version}/assets/{digest} | Template assets. Store canonical structured template definition in DynamoDB. |
| migration/{runId}/{artifact} | Restricted manifests, checksums and rejects. Enforce separate retention. |

Block public bucket access. Keep staging and served prefixes or buckets separate with least-privilege policies. Sanitize HTML and URLs, parse CSS and reject unapproved external references, validate JSON against versioned schemas, and reject executable uploads. Verify content by sniffing and malware scanning before promotion. Serve untrusted media from a separate origin with safe MIME and download disposition. Use CSP and avoid arbitrary widget code. Reconcile writes interrupted between DynamoDB and S3. Garbage-collect only after checking references and rollback retention.

Enable encryption in transit and at rest, DynamoDB point-in-time recovery and S3 versioning where retention permits. Secure Web Push keys, guest peppers and signing material in Secrets Manager. Minimize console and application logs, redact endpoints and credentials, restrict audit reads, and test restoration of connected DynamoDB and S3 state. Set retention independently for notifications, diagnostics, audit, guest verifiers and quarantined files. Use an erasure workflow for profile data and device registrations that preserves required audit evidence under the approved retention policy.

## 12 Migration and verification

| Stage | Exit criteria |
| --- | --- |
| Inventory and mapping | Map legacy IDs, account identities, roles and scope, routes, board IDs, status, HTML, tags, timestamps and attachment paths. Capture collisions and missing parents. |
| Sandbox rehearsal | Synthesize pinned backend dependencies. Verify GraphQL authorization and physical keys. Enable backup, inspect index readiness and exercise production-shaped samples. |
| Backfill | Use stable IDs and checkpointed idempotent upserts. Load identities and board configuration first, then content, joins and revisions. Scan assets and verify checksums before marking READY. |
| Guest and notification migration | Preserve only supported verifier formats under a controlled upgrade path or issue a reset. Re-enroll Web Push where origin or VAPID key changes. Suppress historical outbox sends. |
| Reconciliation | Compare counts by board and state, sample routes and threads, compare checksums, verify uniqueness and references, and replay scoped access checks. Quarantine rejects with reason codes. |
| Cutover and rollback | Freeze legacy writes for final delta, switch traffic after reconciliation, and retain a read-only snapshot. Before rollback, reconcile writes made after cutover or freeze and export them. |

Acceptance tests cover duplicate slug and like requests, concurrent edits, hidden content during GSI lag, board role revocation, cross-board references, guest editing and throttling, comment depth, upload rejection, appearance rollback, and outbox replay after partial push delivery. Verify inbox isolation, unread count transitions and restore consistency. Establish performance and recovery targets before production sign-off.

## 13 Design decisions

| Decision | Rationale or pending approval |
| --- | --- |
| Separate model tables | Amplify model alignment and explicit access patterns. Revisit only measured hot partitions or transaction costs. |
| Server-mediated RBAC | Supports multiple roles and live board scope without assigning direct per-user permission overrides. |
| Immutable appearance versions | Pin skins, templates and widget configuration so releases and rollbacks are reproducible. |
| Durable inbox plus push | In-site persistence and optional per-device Web Push. Default push off. |
| Public edits | Confirm guest moderation defaults and whether published changes replace immediately or require a separate editorial revision model. |
| Open product settings | Confirm full-text engine, final template grammar, notification and audit retention, SLOs, and migration downtime. |
| Proposed implementation details | Confirm page scope precedence, aggregate view semantics and role-update concurrency strategy against the final specifications. |

## 14 Technical references

Amplify Gen 2 secondary indexes  [Documentation](https://docs.amplify.aws/react/build-a-backend/data/data-modeling/secondary-index/)

Amplify Gen 2 custom business logic  [Documentation](https://docs.amplify.aws/react/build-a-backend/data/custom-business-logic/)

Amplify Gen 2 authorization  [Documentation](https://docs.amplify.aws/react/build-a-backend/data/customize-authz/)

Amazon DynamoDB transactions  [Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)

Amazon DynamoDB time to live  [Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
