# NaniteLink CMS

Business Requirements Document (BRD)

Version 1.3  |  11 November 2026  |  Status: Draft for review

Project repository: https://github.com/jokerham/nanitelink-cms  |  Visibility: Public (confirmed)

Document basis: consolidated requirements agreed in project discussions. This is a business baseline, not a claim that features have been implemented.

## Document control

| Field | Value |
| --- | --- |
| Product | NaniteLink CMS |
| Purpose | Configurable content management portal with public content, community boards, administration and extensible widgets |
| Business owner | To be assigned |
| Product owner / approver | To be assigned |
| Version / status | 1.0 / Draft for stakeholder review |
| Decision status | Confirmed requirements separated from assumptions and open questions |

## 1. Executive summary

NaniteLink CMS will provide a modular, responsive, web-based content management portal. Administrators can configure navigation, content types, board-level permissions, layouts, roles and widgets through an administration interface without routine code changes. Members and, where explicitly allowed, guests can contribute to community boards. The solution will support desktop and mobile browsers as a Progressive Web App (PWA), including in-app and opt-in mobile push notifications.

## 2. Business objectives and success measures

| ID | Business requirement | Priority |
| --- | --- | --- |
| OBJ-01 | Enable administrators to publish and reorganize pages, boards and links without redeployment. | Must |
| OBJ-02 | Provide configurable, secure role-based access and board-specific participation rules. | Must |
| OBJ-03 | Deliver a usable mobile-first/desktop experience with PWA installation. | Must |
| OBJ-04 | Allow developers to extend the platform with new widget types while admins configure instances. | Should |
| OBJ-05 | Offer discoverable content, engagement and timely notifications. | Must |

Indicative acceptance measures (targets to agree): administrators can add a menu/page/board and change a layout without a code release; authorization tests pass for all protected actions; build and deployment are repeatable; primary journeys work on desktop, iOS and Android.

## 3. Scope

### 3.1 In scope

Public site, member authentication, self-registration and user profiles.

Administrator-controlled menus, single-content pages, boards and external links.

Posts, threaded comments, likes, view counts, pinned posts, categories, tags, custom fields, attachments and search.

Multi-role RBAC, board-scoped permissions, guest contributions where permitted, moderation and account suspension.

Configurable page layouts, widget placement and an extensible widget registry.

In-site notifications, opt-in Web Push/PWA notifications, responsive design and basic accessibility.

AWS Amplify Gen 2 integration and secure cloud storage for content and media.

### 3.2 Out of scope / not requested

Email notifications (explicitly excluded).

Post version history or revision rollback (explicitly excluded).

Direct per-user permission overrides (explicitly excluded).

A standalone Express API as the initial architecture.

Admin installation of arbitrary untrusted executable widget code without developer deployment.

## 4. Stakeholders and user groups

| Actor | Responsibilities / permitted behavior |
| --- | --- |
| Guest | Browse published public content; post/comment only on boards explicitly allowing guest contributions, with nickname and password. |
| Authenticated member | Manage own profile; create, edit, delete and interact with content according to effective roles and board permissions. |
| Moderator / delegated role | Exercise assigned moderation and board management permissions, if configured by administrators. |
| Administrator | Manage users, roles, menus, boards, content, layouts, widgets and settings; moderate all content. |
| Developer / operator | Implement and deploy widget types, integrations, infrastructure, monitoring and maintenance. |

## 5. Business rules and confirmed decisions

| ID | Business requirement | Priority |
| --- | --- | --- |
| BR-01 | Public self-registration with email verification; no administrator approval before initial login. | Must |
| BR-02 | Newly registered users receive a default authenticated role; role membership may be multiple. | Must |
| BR-03 | Effective permissions are the union of role grants, including optional board-scoped grants; no direct user grants. | Must |
| BR-04 | Only authorized action buttons are displayed; unauthorized actions remain blocked on the server even if called directly. | Must |
| BR-05 | Published posts are publicly visible immediately, unless board visibility rules restrict them; drafts remain private. | Must |
| BR-06 | Comments may nest to five levels maximum; no reply action at level five; server enforces depth. | Must |
| BR-07 | Guest posting/commenting requires nickname and password; store a salted one-way password hash and validate ownership on protected guest changes. | Must |
| BR-08 | Only authenticated users can like posts; maximum one active like per user per post; unlike is supported. | Must |
| BR-09 | Post edit history is not retained; editing overwrites content and updates modification metadata. | Must |
| BR-10 | Email notifications are not used; in-app notifications and opt-in push notifications are required. | Must |

## 6. Detailed functional requirements

### 6.1 Identity, profiles and administration

| ID | Business requirement | Priority |
| --- | --- | --- |
| FR-001 | Users can sign up, verify email, sign in, sign out and recover account access via Cognito. | Must |
| FR-002 | Users can update their nickname, biography and S3-hosted profile image; email is not exposed on public profiles. | Must |
| FR-003 | Admins can list, search, assign roles to, suspend/deactivate and reactivate users, subject to audit controls. | Must |
| FR-004 | Admins can create, rename, deactivate and manage roles and permission grants, including per-board scope. | Must |
| FR-005 | Permission checks are applied consistently to data reads, mutations and storage access, not merely UI. | Must |

### 6.2 Menus, pages and content editing

| ID | Business requirement | Priority |
| --- | --- | --- |
| FR-006 | Admins can create, edit, reorder and nest navigation menu entries using drag and drop. | Must |
| FR-007 | Menu entries support Page, Board and External Link types; internal routing is dynamic. | Must |
| FR-008 | Page entries display a single rich-text content item editable by authorized users. | Must |
| FR-009 | CKEditor 5 supports rich text, links, formatting, tables and media/attachment insertion subject to licensing. | Must |
| FR-010 | Media (images, documents, audio and video) is uploaded to S3 with access controls, validation and size limits. | Must |

### 6.3 Boards and posts

| ID | Business requirement | Priority |
| --- | --- | --- |
| FR-011 | Admins can create/configure multiple boards with independent visibility, posting and commenting permissions. | Must |
| FR-012 | Boards support post list and detail views, creation, editing, deletion, draft/published state and author attribution. | Must |
| FR-013 | Admins can independently enable/disable categories and tags for each board. | Must |
| FR-014 | Admins can define board-specific custom fields: text, number, date, checkbox and dropdown, with required/default options. | Must |
| FR-015 | Admins can configure list columns, custom field visibility, column order, width and available sorting. | Should |
| FR-016 | Lists use numbered pagination and selectable page sizes 10, 20 and 50; avoid infinite scrolling. | Must |
| FR-017 | Multiple pinned posts can be ordered and displayed separately at the top of page one, excluded from ordinary page counts. | Must |
| FR-018 | Posts track views with repeat-refresh mitigation and show counts. | Must |
| FR-019 | Authorized members can like/unlike posts and see counts. | Must |
| FR-020 | Search supports title, body and author across all authorized boards or within one board; date and category/tag filters where available. | Must |

### 6.4 Comments and guest participation

| ID | Business requirement | Priority |
| --- | --- | --- |
| FR-021 | Users can read comments and create replies up to a maximum depth of five. | Must |
| FR-022 | Authorized authors can edit/delete own comments; admins/moderators can remove inappropriate comments. | Must |
| FR-023 | Each board independently specifies whether guests may post and/or comment. | Must |
| FR-024 | Guest contributions capture nickname and password; later editing/deleting requires password verification. | Must |
| FR-025 | Guest password verification, abuse throttling and moderation must be server-side. | Must |

### 6.5 Layouts, widgets and notifications

| ID | Business requirement | Priority |
| --- | --- | --- |
| FR-026 | Admins can select global default and per-page layouts: full-width, sidebar-left/right, two-column, three-column and dashboard. | Must |
| FR-027 | Admins can place, reorder, resize and configure widget instances; responsive layouts adapt to device size. | Must |
| FR-028 | Widget registry initially supports recent posts, announcements and calendar; developers can register additional widget types via deployment. | Should |
| FR-029 | Members receive private in-site notifications for comments on their posts and replies to their comments, with unread count, read/delete and destination links. | Must |
| FR-030 | Users can opt into PWA Web Push on supported devices; subscriptions can be revoked; notifications never disclose private content to unauthorized recipients. | Must |
| FR-031 | PWA provides manifest, service worker and installable experience on supported desktop/Android/iOS environments. | Must |

### 6.6 Administration console and site configuration

The administrator console is a secure, permission-controlled interface for managing the entire site without editing source code for routine configuration. The requirements below elaborate and extend FR-003, FR-004, FR-006–FR-007 and FR-026–FR-028. “Administrator” includes delegated operators only where their assigned roles explicitly grant the relevant capability.

| ID | Administration requirement | Priority |
| --- | --- | --- |
| ADM-001 | Provide a centralized administration dashboard with links to Site Layout, Widgets, Users, Roles, Permissions, Menus, Pages, Boards and site settings. Display only sections permitted by effective roles. | Must |
| ADM-002 | Allow admins to configure the site-wide shell: header, logo, navigation placement, footer, default content width, and default layout template; save and publish settings without redeployment. | Must |
| ADM-003 | Allow admins to select per-page and per-board layout overrides or inherit the site default; support full-width, sidebar-left, sidebar-right, two-column, three-column and dashboard templates. | Must |
| ADM-004 | Provide visual drag-and-drop placement, ordering, resizing and removal of widget instances in layout regions, with responsive desktop/tablet/mobile behavior and preview before publishing. | Must |
| ADM-005 | Allow admins to configure widget settings per instance (e.g. title, source board, item count, display options), visibility by role and placement; preserve settings in persistent storage. | Must |
| ADM-006 | Provide an approved widget registry with initially Recent Posts, Announcements and Calendar; newly coded widget types require developer registration and deployment, not arbitrary admin-uploaded executable code. | Must |
| ADM-007 | Allow admins to create, edit, enable/disable, nest, reorder and delete menu items using a tree editor with drag-and-drop and an explicit sort order. | Must |
| ADM-008 | Support menu targets for a single Page/Post, a Board listing, or an External URL. Internal targets use stable IDs/slugs and are validated against visibility permissions. | Must |
| ADM-009 | Allow admins to select an existing Page/Post or Board from a searchable picker; configure menu label, slug, parent, icon (optional), open-in-new-tab behavior for external links and visibility by role. | Must |
| ADM-010 | Prevent invalid menu structures (cycles, orphaned parents, duplicate conflicting routes); handle deleted/unpublished targets with a clear administrative warning and safe public fallback. | Must |
| ADM-011 | Allow admins to search and filter users, view status and role assignments, assign/remove multiple roles, and suspend/reactivate accounts. Show minimal personal data and protect sensitive identifiers. | Must |
| ADM-012 | Allow admins to create, rename, activate/deactivate and retire roles; assign multiple roles per user and designate a default role for new verified members. | Must |
| ADM-013 | Provide a permission catalog and role-permission matrix for read, create, update, delete, moderation and administration actions; support global and board-scoped role grants. | Must |
| ADM-014 | Calculate effective permissions as the union of assigned role grants. Do not allow direct per-user overrides; ensure permissions changes take effect consistently in UI and backend. | Must |
| ADM-015 | Separate administrative capabilities (users.manage, roles.manage, permissions.manage, menus.manage, layouts.manage, widgets.manage, boards.manage) so access can be delegated by role. | Must |
| ADM-016 | Show admin menus and action controls only to users with the required grants; independently authorize every admin API mutation, data query and relevant file operation server-side. | Must |
| ADM-017 | Allow admins to configure board-level visibility, posting/commenting permissions, guest contribution toggles, categories, tags, custom fields, list columns, pinned-post order and pagination defaults. | Must |
| ADM-018 | Provide draft/preview/publish controls for site navigation and layout changes, with validation and confirmation for disruptive operations. This is configuration publishing, not post revision history. | Should |
| ADM-019 | Record administrative audit events for user status changes, role/permission assignments, menu changes and layout/widget publication, including actor, action, target and timestamp. | Must |
| ADM-020 | Provide clear error states, validation, confirmation for destructive actions and a responsive administration UI; do not expose credentials, guest passwords or other secrets in admin screens. | Must |

## 7. Permissions model

Authorization is additive across one or more assigned roles. Permission examples: menu.manage, page.read, page.write, board.manage, post.create, post.update.own, post.delete.own, comment.create, comment.moderate, widget.manage, role.manage, user.manage. Board-scoped grants apply only to their associated board. The Administrator role has full control. The final permission catalog and conflict handling must be signed off before build.

| Operation | Guest | Member | Administrator |
| --- | --- | --- | --- |
| Read public published content | Yes | Yes | Yes |
| Create board post | Only if guest posting enabled | If role/board allows | Yes |
| Create comment | Only if guest comments enabled | If role/board allows | Yes |
| Edit/delete own contribution | Password validation | Ownership + grant | Yes |
| Like/unlike post | No | Yes, one active like | Yes |
| Manage menus, roles, layouts | No | Only if delegated by role | Yes |

## 8. Core business entities and data expectations

| Entity | Minimum business information |
| --- | --- |
| UserProfile | User ID (Cognito sub), nickname, biography, avatar, account status |
| Role / Permission / RoleGrant | Role definitions, permission actions, optional board scope, user-role assignments |
| Menu | ID, title, parent, type, destination, sort order, visibility |
| Page / Layout / WidgetInstance | Content, layout template, widget type/configuration/position/size |
| Board | Name, settings, access rules, categories/tags flags, list columns, page size |
| Post | Board, author/guest identity, title, body, status, custom field values, timestamps, pinned order, counts |
| Comment | Post, parent, author/guest identity, body, depth/path, timestamps |
| Media | Owner, S3 key, MIME type, size, access scope |
| Like / Notification / PushSubscription | Unique user-post like, recipient/event/read state, push endpoint/device subscription |

## 9. Non-functional requirements

| ID | Business requirement | Priority |
| --- | --- | --- |
| NFR-01 | Responsive usability on current desktop, iOS and Android browsers; keyboard access and accessible controls. | Must |
| NFR-02 | Enforce least privilege across Cognito, AppSync resolvers, Lambda and S3; no secrets committed to public GitHub. | Must |
| NFR-03 | Protect against XSS in rich text, injection, unauthorized object access, brute-force guest passwords and file-upload abuse. | Must |
| NFR-04 | Paginate data efficiently; search and arbitrary page navigation must use an appropriate index/service rather than unrestricted table scans. | Must |
| NFR-05 | Log authentication, permission changes, moderation and operational failures with privacy-aware retention. | Must |
| NFR-06 | Support backup/recovery, infrastructure-as-code, separate environments and repeatable deployment. | Must |
| NFR-07 | Define measurable performance, uptime, file size, retention, localization and recovery targets before production launch. | TBD |

## 10. Solution constraints and integrations

Frontend: React, TypeScript, Vite; modular routing and component architecture.

Hosting/backend: AWS Amplify Hosting and Amplify Gen 2; Cognito authentication, AppSync/GraphQL with DynamoDB, S3 and Lambda for custom logic.

Rich text: CKEditor 5; confirm which plugins are open-source vs commercially licensed before selecting features.

Notifications: in-app notification center and standards-based Web Push; no email delivery.

Repository: github.com/jokerham/nanitelink-cms; Public visibility explicitly approved. CI/CD credentials must be managed in secure environment/secret stores.

PWA on iOS: push support depends on OS/browser requirements, installation to Home Screen and explicit user permission.

Search: title/body full-text search may require dedicated indexing; DynamoDB alone is not a general-purpose full-text search engine.

## 11. Primary business processes

| Process | High-level flow |
| --- | --- |
| Self-registration | Visitor registers → verifies email → signs in → receives default member role → updates profile. |
| Board publishing | Admin creates board → configures permissions/fields → author composes post → server validates → publishes immediately or saves draft. |
| Guest contribution | Guest chooses allowed board → enters nickname/password → submits → password hash stored → edit/delete requires credential verification. |
| Administration | Admin edits menu tree/layout/widget config → changes persisted → site reflects new configuration without code release. |
| Engagement | Member comments/replies → notification record created → recipient sees bell; opted-in devices may receive push. |
| UAT-13 | Admin edits global site shell, previews and publishes layout; public pages update without a new deployment. |
| UAT-14 | Admin overrides one board layout; other boards retain inherited global layout. |
| UAT-15 | Admin adds, reorders, resizes and configures widgets; responsive preview and saved layout match rendering. |
| UAT-16 | Admin creates nested menus targeting a specific post/page, a board and an external URL; target selection and broken-target handling work. |
| UAT-17 | Admin assigns two roles to a user, changes board-scoped grants and verifies immediate effective authorization without user-level overrides. |
| UAT-18 | Delegated menu manager can edit menus but cannot manage users/permissions; unauthorized admin routes and APIs deny access. |
| UAT-19 | Admin suspends and reactivates a member; status and role changes generate audit records. |
| UAT-20 | Admin configures board categories, tags, custom fields, list columns, pinned posts and guest permissions; each board remains independent. |

## 12. Acceptance criteria / UAT scenarios

| ID | Business requirement | Priority |
| --- | --- | --- |
| UAT-01 | Admin creates nested Page/Board/Link menus, reorders them and sees changes reflected without deployment. | Must |
| UAT-02 | Self-registered verified user signs in without admin approval and cannot access admin functions. | Must |
| UAT-03 | Two roles assigned to one user combine permissions; board-specific grants do not leak to other boards. | Must |
| UAT-04 | Unauthorized controls are hidden and direct API requests are denied. | Must |
| UAT-05 | Guest can contribute only on enabled boards and can edit/delete only with valid password. | Must |
| UAT-06 | Sixth-level reply is prevented in UI and backend. | Must |
| UAT-07 | Pinned posts display above first-page ordinary posts and are excluded from ordinary pagination totals. | Must |
| UAT-08 | Like toggling cannot create multiple active likes per user/post. | Must |
| UAT-09 | Search and pagination respect board visibility; inaccessible content does not appear in results. | Must |
| UAT-10 | Notification appears for eligible event; user can read/delete; push works only after permission/subscription. | Must |
| UAT-11 | Configured widgets/layouts render on desktop and mobile; unregistered widget code cannot be installed by admin. | Must |
| UAT-12 | Public repository contains no credentials, access keys, private user data or real environment secrets. | Must |

## 13. Dependencies, risks and mitigations

| Risk / dependency | Mitigation / decision needed |
| --- | --- |
| RBAC complexity and privilege escalation | Central permission catalog; deny by default; integration and negative authorization tests. |
| Full-text search and random-access pagination | Decide search/index architecture and page-token strategy before detailed design. |
| Guest spam and account abuse | Rate limiting, CAPTCHA/anti-bot as needed, moderation, password hashing and throttling. |
| Media licensing/security | CKEditor feature/license review; sanitize content and validate uploads. |
| Push platform differences | Document support matrix, test iOS Home Screen installation and permission flow. |
| Public repository exposure | Git secret scanning, .gitignore, secure CI secrets and periodic dependency review. |
| Scope breadth | Deliver in phased releases with explicit definition of done and traceability. |

## 14. Suggested release phasing (proposal, not a prior decision)

| Phase | Recommended scope |
| --- | --- |
| Phase 1 — Foundation | Repository/CI, Amplify Gen 2, Cognito, RBAC framework, menus, pages, basic boards, responsive shell. |
| Phase 2 — Community | CKEditor/media, post lifecycle, comments/guest credentials, categories/tags/custom fields, likes/views, pinned posts and pagination. |
| Phase 3 — Configuration | Advanced layouts/widgets, board columns, search/indexing, user/admin tools and moderation. |
| Phase 4 — Engagement/hardening | PWA install, in-app/Web Push notifications, security/performance/UAT, operational readiness. |
| OQ-10 | Which site branding controls (theme palette, typography, logo assets) are required at launch? |
| OQ-11 | Should layout/menu publication support rollback of configurations, and what audit retention is required? |
| OQ-12 | What maximum menu nesting depth and widget placement constraints should be enforced? |

## 15. Open questions requiring sign-off

| ID | Question / decision |
| --- | --- |
| OQ-01 | What are the exact role/permission names, default grants and guest read restrictions? |
| OQ-02 | What should happen to replies when a parent comment is deleted (soft-delete vs cascade)? |
| OQ-03 | Which rich-text/media features require CKEditor commercial licenses? |
| OQ-04 | What are allowed file types, maximum sizes, quotas, retention and virus-scanning requirements? |
| OQ-05 | What are production targets for concurrent users, response times, availability and recovery? |
| OQ-06 | What is the preferred full-text search/indexing service and random-page pagination behavior? |
| OQ-07 | Which moderation controls (reporting, CAPTCHA, content review) are mandatory for launch? |
| OQ-08 | Which languages/locales, timezone behavior and accessibility conformance target are required? |
| OQ-09 | Who approves BRD, UAT, production release and change requests? |

## 16. Approval and change control

This document is a draft consolidated from discussion. Once reviewed, each requirement should be baselined, assigned an owner, linked to solution design and test cases, and managed through a change log. Proposed release phases and unquantified service levels are recommendations pending approval.

| Role | Name | Approval / date |
| --- | --- | --- |
| Business owner | TBD |  |
| Product owner | TBD |  |
| Technical lead | TBD |  |
| Security reviewer | TBD |  |

## 17. Theme skins and administrator-managed layout templates (v1.2)

This section extends, and does not replace, requirements in Sections 6.5 and 6.6. The CMS shall separate visual styling (skins), page structure (templates), and page/widget configuration. Authorized administrators shall manage multiple skins and layouts without rebuilding or redeploying the application for supported stylesheet and declarative template changes.

### 17.1 Functional requirements

| ID | Requirement | Business specification | Priority |
| --- | --- | --- | --- |
| ADM-21 | Skin catalogue | Manage multiple named, versioned skins; designate a default active skin and maintain inactive/draft skins. | Must |
| ADM-22 | Stylesheet-only skin switching | Change the site's look and feel by selecting a different stylesheet/theme package, without changing content, routes, widgets, or template structure. | Must |
| ADM-23 | Skin CSS administration | Upload or edit supported CSS stylesheets and associated approved assets (e.g., fonts/images); validate and preview changes before publication. | Must |
| ADM-24 | Design tokens and overrides | Support configurable colors, typography, spacing, borders and other design tokens, with a documented CSS class/variable contract for widgets. | Should |
| ADM-25 | Multiple layout templates | Create, clone, name, version, activate, archive and manage multiple reusable layout templates, including full-width, sidebar, multi-column and dashboard structures. | Must |
| ADM-26 | Template file editing and upload | Provide an admin editor and upload interface for supported layout-template files; validate their schema and references before saving or publishing. | Must |
| ADM-27 | Dynamic template rendering | Render published layout templates dynamically from stored configuration at request time, without frontend redeployment for supported changes. | Must |
| ADM-28 | Template assignments | Assign a layout template globally or to individual pages, boards, menu destinations or defined page types; apply documented precedence rules. | Must |
| ADM-29 | Template regions and widgets | Define named regions/slots within templates and configure widget placement, ordering, sizing and visibility within those regions. | Must |
| ADM-30 | Preview and publish workflow | Allow draft edits, responsive preview (desktop/tablet/mobile), explicit publish, scheduled publication if supported, and rollback to a prior published version. | Must |
| ADM-31 | Access control and audit | Restrict skin/template editing, uploading, publishing and rollback by role permissions; record actor, timestamp, version and change summary. | Must |
| ADM-32 | Safe template format | Use a declarative JSON/structured template format mapped to an allowlisted React component registry; do not execute arbitrary uploaded JavaScript, JSX, HTML scripts or server-side code. | Must |
| ADM-33 | Asset and upload security | Validate file types, sizes, CSS URLs and referenced assets; block unsafe external imports and script execution; apply CSP and secure asset delivery. | Must |
| ADM-34 | Resilience and fallback | Prevent invalid templates/skins from breaking the public site; retain last known-good published versions and provide an emergency admin fallback. | Must |
| ADM-35 | Responsive and accessible rendering | Require templates and skins to preserve responsive behavior, keyboard navigation, focus visibility and accessible contrast; warn on failed checks. | Must |
| ADM-36 | Template import/export | Support export/import of skin and template packages with metadata, dependencies and compatibility/version checks. | Should |

### 17.2 Administration experience and publishing rules

Admin > Appearance > Skins: list, create/clone, upload CSS and assets, edit, preview, publish, roll back, and select default skin.

Admin > Appearance > Layout Templates: list, create/clone, upload/edit template definitions, configure regions, validate, preview, publish, roll back, and archive.

Admin > Appearance > Assignments: set site default, page-type default, and per-page/per-board overrides; more specific assignment wins unless explicitly configured otherwise.

Drafts shall be invisible to ordinary visitors; publishing shall invalidate relevant caches and preserve an auditable immutable published revision.

Existing page content and board data shall remain intact when switching skins or layouts. A template cannot expose content or actions that the viewer lacks permission to access.

### 17.3 Template and skin model

Suggested entities: Skin(id, name, version, cssAssetKey, assetManifest, status, createdBy, publishedAt); LayoutTemplate(id, name, version, schemaVersion, definition, status, createdBy, publishedAt); LayoutAssignment(scopeType, scopeId, templateId, skinId?, priority); LayoutRevision(targetType, targetId, revision, publishedBy, publishedAt). Store CSS/assets in S3 and metadata/structured templates in the application data store. Templates reference registered components and region IDs; raw executable source is outside the supported administrator upload contract.

### 17.4 Additional UAT acceptance scenarios

UAT-21: An authorized admin uploads a valid CSS skin, previews it and publishes it; colors and typography change across the site without redeployment, while content remains unchanged.

UAT-22: An admin creates two different layout templates, assigns them to two boards and confirms distinct widget/region arrangements.

UAT-23: An admin edits/uploads a valid declarative template file and publishes it; affected pages render the new layout without a code deployment.

UAT-24: An invalid or unsafe template/CSS package is rejected with actionable errors; the last published site remains operational.

UAT-25: An admin previews a draft on mobile and desktop, publishes it, then rolls back to the prior published version.

UAT-26: A non-authorized user cannot access template or skin controls or publish through the API; audit logs record authorized changes.

### 17.5 Decisions to confirm

Should the same skin apply globally, or may administrators assign different skins to individual pages/boards?

Which file formats are approved for template import/export (recommended: versioned JSON plus manifest, with CSS/assets in a separate skin package)?

Should publishing be immediate only, or also support scheduled activation and approval by a second administrator?

Should custom HTML markup be supported within a restricted, sanitized content block, or only registered layout components?

## 18. Notifications and PWA push delivery (expanded in v1.3)

This section elaborates the previously documented FR-029, FR-030 and BR-10. Confirmed channels are in-site notifications and opt-in PWA/Web Push. Email notifications are explicitly out of scope. Notifications are private to authenticated recipients and shall not bypass content permissions.

### 18.1 Functional requirements

| ID | Capability | Requirement (Must) |
| --- | --- | --- |
| NOT-01 | Notification center | Display an in-site notification bell, unread badge/count, and reverse-chronological notification list for authenticated users. |
| NOT-02 | Comment trigger | When a comment is added to a member-owned post, notify the post author (excluding self-notifications). |
| NOT-03 | Reply trigger | When a reply is added to a member-owned comment, notify the parent comment author (excluding self-notifications). |
| NOT-04 | Delivery links | Each notification links to the authorized board/post/comment destination; invalid or deleted destinations show a safe fallback. |
| NOT-05 | Read and delete | Recipients can mark notifications read, mark all read, and delete their own notifications; unread counts update consistently. |
| NOT-06 | Push opt-in | Offer an explicit opt-in flow for Web Push; permission requests occur only after user action and supported platform checks. |
| NOT-07 | Device subscriptions | Register and maintain multiple push subscriptions per account, permit per-device revocation, and remove expired/invalid endpoints. |
| NOT-08 | Cross-device behavior | In-site notifications are account-based and available across signed-in devices; push delivery is subscription/device-specific. |
| NOT-09 | PWA support | Use a web app manifest, service worker, and standards-based Web Push; document iOS installed-home-screen and platform/version constraints. |
| NOT-10 | Push interaction | Tapping a push notification opens/focuses the relevant authorized CMS destination; handle signed-out and revoked-access states safely. |
| NOT-11 | Privacy and authorization | Backend verifies recipients and relevant content permissions; notification previews/push payloads must not expose restricted content. |
| NOT-12 | Delivery reliability | Persist the in-site event before push attempts; support retry/backoff, duplicate prevention and failure monitoring for push delivery. |
| NOT-13 | Preferences | Allow users to enable/disable push delivery and independently manage subscriptions; browser permission denial shall not block in-site notifications. |
| NOT-14 | Administration | Provide authorized administrators with delivery health metrics and safe configuration of event types; never grant access to private user notification contents by default. |
| NOT-15 | No email | Do not generate or send notification emails for any event in the scope of this BRD. |
| NOT-16 | Guest boundaries | Guest posters/commenters do not receive account-based notifications or push unless a future authenticated recipient model is approved. |

### 18.2 Event and recipient rules

New comment on a post → notify its authenticated author; do not notify the author of their own comment.

Reply to a comment → notify the authenticated author of the parent comment; avoid duplicate alerts if the same person also owns the post.

Create notification only for events permitted by board visibility and recipient access rules; do not disclose draft, deleted, private or subsequently restricted content in push previews.

Notification record creation is authoritative; push is a best-effort secondary channel and does not replace the in-site center.

### 18.3 Suggested data and technical controls

Notification(id, recipientUserId, eventType, actorUserId, boardId, postId, commentId, createdAt, readAt?, deletedAt?, deduplicationKey) and PushSubscription(id, userId, endpoint, encryptedKeys, deviceLabel?, createdAt, lastSeenAt, revokedAt?). Store per-user notification records in the backend data store, restrict access by recipient, and send push through a backend worker/Lambda using Web Push VAPID credentials stored in managed secrets, never committed to the public repository. Service worker handles notificationclick navigation.

### 18.4 Additional UAT acceptance scenarios

UAT-N01: A comment on a member post creates exactly one in-site notification, increases unread count and links to the correct post.

UAT-N02: A reply to a comment notifies the parent commenter but not the acting user; duplicate alerts are suppressed.

UAT-N03: A user marks one/all notifications read and deletes a notification; another user cannot view or modify them.

UAT-N04: An opted-in supported PWA receives push; tapping it navigates to the relevant page.

UAT-N05: A user denies or revokes push permission; in-site notifications continue working, and invalid subscriptions are cleaned up.

UAT-N06: A recipient loses board access before opening a notification; neither push preview nor destination reveals restricted content.

UAT-N07: No email notification is sent for any supported trigger.

UAT-N08: On supported iOS, push enrollment follows installed-home-screen requirements; unsupported contexts show clear guidance rather than a broken control.

### 18.5 Open implementation decisions

Retention and automatic deletion policy for read/unread notifications.

Whether to allow user-configurable per-event preferences beyond a global push toggle.

Whether to add future events such as mentions, moderation decisions or announcements (not part of confirmed initial triggers).

Push delivery rate limits and quiet hours (not yet agreed).
