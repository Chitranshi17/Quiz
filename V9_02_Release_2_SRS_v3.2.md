# V9 — Release 2 — Commercial SaaS SRS and Deferred Backlog

**C9 Nexa Pvt. Ltd. | 14 December 2026 | Confidential | Document revision v3.2**

Revision v3.2 adds persona module navigation and delivery mapping; underlying SRS v3.1 decisions and requirement IDs remain unchanged. Derived from V9 VMS SRS v3.1; source requirement IDs retained. Confirmed scope is not implementation evidence. Pending policy defaults require approval.

## 1. Scope and approval status
Confirmed R2: billing and subscription management. Everything else below is a proposed elaboration or deferred candidate, not approved implementation scope. R1 must be accepted first; no retroactive billing or quota enforcement without approval. R1 uses Next.js, Express, MongoDB/Mongoose, Redis/BullMQ and manual provider provisioning. Keep company/branch isolation and safety exit/privacy access independent of commercial status.

## 14. Legacy capabilities and commercial SaaS scope (R2 — billing/subscriptions confirmed; details pending)

S2 documents provider plans, monthly/annual invoices, trial, usage limits, support and close/export; S1 omits these, S4 confirms billing and subscriptions for R2. R1 uses manual provider provisioning without billing, payment or quota enforcement. Support ticketing, paid onboarding and other legacy features remain separately approval-gated. Recommended commercial module: provider defines plan features/limits/prices; company assigned plan/trial; meter completed registrations/manual admissions once per visit (reschedule not extra); 80% warning, 100% new online registration pause only under approved policy, never block safety checkout or privacy rights. Manual invoice generation idempotent by company/period, annual discount, paid/void/past-due, immutable financial history; tax/GST rules finance approval. Company billing page usage/invoices, provider support tickets and audited replies. Suspension/reactivation and closure with export, retention/legal holds, reopen before deletion. S2 sample prices/limits are not approved commercial terms.

Optional paid onboarding: provider sends expiring customer invite; customer chooses plan/cycle, confirms company slug, hosted payment; server computes price, reserves slug; signed idempotent payment webhook creates company/admin/paid invoice exactly once at business level; receipt and password setup; failed/abandoned payment retry, no tenant until verified payment (or approved trial-first policy); duplicate webhook, refund/chargeback, reconciliation and failed provisioning recovery. Never store card data. Auto-renewal, self-service upgrade/downgrade and pro-rata billing future scope. Additional S2 features to decide: host personal QR, recurring/CSV invites, employee CSV import, ICS/calendar subscription, browser push and quiet hours, visitor leave request, configurable form builder, full roll-call snapshot/safe marking (not approved), custom message templates and expanded reports. Do not reintroduce S2 guard approval by phone, mandatory ID images, automatic checkout or unverified returning prefill.


## 2. Proposed functional requirements (approval required)
| ID | Module | Requirement and acceptance outcome |
|---|---|---|
| R2-01 | Plan catalogue | Provider creates draft plan with name, currency, monthly/annual price, limits and feature flags; publish immutable version; existing subscriptions retain agreed terms until authorized change. |
| R2-02 | Subscription | Assign plan to existing company, record start/end and cycle, status and history; prevent overlapping active subscriptions; show renewal date and effective entitlements. |
| R2-03 | Billing | Generate invoice once per company and billing period; snapshot price, tax, discount and currency; use integer minor units; unique invoice number; authorized paid/void actions audited. |
| R2-04 | Customer billing | Company Admin sees own plan, renewal, invoice history and downloads; no other tenant data; provider can filter by status. |
| R2-05 | Renewal | Notify authorized billing contacts before renewal; manual renewal first; automated charging only if separately approved. |
| R2-06 | Usage | If approved, count completed registrations once per visit, not attendance or reschedule; reconcile ledger against source events; define replacement/no-show policy before enabling limits. |
| R2-07 | Trial and limits | If approved, configure trial and thresholds; notify at thresholds; no quota restriction on exit, occupancy, emergency or privacy access. |
| R2-08 | Payment | Optional hosted checkout; server price, signed webhook, dedupe, payment reconciliation, refunds and failed provisioning recovery; no card data. |
| R2-09 | Paid onboarding | Optional expiring customer invite, plan selection, slug reservation, payment confirmation, tenant creation, admin invitation and setup checklist. |
| R2-10 | Offboarding | Optional approved export, closure, legal hold, retention and deletion; do not delete active occupancy or legally retained records. |

## 3. End-to-end commercial workflows (proposed)
### Existing customer subscription
1. Provider selects company and published plan version; validates currency, cycle and effective date.
2. System previews price and entitlements; provider confirms; transaction records subscription and audit event.
3. Billing job creates invoice with unique period key; delivery failure does not duplicate invoice.
4. Company Admin views invoice; finance records verified payment or approved void with reason. No automatic payment assumed.
5. Renewal reminders are scheduled; renewal or expiry follows approved policy. Commercial suspension cannot falsify attendance or prevent safe exit.
### Optional online onboarding
1. Provider creates customer invite; recipient opens expiring link and chooses plan/cycle.
2. Server validates invite and computes total; reserve company code with expiry; redirect to hosted payment.
3. Verify webhook signature and provider transaction, amount, currency and reference; process idempotently.
4. Transaction creates tenant/subscription/invoice or records recoverable provisioning failure. Retry must not create duplicates.
5. Send receipt and admin setup link; customer follows R1 onboarding. Failed/abandoned payments allow retry; refunds and chargebacks require finance workflow.

## 4. Proposed data and API inventory
| Collection | Core fields / constraints |
|---|---|
| PlanVersion | planId, version, currency, priceMinor, cycle, features, limits, publishedAt; immutable published terms |
| Subscription | companyId, planVersionId, status, periodStart/end, effectiveAt, revision; unique active assignment |
| Invoice | companyId, subscriptionId, period, number, line snapshots, totals, status; unique period key and invoice number |
| Payment / PaymentEvent | companyId, invoiceId, external reference, amount, currency, status; unique provider event ID |
| UsageLedger | companyId, visitId, eventType, period, units; unique event key |
| CustomerInvite | tokenHash, email, plan options, expiry, status, reservation; optional |

Proposed REST groups: `/platform/plans`, `/platform/subscriptions`, `/platform/invoices`, `/billing/subscription`, `/billing/invoices`, `/billing/usage`, `/webhooks/payments`, `/platform/customer-invites`. Define OpenAPI, permissions, pagination, idempotency and version conflicts before implementation. Customer routes derive company scope from session; provider commercial access does not grant visitor PII access.

## 5. Remaining feature backlog
| Candidate | Status / boundary |
|---|---|
| Recurring invitations, personal host links, CSV invites and employee import | Deferred candidate; confirm volume and UX |
| Calendar subscriptions / ICS, push and quiet hours | Deferred candidate; confirm channels and privacy |
| Configurable form builder, expanded reports, custom templates | Deferred candidate; confirm field versioning and export rules |
| Support tickets, automated tenant offboarding | Deferred candidate; confirm support and retention ownership |
| Full digital emergency roll call | Not approved for R2; R1 only Currently Inside and print |
| Offline, SSO, HR integration, external API, native app | Outside R1; not approved for R2 |
| Aadhaar verification, automatic physical checkout | Do not reintroduce |


### Persona module catalogue — Release 2 (v3.2)

R2 extends R1 navigation; it does not replace it. **Confirmed** means billing/subscription capability only; detailed commercial rules still need approval. **Proposed/candidate** means do not implement until approved. Routes are proposed.

| Persona | Module ID / navigation | Screens and actions | Scope | Status / requirement |
|---|---|---|---|---|
| Provider | PV2-01 Subscription Plans `/platform/plans` | List, draft, version, publish, retire; agreed terms preserved | Platform commercial | Confirmed capability; R2-01 details proposed |
| Provider | PV2-02 Subscriptions `/platform/subscriptions` | Assign, view history, renew, status | Platform commercial | Confirmed capability; R2-02/05 details proposed |
| Provider | PV2-03 Billing & Invoices `/platform/invoices` | List, detail, generate, download, authorized paid/void | Finance-authorized | Confirmed capability; R2-03 details proposed |
| Provider | PV2-04 Payments `/platform/payments` | Hosted payment, reconciliation, failures, refunds | Finance-authorized | Proposed R2-08 |
| Provider | PV2-05 Revenue & Usage `/platform/analytics` | MRR/ARR, overdue, usage, trials and limits | Aggregated commercial | Proposed R2-06/07 |
| Provider | PV2-06 Customer Invitations `/platform/customer-invites` | Invite, plan selection, payment/provisioning status | Platform commercial | Proposed R2-09 |
| Provider | PV2-07 Support / Offboarding | Tickets, approved export/closure | Scoped support | Candidate R2-10 and backlog |
| Provider | PV2-08 Commercial Settings | Currency, tax, billing cycles, payment configuration | Finance-authorized | Proposed details |
| Company Admin | CA2-01 My Subscription `/admin/subscription` | Own plan, term, renewal and status | Own company | Confirmed capability R2-04 |
| Company Admin | CA2-02 Billing & Invoices `/admin/billing` | Own invoice list/detail/download | Own company | Confirmed capability R2-04 |
| Company Admin | CA2-03 Payments / Usage | Pay invoice, history, usage and limits | Own company | Proposed R2-06/08 |
| Company Admin | CA2-04 Support / Form Builder / Advanced Reports | Tickets, custom fields, expanded analytics | Own company | Candidates |
| Branch Admin | BA2-01 Bulk Employee Import / Advanced Reports / Support | CSV preview/validation, branch analytics, support escalation | Assigned branch | Candidates only |
| Employee / Host | HO2-01 Recurring Visits / Bulk Invitations / Personal QR / Calendar Integration / Notification Preferences | Series, CSV, host link, ICS, quiet hours/push | Own visits | Candidates only |
| Security Guard | SG2-00 No new mandatory module | Retain R1 gate operations and safe exit | Assigned gate | No confirmed addition |
| Visitor | VI2-00 No new mandatory module | Retain R1 journey; optional calendar/communication enhancements | Own visit | No confirmed addition |

### Commercial navigation and acceptance

Provider dashboard may add revenue/renewal metrics only after definitions and scope approval. Company dashboard may show own subscription and outstanding invoices. No billing menus for Branch Admin, Host, Guard or Visitor. Commercial permissions must be separate from support/visitor-data permissions; finance role design remains pending. No visitor payment. Full digital emergency roll call is not approved. R1 safety exit, occupancy and privacy access must remain available regardless of billing status.

QA: verify each commercial route with permitted and forbidden personas, cross-company ID substitution, invoice download authorization, duplicate invoice generation, immutable plan terms, safe suspension and R1 regression. Optional payment tests only after approval.

## 6. Delivery and QA gates
1. Approve pricing, currency, GST/tax, invoice numbering, payment scope, finance roles, subscription lifecycle and suspension policy.
2. Audit R1 data and provisioning contracts; design additive migrations and rollback; do not enable billing for existing customers automatically.
3. Implement plan versions, subscription assignment and invoice generation; test authorization and financial arithmetic.
4. Implement customer billing screens and renewal notifications; add optional usage/payment only after sign-off.
5. Test duplicate invoice jobs, concurrent plan changes, cross-tenant access, failed delivery, renewal boundaries, refunds if applicable, restore and reconciliation.
6. UAT with finance and provider; confirm no R1 regression, especially gate checkout and privacy rights.

AT-29 from v3.1: if online payments approved, duplicate payment webhook creates one tenant/invoice; quota never blocks exit. Additional proposed tests: R2-T01 immutable plan terms; R2-T02 one invoice per period; R2-T03 masked tenant-scoped billing; R2-T04 accurate totals; R2-T05 safe commercial suspension; R2-T06 failed payment recovery; R2-T07 migration without surprise billing.

## 7. Open decisions
D01-detail: pricing, taxes, currency, trial, payment scope, support and quota policy. D14-detail: approve each legacy candidate separately. Finance/legal must confirm invoice, retention and payment rules. No approved prices, dates, estimates or payment vendor exist in the source. Product owner, finance, engineering and QA sign-off required.
