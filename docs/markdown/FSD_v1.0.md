# Functional Specification Document

Functional behavior, interfaces, business rules and testable acceptance criteria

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

## 1. Purpose, scope and conventions

The application is a configurable content-management portal with public pages, boards, user-generated content and a permission-governed administration console. “Shall” denotes a required behavior; “proposed” denotes an implementation recommendation requiring confirmation.

Actors: Guest, Authenticated Member, content owner, delegated administrator and full administrator. Roles may overlap; effective rights are the union of active role grants.

User-facing controls are visible only when the effective permission allows the action. Hiding controls never substitutes for server authorization.

Published content may be public; drafts remain private. No post revision history is required.

External links may be opened in the same or new tab as configured; validate schemes and display safe external-link handling.

## 2. Navigation and page map

| Area | Pages / components | Access |
| --- | --- | --- |
| Public | Home, menu-driven content page, board list/detail, search, signup/login | Guest for public resources |
| Member | Profile editor, own posts/comments, notification center, push preferences | Authenticated member |
| Administration | Dashboard; menus; pages; boards; users; roles; permission matrix; appearance/skins; templates; widgets; assignments; audit | Role-specific grants only |

## 3. Detailed functional specifications

### 3.1 Identity, profiles and user lifecycle

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-001 / FR-001 | Cognito self-signup, email verification, sign-in/out and recovery; verified users immediately receive the configured default role; no manual approval. | Verified new member signs in and receives default role; unverified account cannot bypass verification. |
| FS-002 / FR-002 | Member edits own nickname, biography and S3-hosted avatar. Public profile excludes email and security fields. | Own profile changes persist; other members cannot update it. |
| FS-003 / FR-003, ADM-011 | Authorized administrator filters/searches accounts, views status and roles, suspends/reactivates and assigns multiple roles. | Suspended user loses authorized access; changes appear in audit trail. |

### 3.2 Roles, permissions and authorization

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-004 / FR-004, ADM-012 | Administrators create/rename/activate/deactivate roles and assign zero or more roles to members; prevent removal of last active super-admin (proposed safety rule). | Role lifecycle updates effective permissions; safety rule prevents lockout. |
| FS-005 / FR-005, ADM-013–016 | Permission catalog covers site, user, role, menu, page, board, post, comment, widget, skin, template, publish and audit actions. Role grants may be global or board-scoped; no per-user overrides. | Union of role grants is applied consistently to API and UI; unauthorized API calls are rejected. |
| FS-006 / FR-023, ADM-017 | Each board separately configures guest/member/admin permissions for reading, posting, commenting, replies and moderation. | Same account can post in one board but not another; denied buttons absent. |

### 3.3 Menu and content-page administration

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-007 / FR-006–008, ADM-007–010 | Menu tree supports create/edit/disable/delete, parent-child nesting, drag/drop ordering, route slugs and visibility. Targets: single page/post, board, external URL. | Menus resolve correct destination; cycles, invalid targets and duplicate route conflicts are rejected. |
| FS-008 / FR-008–010 | Single-content pages use CKEditor 5 rich text; media/attachments uploaded to S3 through authorized upload flow. Embedded media is rendered safely. | Page edit persists rich text and authorized assets; unsafe HTML/scripts cannot execute. |
| FS-009 / ADM-009 | Menu target selector searches existing pages/posts/boards and stores stable target IDs; external links validate HTTPS/HTTP and safe target behavior. | Renamed content still resolves by ID; broken targets show admin warning. |

### 3.4 Board configuration, posts and discovery

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-010 / FR-011–015 | Board admin configures title/slug, status, permissions, optional categories/tags, typed custom fields (text, number, date, checkbox, dropdown), required/default rules and list columns/order/width/sort. | Configuration affects forms, validation and list rendering for only that board. |
| FS-011 / FR-012, FR-016 | Board supports list, detail, create/edit/delete for authorized authors. Published posts immediately visible; drafts restricted. Numbered pagination with 10/20/50 page sizes; use stable page-token/index strategy. | Page N shows correct records without duplicates; unauthorized draft cannot be read. |
| FS-012 / FR-017 | Multiple pinned posts have admin-defined ordering and appear above regular records on first page, excluded from ordinary page counts. | Pins appear once in defined order and do not reduce regular page size. |
| FS-013 / FR-018–020 | View counter mitigates rapid repeat refreshes; authenticated likes toggle once per member/post; search by title/body/author across accessible boards or a single board, with optional date/category/tag filters. | Repeated likes cannot inflate count; inaccessible content absent from results. |
| FS-014 / FR-009–010 | Post editor supports headings, lists, tables, links, images, media embeds and attachments subject to licensing and upload policy. | Supported editor features persist; unsupported premium CKEditor features are not silently assumed. |

### 3.5 Threaded comments and guest participation

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-015 / FR-021–022 | Comments have parent, root/thread path and depth 1–5. Replies allowed through depth 5; reply button hidden at depth 5 and API rejects depth 6. | Depth-five reply is denied on both client and server. |
| FS-016 / FR-023–025 | Guest posting/commenting available only when board permits. Guest provides nickname/password; store salted password hash only. Edit/delete requires password verification or admin moderation permission. | Wrong password rejected with throttling; no plaintext password in DB/logs. |
| FS-017 / FR-022 | Authenticated author may edit/delete own comment, subject to board rights; administrators may moderate. Delete behavior with descendants shall be defined (proposed soft-delete/tombstone). | Thread remains structurally valid after deletion. |

### 3.6 Appearance, skins and dynamic layouts

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-018 / FR-026–028, ADM-001–006 | Admin dashboard manages site shell, responsive default layout, page/board overrides and widget registry. Widgets have type, region, order, dimensions, settings and permission visibility. | Admin can reposition configured widgets and changes render without app redeploy. |
| FS-019 / ADM-21–24 | Manage multiple named skins with draft/published versions, CSS files and approved assets. Skin switch changes appearance only, not data/routes/template structure. | Changing active stylesheet updates site visual theme without deployment. |
| FS-020 / ADM-25–29 | Manage multiple versioned declarative JSON layout templates; admin may upload/edit file, configure regions, and assign templates to site, page type, page or board. More-specific override takes precedence. | Two boards can use different templates; uploaded valid template renders dynamically. |
| FS-021 / ADM-30–36 | Admin preview/publish/rollback for skins/templates, validation, audit and last-known-good fallback. Templates map only to allowlisted registered React components; no executable JS/JSX uploads. | Invalid package rejected; rollback restores prior layout; non-admin publish denied. |

### 3.7 In-site notifications and PWA Web Push

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-022 / FR-029, NOT-01–05 | Authenticated member receives private notification when another person comments on their post or replies to their comment. Bell shows unread count; center lists event, date, link and read/delete actions. | Correct recipient sees event and deep-link; no self-notification by default (proposed). |
| FS-023 / FR-030–031, NOT-06–10 | PWA manifest/service worker; user explicitly opts into push; per-device subscriptions saved/revoked; click opens relevant post/comment. iOS push depends on supported installed home-screen PWA. | Opt-in supported device receives test event; revoked subscription no longer receives pushes. |
| FS-024 / NOT-11–16 | Server validates recipients and content access, retries transient delivery failures, removes expired subscriptions, supports notification preferences; admin can manage notification service settings without reading private messages by default. No email channel. | Unauthorized notification access denied; push failure does not erase in-site event; no email sent. |

### 3.8 Administration workflow, audit and publishing

| ID / BRD trace | Behavior and validation | Acceptance evidence |
| --- | --- | --- |
| FS-025 / ADM-018–020, ADM-31 | Preview drafts separately from published configuration. Publish atomically with cache invalidation; capture actor/time/old-new reference for security-relevant administrative actions. | Visitors see last published configuration until publish; audit identifies editor and revision. |
| FS-026 / ADM-015–016 | Delegated admin rights are independently granted (e.g., users.manage, roles.manage, layouts.publish, menus.manage). Unauthorized navigation/actions are omitted from UI and rejected at API. | Delegated menu editor cannot manage users or publish skins. |

## 4. Suggested logical entities and relationships

| Entity | Key fields / relationships |
| --- | --- |
| UserProfile | userId (Cognito sub), nickname, bio, avatarKey, status |
| Role / Permission / RoleGrant / UserRole | roleId, permissionCode, optional scopeType+scopeId, userId |
| Menu / Page / Board | menu targetType+targetId; Page content; Board configuration and permissions |
| Post / PostLike / ViewCounter | postId, boardId, authorId or guest credential reference, status, customFieldValues |
| Comment | commentId, postId, parentId, threadPath, depth, authorId or guest credential reference |
| Widget / WidgetPlacement | widgetType registry key, settings, templateId, regionId, order, size |
| Skin / LayoutTemplate / LayoutAssignment / Revision | versioned CSS asset, declarative template JSON, scope overrides, publication history |
| Notification / PushSubscription | recipientId, eventType, targetId, readAt, deletedAt; endpoint/device key |

## 5. Business rules and validation

Access is deny-by-default. Board-specific grants apply only within their scope; administrative overrides require explicit permission.

Guest password hashes must be stored separately from publicly readable content; anonymous credentials never returned through content APIs.

Page/board/menu deletion shall warn about dependencies; avoid leaving broken navigation.

Publishing a skin/template shall not expose protected widgets or unpublished content.

Notification deep links must re-check access at click time; push payloads should minimize personal information.

Pagination, search and counters must be designed for DynamoDB/AppSync limitations; do not assume native full-text indexing or random-offset pagination.

## 6. Interfaces and external dependencies

| Component | Responsibilities / integration |
| --- | --- |
| React + TypeScript + Vite | SPA frontend and admin console |
| Amplify Gen 2 / Cognito | Authentication and identity lifecycle |
| Amplify Gen 2 / AppSync / DynamoDB | Authorized data APIs, content and configuration |
| Amazon S3 | Uploads, media, skin stylesheets and approved assets |
| Lambda / server functions | Privileged mutations, guest credential verification, counters and push delivery |
| CKEditor 5 | WYSIWYG editing; licensing verification for chosen features |
| Service worker / Web Push | PWA offline shell as supported, subscriptions and push display |

## 7. UAT coverage and traceability

| UAT group | Scenarios | BRD coverage |
| --- | --- | --- |
| Identity & access | Signup, verification, role union, board-specific deny, suspension | FR-001–005; ADM-011–017 |
| Content | Menus, page editing, uploads, posts, custom fields, search, pagination, pinned | FR-006–020; ADM-007–010 |
| Comments | Guest password, moderation, maximum depth | FR-021–025 |
| Appearance | CSS switch, template upload, preview, assignment, rollback, invalid file | ADM-21–36; FR-026–028 |
| Notifications | Comment/reply events, unread, deep-link, push opt-in, unsubscribe, privacy | FR-029–031; NOT-01–16 |
| Admin governance | Delegated admin rights, audit, safe publishing | ADM-001–020 |

## 8. Open decisions and assumptions

Confirm whether skins may vary by page/board or only globally.

Confirm template package schema/version and whether sanitized HTML blocks are allowed; arbitrary executable uploads remain prohibited.

Confirm notification retention, quiet hours and additional event types.

Confirm deleted comments behavior and whether guests may upload attachments.

Confirm search technology and page-jump strategy before performance sign-off.

Confirm exact admin permission catalog and role seed matrix.
