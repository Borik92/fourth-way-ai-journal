# 2026-12-29 — Student Re-entry History, Applicant Rejoining Indicator & Historical Leaving Dates

## Summary
Added enrollment history tracking by normalized phone number for re-entered students in **Student Forms**, cross-referenced student records in **Applicants** to flag rejoining students, and added optional `leftDate` support on admin student create/update so historical inactive students retain their real leaving dates.

## Changes

### Backend (`fourth-way-server`)
- **Historical `leftDate` Support** (`create-new-student-form.dto.ts`, `new-student-form.service.ts`): Added optional validated `leftDate` (`YYYY-MM-DD`, non-future, `>= entryDate`) to `CreateNewStudentFormDto` / `UpdateNewStudentFormDto` for `inactive` students (falling back to today when omitted).
- **Student Re-entry Count & History API** (`new-student-form.service.ts`, `new-student-form.controller.ts`):
  - Added `entryCount` (grouped by normalized phone number) to `POST /api/new-student-forms/list`.
  - Added `GET /api/new-student-forms/:id/history` returning all non-deleted enrollment records sharing the same normalized phone ordered by `entryDate DESC, createdDt DESC` along with active/inactive/new counts.
- **Applicants Rejoining Student Cross-Reference** (`applicant.module.ts`, `applicant.service.ts`):
  - Registered `NewStudentFormEntity` in `ApplicantModule`.
  - Enriched `POST /api/applicant/list` with `studentHistory` (`entryCount`, `latestStatus`, `latestEntryDate`, `latestLeftDate`) matched by normalized phone number.
  - Enriched `GET /api/applicant/:id/history` with `studentForms` listing all prior student enrollments for that phone number.

### Admin (`fourth-way-admin`)
- **Student Forms Re-entry UI** (`pages/new-student-forms/*`, `components/student-form-history-modal/*`):
  - Marked re-entered students (`entryCount > 1`) with a purple left accent, clickable `N× Re-entered` badge, mobile summary bar, and row History button.
  - Created standalone `StudentFormHistoryModal` displaying enrollment counts and a timeline of all enrollments (joined date, leaving date, birth date, email, status, and quick Preview).
  - Fixed desktop `Actions` cell height misalignment on multi-line rows by keeping `<td class="actions-cell">` as a native `table-cell` and moving flex layout to an inner `.actions-cell-inner` wrapper.
  - Changed the `Status` column and mobile card header to display read-only colored status tags only, moving status changes exclusively to `StudentFormEditorModal` where selecting `Inactive` reveals a required `Date of leaving the school / Դպրոցից հեռանալու ամսաթիվ` picker defaulting to today.
  - Set default page size to `20` on both `Student Forms` and `Applicants` and enabled page-size switching (`10 / 20 / 50 / 100`) on both desktop tables and mobile pagination with `nzPlacement="topRight"` (opens upward above the pagination bar so it never clips under the bottom edge) and URL/state persistence.
  - Simplified "enrollment(s)" wording across Student Forms and Applicants history labels/tooltips to plain phrasing (`joined N times`, `Student History`, `All Entries`, `Previous School History`).
  - Formatted all display dates (`Birth date`, `Entry date`, `Left date`) across Student Forms list, mobile cards, and history dialogs as `dd MMM yyyy` (e.g. `15 Sep 1990`) to match the `Submitted` column, while keeping PDF export and Form Preview in `MM.DD.YYYY`.
  - Renamed localStorage state key `fw_new_student_forms_list_state` → `fw_student_forms_list_state` (with one-time legacy key migration) and renamed PostgreSQL table `new_student_form` → `student_form` via an idempotent pre-sync `ALTER TABLE ... RENAME TO` migration in `app.module.ts`.
  - Backfilled `created_dt` date portion on today's imported inactive prod records to match each student's `entry_date` while preserving the original `+04:00` time-of-day.
  - Added seamless **Back to History** return navigation when opening a student Preview from `StudentFormHistoryModal` so closing/going back from Preview restores the History dialog instead of dropping back to the list.
  - Added inline copy-to-clipboard icon buttons next to both phone number and email on Student Forms desktop rows and mobile cards, styled identically to Applicants' green `#10b981` / `#059669` hover copy icon button.
  - Combined the separate `Full name`, `Phone number`, and `E-mail` filter inputs on Student Forms into a single unified `Search by name, phone, or email` input backed by a new `search` filter on `POST /api/new-student-forms/list` (supporting full name in either order, email, raw phone, and normalized/local Armenian phone digits, with backward-compatible URL/storage restoration).
  - Added a required `Date of leaving the school / Դպրոցից հեռանալու ամսաթիվ` picker (defaulting to today, non-future, `>= entryDate`) inside `SendStudentFormsEmailModal` for active → inactive emails, wired through `leftDate` on `POST /api/new-student-forms/send-email` so generated PDFs, filenames, and saved student `leftDate` all use the chosen leaving date before sending.
  - Added server- and UI-side sorting for `Phone number`, `E-mail`, and `Status` columns on Student Forms (`sortBy` now accepts `phoneNumber`, `email`, and `status`).
  - Added a reusable Admin-styled `PhoneInput` (`platform/shared/components/phone-input/*`) with searchable country flag + dial-code selector (defaulting to Armenia `+374`, excluding `AZ`, parsing existing E.164 values, and auto-detecting pasted `+...` numbers) and per-country `libphonenumber-js` validation, wired into `StudentFormEditorModal`.
- **Applicants Rejoining Student UI** (`pages/applicant/pages/list/*`, `components/applicant-history-modal/*`):
  - Marked applicants matching a student phone number with a teal `Rejoining` badge, row/card accent, tooltip with prior enrollment status/dates, and clickable History access even on single applications.
  - Added a **Previous Student Enrollments** section and `Rejoining student` summary pill inside `ApplicantHistoryModal`.
  - Removed the green `mobile` phone icon next to phone numbers in the Applicants list (desktop table and mobile cards), keeping the clickable phone link and copy icon button.
  - Fixed `<nz-select>` upward placement (`nzPlacement="topRight"`) across the entire admin app by removing the legacy `.ant-select-dropdown { position: absolute; }` override in `styles.scss` (which collapsed CDK overlay height to `0px` and caused upward dropdowns to render downward off-screen), and added `32px` bottom padding to both Applicants and Student Forms list containers.
  - Made the default Student Form email recipient environment-driven (`defaultStudentFormRecipientEmail`): `borikosipyan@gmail.com` in `environment.local.ts` for local builds and `donations@beingpresent.org` in `environment.prod.ts` and `environment.ts`.
  - Updated default Student Form email subjects in both `SendStudentFormsEmailModal` and `NewStudentFormService` to prefix with `Yerevan Center` (`Yerevan Center New Student Form(s)` / `Yerevan Center Inactive Student Form(s)`).
  - Added centered confirmation dialogs (`nzMaskClosable: false`) before downloading exported PDFs across both **Applicants** (`exportSelectedPdf`) and **Student Forms** (`exportPdf` — desktop rows, mobile cards, and Preview modal).
  - Updated Student Forms badge/tooltip copy from `Re-entered` to `Rejoined`, extended server-side rejoin detection (`entryCount` and `GET /api/new-student-forms/:id/history`) to match students sharing either the same normalized phone number **or** the same normalized email (without double-counting), and displayed each entry's phone number in `StudentFormHistoryModal`.
  - Updated global modal layout (`assets/styles/global.scss`) so all admin dialogs on mobile (`<= 768px`) and Student Forms dialogs on all viewports are vertically centered (`top: 0`), expand up to nearly the full viewport height (`calc(100dvh - 28px - env(safe-area-inset-top) - env(safe-area-inset-bottom))`) with clean top/bottom gaps, pin `.ant-modal-header` and `.ant-modal-footer`, and scroll strictly inside `.ant-modal-body`.
  - Automatically scrolled the `Date of leaving the school` field into view inside `StudentFormEditorModal` whenever the user switches a student's status to `Inactive`.

## Verification
- `fourth-way-server`: 21/21 Jest suites (132/132 tests) + `nest build` passed.
- `fourth-way-admin`: 14/14 Vitest suites (72/72 tests) + production `ng build` passed.
