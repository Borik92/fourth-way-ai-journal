# 2026-12-31 — Admin Member Role Fix & Multi Phone/Email Student Forms

## Summary
1. Fixed existing member role updates in `fourth-way-admin` and `fourth-way-server` so changing a member's role reliably saves, displays custom roles, and records activity.
2. Added full support for multiple phone numbers and multiple email addresses (1 to 5 each) on student forms across `fourth-way-server`, `new-student-form`, and `fourth-way-admin` while preserving backward compatibility and all existing workflows.

## Changes

### Backend (`fourth-way-server`)
- **Member Role Update Fix**:
  - `src/modules/member/dto/update-member-role.dto.ts`: Trimmed `id` and `role` via `@Transform`.
  - `src/modules/role/role.service.ts`: Updated `roleExists()` to invalidate and reload the in-memory role cache once from PostgreSQL on a cache miss before rejecting a slug.
  - `src/modules/member/member.service.ts`: Switched `updateRole()` from `adminRepository.save(member)` to a surgical `adminRepository.update({ id, deleted: false }, { role })` and recorded `UPDATE_MEMBER_ROLE` member activity.
  - `src/app.module.ts`: Added an idempotent PL/pgSQL startup migration dropping any legacy PostgreSQL `CHECK` constraint on `"member"."role"` so custom role slugs always save cleanly.
- **Multi Phone & Email Student Forms**:
  - `src/modules/new-student-form/entities/new-student-form.entity.ts` & `src/app.module.ts`: Added `emails` (`text[]`) and `phone_numbers` (`text[]`) columns with idempotent `ADD COLUMN IF NOT EXISTS` and backfill migrations, keeping legacy `email` and `phone_number` synced to index `0` (`MAX_STUDENT_CONTACTS = 5`).
  - `src/modules/new-student-form/dto/create-new-student-form.dto.ts`: Accepted `emails[]` / `phoneNumbers[]` (max 5 each) alongside legacy single `email` / `phoneNumber` fields.
  - `src/modules/new-student-form/new-student-form.service.ts`:
    - Normalized, validated, and deduplicated all emails (lowercased) and phone numbers (E.164) in `validateAndNormalizePayload()`.
    - Enforced public submission cooldowns across every submitted phone and email.
    - Updated `getList()` unified search and legacy `email`/`phoneNumber` filters to query across PostgreSQL `emails` and `phone_numbers` arrays via `unnest(...)`.
    - Updated `getStudentEntryCounts()` and `getStudentHistory()` to match rejoined students whenever any normalized phone or email overlaps across arrays without double-counting.
  - `src/modules/applicant/applicant.service.ts`: Updated `getPhoneStudentSummaries()` and `getApplicantHistory()` to cross-reference applicant phone numbers against all entries in `student_form.phone_numbers` and return `emails`/`phoneNumbers` on linked `studentForms`.
  - `src/modules/new-student-form/new-student-form-pdf.service.ts` & `new-student-form-mail.service.ts`: Listed all emails and formatted phone numbers in both bilingual New/Inactive Student Form PDFs and admin submission reminder emails (HTML and plain text).

### Public Registration Form (`new-student-form`)
- `src/app/shared/api/student-form.service.ts` & `src/app/shared/validators/student-form.validators.ts`: Added `emails` / `phoneNumbers` payload fields and `normalizePhoneKey()`.
- `src/app/pages/student-form/student-form-page.ts`, `.html`, `confirm-submit-dialog.ts`, & `.spec.ts`:
  - Replaced single `email`/`phoneNumber` controls with `FormArray`s (1–5 entries each), preserving `#email` and `#phoneNumber` IDs on index `0`.
  - Added Armenian add/remove controls, keyboard focus management, duplicate email/phone validation, and stacked multi-contact display in the confirmation dialog.

### Admin UI (`fourth-way-admin`)
- **Member Role Change Fix**:
  - `src/app/pages/members/members.component.ts`, `.html`, & `.spec.ts`: Added a fallback in `loadAssignableRoles()` using `RoleViewService.availableRoleDefinitions()`, bound `[formGroup]="changeRoleForm"` with explicit modal footer submission (`type="submit" form="change-member-role-form"`), added inline `<nz-alert>` error feedback, converted `isSmallScreen` to a signal, and applied immediate optimistic role updates before refreshing.
  - `src/app/pages/members/components/member-activity-modal/member-activity-modal.ts`, `.html`, & `.spec.ts`: Added `UPDATE_MEMBER_ROLE` activity icon/color and rendered member roles dynamically via `RoleViewService.getRoleMeta()`.
- **Multi Phone & Email Student Forms**:
  - `src/app/platform/api/new-student-form/models/new-student-form.interface.ts`: Added `emails`/`phoneNumbers` fields and normalization helpers `getStudentEmails()` / `getStudentPhoneNumbers()`.
  - `src/app/pages/new-student-forms/components/student-form-editor-modal/*`: Converted email and phone fields to `FormArray`s (1–5 entries each) with Add/Remove buttons, duplicate validation, and E.164 normalization on save.
  - `src/app/pages/new-student-forms/new-student-forms.ts`, `.html`, `.scss`, & `.spec.ts`: Displayed stacked clickable phone/email links with individual copy buttons in both desktop table and mobile cards.
  - `src/app/pages/new-student-forms/components/student-form-preview-modal/*` & `student-form-history-modal/*`: Rendered all emails and formatted phone numbers across previews, history summary headers, and history cards.
  - `src/app/platform/api/applicant/response/applicant.interface.ts` & `src/app/pages/applicant/components/applicant-history-modal/applicant-history-modal.html`: Displayed all emails and phone numbers in Applicant Previous School History entries.

## Verification
- `fourth-way-server`: 22/22 Jest suites (142/142 tests) passed + `nest build` succeeded.
- `new-student-form`: 3/3 Vitest suites (13/13 tests) passed + production SSR `build:prod` succeeded.
- `fourth-way-admin`: 17/17 Vitest suites (78/78 tests) passed + production `ng build` succeeded.
