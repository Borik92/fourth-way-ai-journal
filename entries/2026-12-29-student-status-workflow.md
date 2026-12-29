# 2026-12-29 — Student Status Workflow, Inactive PDF & Modal Scroll Lock

## Summary
Added `new`, `regular`, and `inactive` student statuses with multi-select status filtering (defaulting to `new`), automatic status transitions and Inactive Student Form PDF generation on email send, bulk delete, inline/modal status editing, and background scroll locking behind admin dialogs.

## Changes

### Backend (`fourth-way-server`)
- **Schema & Migration** (`new-student-form.entity.ts`, `app.module.ts`): Added `status` (`'new' | 'regular' | 'inactive'`, default `'new'`) and nullable `left_date` (`date`) columns + composite index `(deleted, status, created_dt)` via idempotent pre-sync SQL migration.
- **DTOs & Endpoints** (`create-new-student-form.dto.ts`, `get-new-student-form-list.dto.ts`, `update-new-student-form-status.dto.ts`, `delete-many-new-student-forms.dto.ts`, `new-student-form.controller.ts`):
  - Added `statuses` multi-filter array to `POST /api/new-student-forms/list`.
  - Added `PATCH /api/new-student-forms/:id/status` and `POST /api/new-student-forms/delete-many` (both protected by `new_student_forms: 'edit'`).
  - Public submissions always start as `'new'`; admin create/update accept optional `status`.
- **PDF & Email Transitions** (`new-student-form-pdf.service.ts`, `new-student-form.service.ts`):
  - Rejects `send-email` when selected students have mixed statuses or include `'inactive'`.
  - Sending email for `'new'` students attaches `New Student Form` PDFs and automatically transitions them to `'regular'`.
  - Sending email for `'regular'` students attaches `Inactive Student Form` PDFs (`Ոչ ակտիվ ուսանողի հարցաթերթիկ`) including `Date of leaving the school / Դպրոցից հեռանալու ամսաթիվ` (`MM.DD.YYYY`, sending date without hours), saves `leftDate`, and transitions them to `'inactive'`.
  - Exporting an `'inactive'` student's PDF renders the `Inactive Student Form` template with their stored `leftDate`.

### Admin (`fourth-way-admin`)
- **Status Filter & Persistence** (`new-student-forms.ts`, `new-student-forms.html`, `new-student-forms.scss`):
  - Added multi-select Status dropdown (`New`, `Regular`, `Inactive`) defaulting to `['new']` and persisted alongside all other filters, sorting (`Submitted` descending default), and pagination in URL query params + `localStorage`.
  - Added `Status` column with inline dropdown for editors (`canEdit`) and colored tags for read-only users, plus status selector in `student-form-editor-modal`.
- **Selection Actions & Modals**:
  - Disables `Send Email` (with explanatory tooltip) when selection includes `'inactive'` students or mixed statuses; hides `Send Email` in `student-form-preview-modal` for `'inactive'` students and renders the `Inactive Student Form` layout + leaving date.
  - Added bulk `Delete` toolbar button (available for any selected items including mixed statuses and `'inactive'`).
  - Updated `send-student-forms-email-modal` to show a status-transition notice and default subject (`New Student Form` vs `Inactive Student Form`).
- **Latin-Letters-Only Name Validation** (`new-student-form`, `fourth-way-admin`, `fourth-way-server`): Enforced `/^[A-Za-z]+(?:[\s'-][A-Za-z]+)*$/` on `firstName` and `lastName` across the public registration form (Armenian error messages), admin Create/Edit modal, and backend DTO/service validation.
- **Mobile Confirmation Dialog Header Fix** (`new-student-form/src/app/pages/student-form/confirm-submit-dialog.ts`): Split the native `<dialog>` into a pinned `shrink-0` header, scrollable middle body (`flex-1 min-h-0 overflow-y-auto overscroll-contain`), and pinned `shrink-0` footer inside `overflow-hidden` with safe-area positioning (`top/bottom: env(safe-area-inset-*)`) and `max-h-[calc(100svh-2.5rem-env(safe-area-inset-top,0px)-env(safe-area-inset-bottom,0px))] sm:max-h-[90dvh]` so `autofocus` on the Cancel button no longer scrolls the dialog header off-screen and the dialog stays clear of the iPhone bottom bar and home indicator, resetting body scroll to top on open.
- **Public Form Header Parity with Frontend** (`new-student-form/src/app/pages/student-form/student-form-page.html`): Matched the sticky header height (`h-20.5`), circular icon medallion (`w-12 h-12 rounded-full bg-frame-ink/10 border border-frame-ink/15 p-1.5` with `72x72` `gold-boat-72.webp`), title (`font-display text-xl font-semibold tracking-tight`), and subtitle (`text-xs sm:text-[13px]`) to `fourth-way-frontend`.
- **Admin Navigation Title** (`header.component.html`, `role.interface.ts`): Renamed the admin navigation and permissions label from `New Student Forms` to `Student Forms`.
- **Scroll Lock** (`src/assets/styles/global.scss`): Locked background `html`/`body` scrolling while any ng-zorro modal mask is open (`html:has(.ant-modal-mask)`).
- **Collapsible Responsive Filters & Mobile Cards** (`applicant/pages/list/*`, `new-student-forms/*`): Added a unified collapsible `Filters` toggle button (with active-filter count badge, rotating chevron, `aria-expanded`/`aria-controls`, and smooth CSS grid-row collapse) at `<= 1024px` on both `Applicants` and `New Student Forms`, redesigned `New Student Forms` mobile action bar and cards (`.mobile-student-card`) to match `Applicants` (avatar initial circle, clickable header selection with blue highlight, inline status selector/tag, phone + copy button, email, compact dates row, and action footer), and eliminated selection layout shift by keeping `.action-bar-top` single-row (`min-height: 30px`) with a `visibility: hidden` placeholder for the selected count badge.

## Verification
- `fourth-way-server`: 21/21 Jest suites (120/120 tests) + `nest build` + visual inspection of rendered `Inactive Student Form` PDF passed.
- `fourth-way-admin`: 12/12 Vitest suites (65/65 tests) + production `ng build` passed.
- `new-student-form`: 3/3 Vitest suites (13/13 tests) + production `build:prod` passed.
