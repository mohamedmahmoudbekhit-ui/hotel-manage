# Hotel Management — Business Epics and User Stories

**Product:** Hotel Management, a multi-tenant hotel / guest-house property management system (PMS)  
**Backlog basis:** User requests in this project's conversation and the current repository code  
**Status snapshot:** 2026-12-28  
**Purpose:** A consolidated, product-facing record of requested business outcomes, acceptance criteria, and whether current code supports them.

> Status describes evidence in the current repository, not a guarantee about production data or every deployed setting. A screen or helper alone does not prove a complete business workflow. Items marked “Needs runtime verification” require a live environment check.

## Status legend

| Status | Meaning |
| --- | --- |
| **Implemented** | A connected user workflow and supporting behavior are present in current code. |
| **Partially implemented** | A meaningful part exists, but an acceptance criterion, path, or enforcement boundary is incomplete. |
| **Implemented with known issue** | Present, with the specific limitation called out in the story. |
| **Backend only** | Supporting server/data behavior exists, but the corresponding user-facing workflow was not found. |
| **Requested / not found** | Requested in the conversation; no supporting implementation was identified in the current project. |
| **Needs runtime verification** | The code does not establish actual deployed configuration, real account state, or external-service behavior. |
| **Superseded** | A later request replaced the earlier requirement; the older version is retained only for traceability. |

## Product boundary

The product manages hotel setup, room-night bookings, expenses, performance reporting, hotel team access, platform-level hotel subscriptions, and inbound/outbound iCal availability exchange. Manual bookings and monthly hotel state are stored in the hotel's state document; imported iCal reservations have their own records and local overrides. iCal is availability exchange, not a full OTA channel manager: the app does not demonstrate rate distribution, payment settlement, or control over when an OTA polls a public feed.

## Epic summary

| Epic | Business outcome | Current status |
| --- | --- | --- |
| E01 | A recognizable, configurable hotel workspace | Partially implemented |
| E02 | Safe hotel-user sign-in, activation, and recovery | Implemented, with manual link-sharing workflow |
| E03 | Separate, strongly protected Platform Console | Implemented; deployed access still needs verification |
| E04 | Tenant isolation and hotel team permissions | Partially implemented; authorization consistency needs hardening/verification |
| E05 | Platform hotel onboarding and subscription administration | Implemented for manual administration; automated lifecycle is incomplete |
| E06 | Hotel rooms, reservation channels, and operating assumptions | Partially implemented |
| E07 | Create, edit, cancel, refund, and delete bookings as reservations | Implemented with booking/overlap edge cases |
| E08 | Monthly and daily calendar operations | Implemented; operational statuses are derived, not task workflows |
| E09 | Inbound iCal imports and source reconciliation | Implemented with sync-operation gaps |
| E10 | Publish room availability through outbound iCal | Implemented for the supported manual-booking scope |
| E11 | Expenses and monthly financial assumptions | Implemented with validation and accounting-scope limitations |
| E12 | Dashboard, charts, monthly summary, and money precision | Implemented; some metric definitions/labels need review |
| E13 | Booking exports | Implemented for CSV and calendar-snapshot PDF; other report needs differ |
| E14 | Mobile-first calendar and responsive usability | Partially implemented; physical-device audit not established |
| E15 | Security finding remediation requested by the owner | Needs runtime/security-scan verification |
| E16 | Feature audit and business backlog documentation | Partially implemented / current backlog document added |

---

## E01 — Hotel workspace identity and first-time setup

### E01-S01 — Use the Hotel Management product identity

**As a hotel operator,** I want a clear, professional hotel management workspace rather than a spreadsheet-like prototype, **so that** I can use it as my day-to-day PMS.

- **Acceptance criteria:** Product-facing labels use “Hotel Management”; hotel/property name remains a separate setting; the visual hierarchy supports fast operational use.
- **Status:** **Implemented** for the product name and core workspace.
- **Evidence:** `README.md`; route titles under `src/routes/`; `src/components/app-sidebar.tsx`.

### E01-S02 — Complete first-time hotel setup

**As a hotel owner,** I want to enter my hotel name, rooms, local currency, default USD rate, and management share, **so that** the calendar and reports can use my hotel's operating assumptions.

- **Acceptance criteria:** Required hotel setup is saved before normal hotel use; at least one room is retained; new months inherit the configured defaults.
- **Status:** **Implemented**.
- **Evidence:** `src/routes/_authenticated/onboarding.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/utils.ts`.

### E01-S03 — Change the hotel name and add a logo

**As a hotel owner,** I want to edit the property name and upload a hotel logo, **so that** the workspace reflects my business.

- **Acceptance criteria:** Reject a blank hotel name; accept and display a supported image; show the saved identity in the app shell.
- **Status:** **Partially implemented.** The Settings UI changes the hotel name and logo; current state normalization does not reliably restore the logo after reload, so persistence across sessions is not confirmed.
- **Evidence:** `src/routes/_authenticated/settings.tsx`; `src/components/app-sidebar.tsx`; `src/lib/hotel/store.tsx`.

### E01-S04 — Use the app in Arabic and English

**As a user,** I want to switch between Arabic and English, **so that** I can work in my preferred language and reading direction.

- **Acceptance criteria:** Language can be switched; Arabic uses right-to-left layout and places navigation on the right; all user-facing flows are translated.
- **Status:** **Partially implemented.** A language switch and RTL layout exist, but several labels remain hard-coded in English.
- **Evidence:** `src/lib/i18n.tsx`; `src/routes/_authenticated/route.tsx`; `src/components/app-sidebar.tsx`.

### E01-S05 — Protect spreadsheet-style calculated cells

**As a hotel operator,** I want calculated values protected from accidental edits, **so that** totals stay consistent.

- **Acceptance criteria:** Users can edit allowed inputs without overwriting formulas or derived totals.
- **Status:** **Requested / not found.** This product uses app forms and derived calculations rather than editable spreadsheet formula cells.
- **Evidence checked:** `src/routes/_authenticated/`; `src/lib/hotel/`.

---

## E02 — Hotel-user authentication, invitations, and recovery

### E02-S01 — Sign in to an existing hotel account

**As an invited hotel user,** I want to sign in with my registered email and password, **so that** I can reach my hotel workspace.

- **Acceptance criteria:** Normalize email whitespace/case; show a clear invalid-credentials message and recovery path; send authenticated users without hotel access to an explanatory state.
- **Status:** **Implemented** in the login and access-gate paths. Successful access still depends on the real account credentials and active membership.
- **Evidence:** `src/routes/login.tsx`; `src/routes/_authenticated/route.tsx`; `src/lib/auth/account.functions.ts`.

### E02-S02 — Activate a hotel-owner invitation

**As a hotel owner,** I want to open a single-use invitation and set my own password, **so that** my account is activated without an email-provider dependency.

- **Acceptance criteria:** Invitation identifies the hotel; email is read-only; password and confirmation are required; password is at least eight characters with uppercase, lowercase, and number; token expires after 24 hours and cannot be reused; successful activation leads to standard login.
- **Status:** **Implemented** for the current manual-link onboarding path.
- **Evidence:** `src/routes/activate.tsx`; `src/routes/accept-invite.tsx`; `src/lib/auth/account.functions.ts`; `src/lib/admin/invite.functions.ts`.

### E02-S03 — Share and regenerate invitations manually

**As a Super Admin or Hotel Owner,** I want to copy and regenerate a pending user's invitation link, **so that** I can onboard users without sending email from the product.

- **Acceptance criteria:** Show a copyable link; regenerating invalidates the previous link; each link is single-use and expires after 24 hours.
- **Status:** **Implemented** for hotel owners and hotel staff invitations.
- **Evidence:** `src/routes/control/_shell/hotels.tsx`; `src/routes/_authenticated/users.tsx`; `src/lib/admin/invite.functions.ts`; `src/lib/team/users.functions.ts`.

### E02-S04 — Request and complete a password reset

**As a hotel user,** I want to request a reset and set a new password from a secure link, **so that** I can recover access without exposing whether an account exists.

- **Acceptance criteria:** Request acknowledgement does not disclose account existence; Super Admin can generate and manually share a single-use reset link; link expires after one hour; completion records the event and leads back to login.
- **Status:** **Implemented** as a manual support workflow; automatic email delivery is not part of the current direction.
- **Evidence:** `src/routes/forgot-password.tsx`; `src/routes/reset-password.tsx`; `src/routes/new-password.tsx`; `src/lib/auth/reset-requests.functions.ts`.

### E02-S05 — Keep customer onboarding invitation-only

**As the platform owner,** I want public registration, Google sign-in, email confirmation, OTP, and magic-link requirements removed from the hotel-owner invitation flow, **so that** the account is activated only through an administrator-issued invitation and password setup.

- **Acceptance criteria:** No public account creation path is offered; invited customer users set a password directly; ordinary hotel sign-in uses `/login`.
- **Status:** **Implemented** for the current hotel account flow; verify configured providers in the deployed auth settings before relying on environment-specific configuration.
- **Evidence:** `src/routes/login.tsx`; `src/routes/activate.tsx`; `src/routes/accept-invite.tsx`; `src/routes/auth.tsx`.

### E02-S06 — Keep activation and password-reset actions auditable

**As a platform administrator,** I want account lifecycle actions recorded, **so that** invitation, activation, and recovery events can be investigated.

- **Acceptance criteria:** Record action, target identity, timestamp, and actor where available; never expose token secrets in audit views.
- **Status:** **Implemented in supporting account/audit code; completeness of every lifecycle event needs runtime verification.**
- **Evidence:** `src/lib/auth/account.functions.ts`; `src/lib/auth/reset-requests.functions.ts`; `auth_audit_log` migrations.

---

## E03 — Separate Platform Console and Super Admin protection

### E03-S01 — Use a separate Platform Console

**As a Super Admin,** I want a separate administration area from hotel workspaces, **so that** platform operations are not mixed with customer operations.

- **Acceptance criteria:** Console is reached through the simple `/control` path; hotel-app access does not admit a platform administrator as an ordinary hotel user.
- **Status:** **Implemented in the route structure.** Separate hostnames such as `admin.domain.com` and `app.domain.com` are not shown as configured custom domains.
- **Evidence:** `src/routes/control/`; `src/routes/control/route.tsx`; `src/routes/_authenticated/route.tsx`.

### E03-S02 — Require authenticator-app MFA for Super Admins

**As a Super Admin,** I want a verified authenticator second factor and recovery codes, **so that** a password alone cannot open the platform console.

- **Acceptance criteria:** Console checks the Super Admin role and second-factor assurance; enrolled admins can verify an authenticator code and use recovery codes; recovery codes can be regenerated.
- **Status:** **Implemented in the console flow; deployed provider configuration and recovery experience need runtime verification.**
- **Evidence:** `src/routes/control/_shell/route.tsx`; `src/routes/control/login.tsx`; `src/routes/control/set-password.tsx`; `src/lib/admin/mfa.functions.ts`.

### E03-S03 — Set a first-time Super Admin password

**As an authorized Super Admin,** I want to set my password the first time I enter the console, **so that** initial access does not depend on a broken or confusing email button.

- **Acceptance criteria:** Only an allowlisted platform admin can complete the bootstrap; password setup continues into the protected console/MFA flow; bootstrap tokens are single-use.
- **Status:** **Implemented in the account and console routes; security and deployed-flow checks remain runtime verification.**
- **Evidence:** `src/routes/control/set-password.tsx`; `src/lib/admin/console-password.functions.ts`; `src/lib/auth/platform-admin.server.ts`.

### E03-S04 — Send an email confirmation on every Super Admin login

**As the platform owner,** I previously requested an email confirmation for each Super Admin login.

- **Status:** **Superseded / unresolved against later direction.** A later request selected authenticator-app MFA as the enterprise access method. The history does not say whether both email confirmation and authenticator MFA should remain required; current console evidence shows AAL2 authenticator MFA, not a per-login email confirmation requirement.
- **Evidence:** Request history; `src/routes/control/_shell/route.tsx`; `src/lib/admin/mfa.functions.ts`.

### E03-S05 — Restrict platform-admin identities to the correct account list

**As the platform owner,** I want Super Admin detection to use the intended allowlist and not block a normal hotel employee, **so that** administrator access and hotel invitations do not conflict.

- **Acceptance criteria:** Resolve platform role centrally; allowlisted Super Admins enter the console; non-admin employees remain eligible for hotel membership; ordinary hotel routes reject Super Admin sessions.
- **Status:** **Implemented in application code; deployed account membership and access have not been independently checked in this document.**
- **Evidence:** `src/lib/auth/platform-admin.server.ts`; `src/routes/control/route.tsx`; `src/routes/_authenticated/route.tsx`; `src/lib/team/users.functions.ts`.

---

## E04 — Tenant isolation and hotel team permissions

### E04-S01 — Keep each hotel's information isolated

**As a hotel user,** I want access limited to my own hotel's data, **so that** another tenant's rooms, bookings, settings, and reports remain private.

- **Acceptance criteria:** Every hotel-scoped operation resolves the caller's organization; data policies enforce tenant scope; unauthorized cross-tenant access is denied.
- **Status:** **Partially implemented.** Organization membership and tenant-scoped schema/policies are present. This document does not exercise every policy against live users or certify all routes and functions against cross-tenant access.
- **Evidence:** `src/lib/hotel/state.functions.ts`; `src/lib/hotel/calendar.functions.ts`; `src/lib/admin/orgs.functions.ts`; `supabase/migrations/`.

### E04-S02 — Invite and manage hotel staff

**As a Hotel Owner,** I want to invite, disable, reactivate, and permanently delete hotel users, **so that** I can manage who can work in my hotel.

- **Acceptance criteria:** Show team name/email/role/status; generate shareable invitations; prevent self-deletion and deleting the last active Hotel Owner; confirm irreversible deletion; revoke access immediately; record relevant actions.
- **Status:** **Implemented** for the visible management workflow and deletion guardrails; every server-side permission path should still be verified consistently.
- **Evidence:** `src/routes/_authenticated/users.tsx`; `src/lib/team/users.functions.ts`; `auth_audit_log` migrations.

### E04-S03 — Limit Booking Agents to booking work

**As a Hotel Owner,** I want a Booking Agent to work with bookings but not administration, settings, subscriptions, reports, or user management, **so that** staff access follows their job responsibilities.

- **Acceptance criteria:** Booking Agents see only permitted navigation and are redirected from blocked pages; server-side operations enforce the same restrictions.
- **Status:** **Partially implemented.** The UI and route gate restrict the visible app to `/bookings`; server-side hotel-state/calendar functions generally check active membership rather than consistently enforcing the same owner-versus-agent boundary.
- **Evidence:** `src/routes/_authenticated/route.tsx`; `src/components/app-sidebar.tsx`; `src/lib/hotel/state.functions.ts`; `src/lib/hotel/calendar.functions.ts`.

### E04-S04 — Change a current user's role

**As a Hotel Owner,** I want to change an existing user's role without deleting and re-inviting them, **so that** staff responsibilities can evolve.

- **Acceptance criteria:** Change a member between supported hotel roles with audit history and least-privilege enforcement.
- **Status:** **Requested / not found.** Role choice is available during invitation, but a separate role-change workflow was not identified.
- **Evidence checked:** `src/routes/_authenticated/users.tsx`; `src/lib/team/users.functions.ts`.

---

## E05 — Platform hotel onboarding and subscription administration

### E05-S01 — Create a pending hotel and owner invitation

**As a Super Admin,** I want to create a hotel account with an owner and subscription plan, **so that** the owner can activate a new tenant.

- **Acceptance criteria:** Capture hotel name, owner/contact details, plan, and optional notes; create a pending owner account; generate a 24-hour activation link for manual sharing.
- **Status:** **Implemented** for the create-and-share flow.
- **Evidence:** `src/routes/control/_shell/hotels.tsx`; `src/lib/admin/orgs.functions.ts`; `src/lib/admin/invite.functions.ts`.

### E05-S02 — Find and maintain hotel accounts

**As a Super Admin,** I want to search, filter, edit, suspend, reactivate, extend, and delete hotel accounts, **so that** I can administer the platform portfolio.

- **Acceptance criteria:** Search hotel/owner contact; filter subscription status; edit hotel/contact/plan/status/renewal/expiry/notes; confirm destructive hotel deletion; expose pending/active/expired owner invitation state.
- **Status:** **Implemented** for the current console workflow.
- **Evidence:** `src/routes/control/_shell/hotels.tsx`; `src/lib/admin/orgs.functions.ts`.

### E05-S03 — Track subscription plan and history

**As a Super Admin,** I want to see subscription changes and their history, **so that** I can understand plan/status changes over time.

- **Acceptance criteria:** Record old/new subscription state, actor, and timestamp; expose history from the hotel management experience.
- **Status:** **Partially implemented.** Subscription history is written/read by backend operations, but the hotel console screen does not expose a full history detail view.
- **Evidence:** `src/lib/admin/orgs.functions.ts`; subscription-history migrations; `src/routes/control/_shell/hotels.tsx`.

### E05-S04 — Monitor hotel portfolio and indicative MRR

**As a Super Admin,** I want portfolio counts and a subscription-revenue estimate, **so that** I can monitor platform growth.

- **Acceptance criteria:** Show hotel totals and active/trial/expired/suspended counts; identify MRR as an estimate based on plan settings, not collected payments.
- **Status:** **Implemented** as platform summary/estimate; this is not payment collection or revenue recognition.
- **Evidence:** `src/routes/control/_shell/index.tsx`; `src/lib/admin/orgs.functions.ts`.

### E05-S05 — Notify operators about upcoming expiry and renewals

**As a platform operator and Hotel Owner,** I want expiry reminders before a subscription lapses, **so that** access interruptions can be prevented.

- **Acceptance criteria:** Alert Super Admin for accounts expiring within seven days; inform hotel admin before renewal; expired status/access behavior follows the date policy.
- **Status:** **Requested / not found for automated notifications.** The current app supports manually changing subscription dates/status. Passing an expiry date is not evidenced as automatically changing status or sending notices.
- **Evidence checked:** `src/routes/control/_shell/hotels.tsx`; `src/lib/admin/orgs.functions.ts`; `src/routes/_authenticated/route.tsx`.

### E05-S06 — Collect subscription payments and renew automatically

**As the platform owner,** I want payment collection and automatic renewal tied to subscriptions, **so that** billing can operate without manual status changes.

- **Status:** **Requested / not found.** Plan pricing and MRR estimates exist, but no payment gateway, invoices, or automated renewal workflow was identified.
- **Evidence checked:** `src/routes/control/`; `src/lib/admin/`.

---

## E06 — Rooms, reservation channels, and hotel settings

### E06-S01 — Add and remove rooms

**As a Hotel Owner,** I want to maintain the rooms used by my calendar, **so that** bookings and reports match my property.

- **Acceptance criteria:** Prevent duplicate exact room names; retain at least one room; new rooms appear in monthly data and integration setup.
- **Status:** **Partially implemented.** Add/remove is present; deleting a room does not clean up historical bookings or its relational calendar-integration room record. A room-rename workflow was not found.
- **Evidence:** `src/routes/_authenticated/settings.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/calendar.functions.ts`.

### E06-S02 — Add and manage reservation channels

**As a Hotel Owner,** I want to add channels such as Airbnb, Booking, Offline, and other sources with a color and currency, **so that** each booking is attributed and reported correctly.

- **Acceptance criteria:** Configure channel name, color, and currency; show color throughout the app; channel totals feed all relevant calculations; protect the last remaining channel from removal.
- **Status:** **Partially implemented.** Add/edit/remove and color propagation exist; supported currency choices are LOCAL or USD (not arbitrary per-channel currencies), and changing/removing a channel may change how older records are displayed or attributed.
- **Evidence:** `src/routes/_authenticated/settings.tsx`; `src/lib/hotel/types.ts`; `src/lib/hotel/utils.ts`.

### E06-S03 — Set monthly exchange and management assumptions

**As a Hotel Owner,** I want default and month-specific USD rates and management percentages, **so that** financial figures can reflect the hotel's agreed assumptions.

- **Acceptance criteria:** New months inherit defaults; current month assumptions can be changed independently; existing months are not silently rewritten when defaults change.
- **Status:** **Implemented**.
- **Evidence:** `src/routes/_authenticated/settings.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/utils.ts`.

### E06-S04 — Connect a live exchange-rate provider

**As a Hotel Owner,** I want exchange rates refreshed from a provider, **so that** USD conversion does not depend only on manual entry.

- **Status:** **Requested / not found.** Rates are configurable manually; no live rate provider was identified.
- **Evidence checked:** `src/routes/_authenticated/settings.tsx`; `src/lib/hotel/`.

---

## E07 — Reservation creation, editing, statuses, and deletion

### E07-S01 — Add a booking from a calendar slot or date-range form

**As a hotel operator,** I want to create a booking by selecting a room, check-in/out, channel, total price, guest information, and note, **so that** the correct nights appear on the calendar.

- **Acceptance criteria:** Support direct empty-slot creation and a general Add Booking form; use the selected channel's currency; checkout date is excluded from occupied/revenue nights; display the channel color; split total across stayed nights; allow notes and guest name.
- **Status:** **Implemented** for both entry paths and the booking form.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/utils.ts`.

### E07-S02 — Edit a multi-night reservation as one booking

**As a hotel operator,** I want to open one multi-night reservation and edit one total price, room, dates, channel, status, guest information, and notes, **so that** I do not have to edit each calendar night separately.

- **Acceptance criteria:** Preserve stable booking identity; date changes preserve the entered total and recalculate per-night allocation; nightly amounts sum back to the total; calendar still renders separate night cells.
- **Status:** **Implemented** for the whole-booking edit workflow and cent-remainder distribution. Conflict handling can skip occupied destination nights after original nights are cleared, so move/edit edge cases need additional hardening.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/utils.ts`.

### E07-S03 — Prevent or explicitly manage booking overlaps

**As a hotel operator,** I want to avoid accidental double booking while still being able to create a replacement when appropriate, **so that** room availability stays understandable.

- **Acceptance criteria:** Detect occupied room-nights; explain conflicts; only permit intentional overlap/replacement; preserve each reservation as an independent booking.
- **Status:** **Partially implemented.** The UI/store support replacement/overlap cases, but manual creation is not an all-or-nothing conflict transaction and does not consistently check imported reservations before writes.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/calendar.functions.ts`.

### E07-S04 — Record guest details and internal notes

**As a hotel operator,** I want to save a guest name and an internal note on a booking, **so that** staff have the context they need without cluttering the calendar.

- **Acceptance criteria:** Save and edit both fields; calendar shows a small note indicator when a note exists; guest name is shown before note in Daily View.
- **Status:** **Implemented** for manual booking details and the requested visual cues.
- **Evidence:** `src/lib/hotel/types.ts`; `src/routes/_authenticated/bookings.tsx`; `src/components/daily-view.tsx`.

### E07-S05 — Use one booking status control

**As a hotel operator,** I want one Status dropdown for Confirmed, Canceled, No Show / Early Departure, and Canceled with Refund, **so that** every reservation has one clear lifecycle state.

- **Acceptance criteria:** Persist status across reloads; default to Confirmed; status applies to the whole reservation; calendar identifies refunded bookings as “Refunded.”
- **Status:** **Implemented** for manual bookings and imported overrides; legacy status data is normalized by the shared status rules.
- **Evidence:** `src/lib/hotel/types.ts`; `src/lib/hotel/utils.ts`; `src/lib/hotel/store.tsx`; `src/routes/_authenticated/bookings.tsx`.

### E07-S06 — Apply refund adjustments without double-counting booking revenue

**As a hotel operator,** I want to record whether a refund went to the guest or host and its amount, **so that** revenue reflects only the signed refund adjustment for a refunded booking.

- **Acceptance criteria:** Refund amount is positive; “to guest” is negative and “to host” positive; refunded booking's original revenue is excluded; refunded bookings do not occupy rooms; no actual payment transfer is implied.
- **Status:** **Implemented** in the calculation and status model; this records accounting adjustments only, not a money movement.
- **Evidence:** `src/lib/hotel/utils.ts`; `src/lib/hotel/store.tsx`; `src/lib/hotel/types.ts`.

### E07-S07 — Replace a no-show or early-departure booking

**As a hotel operator,** I want to create a replacement booking after marking the original No Show / Early Departure, **so that** later nights can be resold without erasing the original record.

- **Acceptance criteria:** Offer replacement only after the original status is saved; prefill room/check-in where appropriate; keep original and replacement independent for finance and calendar display.
- **Status:** **Partially implemented.** Replacement/overlap flows are present, but code review does not establish every requested prerequisite and accounting edge case end-to-end.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/store.tsx`.

### E07-S08 — Delete a complete reservation

**As a hotel operator,** I want Delete to remove every night of the selected multi-day reservation, **so that** I cannot accidentally delete only one day of a stay.

- **Acceptance criteria:** Confirmation clearly names whole-booking scope/date range; all nights matching the stable booking ID are removed, including across month boundaries; imported records are not deleted through the manual booking action.
- **Status:** **Implemented** for manual whole-booking deletion.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/store.tsx`.

### E07-S09 — Keep reservation history and undo actions

**As a hotel operator,** I want a recoverable booking history and an undo path, **so that** accidental deletion or edits can be reviewed and reversed.

- **Status:** **Requested / not found.** Manual bookings are held in monthly hotel state; a full reservation version history and undo workflow were not identified.
- **Evidence checked:** `src/lib/hotel/store.tsx`; `src/lib/hotel/types.ts`.

---

## E08 — Monthly and daily calendar operations

### E08-S01 — View monthly room availability and reservations

**As a hotel operator,** I want a month grid organized by room and day, **so that** I can scan availability and reservation spans.

- **Acceptance criteria:** Show room rows and date cells; use channel colors and nightly price; distinguish unrelated bookings even on adjacent dates; preserve stable multi-night booking identity and separate overlap lanes.
- **Status:** **Implemented** in the current calendar rendering.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/types.ts`.

### E08-S02 — Keep room labels visible while scrolling

**As a hotel operator,** I want the room row/column labels to stay visible while scrolling through dates, **so that** I know which room I am reading.

- **Status:** **Implemented** in the monthly calendar presentation.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`.

### E08-S03 — Switch to a daily room-operations view

**As a hotel operator,** I want a Daily View with a room number/name and an operational status, **so that** I can quickly see each room's day state.

- **Acceptance criteria:** Daily status priority is Turnover → Check-in → Check-out → Occupied → Vacant; show guest name before note; these are derived calendar labels, not actual check-in/out or housekeeping tasks.
- **Status:** **Implemented** as a derived display.
- **Evidence:** `src/components/daily-view.tsx`; `src/routes/_authenticated/bookings.tsx`.

### E08-S04 — Open booking details in a suitable panel

**As an operator,** I want booking details in a right-side drawer on desktop and a bottom sheet on mobile, **so that** I retain calendar context.

- **Status:** **Implemented** in the responsive booking-details pattern.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/components/ui/sheet.tsx`.

### E08-S05 — Highlight today's date

**As an operator,** I want today's date highlighted only in the actual current month, **so that** I can locate today without confusing it with channel styling.

- **Status:** **Implemented** in monthly calendar day cells.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`.

### E08-S06 — Distinguish reservations that overlap or touch

**As an operator,** I want each reservation to remain a distinct block, **so that** adjacent stays are never mistaken for one continuous stay.

- **Acceptance criteria:** Group strictly by booking ID; assign stable vertical lanes across nights; retain clear start/middle/end borders and status styling.
- **Status:** **Implemented** for the stable lane-based calendar logic. The historical request for equal-width side-by-side overlap blocks conflicts with later stacking language; independent identity is the consistent requirement, exact overlap layout remains open.
- **Evidence:** `src/routes/_authenticated/bookings.tsx` (`lanesByRoom` and booking identity usage).

### E08-S07 — Keep operational status separate from finance and monthly visuals

**As an operator,** I want room-operation status priority confined to Daily View, **so that** the monthly booking visualization and financial rules remain unchanged.

- **Status:** **Implemented** as a Daily View-only display rule; the status values themselves are derived from booking dates.
- **Evidence:** `src/components/daily-view.tsx`; `src/routes/_authenticated/bookings.tsx`.

---

## E09 — Inbound iCal integrations and imported reservations

### E09-S01 — Configure multiple external calendars for a room

**As a Hotel Owner,** I want multiple named iCal sources per room, **so that** reservations from more than one external calendar can block PMS availability.

- **Acceptance criteria:** Store source name, platform, iCal URL, room, active state, mapped channel/color, and sync status/timestamps; allow add/edit/delete; do not merge sources solely because dates or UIDs match across sources.
- **Status:** **Implemented** for source management and source-scoped records.
- **Evidence:** `src/components/calendar-integrations.tsx`; `src/lib/hotel/calendar.functions.ts`; `src/lib/hotel/calendar-sync.server.ts`; migrations for `rooms` and `calendar_sources`.

### E09-S02 — Validate and test an iCal connection before relying on it

**As a Hotel Owner,** I want URL validation, safe fetching, a connection test, and a preview, **so that** I can diagnose a bad calendar link before importing it.

- **Acceptance criteria:** Validate likely iCal URL; block private/internal hosts and unsafe redirects; test fetch and parse without persistence; display sample upcoming events and meaningful errors.
- **Status:** **Implemented** in the source setup/test workflow.
- **Evidence:** `src/lib/ical/fetch.server.ts`; `src/lib/ical/parse.ts`; `src/lib/hotel/calendar.functions.ts`; `src/components/calendar-integrations.tsx`.

### E09-S03 — Reconcile each source against its current feed

**As an operator,** I want a valid feed's current state to create, update, and remove only that source's imported reservations, **so that** changed dates and cancellations do not create stale or duplicate blocks.

- **Acceptance criteria:** Match stable external UID within source; update existing UID records when dates/details change; delete records absent from a successful feed; handle external unavailable blocks; never touch manual PMS bookings or another source; failed fetch/parse does not delete existing data.
- **Status:** **Implemented** in source-scoped reconciliation; a database-write failure after partial writes can still leave a partially reconciled source.
- **Evidence:** `src/lib/hotel/calendar-sync.server.ts`; `src/lib/ical/parse.ts`; `docs/feature-audit/03-ical.md`.

### E09-S04 — Manually sync and review sync results

**As a Hotel Owner,** I want to sync one or all sources and see last sync/error history, **so that** I can confirm whether a feed is healthy.

- **Acceptance criteria:** Manual sync reports imported/changed/removed or error status; source shows last sync/success/error; recent sync log is readable.
- **Status:** **Implemented** for the user-triggered path and logs.
- **Evidence:** `src/lib/hotel/calendar.functions.ts`; `src/components/calendar-integrations.tsx`; `calendar_sync_logs` migrations.

### E09-S05 — Synchronize feeds automatically

**As a hotel operator,** I want active sources refreshed automatically (latest requested cadence: every five minutes), **so that** availability stays current without manual intervention.

- **Acceptance criteria:** Schedule a server-side sync; run only active sources; failed sources preserve last good state and log errors; app refreshes its imported reservation view after updates.
- **Status:** **Needs runtime verification.** A public scheduled-sync handler exists and the UI has imported-data refresh logic, but a five-minute scheduler definition was not found in migrations. Cron configuration in the hosted environment cannot be asserted from repository code.
- **Evidence:** `src/routes/api/public/hooks/sync-ical.ts`; `src/lib/hotel/calendar-sync.server.ts`; `src/routes/_authenticated/bookings.tsx`; `docs/feature-audit/03-ical.md`.

### E09-S06 — Edit imported reservation details without changing the source feed

**As an operator,** I want to set a local price, internal note, channel, and status for an imported reservation, **so that** external calendar data remains intact while the PMS has useful financial context.

- **Acceptance criteria:** Save local override separately; do not change provider UID/dates/original event data; apply mapped channel currency/color and optional local override; override survives routine sync while the source reservation remains present.
- **Status:** **Implemented** for separate imported-reservation overrides.
- **Evidence:** `src/lib/hotel/calendar.functions.ts`; `src/lib/hotel/utils.ts`; `src/components/calendar-integrations.tsx`; `ical_reservation_overrides` migrations.

### E09-S07 — Make imports part of hotel reporting

**As an operator,** I want imported reservations to affect occupancy and, when priced, revenue and channel reports, **so that** the dashboard reflects the whole inventory.

- **Acceptance criteria:** Merge imports into monthly analytics; apply the same booking statuses, channel mapping, date-night, and refund rules; a missing imported price does not invent revenue.
- **Status:** **Implemented** in shared analytics paths; imports without a price override contribute zero ordinary revenue while still affecting occupancy.
- **Evidence:** `src/lib/hotel/utils.ts`; `src/routes/_authenticated/index.tsx`; `src/routes/_authenticated/charts.tsx`; `src/routes/_authenticated/summary.tsx`.

### E09-S08 — Pause, hide, or remove imported items safely

**As an operator,** I want to pause a source or hide an unwanted imported item without confusing that action with a provider cancellation, **so that** local display choices do not rewrite external data.

- **Acceptance criteria:** Pausing stops source fetches; hiding affects local display only; deleting a source removes its imported records; user understands whether a local override will survive removal/reappearance.
- **Status:** **Partially implemented.** Inactive sources are skipped and imported items can be hidden; hidden entries do not have a discovered unhide path, inactive feeds are not reconciled, and feed deletions cascade-delete overrides.
- **Evidence:** `src/lib/hotel/calendar-sync.server.ts`; `src/lib/hotel/calendar.functions.ts`; `docs/feature-audit/03-ical.md`.

---

## E10 — Outbound room availability feeds

### E10-S01 — Publish one secure iCal feed per room

**As a Hotel Owner,** I want a unique tokenized calendar link for each room, **so that** an external channel can read PMS availability.

- **Acceptance criteria:** Public read-only `.ics` link; copy/preview/regenerate controls; invalid token is not found; regenerating invalidates the old token.
- **Status:** **Implemented** for the current per-room feed workflow.
- **Evidence:** `src/components/ical-export.tsx`; `src/routes/api/public/ical/$roomId/{$token}[.]ics.ts`; `src/lib/ical/export.server.ts`; `src/lib/hotel/calendar.functions.ts`.

### E10-S02 — Reflect the latest supported PMS availability in every feed read

**As a hotel operator,** I want a feed to show current room availability after a PMS booking/block/cancellation/deletion, **so that** an OTA's next calendar fetch sees current state.

- **Acceptance criteria:** Endpoint reads current persisted state; responses disable stale caching; feed includes supported blocking manual bookings and excludes canceled/refunded stays; existing tokens and inbound sync remain unchanged.
- **Status:** **Implemented** for live, no-cache reads of the supported manual-booking scope. The PMS cannot force external channels to poll immediately, and imported reservations are deliberately excluded to avoid feedback loops.
- **Evidence:** `src/lib/ical/export.server.ts`; `src/routes/api/public/ical/$roomId/{$token}[.]ics.ts`; `docs/feature-audit/03-ical.md`.

### E10-S03 — Publish external/imported reservations to other OTAs

**As a hotel operator,** I want imported OTA reservations redistributed to other connected calendars, **so that** channels stay synchronized with each other.

- **Status:** **Requested / not found; excluded by current design.** Outbound iCal intentionally exports manual PMS bookings only to avoid feeding an external booking back into its source/other channels. A complete OTA channel manager would be a separate feature.
- **Evidence:** `src/lib/ical/export.server.ts`; `docs/feature-audit/03-ical.md`.

---

## E11 — Expenses and monthly financial assumptions

### E11-S01 — Record and maintain monthly expenses

**As a hotel operator,** I want to add, edit, and delete expense items, **so that** monthly net results include operating costs.

- **Acceptance criteria:** Expense has label, amount, and optional date; monthly total is the sum of item amounts; selected month controls the list and total.
- **Status:** **Partially implemented.** Add/edit/delete and totals exist; editing does not apply the same positive-amount/nonempty-label validation as add, and an entered date can differ from the selected month while the item remains attached to that month.
- **Evidence:** `src/routes/_authenticated/expenses.tsx`; `src/components/expense-breakdown.tsx`; `src/lib/hotel/store.tsx`; `src/lib/hotel/utils.ts`.

### E11-S02 — Put expense entry before the expense list

**As a hotel operator,** I want total expenses and month selection first, then the Add Expense form, then the expense list, **so that** the page's main action is easy to find.

- **Status:** **Implemented** in the current Expenses page ordering.
- **Evidence:** `src/routes/_authenticated/expenses.tsx`; `src/components/expense-breakdown.tsx`.

### E11-S03 — Calculate net and management/owner shares

**As a hotel owner,** I want net revenue and management/owner shares calculated using the selected month's rates and percentage, **so that** I can review the settlement basis.

- **Acceptance criteria:** Net = revenue minus expenses; management share uses the month's percentage; owner share is the remainder; values do not imply an actual payout or approval.
- **Status:** **Implemented** as a calculation only. No payout, close, approval, or settlement ledger was found.
- **Evidence:** `src/lib/hotel/utils.ts`; `src/routes/_authenticated/index.tsx`; `src/routes/_authenticated/summary.tsx`.

### E11-S04 — Add a real payment and expense settlement workflow

**As a hotel owner,** I want to track payments, deposits, invoices, taxes, and cash reconciliation, **so that** the PMS can manage money movement as well as calculate revenue.

- **Status:** **Requested / not found.** Refund fields and revenue calculations do not represent payment processing or a settlement ledger.
- **Evidence checked:** `src/lib/hotel/`; `src/routes/_authenticated/`.

---

## E12 — Dashboard, charts, summary, and exact money calculations

### E12-S01 — Review monthly hotel KPIs

**As a hotel operator,** I want revenue, occupancy, booking counts, average revenue, best room, empty days, expenses, and owner/management shares, **so that** I can understand the selected month quickly.

- **Status:** **Implemented with known metric-definition issue.** Dashboard KPIs include manual and imported bookings. Current `bookingsCount` is based on non-cancelled nightly entries, not distinct reservations; `average revenue per booking` uses that same count.
- **Evidence:** `src/routes/_authenticated/index.tsx`; `src/lib/hotel/utils.ts`.

### E12-S02 — Compare channels, rooms, and occupancy over time

**As a hotel operator,** I want charts for channel mix/revenue, room revenue, and occupancy trend, **so that** I can compare performance.

- **Status:** **Implemented.** Chart calculation currently reads monthly hotel analytics; missing months are not evidenced as automatically filled with empty values.
- **Evidence:** `src/routes/_authenticated/charts.tsx`; `src/lib/hotel/utils.ts`.

### E12-S03 — Compare monthly summary results

**As a hotel owner,** I want a month-by-month summary of revenue, booking count, occupancy, net, and change from the prior stored month, **so that** I can see trends.

- **Status:** **Implemented** for stored months; the booking-count definition follows the nightly-entry metric described above.
- **Evidence:** `src/routes/_authenticated/summary.tsx`; `src/lib/hotel/utils.ts`.

### E12-S04 — Preserve money precision through financial aggregation

**As a hotel owner,** I want raw booking, expense, and refund values summed before display formatting, **so that** totals such as 15.64 + 10.05 display as 25.69 rather than a rounded intermediate result.

- **Acceptance criteria:** Preserve source precision; aggregate before final formatting; use the same method for dashboard, channel, room, charts, monthly summary, expenses, net, refunds, and exports; historical values are recomputed from originals rather than rewritten.
- **Status:** **Implemented in current calculation/formatting code.** `computeMonthTotals` sums unrounded values, `formatCurrency` displays two decimal places, and chart/export paths use raw amounts. The requested examples should still be exercised through the live month data for end-to-end confidence.
- **Evidence:** `src/lib/hotel/utils.ts`; `src/routes/_authenticated/charts.tsx`; `src/routes/_authenticated/summary.tsx`; `src/lib/hotel/export.ts`; `.lovable/plan/exact-money-totals-no-early-rounding-2026-09-04.md`.

### E12-S05 — Show channel revenue in native currency with local equivalent

**As an operator,** I want each foreign-currency channel's native revenue as the primary figure and the EGP/local equivalent second, **so that** I can read both the channel amount and its local impact.

- **Status:** **Implemented** for the dashboard's USD channel display when the hotel's local currency is different; live exchange rates are not integrated.
- **Evidence:** `src/routes/_authenticated/index.tsx`; `src/lib/hotel/utils.ts`.

### E12-S06 — Define business metrics as distinct bookings where needed

**As an owner,** I want booking-count and average-per-booking metrics to mean distinct reservations rather than occupied booking-nights, **so that** KPIs match ordinary business language.

- **Status:** **Requested / metric-definition gap.** Current implementation counts non-canceled nightly entries. A product decision is needed on whether historical dashboard counts should change.
- **Evidence:** `src/lib/hotel/utils.ts` (`computeMonthTotals`).

---

## E13 — Booking exports

### E13-S01 — Export filtered bookings to Excel-friendly CSV

**As an operator,** I want to export bookings matching my date, room, and channel filters, **so that** I can work with the selected records outside the app.

- **Acceptance criteria:** CSV is Excel-friendly; filters match the visible selection; include booking dates, room, source/channel, status, nights, currency, and amount.
- **Status:** **Partially implemented.** CSV generation and filters exist; manual guest-name output uses the first line of notes rather than the dedicated guest-name field, and guest-count remains a placeholder.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/export.ts`.

### E13-S02 — Export the visible calendar as a PDF snapshot

**As an operator,** I want Export → PDF to capture only the visible filtered calendar, **so that** the PDF matches the calendar I am currently viewing.

- **Acceptance criteria:** Respect month, Monthly/Daily view, date/source/room filters; retain room/day structure, booking blocks, colors, prices/currencies, borders, and “Refunded”; omit app navigation and unrelated controls; paginate tall calendars.
- **Status:** **Implemented in the current Bookings page wiring** as a DOM snapshot export. The wrapper currently contains calendar-view content and the monthly legend; exact exclusion of every unrelated element should be confirmed for each responsive/view state.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/export.ts` (`exportCalendarSnapshotPdf`).

### E13-S03 — Generate a separate tabular landscape booking PDF

**As an operator,** I previously requested a professional landscape report with hotel, period, and table.

- **Status:** **Superseded for the Bookings page action.** The later explicit requirement is a calendar-only visual snapshot, not a generic table. A separate report PDF helper may exist but is not the current Bookings PDF behavior.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/lib/hotel/export.ts`.

---

## E14 — Mobile calendar and responsive experience

### E14-S01 — Use a compact two-level monthly calendar on phones

**As a mobile user,** I want to scan rooms in a two-column overview, select one room, then use a full-size interactive room calendar, **so that** I can manage availability without zooming out.

- **Acceptance criteria:** Overview uses two room cards per row and color-only monthly availability; select a room to open the full calendar; occupied day opens booking details; empty day opens Add Booking with room/date filled; preserve month and existing business rules.
- **Status:** **Implemented** in the mobile calendar path.
- **Evidence:** `src/routes/_authenticated/bookings.tsx` (`MobileRoomCalendar` and room overview path); `src/hooks/use-mobile.tsx`.

### E14-S02 — Use a card layout for Daily View on phones

**As a mobile user,** I want daily room information in readable cards rather than a wide table, **so that** I can use it without horizontal scrolling.

- **Status:** **Implemented** in the Daily View mobile presentation.
- **Evidence:** `src/components/daily-view.tsx`.

### E14-S03 — Keep drawers and sheets within the phone viewport

**As a mobile user,** I want booking sheets to fit the screen width, stay within roughly 90–95% of screen height, and scroll internally, **so that** form fields and actions remain reachable.

- **Status:** **Partially implemented.** Responsive drawer/bottom-sheet behavior and internal scrolling are present; physical device and safe-area behavior have not been certified across all requested devices.
- **Evidence:** `src/routes/_authenticated/bookings.tsx`; `src/components/ui/sheet.tsx`; `src/hooks/use-mobile.tsx`.

### E14-S04 — Close mobile navigation after selecting a destination

**As a mobile user,** I want the sidebar drawer to close after I choose any navigation item, **so that** the destination page is immediately usable.

- **Status:** **Implemented** on route change.
- **Evidence:** `src/components/app-sidebar.tsx`.

### E14-S05 — Prevent horizontal overflow across the application

**As a mobile user,** I want all existing screens usable from 320px to 430px without zooming, hidden content, or page-level horizontal overflow, **so that** the same workflows work on real devices.

- **Acceptance criteria:** Fix root viewport/min-width/flex causes; do not use body-level `overflow-x: hidden` as a workaround; keep touch targets and text readable; preserve desktop/tablet behavior.
- **Status:** **Partially implemented.** Multiple layout corrections were made; the project has not established a current physical-device audit for every screen and breakpoint.
- **Evidence:** `src/styles.css`; `src/components/app-sidebar.tsx`; `src/routes/_authenticated/`; `src/components/daily-view.tsx`.

### E14-S06 — Collapse booking filters by default

**As an operator on desktop, tablet, or mobile,** I want the filter area collapsed until needed, **so that** the calendar receives more space.

- **Status:** **Implemented** with an active-filter indicator.
- **Evidence:** `src/routes/_authenticated/bookings.tsx` (`filtersOpen`, `filtersActive`).

### E14-S07 — Certify specific real devices and tablet/desktop widths

**As the product owner,** I want a responsive audit on named iPhone, Android, tablet, laptop, and desktop sizes, **so that** apparent DevTools success does not conceal physical-device overflow.

- **Acceptance criteria:** Test at 320–430px phones, tablet, and 1440px+; include actual device/browser behavior and report remaining exceptions.
- **Status:** **Requested / not verified.** Current code inspection and preview checks do not certify every physical device.
- **Evidence:** User-request history; no complete device-test report was found in the repository.

---

## E15 — Security scan remediation requests

### E15-S01 — Remediate only the explicitly named security findings

**As the platform owner,** I want requested scan findings fixed without changing or ignoring unrelated findings, **so that** remediation is scoped and reviewable.

- **Acceptance criteria:** For each request, address only the enumerated `internal_id` values and record the disposition in the security finding manager; do not imply completion from an assistant summary alone.
- **Status:** **Needs runtime/security-scan verification.** Current source/migration evidence and the latest scan-result disposition were not queried as part of this backlog document.
- **Requested finding IDs across the history:**
  - `ical_url_ssrf`
  - `sync_ical_public_key`
  - `SUPA_anon_security_definer_function_executable`
  - `SUPA_authenticated_security_definer_function_executable`
  - `organization_invitations_missing_select_policy`
  - `storage_objects_no_rls_policies`
  - `organization_invitations_missing_select_scope`
  - `subscription_plans_public_read`
  - `SUPA_auth_leaked_password_protection`
  - `organization_invitations_no_delete_super_admin_check`
  - `password_reset_requests_no_self_read`
- **Evidence:** Request history; security-related migration/function locations under `supabase/migrations/` and `src/lib/`.

---

## E16 — Product audit and backlog documentation

### E16-S01 — Maintain a code-based feature audit

**As the product owner,** I want an audit describing what the PMS actually does, including flows, edge cases, roles, mobile differences, and limitations, **so that** planning is grounded in the current product.

- **Acceptance criteria:** Tie implementation claims to code read during the audit; distinguish code evidence from runtime claims; list gaps and tests; document booking and iCal lifecycles in depth.
- **Status:** **Partially implemented.** `docs/feature-audit/00-overview.md` and `docs/feature-audit/03-ical.md` exist, but the overview points to several audit parts that are not present in the repository.
- **Evidence:** `docs/feature-audit/00-overview.md`; `docs/feature-audit/03-ical.md`; `.lovable/plan/complete-feature-audit-documentation-only-2026-08-18.md`.

### E16-S02 — Keep a combined business epic and story backlog with status

**As the product owner,** I want current capabilities and historical feature requests consolidated into epics/stories with implementation status, **so that** I can see shipped scope and remaining work together.

- **Acceptance criteria:** Deduplicate repeated requests; show user story, concise acceptance criteria, status, evidence, and superseded conflicts; do not treat prior assistant claims as proof.
- **Status:** **Implemented by this document.**
- **Evidence:** `docs/BUSINESS_EPICS_AND_STORIES.md`.

---

## Requested scope not found as a standalone product area

These are not current epic commitments because no complete workflow was specified or implementation was found:

| Area | Current repository finding |
| --- | --- |
| Guest CRM and reusable guest profiles | Not found. Booking guest names/notes exist, but no guest directory or stay-history workflow. |
| Actual front-desk check-in/check-out | Not found. Daily statuses are derived from reservation dates, not operational check-in actions. |
| Housekeeping, maintenance, and work orders | Not found. |
| Deposits, invoices, taxes, and payment gateway | Not found. Revenue/refund calculations are not payments. |
| Room types, rate plans, seasonal pricing, and OTA inventory/rate API | Not found. iCal exchanges availability only. |
| Automatic subscription payment, renewal, and expiry notification | Not found as an end-to-end workflow. |
| Live foreign-exchange-rate service | Not found; rates are manually configured. |
| Direct booking engine | Not found. |

## Historical decisions, superseded requests, and one-off operations

- **Product name:** “7 Heaven” was later replaced by **Hotel Management** as the web-app name.
- **Hotel-user onboarding:** Email confirmation/provider-based flows were superseded by invitation-only manual links and password activation; public registration and Google authentication were requested for removal.
- **Super Admin step-up:** Per-login email confirmation was requested before the later authenticator-app MFA architecture. Whether both are desired remains unresolved.
- **Booking statuses:** Status was initially removed from booking details, then later reintroduced as one Status dropdown with Confirmed, Canceled, No Show / Early Departure, and Canceled with Refund.
- **PDF export:** A report-style booking PDF request was superseded by the calendar-only snapshot requirement for the Bookings page's PDF action.
- **Booking deletion/editing:** Earlier per-day actions were superseded by whole-reservation edit and delete behavior for multi-night bookings.
- **Calendar layout:** Adjacent dates must remain distinct unless they share a stable booking ID. Historical equal-width overlap and stacking requests differ on exact lane presentation; preserve booking identity while final visual preference remains open.
- **iCal checkout boundary:** Use the explicit business rule “nights = checkout − check-in”; checkout day is not an occupied night. Some historical imported-block wording described end dates less precisely.
- **Data preservation:** Repeated requests say existing features and account data should remain unchanged. A one-time request to remove hotel records and restart onboarding is not a permanent application behavior; database completion of that operation is not inferred here.
- **Export details:** The current Bookings PDF is a calendar snapshot, not the separate tabular report requested earlier. CSV guest-name and guest-count details remain listed as gaps above.

## Source map for product evidence

| Business area | Main current-code evidence |
| --- | --- |
| Customer auth and route access | `src/routes/login.tsx`, `src/routes/activate.tsx`, `src/routes/forgot-password.tsx`, `src/routes/reset-password.tsx`, `src/routes/_authenticated/route.tsx`, `src/lib/auth/` |
| Platform console and hotel accounts | `src/routes/control/`, `src/lib/admin/` |
| Hotel setup and settings | `src/routes/_authenticated/onboarding.tsx`, `src/routes/_authenticated/settings.tsx`, `src/lib/hotel/store.tsx` |
| Bookings and calendar | `src/routes/_authenticated/bookings.tsx`, `src/components/daily-view.tsx`, `src/lib/hotel/store.tsx`, `src/lib/hotel/types.ts` |
| Inbound/outbound iCal | `src/components/calendar-integrations.tsx`, `src/components/ical-export.tsx`, `src/lib/hotel/calendar-sync.server.ts`, `src/lib/ical/`, `src/routes/api/public/`, `docs/feature-audit/03-ical.md` |
| Dashboard/finance/reporting | `src/routes/_authenticated/index.tsx`, `src/routes/_authenticated/charts.tsx`, `src/routes/_authenticated/summary.tsx`, `src/routes/_authenticated/expenses.tsx`, `src/lib/hotel/utils.ts`, `src/lib/hotel/export.ts` |
| Team roles | `src/routes/_authenticated/users.tsx`, `src/lib/team/users.functions.ts`, `src/routes/_authenticated/route.tsx` |
| Data and access policies | `supabase/migrations/`, `src/lib/hotel/state.functions.ts`, `src/lib/hotel/calendar.functions.ts` |

## Recommended next validation work

1. Verify all database policy and server-function authorization paths, especially Booking Agent writes and cross-tenant access.
2. Verify the deployed five-minute iCal scheduler and inspect its recent success/failure logs.
3. Exercise real booking flows for cross-month edits, overlapping manual/imported stays, full-booking deletion, status/refund persistence, and exact total-to-night distribution.
4. Confirm the Dashboard's booking-count and average-per-booking definitions with the product owner before changing their metric semantics.
5. Test PDF output in Monthly/Daily and mobile/desktop views, including whether the monthly legend should remain in the snapshot.
6. Complete a physical-device responsive pass and fix the known hotel-logo reload persistence gap.
7. Retrieve current scan findings and dispositions before claiming the requested security finding set is fully resolved.