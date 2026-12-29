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

## Server & Deployment Configuration (Phase 4)
- Configured PM2 process `New_student_form_4046` (`/root/projects/new-student-form`, Node 22, port `4046`, `TRUST_PROXY_HEADERS=true`) in `/root/deploy/ecosystem.config.cjs` and saved PM2 process list.
- Added `new-student-form` target to `/root/deploy/deploy-receiver.mjs`, `/root/deploy/apply-release.sh`, and `/etc/nginx/sites-available/deploy.fourthway.am` (`POST https://deploy.fourthway.am/hooks/deploy/new-student-form`).
- Added `/etc/nginx/conf.d/new-student-rate-limit.conf` (`student_submit_limit` 2r/m, `student_site_limit` 30r/m, `student_conn_limit`, and `$is_blocked_bot` UA map for AI scrapers, search crawlers, and CLI bots).
- Added `/etc/nginx/sites-available/new-student.fourthway.am` using existing wildcard Cloudflare Origin SSL cert (`*.fourthway.am`), `X-Robots-Tag`, `403` on bots/AI, `404` on `/sitemap.xml` and `/llms.txt`, and `/robots.txt` passthrough.
- Updated `/etc/nginx/sites-available/api.fourthway.am` with dedicated `location = /api/new-student-forms/submit` (`client_max_body_size 16k`, `limit_req` burst 3 nodelay, `limit_conn` 5, `POST`/`OPTIONS` only).
- Updated production `/root/projects/fourth-way-server/.env` to include `https://new-student.fourthway.am` in `CORS_ORIGINS` and Gmail SMTP configuration (`yerevan2be@gmail.com`).
- Verified locally on server and live via Cloudflare HTTPS (`https://new-student.fourthway.am`): human browser UA → `HTTP/2 200` + `X-Robots-Tag` + `no-store`; `GPTBot` / `Googlebot` → `HTTP 403`; `/robots.txt` → `Disallow: /`; `/sitemap.xml` → `HTTP 404`.
- Created Cloudflare proxied `A` DNS record `new-student.fourthway.am` → `206.189.58.224` (zone `fourthway.am`).
- Extended Cloudflare zone WAF & Rate-Limit rulesets to cover `POST /api/new-student-forms/submit` (strict `Origin: https://new-student.fourthway.am` enforcement + L7 rate-limiting + Managed Challenge on suspicious traffic) and `new-student.fourthway.am` (Managed Challenge on `cf.client.bot` / `cf.threat_score > 5`).
- Configured `DEPLOY_TOKEN` GitHub Actions secret on `Borik92/new-student-form` matching the server deploy receiver.
- Ready to commit & push `fourth-way-server`, `fourth-way-admin`, and `new-student-form` to `main` (triggering automatic deployments for all three).
