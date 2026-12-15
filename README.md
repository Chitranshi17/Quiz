# V9 — Visitor Management System
## Complete Enterprise SaaS UI/UX Design — Release 1

### 1. Your role

Act as a Senior Product Designer, Enterprise SaaS UI/UX Architect and Design System Specialist with more than 10 years of experience designing enterprise web applications, visitor management systems, workplace security platforms and multi-tenant SaaS products.

Design a complete, modern, premium, production-oriented UI/UX for a new application called **V9 — Visitor Management System**, developed by C9 Nexa Pvt. Ltd.

This is a completely new Greenfield application. Do not assume any existing UI components or legacy application design.

The application will subsequently be implemented using Claude Code with Next.js, TypeScript, Tailwind CSS, React Hook Form and reusable React components.

Design Release 1 only.

### 2. Product overview

V9 is a multi-tenant Visitor Management System that allows organizations to manage their complete visitor lifecycle, including:

- Company and branch onboarding.
- Employee invitations.
- Walk-in visitor registration.
- Mobile OTP verification.
- Host approvals.
- Privacy notice and consent.
- Safety induction.
- Video training and assessments.
- Digital QR visitor passes.
- Security gate verification.
- Physical check-in and checkout.
- Visitor asset management.
- Multi-day visits.
- Same-day re-entry.
- Meeting completion.
- Visit rescheduling and cancellation.
- Visitor blocking.
- Notifications and reminders.
- Reports and audit logs.
- Emergency occupancy lists.
- Visitor privacy rights.

The product should be suitable for corporate offices, manufacturing facilities, industrial premises and organizations with multiple locations.

### 3. Design philosophy

Create a premium enterprise SaaS product that is:

- Modern and visually consistent.
- Minimal but operationally complete.
- Easy for non-technical users.
- Professional rather than overly decorative.
- Suitable for daily enterprise use.
- Optimized for fast security gate operations.
- Mobile-first for visitors.
- Accessible to users with different technical abilities.
- Scalable for future modules.

Use inspiration from the design quality of Linear, Stripe Dashboard, Notion and modern enterprise management platforms, without directly copying their designs.

Avoid:

- Excessive gradients.
- Glassmorphism.
- Unnecessary illustrations.
- Oversized cards.
- Excessive whitespace.
- Crowded dashboards.
- Too many colours.
- Excessive rounded containers.
- Repetitive action buttons.
- Decorative charts without operational value.
- Generic admin template appearance.

### 4. Global design system

Use the following design tokens:

**Colours**

- Primary: #4F46E5
- Primary hover: #4338CA
- Sidebar: #0F172A
- Page background: #F8FAFC
- Surface: #FFFFFF
- Primary text: #1E293B
- Secondary text: #64748B
- Border: #E2E8F0
- Success: #16A34A
- Warning: #D97706
- Error: #DC2626
- Information: #0284C7

**Typography**

Use Inter font.

- Page heading: 24–28px, semibold.
- Section heading: 18–20px, semibold.
- Card heading: 14–16px, medium.
- Body text: 14px.
- Secondary text: 12–13px.
- KPI values: 28–32px.

**Spacing**

Use a consistent 4px and 8px spacing system.

**Components**

Create a shared reusable component library containing:

- Primary, secondary, outline, ghost and destructive buttons.
- Text inputs.
- Phone inputs with country code.
- Password inputs.
- Searchable select.
- Multi-select.
- Date picker.
- Time picker.
- Date range picker.
- Checkbox and radio group.
- Toggle switch.
- File uploader.
- Camera capture.
- OTP input.
- Search input.
- Data table.
- Pagination.
- Filter drawer.
- Status badge.
- KPI card.
- Modal.
- Confirmation dialog.
- Side drawer.
- Tabs.
- Breadcrumbs.
- Stepper.
- Timeline.
- Calendar.
- Notification dropdown.
- Avatar.
- Tooltip.
- Toast.
- Alert banner.
- Skeleton loader.
- Empty state.
- Error state.
- QR code card.
- Printable visitor badge.

Use Lucide-style outline icons.

Design default, hover, focus, selected, disabled, loading, validation error and success states for interactive components.

### 5. Responsive design

Generate responsive designs for:

- Desktop: 1440px.
- Laptop: 1280px.
- Tablet: 1024px and 768px.
- Mobile: 390px.

Provider, Company Admin and Branch Admin portals should be desktop-first and responsive.

Employee portal should work equally well on desktop and mobile.

Security Guard portal should be tablet-first with large touch targets and mobile support.

Visitor registration should be mobile-first.

Do not design a native mobile application. All experiences must work in a web browser.

### 6. Shared authenticated application layout

Create a consistent application shell for all staff portals.

**Left sidebar**

- V9 logo.
- Product name.
- Role-specific navigation.
- Expandable navigation groups where needed.
- Active menu highlighting.
- Collapsible sidebar.
- Settings and profile access.
- Company branding where applicable.

**Top header**

- Breadcrumbs.
- Current company context where applicable.
- Authorized branch selector where applicable.
- Assigned gate selector for security guards.
- Current date and branch timezone.
- Notification bell with unread count.
- User avatar and profile menu.

**Main content**

- Clear page title.
- Short contextual description.
- One prominent primary action.
- Relevant KPI summary.
- Search and filters.
- Main data or form content.

Do not display company, branch or gate selectors to users who are not authorized to switch context.

Do not include a role-switching feature in the production UI.

### 7. Authentication screens

Design:

1. Staff login.
2. Forgot password.
3. Reset password.
4. Set password from staff invitation.
5. MFA verification.
6. MFA setup and recovery.
7. Session expired.
8. Account disabled.
9. Unauthorized access.
10. Invalid or expired invitation.

Use a professional split-screen login layout on desktop and a simple single-column layout on mobile.

Include V9 branding and subtle security-related graphics.

Visitors must not use the staff login screen or create a staff account.

---

## 8. Persona 1 — Provider / Platform Admin

Route group: /platform

The Provider manages the entire SaaS platform without unrestricted access to customer visitor information.

### PV-01 — Platform Dashboard

Design an executive operational dashboard with:

- Total companies.
- Active companies.
- Suspended companies.
- Pending company setup.
- System health.
- Failed background jobs.
- Notification delivery health.
- Company onboarding trend.
- Recent customer activity.
- Recent platform audit activity.

Include a prominent Add Company button.

Do not include revenue, MRR, subscriptions, payments or billing metrics.

### PV-02 — Customers

Design:

- Company listing.
- Search and status filters.
- Create company form.
- Company details.
- Company edit.
- Admin invitation delivery status.
- Resend admin invitation.
- Suspend company confirmation.
- Reactivate company confirmation.

Company creation fields:

- Company name.
- Unique company code.
- Primary admin name.
- Primary admin email.
- Contact details.
- Company status.

Show setup completion status.

### PV-03 — Platform Users

Design platform user listing, invitations, user details, authorized disable actions and MFA status.

Keep detailed platform administration permissions subject to approval.

### PV-04 — Monitoring

Design:

- API health.
- Background worker health.
- Queue status.
- Failed jobs.
- WhatsApp, email and SMS delivery health.
- Authorized retry actions.
- Incident details with redacted information.

### PV-05 — Support Access

Design an approval-gated concept for requesting, reviewing, expiring and revoking scoped support access.

Show disabled-by-default behavior.

Do not expose customer visitor PII.

### PV-06 — Platform Audit

Design searchable audit records with actor, action, target, timestamp, result and details.

### PV-07 — Settings and Profile

Design platform configuration, managed communication integrations, password, MFA and account security.

---

## 9. Persona 2 — Company Admin

Route group: /admin

Company Admin manages one company and its authorized branches.

### CA-01 — Company Dashboard

Design:

- Today's expected visits.
- Pending approvals.
- Currently inside.
- Checked-out visits.
- No-shows.
- Overstay alerts.
- Branch comparison.
- Visitor trend chart.
- Upcoming visits.
- Operational alerts.
- Company setup progress.

Distinguish visitor counts, visit counts and attendance sessions.

Include branch and date filters.

### CA-02 — Organization Management

Design:

- Company profile.
- Onboarding checklist.
- Branch listing.
- Create and edit branch.
- Branch details.
- Department management.
- Staff management.
- Host management.
- Alternate host assignment.
- Security guard management.
- Gate management.
- Staff invitations.
- Staff deactivation.

Use organized tabs and reusable forms.

The onboarding checklist should cover:

- Company branding.
- Privacy notice and grievance contact.
- Branch setup.
- Gate setup.
- Department setup.
- Host setup.
- Security guard setup.
- Safety induction.
- Communication channels.
- Visitor policies.
- Retention settings.
- Test notification delivery.
- Test badge printing.

### CA-03 — Visitor Management

Design:

- Visitor master list.
- Visitor profile.
- Visitor visit history.
- Visit monitoring list.
- Visit detail.
- Company-wide blocked visitors.
- Block visitor dialog.
- Unblock visitor confirmation.

Mask sensitive information in lists.

Do not grant Company Admin direct host approval or live gate check-in actions.

### CA-04 — Safety Induction

Design:

- Induction dashboard.
- Induction version listing.
- Create induction draft.
- Video upload.
- Safety rules editor.
- PPE requirements.
- Emergency instructions.
- Quiz question builder.
- Multiple-choice question editor.
- Pass score settings.
- Attempt limit settings.
- Validity settings.
- Mandatory version setting.
- Visitor preview.
- Publish confirmation.
- Published version history.
- Authorized attempt reset.

Published versions must appear immutable.

Show pending policy defaults as configurable values rather than permanent requirements.

### CA-05 — Reports

Design:

- Visitor log report.
- Daily entry and exit report.
- Currently Inside report.
- Attendance summary.
- Asset reconciliation report.
- Induction report.
- No-show and overstay report.
- Block attempt report.
- Delivery failure report.
- Privacy request SLA report.

Include scoped filters, date ranges, authorized CSV export and print.

### CA-06 — Privacy Management

Design:

- Privacy notice version list.
- Create notice.
- Notice preview.
- Publish notice.
- Consent evidence.
- Privacy request inbox.
- Request details.
- Correction requests.
- Withdrawal requests.
- Erasure requests.
- Grievance requests.
- Retention settings.
- Request resolution history.

Show request owner, due date, status and decision.

### CA-07 — Company Audit

Design an audit table with filters, event details, actor, branch, timestamp and redacted before/after values.

### CA-08 — Company Settings

Organize settings into clear sections:

- General and branding.
- Visitor registration policy.
- Photo and ID requirements.
- Gate OTP configuration.
- Visit windows.
- Multi-day and re-entry policies.
- Asset policies.
- WhatsApp integration.
- Email integration.
- SMS integration.
- Notification templates.
- Employee reminders.
- Visitor reminders.
- Privacy and retention.

WhatsApp integration must support:

- Company-owned WhatsApp Business account.
- Provider-managed WhatsApp Business account.

Show connection status, template mapping, test connection and permitted fallback.

Never display saved secret credentials.

Gate OTP should be company-configurable. Illustrate Off, Always and Risk-based as proposed configuration options.

Employee and visitor reminder timing must be independently configurable.

### CA-09 — Profile and Security

Design personal details, password change, MFA and session security.

---

## 10. Persona 3 — Branch Admin

Route group: /branch

Branch Admin manages only their authorized branch.

### BA-01 — Branch Dashboard

Show:

- Expected visitors.
- Pending approvals.
- Ready for entry.
- Currently inside.
- Checked-out visitors.
- Overstay alerts.
- Asset exceptions.
- Gate activity.
- Upcoming visits.

### BA-02 — Organization

Design branch departments, employees, alternate hosts, guards, gate assignments and staff invitations.

### BA-03 — Gates and QR

Design:

- Gate listing.
- Create gate.
- Edit gate.
- Gate detail.
- Permanent gate QR.
- QR print preview.
- Rotate QR confirmation.
- Gate deactivation confirmation.

### BA-04 — Visitor Management

Design:

- Branch visit listing.
- Visitor history.
- Visit details.
- Authorized fallback approval.
- Reschedule.
- Cancel.
- Reassign host.
- Branch visitor blocking.
- Unblock.
- Branch closure and affected visit preview.

Branch closure must show affected visits and individual operation results.

### BA-05 — Currently Inside

Design:

- Live occupancy count.
- Currently Inside table.
- Entry time.
- Current duration.
- Host.
- Gate.
- Badge number.
- Overstay indicators.
- Emergency print.
- Authorized missed checkout correction.

Never automatically mark a visitor as checked out.

### BA-06 — Assets

Design asset policies, visitor asset records, prohibited item rules, reconciliation history and exceptions.

### BA-07 — Reports and Audit

Design branch-scoped reports, filters, authorized export and audit history.

### BA-08 — Settings and Profile

Design branch timezone, operating hours, applicable company policies and account security.

---

## 11. Persona 4 — Employee / Host

Route group: /employee

The Employee manages their own visits and explicitly authorized alternate-host visits.

### HO-01 — Employee Dashboard

Create a simple productivity-focused dashboard with:

- Today's visits.
- Upcoming visits.
- Pending approvals.
- Expected arrivals.
- Visitors currently inside.
- Completed visits.
- Today's schedule.
- Recent notifications.

Primary action: Invite Visitor.

### HO-02 — Invite Visitor

Design a professional invitation form.

Fields:

- Visitor mobile number.
- Visitor name.
- Visitor email.
- Visitor company.
- Purpose of visit.
- Branch.
- Gate.
- Visit date.
- Start time.
- End time.
- Optional notes.
- Multi-day visit schedule.
- Optional additional group members.

Show authorized returning visitor lookup and prefill.

Support single and group invitations.

Each group member must have an independent visit and pass.

After successful invitation, show:

- Invitation created.
- Delivery status.
- Copy registration link.
- Resend invitation.
- View visit details.

Do not claim delivery succeeded when it failed.

### HO-03 — My Visits

Design a modern visit management table.

Columns:

- Visitor.
- Visit reference.
- Purpose.
- Scheduled date and time.
- Branch/gate.
- Visit status.
- Induction status.
- Pass status.
- Actions.

Create tabs or filters for:

- Upcoming.
- Pending approval.
- Currently inside.
- Completed.
- Cancelled.
- No-show.

Design a visit detail page containing:

- Visitor summary.
- Current visit status.
- Schedule.
- Registration progress.
- Approval information.
- Induction status.
- Pass information.
- Notification delivery.
- Attendance history.
- Visit change timeline.

Contextual actions:

- Resend invitation.
- Reschedule.
- Extend visit.
- Cancel visit.
- Reassign host.
- Meeting Done.
- Block visitor within permitted scope.

Meeting Done must be visible only to the authorized host or alternate after physical entry.

Meeting Done must not change physical attendance status.

### Reschedule experience

Create a dedicated reschedule dialog showing:

- Existing visit date and time.
- New visit date and time.
- Reason.
- Additional notes when required.
- Timezone.
- Validation errors.
- Confirmation summary.

After confirmation, show that:

- The existing visit has been updated.
- The visitor and employee will receive updated notifications.
- Their reminders will be updated.
- The old schedule remains available in history.

Do not create a duplicate visit for normal rescheduling.

### HO-04 — Approvals

Design an approval inbox containing:

- Walk-in requests.
- Visitor reschedule requests.

Show visitor name, purpose, requested time, wait duration and relevant visit details.

Design approve, reject, accept reschedule and decline reschedule dialogs.

Rejection requires a reason.

### HO-05 — Calendar

Design day, week and month views for the employee's own visit schedule.

Include visit status colours and click-to-view details.

Do not include external calendar subscriptions.

### HO-06 — Notifications

Design:

- Registration notifications.
- Walk-in requests.
- Arrival notifications.
- Departure notifications.
- Reschedule notifications.
- Reminders.
- Read/unread filters.

### HO-07 — Profile

Design account information, password change and MFA.

---

## 12. Persona 5 — Security Guard

Route group: /gate

This portal is operationally critical.

Prioritize speed, clarity, touch accessibility and minimal clicks.

Use larger buttons and readable typography.

### SG-01 — Security Dashboard

Design:

- Prominent Scan Visitor Pass button.
- Search Visitor button.
- Assisted Registration button.
- Expected visitors.
- Pending approvals.
- Ready for entry.
- Currently inside.
- Checked-out visitors.
- Overstay alerts.
- Gate context.

Show the current branch, assigned gate and local time clearly.

### SG-02 — Gate Operations

Design a complete gate verification workspace.

Screens:

1. QR scanner.
2. Camera permission request.
3. Manual pass search.
4. Visitor search.
5. Visitor verification.
6. Gate OTP verification when required.
7. Visual identity verification.
8. Asset verification.
9. Check-in confirmation.
10. Check-in success.
11. Badge print preview.
12. Badge reprint.
13. Checkout verification.
14. Asset reconciliation.
15. Temporary exit.
16. Daily exit.
17. Same-day re-entry.
18. Final checkout.
19. Checkout success.

The visitor verification screen should display:

- Visitor photo when permitted.
- Visitor name.
- Company.
- Host.
- Purpose.
- Scheduled visit window.
- Approval status.
- Induction validity.
- Pass validity.
- Gate verification.
- Block check.
- OTP requirement.
- Asset information.

Use a clear verification checklist.

Display a large Ready for Entry indicator only when all required conditions are satisfied.

Create distinct failure states:

- Invalid pass.
- Expired pass.
- Revoked pass.
- Wrong gate.
- Outside visit window.
- Pending approval.
- Induction incomplete.
- Induction expired.
- OTP failed.
- Blocked entry.
- Already checked in.
- Prohibited asset.
- Network failure.

Never allow the UI to bypass mandatory checks.

Print badges only after successful check-in.

### Visitor badge

Design printable 80mm and A6 visitor badges.

Include:

- Company logo.
- Visitor name.
- Visitor company.
- Host name.
- Branch.
- Badge number.
- Validity.
- Opaque QR code.
- Asset count.

Do not print mobile number or government ID details.

### Asset management

Design an asset entry form with:

- Asset type.
- Make/model.
- Optional serial number.
- Quantity.
- Remarks.
- Optional photo.

Design checkout reconciliation showing:

- Quantity brought in.
- Quantity taken out.
- Quantity left on site.
- Remaining unreconciled quantity.
- Required remarks.
- Authorized exception reason.

### SG-03 — Expected and Pending

Design expected, ready and pending visitor tabs.

Show host approval status and waiting duration.

Security guards must not approve or reject walk-in requests.

### SG-04 — Assisted Registration

Design a guided registration process for visitors who need help.

Include privacy notice, OTP, visitor details, host selection, consent and approval status.

The visitor must personally provide consent.

Do not allow silent OTP or approval bypass.

### SG-05 — Currently Inside

Design:

- Live occupancy.
- Visitor name.
- Host.
- Badge number.
- Entry time.
- Duration.
- Meeting completion indicator.
- Overstay alert.
- Checkout action.
- Correction request.
- Emergency print.

Emergency functionality must be limited to viewing and printing the Currently Inside list.

Do not include digital evacuation sessions, safe marking or full roll-call management.

### SG-06 — History

Design gate-scoped daily attendance history and authorized print history.

### SG-07 — Notifications and Profile

Design operational alerts, notification details, account information and security.

---

## 13. Persona 6 — Public Visitor Experience

Route group: /visitor

The visitor experience must be mobile-first, simple, friendly and accessible.

Visitors do not require staff accounts.

Do not display a sidebar.

Use company branding, a compact header and a clear progress stepper.

### VI-01 — Registration

Create two separate entry journeys:

**Invited visitor**

1. Invitation landing page.
2. Visit information.
3. Privacy notice before personal data collection.
4. Mobile OTP verification.
5. Visitor details.
6. Consent.
7. Photo and ID details according to company policy.
8. Registration confirmation.
9. Safety induction.

An invited visitor is already pre-approved by the host. Do not add a second host approval step.

**Walk-in visitor**

1. Scan permanent gate QR.
2. Company and gate welcome screen.
3. Privacy notice.
4. Mobile number entry.
5. OTP verification.
6. Visitor details.
7. Host search.
8. Purpose of visit.
9. Consent and configured identity details.
10. Submit request.
11. Waiting for host approval.
12. Approval outcome.
13. Safety induction.

Returning visitor information must not be displayed before OTP verification.

### VI-02 — Approval and Safety Induction

Design:

- Waiting for approval.
- Approval successful.
- Request declined.
- Request expired.
- Safety induction introduction.
- Video player with progress.
- Safety rules.
- PPE instructions.
- Emergency information.
- Quiz.
- Question progress.
- Quiz result.
- Retry assessment.
- Attempts exhausted.
- Safety acknowledgement.
- Induction completed.
- Previously valid induction.

Use clear step-by-step guidance.

Do not expose quiz answer keys.

Do not mark induction complete if required steps have not been completed.

### VI-03 — Digital Gate Pass

Design a premium mobile digital visitor pass containing:

- Company logo.
- Visitor name.
- Host.
- Branch and gate.
- Visit date.
- Validity window.
- Pass reference.
- Large QR code.
- Entry instructions.
- Pass status.
- Manage Visit link.
- Manage My Data link.

Create active, expired, revoked, used and upcoming pass states.

An active pass must not imply entry is allowed outside the authorized visit window.

### VI-04 — Manage Visit

Design:

- Visit summary.
- Request reschedule.
- Select preferred date and time.
- Enter reason.
- Request submitted.
- Pending host decision.
- Accepted reschedule.
- Declined reschedule.
- Eligible cancellation.
- Request a new registration link.

A visitor requests a reschedule; the host approves or declines it.

The visitor cannot directly change the confirmed schedule.

### VI-05 — Manage My Data

Design:

- Secure identity verification.
- Privacy information.
- View personal information.
- Request correction.
- Withdraw consent.
- Request erasure.
- Submit grievance.
- Request tracking.
- Grievance contact.
- Help.

Use simple language rather than technical or legal jargon.

### Public exception screens

Create:

- Expired invitation.
- Invalid link.
- OTP expired.
- OTP attempts exceeded.
- Registration unavailable.
- Visit cancelled.
- Visit rejected.
- Entry unavailable.
- Network error.
- Camera permission denied.
- Help and contact information.

Never expose internal visitor blocking reasons.

---

## 14. Status design system

Maintain separate status groups for visits, induction, passes and notification delivery.

**Visit status**

- Invited.
- Pending Approval.
- Approved.
- Rejected.
- Cancelled.
- Checked In.
- Checked Out.
- No Show.
- Expired.

**Induction status**

- Not Required.
- Valid.
- Pending.
- In Progress.
- Passed.
- Failed.
- Expired.

**Pass status**

- Not Issued.
- Active.
- Revoked.
- Expired.
- Used.

**Notification status**

- Queued.
- Sent.
- Delivered.
- Read.
- Failed.
- Skipped.

Use consistent badges with text and colour.

Do not rely on colour alone.

Ready for Entry should be a derived operational indicator, not an additional visit lifecycle status.

Rescheduled should be represented in the visit timeline rather than as a permanent lifecycle status.

Meeting Done should be a separate indicator.

---

## 15. Table and form standards

All enterprise listing screens should include:

- Page title and description.
- Primary action where authorized.
- Search.
- Relevant filters.
- Sortable columns.
- Pagination.
- Loading skeleton.
- Empty state.
- Error and retry state.
- Contextual row actions.
- Responsive layout.

Use a three-dot action menu for secondary row actions.

Do not show unauthorized actions.

Use confirmation dialogs for destructive actions.

For forms:

- Group related fields.
- Clearly indicate required and optional fields.
- Use inline validation.
- Use accessible labels.
- Show field-level errors.
- Prevent duplicate submissions.
- Show submitting state.
- Warn about unsaved changes.
- Use a consistent Save and Cancel layout.

Avoid excessively long forms. Use sections or steppers where appropriate.

---

## 16. Important business rules for UI design

1. Provider must not have unrestricted access to customer visitor information.
2. Company Admin is limited to their own company.
3. Branch Admin is limited to authorized branches.
4. Employee is limited to their own or explicitly assigned alternate-host visits.
5. Security Guard is limited to assigned gates.
6. Visitor is limited to their own verified visit.
7. Guard cannot approve visitor requests.
8. Host cannot unblock visitors.
9. Visitor cannot approve their own reschedule.
10. Meeting Done does not physically check out a visitor.
11. Checkout must not depend on Meeting Done.
12. Rescheduling must notify both employee and visitor and update both reminders.
13. Multi-day visits and same-day re-entry must be supported.
14. Currently Inside must represent actual open attendance.
15. Never automatically check out a visitor.
16. Blocked visitors who are already inside must remain visible until actual exit.
17. Never collect or display full Aadhaar numbers or Aadhaar images.
18. Gate OTP is company-configurable.
19. Public returning-profile OTP is mandatory.
20. Emergency management is Currently Inside and print only.
21. Do not expose internal rejection or block details to public visitors.
22. Show branch timezone consistently.
23. Pending policy decisions must remain configurable or clearly marked for review.

---

## 17. Strict Release 1 scope exclusions

Do not design or include:

- Subscription plans.
- Billing.
- Invoices.
- Online payments.
- Pricing.
- Trial management.
- Revenue analytics.
- MRR or ARR.
- Usage quota enforcement.
- Paid customer onboarding.
- Recurring invitations.
- Personal host QR links.
- Bulk CSV employee import.
- External calendar subscriptions.
- Full digital emergency roll call.
- Custom form builder.
- Support ticketing.
- Automated tenant offboarding.
- Native mobile application.
- Offline synchronization.
- SSO.
- HR integrations.
- Aadhaar verification.
- Custom role builder.

Do not add placeholders for these features in Release 1 navigation.

---

## 18. Design deliverables

Create a connected design project containing:

1. Global design system.
2. Reusable component library.
3. Authentication screens.
4. Provider portal.
5. Company Admin portal.
6. Branch Admin portal.
7. Employee portal.
8. Security Guard portal.
9. Public visitor experience.
10. Responsive layouts.
11. Loading, empty and error states.
12. Dialogs and confirmation screens.
13. Status badge library.
14. Notification designs.
15. Printable visitor badges.
16. Printable Currently Inside list.
17. End-to-end clickable prototype where supported.

Maintain the same colours, typography, spacing, icons, components and interaction patterns throughout.

Use realistic but fictional Indian company, branch, employee and visitor data.

Name each screen with its persona and module ID.

Examples:

- PV-01 — Provider Dashboard
- CA-04 — Safety Induction
- BA-03 — Gate Management
- HO-02 — Invite Visitor
- SG-02 — Gate Verification
- VI-03 — Digital Visitor Pass

Create separate screens for important workflow steps rather than combining unrelated modules into one screen.

If generation limits prevent completing everything at once, generate one persona at a time and retain the approved global design system.

### Final instruction

Create a cohesive, premium, enterprise-ready UI/UX design for the complete V9 Release 1 application.

Prioritize usability, business workflow correctness, operational efficiency, accessibility, security and consistency.

The output should be suitable for handing over to Claude Code for full-stack Greenfield development.

Do not implement backend functionality or claim that visual prototypes enforce backend security.
