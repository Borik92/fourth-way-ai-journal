# 2026-12-30 — Migrate Production API to `fourthway.am/api`, Multi-Layer Bot Blocking & Decommission `api.fourthway.am`

## Summary
Migrated the production backend API across all four Fourth Way projects, VPS Nginx, and Cloudflare from `https://api.fourthway.am/api/...` to `https://fourthway.am/api/...` (with zero `/api/api/` duplication, e.g. `https://fourthway.am/api/new-student-forms/list`), closed `/api` to bots, AI crawlers, and search engines across every layer, migrated uploaded media URLs to `https://fourthway.am/media/...`, and permanently removed `api.fourthway.am` from Cloudflare DNS/redirects/WAF and VPS Nginx.

## Changes

### Backend (`fourth-way-server`)
- **Production Base URL & Media Normalization** (`src/config/app.config.ts`, `src/modules/upload/upload.service.ts`, `src/app.module.ts`):
  - Updated production default `app.baseUrl` and `UploadService` fallback from `https://api.fourthway.am` to `https://fourthway.am` and stripped any trailing `/api` in `UploadService.getBaseUrl()` so uploaded media always resolves to `https://fourthway.am/media/uploads/...`.
  - Added an idempotent pre-sync SQL migration in `src/app.module.ts` rewriting legacy `https://api.fourthway.am/media/` and `/static-media/` URLs in `article` (`content`, `cover_image`, `seo_image`) to `https://fourthway.am/...`.
  - Added `BOT_BLOCKER_TRUSTED_IPS` config support (`.env.example`, `src/config/app.config.ts`) so origin SSR requests remain allowed.
- **API Bot, AI Crawler & Search Engine Blocking** (`src/common/middleware/api-bot-blocker.middleware.ts`, `src/main.ts`, `src/app.controller.ts`):
  - Added production `/api` middleware returning `403 Forbidden` with `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex, noai, noimageai` and `Cache-Control: private, no-store` for search engines, AI crawlers/scrapers, SEO bots, headless browsers, CLI HTTP clients, and empty User-Agents (while allowing `OPTIONS`, local dev/test, and loopback/trusted origin SSR IPs).
  - Scoped `X-Robots-Tag` strictly to non-media routes so `/media/*` and `/static-media/*` remain crawlable for article images and `og:image`.
  - Added `Disallow: /api` alongside `Disallow: /api/` in `AppController.getRobots()`.
  - Added unit tests in `api-bot-blocker.middleware.spec.ts` and updated `upload.service.spec.ts` & `article-html-sanitizer.util.spec.ts`.

### Public Frontend (`fourth-way-frontend`)
- Updated `src/environments/environment.prod.ts`, `src/environments/environment.ts`, `src/server.ts`, and `src/server-seo.ts` to use `https://fourthway.am/api/` and CSP origin `https://fourthway.am`.
- Added `Disallow: /api/` and `Disallow: /api` to `public/robots.txt` and added an explicit `404` handler for `/api` in `src/server.ts` so frontend SSR never serves `/api`.
- Added runtime fallback normalization for legacy `https://api.fourthway.am/media/` URLs in `article.service.ts` and `article-detail.component.ts`.

### Admin (`fourth-way-admin`)
- Updated `src/environments/environment.prod.ts`, `src/environments/environment.ts`, `src/server.ts` CSP, and `auth.service.ts` comment to `https://fourthway.am/api/` / `https://fourthway.am`.
- Added runtime fallback normalization for legacy `https://api.fourthway.am/media/` URLs in `article-editor.component.ts`, `article-preview.component.ts`, and `image-cropper-modal.ts`.

### Student Intake Form (`new-student-form`)
- Updated `src/environments/environment.prod.ts` to `https://fourthway.am/api/` and `src/server.ts` CSP `connect-src` to `https://fourthway.am`.

### Infrastructure (VPS Nginx + Cloudflare)
- **VPS Nginx & Server `.env`**:
  - Split `/etc/nginx/sites-available/fourthway.am` into dedicated `fourthway.am` (proxying `/api`, `/api/`, `/api/new-student-forms/submit` with 16k + rate/conn limits, `/media/`, and `/static-media/` to `127.0.0.1:5044`, blocking bots via `$block_api_bot` with trusted SSR IP exemption, blocking `/swagger`, and 301-redirecting all other paths to `https://www.fourthway.am`) and `www.fourthway.am` (returning `404` on `/api*` and proxying site traffic to `127.0.0.1:4044`).
  - Updated `/etc/nginx/conf.d/new-student-rate-limit.conf` with `$is_trusted_ssr_ip` geo map, expanded `$is_blocked_bot`, and `$block_api_bot`.
  - Updated `/root/projects/fourth-way-server/.env` (`BASE_URL=https://fourthway.am`, `BOT_BLOCKER_TRUSTED_IPS=206.189.58.224`).
  - Removed `/etc/nginx/sites-enabled/api.fourthway.am` and `/etc/nginx/sites-available/api.fourthway.am`.
- **Cloudflare (`fourthway.am` zone)**:
  - Updated apex → `www` Dynamic Redirect rules to exclude `/api`, `/api/*`, `/media/*`, and `/static-media/*`, and deleted the legacy `http://api.fourthway.am/*` redirect rule.
  - Updated Custom WAF rules (5-rule Free plan budget) and Rate-Limiting rule to `http.host eq "fourthway.am"`, adding edge blocking of `cf.client.bot`, AI crawlers, search engines, CLI HTTP clients, and empty User-Agents on `/api*` while preserving the origin SSR skip rule and strict `Origin` enforcement on public form/auth `POST` endpoints.
  - Purged cached `/robots.txt` and deleted the `api.fourthway.am` `A` DNS record (`NXDOMAIN`).

## Verification & Security Check
- **Local Tests & Builds**:
  - `fourth-way-server`: 22/22 Jest suites (138/138 tests) + `nest build` passed.
  - `fourth-way-frontend`: 12/12 Vitest suites (41/41 tests) + `build:prod` passed.
  - `fourth-way-admin`: 14/14 Vitest suites (72/72 tests) + production `ng build` passed.
  - `new-student-form`: 3/3 Vitest suites (13/13 tests) + `build:prod` passed.
- **GitHub Actions**: All 4 production deployment workflows succeeded.
- **Live & Security Audit**:
  - Verified zero `/api/api/` paths; `POST https://fourthway.am/api/new-student-forms/list` (unauth browser) returns `401`; `GET /api/auth/session` returns `200`; `GET /api/article/active` returns `200` with `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex, noai, noimageai`, `HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `CORP: same-site`.
  - Verified all 17 tested bots/AI crawlers/search engines/CLI agents/empty UA (`Googlebot`, `bingbot`, `YandexBot`, `GPTBot`, `ChatGPT-User`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot`, `Bytespider`, `Meta-ExternalAgent`, `AhrefsBot`, `HeadlessChrome`, `curl`, `python-requests`, empty UA) receive `403` on `/api/*` at Cloudflare edge and direct NestJS origin.
  - Verified strict CORS (`Access-Control-Allow-Credentials: true` restricted to `https://admin.fourthway.am`; untrusted origins receive no ACAO header and `403` on `POST` form/auth endpoints).
  - Verified `www.fourthway.am` (`/`, `/faq`, `/articles/gurdjieff-system`, `/sitemap.xml`, `/llms.txt`, `/robots.txt`), `admin.fourthway.am`, and `new-student-form.fourthway.am` all work cleanly with updated CSPs and zero `api.fourthway.am` references.
  - Verified `api.fourthway.am` resolves to `NXDOMAIN` on `1.1.1.1` and no longer exists in Cloudflare DNS or Nginx.
