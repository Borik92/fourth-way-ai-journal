# 2026-12-29 — Admin Settings New Student Form Email Reminders

## Summary
Added a per-user **Notifications** section in Admin Settings allowing any authenticated admin user to opt in to email reminders with their chosen email address whenever a new student submits the public registration form.

## Changes

### Backend (`fourth-way-server`)
- **Member Schema & Migration** (`admin.entity.ts`, `app.module.ts`): Added `notify_new_student_form` (`boolean`, default `false`) and `notification_email` (`varchar(255)`, nullable) columns to `member` along with idempotent pre-sync `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements for `DB_SYNCHRONIZE=false` production deployments.
- **Notification Preferences API** (`auth.controller.ts`, `auth.service.ts`, `update-notification-settings.dto.ts`):
  - Added `GET /api/auth/notifications` and `PUT /api/auth/notifications` protected by `JwtAuthGuard` and `TwoFactorGuard` (available to all authenticated admin roles).
  - Validates and normalizes `notificationEmail` (trimmed/lowercased, required when reminders are enabled, valid email format whenever provided).
- **Non-Blocking Submission Reminders** (`new-student-form.module.ts`, `new-student-form.service.ts`, `new-student-form-mail.service.ts`):
  - After saving a public submission in `submitPublicForm`, asynchronously queries active (`deleted = false`, `disabled = false`) members with `notifyNewStudentForm = true`, deduplicates their emails, and sends a formatted HTML + plain-text reminder email (with `MM.DD.YYYY` dates and direct Admin link) via `NewStudentFormMailService.sendNewSubmissionReminder` (using `bcc` when multiple users subscribe).
  - Delivery errors or missing SMTP credentials are logged and never block or fail the student's public submission.

### Admin (`fourth-way-admin`)
- **Settings Navigation & Route** (`settings.html`, `settings.routes.ts`): Added `Notifications` (`/admin/settings/notifications`) right under `Security & Passkeys` for all logged-in users.
- **Notifications Settings Page** (`pages/settings/pages/notifications/*`): Created standalone `NotificationsSettings` component with an enable/disable toggle (`nz-switch`), live status badge (`Enabled`/`Disabled`), validated email input (with required asterisk highlighted red only when invalid), and Save/Cancel controls backed by `AuthService.getNotificationSettings()` / `updateNotificationSettings()`.
- **Status Rename (`regular` → `active`) & Active PDF Export/Preview** (`fourth-way-server`, `fourth-way-admin`): Renamed student status `regular` to `active` (`Active` label) with an idempotent DB migration (`UPDATE "new_student_form" SET "status" = 'active' WHERE "status" = 'regular'`) and legacy filter fallback; exporting PDF or opening Form Preview for an `active` student now renders the `Inactive Student Form` template with today's `Date of leaving the school` (`MM.DD.YYYY`), matching the emailed PDF. Also kept the multi-select status filter single-line (`[nzMaxTagCount]="1"`, compact `+N` overflow badge, `height: 32px`, `flex-wrap: nowrap`) so selecting multiple statuses never breaks filter bar alignment.

## Verification
- `fourth-way-server`: 21/21 Jest suites (126/126 tests) + `nest build` passed.
- `fourth-way-admin`: 13/13 Vitest suites (67/67 tests) + production `ng build` passed.
