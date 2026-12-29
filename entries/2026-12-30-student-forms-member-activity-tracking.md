# 2026-12-30 — Student Forms Member Activity History Tracking

## Summary
Extended **Member Activity History** tracking to cover the **Student Forms** (`/admin/new-student-forms`) page visits and all admin actions performed on student form records.

## Changes

### Backend (`fourth-way-server`)
- **Page Visit Tracking** (`src/modules/member/member.service.ts`): Added `/admin/new-student-forms` (and `/new-student-forms`) path recognition in `MemberService.recordPageVisit` (`actionKey: 'page_visit:new_student_forms'`, `actionType: 'PAGE_VISIT'`, `actionTitle: 'Visited Student Forms'`).
- **Student Form Action Tracking** (`src/modules/new-student-form/new-student-form.module.ts`, `new-student-form.controller.ts`, `new-student-form.service.ts`):
  - Imported `MemberModule` into `NewStudentFormModule` and injected `MemberService` into `NewStudentFormService`.
  - Passed `@CurrentAdmin()` from `NewStudentFormController` and recorded member activities for:
    - `CREATE_STUDENT_FORM` (`create_student_form`) — Created student form
    - `UPDATE_STUDENT_FORM` (`update_student_form`) — Updated student form
    - `UPDATE_STUDENT_FORM_STATUS` (`update_student_form_status`) — Changed student status to New/Active/Inactive
    - `DELETE_STUDENT_FORM` (`delete_student_form`) — Deleted student form(s) (single and bulk delete)
    - `SEND_STUDENT_FORM_EMAIL` (`send_student_form_email`) — Sent new/inactive student form email
    - `EXPORT_STUDENT_FORM_PDF` (`export_student_form_pdf`) — Exported student form PDF
- **Applicant PDF Export Tracking** (`src/modules/applicant/dto/record-applicant-pdf-export.dto.ts`, `applicant.controller.ts`, `applicant.service.ts`):
  - Added `POST /api/applicant/activity/export-pdf` (permission `applicants: 'read'`, rate-limited) recording `EXPORT_APPLICANT_PDF` (`export_applicant_pdf`) for both Applicants and Called Applicants PDF exports.

### Admin (`fourth-way-admin`)
- **Fixed Page Visit Tracking for HttpOnly Cookie Auth** (`src/app/platform/services/activity-tracker.service.ts`):
  - Root cause: `ActivityTrackerService.handleNavigation` previously checked `authService.getToken()`, which returns `''` in production/same-site cookie auth, silently skipping all `POST /api/member/activity/page-visit` calls.
  - Updated `ActivityTrackerService` to authenticate via `authService.currentUser()` (with a reactive `effect()` to track on SSR hydration once `getAuthUser()` resolves and reset `lastTrackedPath` on logout) alongside dev `getToken()`.
- **Applicant PDF Export Tracking** (`src/app/platform/api/applicant/applicant.service.ts`, `src/app/pages/applicant/pages/list/list.component.ts`): Wired `recordPdfExport(count, isCalledList)` after client-side PDF generation succeeds.
- **Activity Modal Icons & Colors** (`src/app/pages/members/components/member-activity-modal/member-activity-modal.ts`): Added dedicated Ant Design icons and colors for all six Student Form action types, `EXPORT_APPLICANT_PDF`, `DELETE_CALLED_APPLICANTS`, and `UPDATE_ARTICLE_SORT_ORDER`.

## Verification
- `fourth-way-server`: 22/22 Jest suites (141/141 tests) + `nest build` passed.
- `fourth-way-admin`: 16/16 Vitest suites (75/75 tests) + production `ng build` passed.
