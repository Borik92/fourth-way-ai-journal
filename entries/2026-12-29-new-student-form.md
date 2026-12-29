# 2026-12-29 — New Student Form, Admin Management, Bilingual PDF Export & Email

## Summary
Built the standalone `new-student-form` Angular 22 SSR app and integrated full backend support, role-based permissions, bilingual PDF export, and multi-select email delivery across `fourth-way-server` and `fourth-way-admin`.

## Changes by Repository

### `fourth-way-server`
- Added `NewStudentFormModule` (`src/modules/new-student-form/`) with PostgreSQL table `new_student_form` and idempotent pre-sync startup migration in `src/app.module.ts`.
- Added public submission endpoint `POST /api/new-student-forms/submit` protected by multi-window per-IP rate limiting (2/min, 5/15m, 10/24h), global circuit-breaker (60/min), 16 KB payload cap, per-phone/email cooldown, and honeypot validation.
- Added protected endpoints for paginated/filtered list (`POST /list` with fullName, phone, email, birthDate range, entryDate range), single bilingual PDF export (`GET /:id/pdf` via `jspdf` + `jspdf-autotable` + bundled `DejaVuSans` fonts), email with selected PDFs attached (`POST /send-email` via `nodemailer` using `yerevan2be@gmail.com` SMTP configured in `.env`), and Admin CRUD (`POST`, `PUT /:id`, `DELETE /:id`).
- Added `new_student_forms` page permission to `RoleModule` (`super_admin`: `edit`, `admin`: `read`, `guest`: `none`) with safe backfill for existing system roles.
- Added `https://new-student.fourthway.am` to default `PUBLIC_CORS_ORIGINS` in `src/config/app.config.ts`.
- Verified: 21/21 Jest suites (118 tests) passed; `npm run build` succeeded.

### `new-student-form`
- Created Angular 22 SSR standalone project with Tailwind CSS 4 (Fourth Way Deep Forest theme) and `.github/workflows/deploy.yml` targeting `https://deploy.fourthway.am/hooks/deploy/new-student-form`.
- Built 6 bilingual fields (`Անուն / First name`, `Ազգանուն / Last name`, `Ծննդյան ամսաթիվ / Birth date`, `Դպրոցին միանալու ամսաթիվ / Entry date`, `Էլ. հասցե / E-mail`, `Հեռախոսահամար / Phone number`) with non-empty/non-whitespace validation, non-future date rules, Armenian error messages, and international country-flag/search phone input (`libphonenumber-js/min`).
- Added Armenian pre-submit confirmation `<dialog>` with data preview → loader state → Armenian success or error state (`429`/`400`/`5xx`).
- Hardened against SEO indexing and bots/AI crawlers (`robots.txt` disallowing all + AI bots, `X-Robots-Tag`, `403` User-Agent blocker middleware in `src/server.ts`, `404` on `/sitemap.xml` and `/llms.txt`, `no-store` caching).
- Verified: 3/3 Vitest suites (11 tests) passed; `npm run build:prod` succeeded.

### `fourth-way-admin`
- Integrated `new_student_forms` permission into `RoleViewService`, `RoleEditorModal`, `HeaderComponent`, and `admin-workspace.routes.ts` (`/admin/new-student-forms`).
- Built `NewStudentForms` page with search filters (full name, phone, email, birth date range, entry date range), cross-page multi-select checkboxes, bilingual form preview modal, per-item PDF export button, Send Email dialog (default `donations@beingpresent.org`, email validation, message textarea, selected PDF attachments), and permission-gated Create/Edit/Delete.
- Verified: 12/12 Vitest suites (63 tests) passed; `npm run build` succeeded.

## Remaining / Next Step
- Phase 4: Configure `new-student.fourthway.am` subdomain DNS, Nginx reverse proxy + bot/AI blocking + edge rate limits on `/api/new-student-forms/submit`, SSR service, `/hooks/deploy/new-student-form` deploy hook, production server `.env` (`PUBLIC_CORS_ORIGINS` + Gmail SMTP), and GitHub `DEPLOY_TOKEN` secret.
