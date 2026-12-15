# V9 — Release 1 — Development Readiness and Implementation Plan

**C9 Nexa Pvt. Ltd. | 14 December 2026 | Confidential | Document revision v3.2**

Revision v3.2 adds persona module navigation and delivery mapping; underlying SRS v3.1 decisions and requirement IDs remain unchanged. Derived from V9 VMS SRS v3.1; source requirement IDs retained. Confirmed scope is not implementation evidence. Pending policy defaults require approval.

## 1. Start here: mandatory read-only audit
Do not choose rebuild or upgrade before approval (D17). Obtain repository access, branch/commit, environment examples, dependency lockfiles, API docs, schema/index inventory, anonymized data statistics, test results and deployment configuration. Do not access production PII or modify source during audit. Run existing tests only in isolated environment; record commands, exit codes and failures. Map every requirement ID to file/function/API/test and classify implemented/partial/missing/conflicting/refactor. Compare upgrade vs greenfield on reuse, migration, security, regression, effort and operational risk. Deliver gap matrix, architecture decision record, migration/rollback plan and sign-off. Missing repository is a blocker, not evidence of missing features.

## 2. Implementation sequence and sprint-ready work packages
Each package requires approved relevant policy, API contract, backend and frontend implementation, migration/index review, tests, QA evidence and demo. No calendar estimate until audit.
| Package | Backend / data | Frontend | Exit gate |
|---|---|---|---|
| P0 Audit | inventory and threat model | route/component inventory | approved approach and policy owners |
| P1 Foundation | tenant repositories, auth, permissions, audit, outbox | shells, login, MFA, errors | AT-01–03 |
| P2 Setup | company/branch/gate/user lifecycle | provider/admin setup and QR | scoped setup and deactivation |
| P3 Identity | OTP, visitor unique index, notice/consent | mobile-first notice, OTP, details | AT-05,23,24 |
| P4 Invite | preapproval, tokens, group, delivery | host add/detail, public registration | AT-04,07 |
| P5 Walk-in | approval CAS, escalation, timeout | waiting, host decision, guard pending | AT-06,20 |
| P6 Induction | immutable versions, progress, scoring | admin editor, video/quiz/ack | AT-08,09 |
| P7 Gate | pass, attendance, OTP, assets, correction | scan/search, print, checkout/re-entry | AT-10–13,18,30,34 |
| P8 Visit changes | revision, reschedule, block, meeting done | request/decision, history, alerts | AT-14–19,25,26,31 |
| P9 Delivery | dual WhatsApp modes, outbox recovery, reminders | settings, delivery log, retry | AT-21,22,32,33 |
| P10 Release | reports, privacy jobs, operational hardening | dashboards, exports, rights queue | AT-23–28,35; UAT |

Introduce privacy before collecting data and delivery adapters before OTP/invites; P9 is hardening, not first integration. R2 billing excluded.

## 3. Proposed repository layout and engineering rules
After audit approve layout; example `apps/web` (Next.js), `apps/api` (Express), `apps/worker` (BullMQ), `packages/contracts` (shared schemas/types), `deploy`, `docs`, `tests`. Within API use modules with routes/controllers, validation, services, scoped repositories and tests. Avoid duplicating business rules in Next.js. Pin supported Node and package versions, use lockfile, lint/typecheck/build in CI. Configure local Mongo replica set, Redis, private storage emulator and test notification adapters; do not use production credentials. Document exact commands after repo decision; no invented scripts assumed available.

## 4. Technical implementation reference
## 5. Architecture and technology

ARCH-01: Next.js + TypeScript frontend; Node.js + Express + TypeScript REST API; MongoDB + Mongoose; Redis + BullMQ persistent workers. Proposed supporting choices: Tailwind CSS, Zod, private S3-compatible object storage, SMTP/Nodemailer, Meta WhatsApp Cloud API, SMS provider (e.g. MSG91), Docker, Nginx, OpenAPI, Vitest/Supertest, Testing Library, Playwright and axe. Select supported runtime/library versions and pin lockfiles at implementation. Use a modular monolith initially, separate worker process, no mandatory microservices. MongoDB replica set required for multi-document transactions. Redis is not authoritative business storage.

```mermaid
flowchart LR
  B[Visitor and staff browsers] --> N[Next.js web]
  N --> A[Express REST API]
  A --> M[(MongoDB replica set)]
  A --> S[Private object storage]
  M --> O[Durable outbox dispatcher]
  O --> Q[Redis / BullMQ]
  Q --> W[Worker]
  W --> C[WhatsApp / Email / SMS]
  C --> A
```

ARCH-02: Separate modules auth, tenancy, setup, visitors, visits, induction, passes, gate, assets, blocks, privacy, notifications, reports, audit, provider. API owns authorization and business state; Next.js must not bypass it. Tenant-specific responses must not be publicly cached; no PII in build output or browser telemetry. Use request IDs and structured redacted logs. Development/staging/production isolated; secrets injected, never committed. Public HTTPS links must use trusted configured origins.

## 6. Organization, roles and permissions

ORG-01: Provider > Company > Branch > Gate/Department/User/Visit. Company has shared induction, notice, branding and policy; branch has timezone, operating hours, gates and local staff. Department is organizational metadata, not approval authority. Gate QR is opaque random token, revocable/rotatable; inactive gate rejects new registrations. Historical records retain references to inactive entities. UTC storage, IANA branch timezone for display, visit windows and scheduling; validate ambiguous/nonexistent local times. Company admin has no required branch; provider has no customer company scope.

| Action | Provider | Company Admin | Branch Admin | Host | Security |
|---|---|---|---|---|---|
| Create/suspend company | Yes | No | No | No | No |
| Company profile, branches, induction, privacy | No | Company | Read applicable policy | No | No |
| Gates, departments, staff | No | Company | Own branch | No | No |
| Invite | No | No | Optional own branch | Own | No |
| Walk-in approve/reject | No | No | Fallback own branch | Assigned/authorized alternate | No |
| Reschedule/cancel/reassign | No | No | Own branch | Own (reassign to authorized alternate) | No |
| Meeting Done | No | No | No | Own / authorized alternate | No |
| Block | No | Company | Branch; company-wide pending approval | Own branch | No |
| Unblock | No | Company | Own branch only | No | No |
| Check-in/out, assets, print | No | No | Correction only | No | Assigned gate |
| Reports/export | Platform metrics | All branches | Own branch | Own visits | Today/inside assigned gate |
| Audit | Platform | Company | Branch | No | No |
| Privacy request resolution | No by default | Company | Only delegated if approved | No | No |

AUTH-01: fixed permission codes (visit.create/approve/reschedule, gate.checkin/checkout, asset.manage, visitor.block, report.export etc.). Derive company/branch/gate/role from verified session and current assignment, never browser scope. Repository enforces companyId on every query including aggregation, joins, exports, background jobs, files and nested IDs. Host own visits or explicit alternate assignment; guard assigned gate(s) only. Cross-company IDs return non-disclosing error. Provider separate identity/token audience; support access off by default, proposed company approval, ticket, time limit, least privilege, reason, MFA and audit. No impersonation by default.

AUTH-02: Staff invitation by email, single-use expiring set-password link, no plaintext password. Login, refresh rotation, logout/revoke, forgot/reset, MFA setup/recovery, disable user, resend invite. Proposed defaults from S2: access 15 min, refresh 7 days HTTP-only Secure SameSite cookie, password setup/reset 24h, five failed attempts lock 15 min, MFA mandatory for provider and privileged admins. Use Argon2id or bcrypt, strong password policy, rate limits and generic login/reset responses. Revoke sessions on disable, role change or password reset. Prevent last active admin removal/self-demotion; alternate host must be active and same branch, no circular escalation. Gate reassignment takes effect immediately.

## 7. Provider and company onboarding

SET-01: Provider creates company with unique code/slug, name, primary admin name/email, status and contact; create company and admin invitation atomically, retry delivery independently. Provider dashboard shows company counts, status, system health, job failures and platform audit without visitor PII. Company admin sets password and completes setup checklist: branding/contact, grievance officer and notice, branch/timezone, gates and QR, departments, hosts/alternates, guards/gate assignments, induction content and publication, communication credentials/templates, retention, asset policy and operating windows. Test delivery and gate print before go-live. Setup incomplete shows actionable errors; no public registration until required policy and branch/gate configuration active (R1-P).

SET-02: Branch admin manages branch gates/departments/hosts/guards, asset restrictions, reports, visit corrections and blocks. Validate unique codes within parent scope, active references, contact channels. Deactivation prevents new assignments, flags upcoming visits for reassignment/cancellation, preserves history. Company suspension stops new invitations and registrations; R1-P retain restricted safety checkout/inside access and privacy rights until site empty; do not strand visitors. Reactivation restores permitted access, not revoked passes automatically.

## 8. Visitor identity and registration

VIS-01: One visitor profile per company + normalized E.164 mobile, unique compound index. Staff lookup scoped, minimal fields name/company/email/last visit, audited and rate-limited. Public lookup never discloses whether number exists or returns saved data before OTP. Invite link alone does not prove phone ownership (R1-P security correction). OTP challenge bound to company, mobile, purpose and session; hash code, expiry 5 min, max 5 attempts/3 sends proposed, cooldown and IP/mobile throttling. WhatsApp authentication template first if permitted, SMS fallback subject to DLT/provider setup. Generic errors. No saved data if verification fails. New mobile is new identity; duplicate merge R2. Concurrent submissions use unique index/upsert; do not overwrite verified identity silently.

VIS-02: Show privacy notice before visitor enters mobile or submits personal data; invitation page provides notice before exposing profile. Host collection of invitee data requires customer-defined lawful basis and notice process (legal review). Visitor confirms 18+; minor handling pending approval; no separate minor registration in R1. Fields: name and mobile required, visitor company optional, email optional unless needed for chosen channel, purpose required per visit, photo off/optional/required, ID type optional by default, ID last four only if approved policy. Never collect full Aadhaar or Aadhaar image; other ID types store type only unless documented approved need. Emergency contact and vehicle number optional proposed additions from S2, not mandatory; emergency contact must differ from own number when supplied. Validate length, email, phone, file size/type, required fields and consent server-side. Visitor may correct contact fields before entry, phone change requires new verification and token/pass reissue; host/purpose/time changes require authorized staff. Historical visit snapshot not silently rewritten.

## 9. End-to-end visit workflows

### 6.1 WF-01 — Host invites visitor (pre-visit)

1. Host signs in, opens Add Visitor, selects own branch and active gate; enters mobile, name, optional email/company, purpose, start/end date and time, optional notes and group members. Existing visitor lookup prefills permitted fields. Each group member has individual visit, token, consent, induction and pass; groupRef links them.
2. API validates active host/branch/gate, block scope, date not past, start < end, configured booking horizon (proposed 90 days), branch hours and usable communication channel. Duplicate submission idempotency; warn on overlapping visits for same visitor rather than silently duplicating.
3. Create INVITED with preapproval recorded (host ID/time); no second approval. Create hashed expiring registration token and outbox event in same transaction. Host sees delivery status, resend and copy-link actions. WhatsApp if permitted/configured, email fallback; no channel means explicit manual copy/assisted route, not false success.
4. Visitor opens secure browser link, sees notice, verifies mobile before profile prefill, confirms/corrects details, gives consent, photo/ID per policy, submits. Status APPROVED; induction state independent. Expired/revoked links show neutral recovery and request-new-link action; resend rotates old registration token when necessary.
5. Complete induction or reuse valid evidence. Pass issued ACTIVE with validity window; ACTIVE does not mean entry allowed outside window. Visitor receives QR/pass link; host receives registered/ready notification. Host calendar updated; optional ICS proposed.
6. Send host AND visitor reminders at configured lead (15/30/60 min, default 30), including current date/time/branch and secure link; visitor reminder is explicit user enhancement. If registration incomplete, send registration reminder instead of ready-pass claim. Rescheduling uses WF-06. At arrival follow WF-04, then meeting completion and WF-05.

### 6.2 WF-02 — Walk-in

1. Scan permanent gate QR; validate gate/company/branch active; show branding and notice. Enter mobile, OTP verify, returning prefill or new details. Select host using minimum 3 characters, scoped active branch list name/department only, rate-limited. Capture purpose, consent, photo/ID as configured.
2. Block check and submit PENDING_APPROVAL. Send host in-app and permitted WhatsApp/email secure action link; guard sees pending and wait duration. Visitor waiting screen uses bounded polling/backoff or SSE; stop on terminal decision, expiry, unmount or unrecoverable error.
3. Host approves/rejects with reason for rejection. Atomic single decision; approval links single-use, expire at earlier of configured 24h or request deadline, confirmation page GET does not mutate; POST consumes token. Security and visitor notified. Approval moves APPROVED, induction pending/valid. Rejection revokes tokens/pass and gives neutral visitor message.
4. At 5 min remind host; at 15 min configurable escalate to alternate and Branch Admin; guard can call but cannot approve on host's behalf. R1-P define final wait timeout (proposed 60 min), expire pending request, notify parties; visitor can cancel before entry. No duplicate escalation after decision.
5. Visitor completes induction and pass, guard verifies and admits. No smartphone: WF-03.

### 6.3 WF-03 — Guard-assisted / lost phone / network failure

Guard opens assisted registration scoped to gate, shows notice and visitor personally accepts; guard must not consent on visitor's behalf. Same block, host approval, induction and entry checks apply. OTP can use visitor's basic phone; no-phone exception requires approved policy, Branch Admin authorization, physical ID verification, recorded reason and separate identity key (R1-P; never invent a phone or bypass consent). Lost phone/pass: guard searches scoped mobile/pass/name, verifies identity, reprints after check-in. No offline mode: use approved manual register during outage, then authorized backfill with actual event time, recorded time, evidence, reason and audit; do not fabricate induction/consent or approval. Backfill must reconcile duplicates and current occupancy. Guard cannot silently bypass blocked entry.

### 6.4 WF-04 — Safety and physical check-in

IND-01: Company Admin drafts version with video, rules/PPE/emergency instructions, questions, pass score, attempt limit, validity days (default 180; 0 every visit), mandatory-for-all flag. Publish immutable version; validate playable media and questions; historical attempts unchanged. Proposed defaults from S2: 60% pass, five attempts, 80% server-observed video progress; confirm policy. Progress events bound to session, monotonic and bounded by elapsed playback; not proof of attention. Quiz locked until video threshold; answer keys server-only; backend scores, randomizes if desired, records attempt. Failure shows retry/replay as configured; exhausted attempts locked, authorized reset with reason, never auto-pass. Acknowledgement mandatory, version/time recorded. Existing passed induction reusable across company branches if not expired/revoked and no mandatory new version; recheck at gate each day. If version changed without mandatory flag, valid previous evidence remains valid. Video failure retry/help, no silent completion. NOT_REQUIRED only when approved policy explicitly exempts; acknowledgement of applicable rules still required.

GATE-01: Guard scans opaque QR or searches scoped visit. Show photo if allowed, name/company, host, purpose, window, asset list and READY or specific reason. Check server-side: active company/branch/gate, correct assigned gate, APPROVED, registered identity/consent, not blocked, valid induction/acknowledgement, ACTIVE pass, current allowed arrival window, no existing open attendance. Visual photo/ID check according to branch policy; no Aadhaar verification. GATE-OTP-01 (confirmed R1): Company Admin configures gate OTP independently of public registration OTP. Proposed modes: OFF, ALWAYS, RISK_BASED (default risk-based for lost pass/no photo, subject to policy sign-off). API evaluates current company policy on every entry/re-entry; when required, challenge is bound to visit, gate and entry attempt, expires, is single-use and rate-limited. Failed or unavailable OTP blocks entry until verified or an explicitly approved exception is recorded; no automatic bypass. Policy changes are audited. Public returning-profile OTP remains mandatory regardless of gate setting. Guard confirms assets and ID check; atomic transaction with visit version, attendance uniqueness and audit/outbox. Two guards racing: one succeeds, other gets ALREADY_CHECKED_IN. Print only after successful entry; browser thermal 80mm/A6 badge with company, branch, badge no, visitor name/company, host, validity, opaque QR, asset count; never mobile/ID. Print/reprint log; print failure does not undo entry. Host arrival alert. MEET-01 (confirmed R1): Meeting Done records doneAt/by, host or authorized alternate only after entry, idempotent, never changes physical status. Show action on host visit detail while checked in; guard sees completion indicator, but checkout does not depend on it. Repeated action returns existing result; audit actor/time and notify guard in-app (proposed). For multi-day visits, completion is visit-level by default; daily meeting completion is not implied.

### 6.5 WF-05 — Assets, exit, re-entry, multi-day and emergencies

ASSET-01: Types laptop/mobile/tablet/camera/drive/tools/other plus company custom types. Make/model, serial/IMEI optional, positive quantity, remarks, optional private photo; minimize serial collection. Host predeclare optional; guard verifies actual items, adds while inside. Branch policy warn/not allowed; prohibited items block admission unless approved policy exception (R1-P). At exit reconcile each quantity taken out or left on site with remark; partial quantities supported, totals must balance. Override requires authorized guard reason and audit; proposed supervisor approval for prohibited items. Badge returned or missing reason. Guard scans/searches, validates open attendance, reconciles, confirms exit, records actual time/duration and host alert. Duplicate exit idempotent. Visitor may request leaving (R1-P from S2), never self-checkout.

GATE-02 (R1 confirmed capability; session design recommended): Visit has attendance sessions with OPEN/CLOSED, local service date, entry/exit gate and guard, timestamps. Temporary exit closes session with TEMPORARY reason; visit remains APPROVED with valid pass and no open session, only if re-entry allowed and window valid. Re-entry repeats entry checks and opens new session; final exit sets CHECKED_OUT and pass USED. For multi-day visits, one planned daily attendance plus approved re-entry; daily close before final day returns APPROVED, pass valid for next authorized day. No automatic physical exit; overstay/cutoff alert to guard, host and Branch Admin, currently-inside list remains accurate. Branch Admin correction requires reason/evidence, original event immutable, correction event appended. Guard correction limited to own gate and policy. EMERG-01 (confirmed R1): Currently Inside list and browser print only; no digital safe marking, roll-call session/history or automated evacuation workflow. Show open attendance records scoped to authorized branch/gate, timestamp and minimal name/host/badge; contact only for authorized emergency use. Refresh before print and label snapshot time; never mark anyone safe or checked out from printing. V9 does not replace site procedure. Existing general report export remains separate; full digital roll-call is not approved for R2.

### 6.6 WF-06 — Reschedule, extend, reassign, cancel

All actions authorize actor/scope, require reason code HOST_BUSY/HOST_ON_LEAVE/VISITOR_REQUEST/VISITOR_LATE/BRANCH_CLOSED/OTHER (OTHER requires text), record old/new values, actor, time, scheduleRevision. Before check-in only except extension while inside. Validate new date/window/gate/host, blocks, consent and induction validity. Atomic optimistic version update plus outbox; if check-in wins, reschedule fails with conflict. No duplicate visit or usage for normal reschedule. Same visit/pass reference retained if identity and scope unchanged; server updates validity, stale QR resolves current window; reissue if security scope/identity changes. Notify **visitor AND employee** immediately with old/new date/time and updated details; notify guard dashboard; calendar update; cancel obsolete jobs and schedule new reminders for both. Workers re-read revision and recipient before send. Never send old-date reminder after confirmed move except unavoidable already-in-flight delivery, followed by correction.

| Scenario | Actor | Outcome |
|---|---|---|
| Same-day delay | Host | Change window, same pass, notifications/reminders reset |
| Host on leave | Host/Branch Admin | Reschedule or reassign active alternate; notify old/new host, visitor, guard; revoke old approval links |
| Visitor cannot come | Visitor requests; host decides | Preferred date/reason, pending request separate from visit; host accepts/declines/cancels; visitor cannot directly change date |
| Late arrival | Host | Proposed grace = min(windowEnd, windowStart + configured grace) only if policy uses arrival deadline; otherwise full window; beyond deadline extend/reschedule before entry |
| No-show | Worker | NO_SHOW only if never entered and window ended; host may create linked replacement visit, reuse valid induction, old pass remains revoked |
| Cancel | Host/Branch Admin or visitor pending request | CANCELLED, revoke pass/tokens, suppress reminders, notify all; cannot cancel physical occupancy |
| Overstay | Host/Branch Admin | Extend departure window while inside, update alerts, notify all; no change to actual entry time |
| Multi-day | Host | Explicit daily windows; daily induction validation, session model above |
| Branch closure | Branch Admin | Preview affected visits, bulk cancel/move with per-record results; inside visitors remain tracked and alerted |
| Wrong visitor | Host | Cancel old and create new; revoke old pass; never transfer consent/induction to different identity |
| Purpose correction | Host | Before entry update and audit; re-consent if purpose materially changes |

R1-P: Define grace as an arrival deadline distinct from departure window; default proposal arrival allowed throughout scheduled window, optional latest-arrival cutoff start+60 min capped at end. Stakeholder must choose before coding. Visitor request can be withdrawn; duplicate pending requests coalesce; decision and reason visible. Pending approval reschedule invalidates stale decision links and requires new host decision.

### 6.7 WF-07 — Block and unblock

Host branch-only; Branch Admin branch-only by default (company-wide authority pending); Company Admin company-wide. Reason mandatory, optional end date, normalized mobile authoritative; ID last4 alone never unique, use only as secondary signal with identity match and human review. BlockEntry scoped source of truth, not global visitor flag. Check invite, registration, approval, pass issue, reschedule, gate validation and atomic entry. Cancel only affected open pre-entry visits and revoke passes; already inside remain CHECKED_IN, alert guard/Branch Admin for safe managed exit; checkout always allowed. Visitor sees neutral message, internal reason restricted. Unblock by authorized admin, expiry job, no automatic revival of cancelled visits. Audit attempts and actions; grievance link available. New phone can evade matching; no biometric surveillance proposed.

## 10. State model and invariants

| From | To | Trigger / condition |
|---|---|---|
| New | INVITED | Authorized host creates pre-approved invitation |
| New | PENDING_APPROVAL | Walk-in submits verified registration |
| INVITED | APPROVED | Visitor registration completed |
| PENDING_APPROVAL | APPROVED / REJECTED | Authorized decision |
| INVITED / PENDING_APPROVAL / APPROVED | CANCELLED | Authorized cancellation or scoped block, no open attendance |
| INVITED / PENDING_APPROVAL | EXPIRED | Registration/request deadline reached |
| APPROVED | CHECKED_IN | All entry conditions and atomic open attendance |
| APPROVED | NO_SHOW | Final window ended, no attendance ever |
| CHECKED_IN | APPROVED | Temporary/daily exit with future authorized entry (R1) |
| CHECKED_IN | CHECKED_OUT | Final physical exit or evidenced correction |
| APPROVED | CHECKED_OUT | Final closure after prior daily/temporary exit, no open session (R1) |

Terminal: REJECTED, CANCELLED, EXPIRED, NO_SHOW, CHECKED_OUT. No resurrection; replacement visit links predecessor. Rescheduling is an event, not status. For a visit with previous attendance, cancellation of remaining days closes future eligibility without deleting history; final status CHECKED_OUT, not NO_SHOW (R1-P). Induction status NOT_REQUIRED/VALID/PENDING/IN_PROGRESS/PASSED/FAILED/EXPIRED; evidence and validity evaluated independently. Pass NONE/ACTIVE/REVOKED/EXPIRED/USED; pass cannot authorize entry by itself; expiry does not force checkout. Visit version and scheduleRevision are separate counters. One open attendance per visit, optionally enforce one per visitor per branch (confirm). All mutations use expected state/version, transactions for cross-document changes and idempotency keys. Audit event and outbox committed with state. Block/check-in race must serialize via shared visitor admission version/lock or equivalent transaction design, not merely two unrelated reads.

## 11. Notifications, reminders and jobs

| Event | Recipients | Channel / timing |
|---|---|---|
| Invite / resend | Visitor | WhatsApp permitted, email fallback, SMS link if configured |
| Registered / pass ready | Host; visitor | In-app host; secure pass link visitor |
| Walk-in request | Host, guard dashboard | Immediate in-app, permitted WhatsApp/email |
| No response | Host then alternate + Branch Admin | 5 / 15 min configurable escalation |
| Approval/rejection | Visitor, guard, host | Immediate, dashboard sound optional |
| Visit reminder | Host AND visitor | Company-configurable lead times for both recipients; proposed 30 min default, 15/30/60 min presets and optional day-before |
| Reschedule request | Host, visitor acknowledgement | Immediate |
| Reschedule/extend/reassign/cancel | Visitor, host(s), security | Immediate; new details, no internal sensitive reason |
| Check-in/out | Host | In-app plus configured channel |
| Meeting Done | Guard dashboard | In-app indicator (proposed notification); no physical checkout |
| Overstay/missed exit | Guard, host, Branch Admin | At cutoff, daily reconciliation; no auto checkout |
| Block inside | Guard, Branch Admin | Immediate safety alert |
| Privacy request/decision | Visitor, company privacy owner | Secure minimal acknowledgement and result |
| Delivery failure | Authorized admin/host | Visible failure and retry action |

NOT-WA-01 (confirmed R1): Support both COMPANY_OWNED and PROVIDER_MANAGED WhatsApp Business account modes. Company Admin selects an authorized connection; provider provisions managed account access without exposing shared credentials. Each company has explicit sender/account and template mappings; credentials encrypted, access scoped, secrets never returned to UI. Validate connection and template approval before activation. Route inbound webhooks by verified account/phone-number ID and correlate delivery to tenant-owned outbound message; shared sender must not permit cross-tenant lookup. Account switching is audited; queued jobs re-read current configuration, historical delivery references remain intact. No silent switch to another company sender. Managed account pricing and commercial terms belong to R2; operational setup and permitted fallback belong to R1.

NOT-REM-01 (confirmed R1): Company Admin configures reminder lead times for employee and visitor, with proposed presets 15/30/60 minutes and optional day-before; default 30 minutes for both. Validate positive offsets, deduplicate and cap configured reminders (limit to be approved). Use branch timezone and current visit/day window. For multi-day visits schedule each authorized day; same-day re-entry does not create duplicate reminders. Reschedule/reassign/cancel increments revision, suppresses stale jobs and creates current reminders for both parties; immediate change notification is independent of reminder timing. Policy edits apply to future unsent reminders with reconciliation and audit; never resend already delivered events solely due to configuration change.

NOT-01: approved WhatsApp templates mapped by company; no ID data, full personal records or raw credentials in message. Only necessary first name, host, branch, time and opaque HTTPS link. Respect optional WhatsApp consent, channel preferences and legal basis; no marketing. If disabled/unapproved/fails use permitted email/SMS; record skip reason, no usable channel shown as failure. In-app persists regardless of external delivery where authorized. Webhook verify raw-body signature and provider account mapping, dedupe event ID, handle out-of-order statuses without regressing delivered/read; reject spoofed events. Track queued/sent/delivered/read/failed/skipped, attempt count, provider reference, last error redacted. External delivery is at-least-once; do not promise exactly once when provider lacks idempotency. Use provider idempotency where supported and reconcile ambiguous sends.

JOB-01: MongoDB durable outbox + BullMQ dispatcher; Redis persistence and monitoring; deterministic job key visit + scheduleRevision + recipient + event type + due time. On reschedule/cancel remove obsolete delayed jobs best effort and revalidate current state/revision before sending. Retry transient errors with exponential backoff/jitter and bounded attempts; permanent failure dead-letter/manual retry with audit. Jobs: host/visitor reminder, escalation, invitation/pass expiry, no-show, overstay, missed checkout report, notification delivery, webhook processing, block expiry, retention/erasure, outbox reconciliation. Use distributed lock/unique execution keys for periodic jobs; worker restart recovers due work, no stale reminders; if due time already passed, skip or send one immediate reminder only while useful (R1-P). Monitor queue lag, failed jobs, stale heartbeat and delivery health. No PII in Redis job payload beyond opaque IDs; fetch scoped data at execution.

## 12. Privacy, security and compliance

PRIV-01: S1 identifies customer as Data Fiduciary and C9 Nexa as Data Processor; execute DPA and clarify provider's own processing roles. India hosting recommended; counsel confirms residency, lawful basis, notice, retention, children's data, grievance and incident obligations. S1 states main duties commence 13 May 2027; date is source claim, not independently verified legal advice. Build controls now. Notice version immutable; plain language, data items/purposes, retention, withdrawal/rights, grievance contact and complaint route. Show before visitor data collection. Required consent unticked; separate optional photo and WhatsApp purposes. Required photo only if documented policy and lawful basis; optional refusal must not block. Returning visitor confirms details; re-consent on changed notice/purpose or withdrawal. Store consent evidence per registration or reference to still-valid consent plus confirmation event; never rewrite history. Withdrawal appended as event, not overwrite original evidence.

PRIV-02: Manage my data link on pass and communications; secure token plus OTP, view/correct/withdraw/erase/grievance. Privacy queue scoped company, status OPEN/IN_REVIEW/COMPLETED/REJECTED_WITH_REASON, due date, owner, decision, evidence, notifications, audit. Withdrawal stops nonessential processing and future invitations/reminders; if currently inside preserve minimum safety data until safe exit and lawful retention, never falsify attendance. Erasure removes/anonymizes profile, snapshots, files, caches, queued payloads and search indexes, subject to documented lawful hold. Backups expire on approved schedule; restoration reapplies deletion ledger. No automatic deletion of open attendance or active legal hold. Confirm outcome securely. Rights SLA/legal exceptions require counsel.

| Data | Proposed source default | Action |
|---|---|---|
| Visitor profile | 12 months after last visit | Delete/anonymize |
| Photo/ID metadata | 90 days after visit | Delete files and references |
| Visit/induction/gate | 12 months | Remove personal fields, retain permitted aggregates |
| Consent | While data held plus approved proof period | Delete when no longer necessary |
| Security/audit | At least 12 months, counsel review | Archive/delete per policy |
| Notification bodies | 30 days | Delete body, retain minimal delivery status |
| Block records | While justified | Periodic review/expiry |

SEC-01: HTTPS, encryption at rest, secrets encrypted/rotated, private object storage with short-lived signed access and tenant checks, upload MIME/magic-byte validation, size limits (proposed 3MB image, 100MB video, 2MB CSV), malware scan and streaming uploads. No full Aadhaar, ID image, password hash, OTP, quiz answers or provider secrets in responses/logs. Mask phone/ID in lists and exports; explicit report.export permission, audit, expiring downloads, CSV formula injection protection. CSP, Helmet, restricted CORS, CSRF for cookie-auth mutations, secure cookies, request validation, public rate limits, anti-enumeration, optional bot protection. Tokens random high entropy, hashed, purpose-bound, expiring/revocable, no raw token logs; QR opaque. Public link pages no third-party tracking, referrer policy no-referrer, no-store. Append-only tamper-evident audit with restricted write/read, retention and integrity checks; audit actor, scope, target, action, time, reason, redacted before/after, correlation ID. Incident runbook: detect, contain, preserve evidence, identify affected tenants/people, notify responsible company, support legally required reporting, remediate and review. No claim of legal certification.

## 13. Data model (MongoDB collections)

All tenant-owned collections include companyId, timestamps, relevant branchId; ObjectId references validated in same tenant. Provider identities separate. Store visit-time snapshots only where necessary and subject to erasure. Schema validation plus application validation; avoid unbounded embedded arrays for audit/history.

| Collection | Required key fields / purpose |
|---|---|
| Company | code/slug, name, branding, status, settings (gate OTP policy, host/visitor reminder offsets), grievance contact, notice/induction pointers |
| CommunicationConnection / TemplateMapping | companyId, mode, authorized sender/account IDs, encrypted credential reference, template mappings, status, revision |
| Branch | companyId, code, name, address, timezone, hours, status |
| Gate | companyId, branchId, code, name, publicTokenHash, status |
| Department | companyId, branchId, code/name, status |
| User / PlatformUser | email, passwordHash, role, company/branch/gate assignment, alternateHostId, status, MFA metadata; platform separate |
| Session / ActionToken / OTPChallenge | subject, scope, purpose, hash, expiry, attempts, used/revoked time |
| Visitor | normalized mobile, name, email, visitorCompany, photoRef, ID type/last4 permitted, identityVersion |
| Visit | visitorId, hostId, altHostId, branch/gate, purpose, start/end UTC, timezone snapshot, source, groupRef, status, version, scheduleRevision, consent/induction/pass refs, doneAt/by, predecessorId |
| VisitDay | visitId, local date, start/end, arrival deadline, status (multi-day) |
| VisitChange / RescheduleRequest | visitId, old/new values, reason, actor, decision, timestamps, revision |
| InductionVersion | version, mediaRef, rules, questions/answer keys private, score/attempt/validity policy, mandatory flag, publishedAt |
| InductionAttempt / Acknowledgement | visitor/visit/version, progress, score, result, attemptNo, completedAt, acknowledgement |
| Pass | visitId, passNumber, tokenHash, validity, status, print count, badge return |
| Attendance / GateEvent | visitId, day, open/closed, entry/exit times/gates/guards, event type, correction ref/reason |
| Asset / AssetPolicy | visitId, type, make/model, optional serial/photo, quantity, reconciliation quantities/status, remarks, actor; branch restrictions |
| BlockEntry | scope branchId nullable, mobile, optional secondary identity evidence, reason, blockedBy, until, unblockedBy |
| NoticeVersion / ConsentRecord | version, purposes, visitor/visit refs, acceptedAt, channel, confirmation/withdrawal events |
| PrivacyRequest / ErasureLedger | type, status, owner, dueAt, decision, legal hold, completion/deletion references |
| Notification / DeliveryAttempt / WebhookEvent | recipient ref, event, channel, status, provider ID, dedupe key, retry metadata |
| Outbox / JobRun | event key, revision, dueAt, status, attempts, lock/heartbeat |
| AuditLog | immutable scoped actor/action/target/time/reason/redacted changes/integrity metadata |
| FileRef | company/branch, owner reference, storage key, MIME, size, expiry, scan status |

Indexes: unique company code; unique company+branch code and branch+gate code; unique company+mobile (partial index for approved no-phone identities); company+branch+windowStart/status; company+host+windowStart; company+visitor+windowStart; unique company+passNumber; unique token hash; unique partial open attendance per visit; company+branch+mobile+active block lookup; unique job/outbox/webhook idempotency key; audit company+time; privacy company+status+dueAt. TTL only for safe ephemeral tokens/challenges, not for records requiring coordinated file deletion or legal holds. Test indexes with representative data and explain plans.

## 14. REST API contract inventory

Base `/api/v1`; paths below proposed canonical inventory, not claims of implemented endpoints. OpenAPI schemas, authorization, error codes, examples and tests required before frontend integration. JSON envelope `{data, meta}` or `{error:{code,message,requestId,fieldErrors}}`; paginated lists, stable sort, max page size; 400/422 validation, 401 unauthenticated, 403 forbidden, 404 scoped not found, 409 state/version conflict, 410 expired token, 429 throttled, 503 unavailable. Idempotency-Key for create and gate mutations; If-Match/version for changes. Public tokens exchanged for scoped short-lived session where practical.

| Area | Methods and routes |
|---|---|
| Auth | POST /auth/login, /refresh, /logout, /forgot-password, /reset-password, /set-password, /mfa/setup, /mfa/verify; GET /auth/me |
| Provider | GET/POST /platform/companies; GET/PATCH /platform/companies/:id; POST /:id/suspend, /reactivate, /resend-admin; GET /platform/health, /audit; support-access request/revoke proposed |
| Setup | GET/POST /branches, /departments, /gates, /users; GET/PATCH /:id per resource; POST gate rotate/deactivate and user invite/resend/disable; GET /gates/:id/qr; GET/PATCH /company/settings |
| Visitor | GET /visitors, /visitors/:id, /visitors/lookup?mobile=; POST /public/lookup/otp, /verify |
| Staff visits | GET/POST /visits; GET/PATCH /visits/:id; POST /visits/:id/approve, /reject, /reschedule, /extend, /cancel, /reassign-host, /resend, /meeting-done, /replacement; POST /visits/:id/reschedule-requests/:requestId/decision |
| Public | GET/POST /public/invitations/:token; GET /public/gates/:token; POST /public/walkin; GET /public/visits/:token/status; POST /public/visits/:token/reschedule-request, /cancel, /request-new-link; POST /public/actions/:token/confirm |
| Induction | GET /public/visits/:token/induction; POST /video-progress, /assessment, /acknowledgement under same resource; GET/POST /induction/versions; PATCH draft; POST /induction/versions/:id/publish; POST /visits/:id/induction/reset |
| Pass/gate | GET /public/passes/:token; POST /visits/:id/pass/revoke; POST /gate/passes/validate, /gate/check-in, /gate/check-out, /gate/re-entry; GET /gate/currently-inside, /gate/expected; POST /gate/visits/:id/print-log, /correction, /backfill |
| Assets | GET/POST /visits/:id/assets; PATCH /assets/:id; POST /visits/:id/assets/reconcile; GET/PATCH /branches/:id/asset-policy |
| Blocks | GET/POST /blocks; DELETE /blocks/:id (logical unblock, audit retained) |
| Privacy | GET/POST /public/privacy/:token; POST OTP verification; GET /privacy-requests; PATCH /privacy-requests/:id; GET/POST /privacy/notices; POST publish |
| Reports/alerts | GET /reports/visitors, /currently-inside, /summary, /assets, /induction, /audit; POST /reports/export; GET /notifications; PATCH /notifications/:id/read; POST authorized delivery retry |
| Integrations | GET/POST /webhooks/whatsapp; POST configured SMS/email delivery webhook; GET /health/live, /health/ready |

Example reschedule request: `{windowStart,windowEnd,reasonCode,reasonText,expectedVersion}`; response includes visitId, status, new scheduleRevision and updated window, not raw token. Check-in request `{visitId,gateId,expectedVersion,idChecked,assetConfirmation}`; server validates gate against session and current rules. Never trust client score, consent on behalf of another, timestamps for live gate events or tenant IDs. Backfill actual timestamps separately authorized.

## 15. Screen inventory and UX

| Audience | Required screens |
|---|---|
| Provider | Login/MFA, overview, companies list/create/detail/suspend, health, platform audit, approved support access |
| Company Admin | Setup checklist, dashboard, branches, users, induction draft/publish/history, notice/consent settings, channels/templates, retention, privacy queue, company reports, blocks, audit |
| Branch Admin | Dashboard, gates/QR print, departments, hosts/alternates, guards, visits/reassign/bulk closure, asset policies, blocks, inside/corrections, branch reports |
| Host | Dashboard/calendar, Add Visitor/group rows, My Visitors filters/detail, delivery status/resend, walk-in approvals, reschedule requests, extend/cancel/reassign, meeting done, notifications, profile/security |
| Guard | Expected/pending/ready/inside/left tabs, scan/search, assisted registration, validation reasons, asset entry/reconcile, check-in/print/reprint, checkout/re-entry, emergency list, correction request |
| Visitor | Gate/invite landing, notice, OTP, details, consent, photo/ID, host selection, waiting, induction/video/quiz/acknowledge, pass, reschedule request, expired/rejected/blocked/help, Manage my data |

Mobile-first public screens, large gate touch targets, keyboard navigation, screen reader labels, accessible errors, loading/empty/retry states, no double submit, camera permission fallback to manual search, print stylesheet. Display branch timezone explicitly, distinguish pending approval vs induction pending vs ready. Destructive actions confirm reason. Do not expose internal block reasons to visitor. Proposed WCAG 2.2 AA target; test real devices, low bandwidth and printer sizes.


**Persona module catalogue — v3.2 (navigation elaboration).** IDs below are new navigation/work-package references, not replacements for existing SRS IDs. Routes are proposed frontend paths, not existing endpoints; public routes must preserve opaque invitation/gate/pass tokens and verified session context. Existing permission matrix, policy approvals and API inventory remain authoritative. A menu never grants a permission. Profile may be an avatar menu; actions such as Meeting Done, reschedule, block, print and checkout belong in detail screens rather than independent sidebar items.

### Provider

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| PV-01 | Dashboard — `/platform` | Company counts, active/suspended, job and delivery health | Platform only; no visitor PII | P2/P10 | /platform/companies; /platform/health  |
| PV-02 | Customers — `/platform/customers` | List, create, detail, edit, suspend/reactivate, resend admin invite | Platform only; no visitor PII | P2 | /platform/companies  |
| PV-03 | Platform Users — `/platform/users` | Authorized staff, invitations, disable, MFA; detailed admin permissions pending | Platform only; no visitor PII | P1 | Platform auth/user contract to define  |
| PV-04 | Monitoring — `/platform/monitoring` | Health, notification failures, authorized retry; redact payloads | Platform only; no visitor PII | P9/P10 | /platform/health; delivery retry  |
| PV-05 | Support Access — `/platform/support-access` | Request, approve/revoke time-limited scoped access; policy approval required | Platform only; no visitor PII | P1/P10 | Support-access contract pending  |
| PV-06 | Audit — `/platform/audit` | Platform activity, filters, authorized export | Platform only; no visitor PII | P1/P10 | /platform/audit  |
| PV-07 | Settings / Profile — `/platform/settings` | Platform configuration, managed integrations, password and MFA | Platform only; no visitor PII | P1/P9 | /auth; platform settings contract pending  |

### Company Admin

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| CA-01 | Dashboard — `/admin` | Today, expected, inside, pending, no-show, overstay, branch comparison | Own company, all branches; no gate mutations | P10 | /reports/summary; /reports/currently-inside  |
| CA-02 | Organization — `/admin/organization` | Setup checklist; branches, departments, users, hosts, guards, gates; deactivate and preserve history | Own company, all branches; no gate mutations | P2 | /branches; /departments; /users; /gates  |
| CA-03 | Visitor Management — `/admin/visitors` | Visitor master/history, visits read/monitor, company blocks/unblock | Own company, all branches; no gate mutations | P3/P8 | /visitors; /visits; /blocks  |
| CA-04 | Safety Induction — `/admin/induction` | Draft video/rules/quiz, publish immutable version, history | Own company, all branches; no gate mutations | P6 | /induction/versions  |
| CA-05 | Reports — `/admin/reports` | Company reports, attendance, assets, induction, authorized export/print | Own company, all branches; no gate mutations | P10 | /reports/*  |
| CA-06 | Privacy — `/admin/privacy` | Notice versions, rights requests, correction/erasure workflow, retention | Own company, all branches; no gate mutations | P3/P10 | /privacy-requests; /privacy/notices  |
| CA-07 | Audit — `/admin/audit` | Company audit filters and authorized export | Own company, all branches; no gate mutations | P1/P10 | /reports/audit  |
| CA-08 | Settings — `/admin/settings` | Branding, visitor policies, gate OTP, visit windows, asset policy, channels, both WhatsApp modes, host/visitor reminder timing, retention | Own company, all branches; no gate mutations | P2/P9 | /company/settings; /branches/:id/asset-policy  |
| CA-09 | Profile — `/admin/profile` | Password, MFA and session security | Own company, all branches; no gate mutations | P1 | /auth/*  |

### Branch Admin

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| BA-01 | Dashboard — `/branch` | Branch expected, pending, inside, overstay and asset alerts | Assigned branch only | P10 | /reports/summary  |
| BA-02 | Organization — `/branch/organization` | Departments, hosts/alternates, guards and gate assignments | Assigned branch only | P2 | /departments; /users  |
| BA-03 | Gates & QR — `/branch/gates` | Create/edit/deactivate, rotate QR, print | Assigned branch only | P2 | /gates  |
| BA-04 | Visitor Management — `/branch/visits` | Branch visitors/history, fallback approval, reschedule/cancel/reassign, blocks/unblock, bulk closure per policy | Assigned branch only | P3/P5/P8 | /visitors; /visits; /blocks  |
| BA-05 | Currently Inside — `/branch/inside` | Live occupancy, emergency print, authorized correction; never automatic checkout | Assigned branch only | P7 | /gate/currently-inside; correction  |
| BA-06 | Assets — `/branch/assets` | Branch asset policy, records and reconciliation exceptions | Assigned branch only | P7 | /branches/:id/asset-policy; /visits/:id/assets  |
| BA-07 | Reports & Audit — `/branch/reports` | Branch reports, exports, audit filters | Assigned branch only | P10 | /reports/*  |
| BA-08 | Settings / Profile — `/branch/settings` | Branch timezone, hours, applicable company policy, account security | Assigned branch only | P1/P2 | /branches; /auth/*  |

### Employee / Host

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| HO-01 | Dashboard — `/employee` | Today/upcoming, approvals, arrivals and meeting status | Own visits or explicitly authorized alternate | P4/P10 | /visits; /reports/summary  |
| HO-02 | Invite Visitor — `/employee/invite` | Single/group invite, visitor name/mobile/email/purpose/window, send and track delivery | Own visits or explicitly authorized alternate | P4 | POST /visits  |
| HO-03 | My Visits — `/employee/visits` | List/detail/history, resend, reschedule, extend, cancel, reassign, Meeting Done after entry, branch block within policy | Own visits or explicitly authorized alternate | P4/P8 | /visits/:id/*; /blocks  |
| HO-04 | Approvals — `/employee/approvals` | Walk-in approve/reject, reschedule request accept/dismiss | Own visits or explicitly authorized alternate | P5/P8 | /visits/:id/approve; /reject; reschedule decision  |
| HO-05 | Calendar — `/employee/calendar` | Own visit schedule and timezone; no external calendar integration in R1 | Own visits or explicitly authorized alternate | P4/P8 | GET /visits  |
| HO-06 | Notifications — `/employee/notifications` | Registration, arrival/departure, requests, reminders and read status | Own visits or explicitly authorized alternate | P9 | /notifications  |
| HO-07 | Profile — `/employee/profile` | Account and MFA | Own visits or explicitly authorized alternate | P1 | /auth/*  |

### Security Guard

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| SG-01 | Dashboard — `/gate` | Scan/search shortcuts, expected, pending, inside, alerts | Assigned gate(s); minimum necessary visitor data | P7/P10 | /gate/expected; /gate/currently-inside  |
| SG-02 | Gate Operations — `/gate/operations` | Scan/search, pass validation, configured OTP, identity/induction/block checks, asset verification, badge print, entry/re-entry, temporary/daily/final exit | Assigned gate(s); minimum necessary visitor data | P7 | /gate/passes/validate; /gate/check-in; /gate/check-out; /gate/re-entry  |
| SG-03 | Expected & Pending — `/gate/expected` | Expected/ready/pending lists, approval status; no guard approval | Assigned gate(s); minimum necessary visitor data | P5/P7 | /gate/expected; scoped /visits  |
| SG-04 | Assisted Registration — `/gate/assisted` | Assist details and registration; visitor personally consents; no OTP bypass | Assigned gate(s); minimum necessary visitor data | P3/P5 | Public registration contracts; assisted contract to define  |
| SG-05 | Currently Inside — `/gate/inside` | Live attendance, emergency print, overstay, request correction | Assigned gate(s); minimum necessary visitor data | P7 | /gate/currently-inside; correction  |
| SG-06 | History — `/gate/history` | Authorized today/gate history and print records | Assigned gate(s); minimum necessary visitor data | P7/P10 | /reports/visitors; print-log  |
| SG-07 | Notifications / Profile — `/gate/profile` | Operational alerts, password and account security | Assigned gate(s); minimum necessary visitor data | P1/P9 | /notifications; /auth/*  |

### Visitor

| Module ID | Navigation / proposed route | Screens and actions | Data scope | Package | API family (base `/api/v1`) |
|---|---|---|---|---|---|
| VI-01 | Registration — `/visitor/register` | Invite/gate landing, notice, OTP, new/returning details, consent, photo/ID per policy, host/purpose | Token/OTP scoped to own visit; no staff account | P3/P4/P5 | /public/invitations; /public/gates; /public/lookup; /public/walkin  |
| VI-02 | Approval & Induction — `/visitor/induction` | Waiting, approval outcome, video, quiz, acknowledgement, retry/locked state | Token/OTP scoped to own visit; no staff account | P5/P6 | /public/visits/:token/status; /induction  |
| VI-03 | Gate Pass — `/visitor/pass` | QR, current window, status, expired/revoked help | Token/OTP scoped to own visit; no staff account | P7 | /public/passes/:token  |
| VI-04 | Manage Visit — `/visitor/manage` | Request reschedule, eligible cancellation, replacement link; no approval authority | Token/OTP scoped to own visit; no staff account | P8 | /public/visits/:token/*  |
| VI-05 | Manage My Data — `/visitor/privacy` | Verified privacy requests and help/grievance contact | Token/OTP scoped to own visit; no staff account | P3/P10 | /public/privacy/:token  |

### Shared navigation and authorization rules

- Staff: login, invitation/password setup, forgot/reset, MFA, forbidden, session expiry and profile. Visitor: no staff login, no sidebar; mobile wizard, token expiry/recovery, neutral rejected/blocked message.
- Every list has scoped filters, stable pagination, loading/empty/error/retry states and accessible labels. Every mutation has server validation, permission, status/version checks, confirmation where destructive, and audit where required.
- Provider support access is disabled by default; Company Admin monitors visits but does not gain host or guard actions. Branch Admin corrections are not live gate actions. Host cannot unblock. Guard cannot approve or consent for visitor. Visitor cannot approve own reschedule.
- R1 has no subscriptions, payment, billing, quota enforcement or full digital roll call. Emergency functionality is Currently Inside and print only.
- Dashboard counts must distinguish visits, distinct visitors and attendance sessions; occupancy comes from open attendance, not scheduled visits. All date filters use branch timezone.

### Persona implementation checklist (every module ID)

1. P0: map module ID to existing route/component/API/model/test and classify implemented, partial, missing, conflicting or refactor; record evidence and policy blockers.
2. Design: define list/detail/form/empty/error/forbidden screens and responsive behavior; approve route and permission codes.
3. Backend: OpenAPI request/response/error examples, scoped repository, service validation, atomic mutations and audit/outbox as applicable. API families above are inventory pointers; undefined endpoints require contract approval, not invented implementation.
4. Frontend: role layout, permission-filtered navigation, server-enforced access, typed API client, loading/error/retry and state-aware actions. Do not duplicate state machine in UI.
5. QA: positive allowed action, forbidden role, cross-tenant/branch/gate/host ID, expired token, invalid state, concurrency/double submit, accessibility and mobile/print where applicable. Link existing AT IDs from the package table.
6. Done: code review, tests, migration/index review, QA evidence, demo and approved policy. Record module ID, requirement IDs, PR, API contract, test IDs and sign-off.

### Release 2 exclusion guard

Do not create billing/payment/subscription routes, menus, jobs or enforcement in R1. R2 persona catalogue is maintained in the companion R2 SRS. Preserve stable company IDs and additive migration compatibility.

## 16. Reports, audit and operational requirements

REPORT-01: scoped date/status/branch/host/gate filters, visitor log, daily in/out, currently inside, summary, failed induction, asset reconciliation, no-show/overstay, block attempts, delivery failures and privacy SLA. Define counts: visits vs distinct visitors vs attendance sessions; duration sum actual closed sessions; open duration shown separately; never count cancellation as checkout. UTC query boundaries derived from branch timezone. Host own history only, guard today/inside assigned gate, Branch Admin branch, Company Admin all branches, Provider aggregate health only. CSV/print permission and audit; large exports asynchronous and expiring. Legacy reports weekly, department, source, busy hours, returning, host/guard performance R2 or approve R1 expansion. Audit includes login, permissions, setup, approval, consent, block, print/revoke, entry/exit, asset override, correction, reschedule, export, privacy, support access and job failures.

NFR-01 (proposed targets, validate with load forecast): p95 ordinary API <= 500ms at agreed representative load excluding external delivery/media; gate validation <= 2s; 99.9% monthly availability target; RPO <= 24h and RTO <= 4h initial targets, improve for production contract. No claim achieved. Define concurrency, tenant count, visit volume, storage and notification budget before capacity tests. Health checks, metrics for latency/error/queue lag/DB connections/worker heartbeat, redacted traces, alerts and runbooks. MongoDB managed replica set recommended; Redis persistence, private network, TLS/auth, backups; object storage encryption/versioning/lifecycle. Backup DB and files, encrypted offsite copies, restore drill including erasure ledger; deploy staging first, backward-compatible migrations/indexes, rollback plan and smoke tests. No production demo credentials/dev inbox. CI lint/typecheck/unit/API/E2E/security scan/build; environment secrets separate; dependency updates reviewed.


## 17. Engineering execution checklist
- Before each story: link requirement and acceptance IDs; approve policy, OpenAPI request/response/error examples, permissions, state transitions and migration impact.
- Backend: validate input, derive scope, use atomic conditional writes and transactions, durable outbox, idempotency, redacted logs; test forbidden and concurrent cases.
- Frontend: use role-specific layouts, typed API client, loading/empty/error/retry, accessible forms, prevent duplicate submission; server remains authoritative; no tenant-specific public caching.
- Workers: persistent queue, bounded retries, dead-letter visibility, re-read revision and policy, recover outbox after Redis loss; test restart and duplicate webhook.
- QA: unit, integration against replica set, E2E per role, cross-tenant negative tests, concurrency, real camera/printer, accessibility, load and recovery. Keep evidence per AT ID.
- Deployment: separate environments, secrets, HTTPS, private database/Redis, health probes, migration rehearsal, backup/restore and rollback. Release only after approved UAT and critical defect closure.

## 18. Acceptance and release gates
## 19. Delivery plan and acceptance criteria

| Phase | Deliverable / exit gate |
|---|---|
| 0 | Review existing repository and data first; decide upgrade vs greenfield; approve remaining decisions in section 17, scope, threat model, data map, OpenAPI conventions and test plan |
| 1 | Repo/CI, auth/MFA, tenancy/permissions/audit, company provisioning; cross-tenant tests pass |
| 2 | Branch/gate/department/staff setup, QR and onboarding checklist |
| 3 | Visitor master, OTP, notice/consent, privacy foundations |
| 4 | Pre-visit/group invites, delivery status, public registration and returning visitor |
| 5 | Walk-in, approval, escalation, assisted mode |
| 6 | Induction versioning, progress, quiz, acknowledgement and validity |
| 7 | Pass, gate, assets, print, attendance/re-entry/multi-day, corrections |
| 8 | Reschedule/extend/reassign/cancel/block, Meeting Done |
| 9 | Durable outbox, notifications, reminders for both parties, webhook and worker recovery |
| 10 | Reports, privacy rights/retention, security/load/device QA, UAT, deployment/restore |

Notification/outbox infrastructure must be introduced in phase 1 and usable delivery adapters before invitation/OTP phases; phase 9 hardens and completes channels. Privacy controls start before any personal data is collected, not deferred to phase 10. Each phase requires reviewed code, API docs, migrations, tests, QA evidence, no unresolved critical defects and rollback notes.

| Test ID | Acceptance scenario / expected result |
|---|---|
| AT-01 | Every endpoint, file, export and worker rejects cross-company/branch/gate access; forged browser scope ignored |
| AT-02 | Host only own/authorized alternate visits; guard cannot approve; provider no visitor PII by default |
| AT-03 | Staff invite/reset single-use, MFA, refresh rotation, disabled session revoked |
| AT-04 | New invite preapproved, duplicate submit one visit, delivery failure visible, resend revokes stale link |
| AT-05 | Returning profile not exposed before OTP, forwarded link cannot reveal saved data, concurrent upsert one visitor |
| AT-06 | Walk-in approval/rejection single decision; 5/15 escalation; cancellation/timeout stops jobs |
| AT-07 | Group members each have independent consent/induction/pass; one failure does not admit others |
| AT-08 | Video progress cannot be forged trivially, quiz answers private, failure/lock/reset and version validity correct |
| AT-09 | Expired induction between registration and arrival blocks entry; mandatory new version requires repeat |
| AT-10 | Wrong gate/date, revoked pass, blocked visitor, missing consent/ID/OTP each rejects entry |
| AT-11 | Two guards concurrent scan one open attendance; duplicate checkout idempotent |
| AT-12 | Print/reprint logged, no mobile/ID, printer failure does not undo entry |
| AT-13 | Asset quantities reconcile; missing item blocks exit unless authorized reason; prohibited item policy enforced |
| AT-14 | Reschedule same day/new day updates same visit, both parties notified/reminded, old jobs skipped after restart |
| AT-15 | Visitor request cannot directly change date; accept/decline, reassign old host loses action rights |
| AT-16 | Concurrent reschedule/check-in and block/check-in produce consistent result; no stale admission |
| AT-17 | No-show terminal, replacement linked, no duplicate usage; pending approval cancellation/expiry valid |
| AT-18 | Temporary exit/re-entry and multi-day daily sessions correct; final exit closes pass; no auto checkout |
| AT-19 | Block branch A not branch B; company-wide blocks both; inside block retains occupancy and allows exit |
| AT-20 | No smartphone assisted consent by visitor; lost phone search; outage backfill authorized/audited |
| AT-21 | WhatsApp opt-out/fallback, signature invalid rejected, duplicate/out-of-order webhook handled |
| AT-22 | Worker crash/retry/outbox reconciliation, stale revision suppression, permanent failure visible |
| AT-23 | Notice changed/withdrawn re-consent; rights OTP; erasure removes files/caches, legal hold respected |
| AT-24 | No full Aadhaar or image stored/printed/logged; export masked and scoped |
| AT-25 | Timezone midnight/DST, late arrival/grace, branch closure and bulk partial failure correct |
| AT-26 | Host deactivated upcoming visits flagged; suspended company safety exit/rights remain available per approved policy |
| AT-27 | Real mobile camera, browser print 80mm/A6, accessibility, slow network and retry tested |
| AT-28 | Backup/restore, worker/Redis restart, deployment rollback, health/alerts demonstrated |

| AT-30 | Gate OTP policy OFF/ALWAYS/RISK_BASED (proposed modes); required OTP cannot be bypassed, registration OTP unaffected |
| AT-31 | Meeting Done authorized and idempotent; guard sees completion; physical status unchanged; checkout still possible without completion |
| AT-32 | Both WhatsApp account modes route correctly; shared sender webhook cannot expose another tenant; switching and fallback audited |
| AT-33 | Configurable reminders for both parties, multi-day scheduling, policy changes and stale jobs tested |
| AT-34 | Currently Inside print matches open attendance and scope; no safe marking or checkout mutation |
| AT-35 | R1 provisioning works without subscription/payment dependency; R2 billing not exposed in R1 |

## 20. Decision register and remaining approvals

### 17.1 Confirmed by stakeholder (S4, 14 December 2026)

| ID | Confirmed decision | Scope |
|---|---|---|
| D01 | Billing and subscription management deferred | R2 |
| D02 | Both company-owned and provider-managed WhatsApp accounts | R1 |
| D03 | Gate OTP company-configurable | R1 |
| D09 | Multi-day visits and same-day re-entry supported | R1 |
| D10 | Company-configurable reminder timing for employee and visitor | R1 |
| D14-A | Employee Meeting Done included | R1 |
| D14-B | Emergency Currently Inside list and print only | R1 |
| D17 | Upgrade vs new build decided after existing code review | Pre-development gate |

### 17.2 Remaining policy and implementation decisions

The confirmed choices above are not reopened by the following detailed questions. Defaults are proposals, not stakeholder approvals.

| ID | Decision | Recommended default / owner |
|---|---|---|
| D01-detail | R2 commercial details | Confirm pricing, payment scope, taxes, trial, support and quota policy before R2 |
| D02-detail | WhatsApp provisioning details | Confirm shared sender vs dedicated managed sender, credentials, templates, consent and operational ownership |
| D03-detail | OTP channel and policy defaults | WhatsApp auth + DLT SMS fallback; approve gate modes/default and exception policy |
| D04 | Host approval link | Single-use confirmation POST, <=24h and request deadline; require login for higher-risk sites |
| D05 | Branch Admin company-wide block | Branch-only default; Company Admin handles company-wide |
| D06 | Induction defaults | 180 days, 60% score, 5 attempts, 80% progress; confirm mandatory content and reset authority |
| D07 | Photo/ID/emergency contact | Photo configurable, ID optional/type only except permitted last4, no Aadhaar image; emergency contact optional |
| D08 | Retention, consent, minors, rights SLA, India hosting | Counsel/customer approve; adult-only baseline pending minor policy; verify legal dates |
| D09-detail | Attendance policy | Confirm daily windows, temporary exit limits and session rules; no automatic checkout |
| D10-detail | Reminder presets and limits | Proposed 30 min default, 15/60 presets, optional day-before; confirm max offsets and channels |
| D11 | Grace and booking horizon | Explicit arrival deadline vs departure, 90-day booking horizon proposed; confirm walk-in window and timeout |
| D12 | No-phone/manual exception and outage backfill | Authorized supervisor, evidence, no fake phone, no silent bypass |
| D13 | Company suspension | Stop new entry, retain restricted checkout/inside and privacy rights |
| D14-detail | Other legacy features | Calendar/recurring/CSV/push/custom forms decide separately; full roll-call excluded from R1 and not approved for R2 |
| D15 | Provider support access | Company-approved, MFA, scoped, time-limited, audited |
| D16 | Performance/SLA and infrastructure | Confirm tenant/visit volumes, availability, RPO/RTO, budget and deployment owner |
| D17-detail | Code review deliverables | Inspect repo and data; compare reuse/refactor/new build; document migration impact and obtain approval before implementation |
| D18 | Identity and block matching | Unique company mobile, secondary ID evidence only, approve no-phone identity and duplicate handling |
| D19 | Asset override and correction | Guard reason with supervisor approval for prohibited assets; Branch Admin evidenced missed checkout correction |
| D20 | Company admin operational authority | Confirm whether company admin can directly invite/approve/cancel; default matrix follows S1 least privilege |

### 17.3 Mandatory existing code review gate

Review repository structure, dependency versions, React/Vite vs Next.js compatibility, API contracts, authentication, tenant/branch isolation, MongoDB schemas/indexes and migration needs, queue/notification adapters, security findings, test coverage, deployment and existing data. Produce a requirement-to-code gap matrix (implemented/partial/missing/conflicting), reproducible test evidence, reuse/refactor/rebuild options with effort and risk, migration/rollback plan, and recommended approach. Obtain stakeholder approval before choosing upgrade or greenfield. No repository review has been performed as part of this document revision.

Approval record: Product owner ___; Engineering lead ___; QA lead ___; Security/privacy owner ___; Customer operations representative ___; date ___ . Record decisions and version changes before marking SRS approved. No production implementation or legal compliance certification is implied by this draft.

## 21. Developer handover template
For each work package record owner, requirement IDs, branch/PR, API contract link, schema/index changes, test commands/results, screenshots or logs, known defects, rollback steps and QA sign-off. Release manager records environment, commit, artifact versions, migration status, smoke tests and monitoring owner. No implementation or source audit has been performed by this document.
