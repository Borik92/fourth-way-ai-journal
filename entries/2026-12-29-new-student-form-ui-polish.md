# 2026-12-29 — New Student Form UI Polish

## Summary
Refined the `new-student-form` UI layout, validation feedback animation, and phone input placeholder.

## Changes (`new-student-form`)
- Placed Birth date and Entry date inputs on separate full-width lines in `src/app/pages/student-form/student-form-page.html` so every field stacks cleanly with consistent alignment.
- Added smooth enter and leave animations (`animate.enter="ui-field-error-enter"` / `animate.leave="ui-field-error-leave"` with `@keyframes` and `prefers-reduced-motion` support) for validation error messages in `src/app/shared/ui/ui-field.ts` and `src/styles.css`.
- Removed the example phone number placeholder (`44 06 86 44`) from `src/app/pages/student-form/student-form-page.html` and `src/app/shared/components/phone-input/phone-input.ts`.
- Made the top page header sticky (`sticky top-0 z-20`) in `src/app/pages/student-form/student-form-page.html`.
- Made the phone country selector dropdown viewport-aware (`openUpward` auto-flip using `bottom-full mb-1.5` when space below is limited + clamped `max-height` and `preventScroll` focus) in `src/app/shared/components/phone-input/phone-input.ts` and `phone-input.html`.
- Tightened desktop vertical spacing (compact sticky header, card padding, field spacing, and `h-10.5` inputs with `min-height: 3rem` preserved on coarse touch devices) so the full form fits on standard desktop screens without scrolling.
- Matched error slot container height (`min-h-4.5`) to error text line-height (`leading-4.5`) in `src/app/shared/ui/ui-field.ts` so showing/hiding errors causes zero layout shift.
- Added Armenian date placeholder (`օօ.աա.տտտտ`) overlay with click-to-open native picker on empty date inputs in `new-student-form`, and updated PDF export date formatting in `fourth-way-server` (`new-student-form-pdf.service.ts`) to English `MM.DD.YYYY` (`en-US` timestamps).
- Fixed `400 Bad Request` on submit caused by Chrome Autofill populating the hidden `website` honeypot input (renamed DOM `id`/`name` to `fw_check_9x`, marked `readonly` + `autocomplete="new-password"` + `data-lpignore="true"`).
- Removed `Դուք պատրաստվում եք ուղարկել ձեր տվյալները։` from `confirm-submit-dialog.ts`, removed the subtitle `Խնդրում ենք լրացնել բոլոր պարտադիր դաշտերը ճշգրիտ տվյալներով։` and ` · New Student Form` from `student-form-page.html`, and enlarged the header icon (`52×52`) and typography (`Չորրորդ ուղի` / `Նոր ուսանողի հարցաթերթիկ`) to balance better with the form.
- Changed `new-student-form` field validation (`isFieldInvalid`) to show error messages only after a field is touched (blur or submit), rather than immediately while typing, and removed premature `(focusout)` handling on `<app-phone-input>`.
- Persisted submitted state in `localStorage` (`fw_new_student_form_submitted`) checked in `afterNextRender()` so refreshing the page keeps the form locked and shows the already-submitted screen.
- Fixed responsive desktop/tablet/mobile admin header in `fourth-way-admin` (`header.component.html`, `header.component.scss`): enforced `white-space: nowrap` & `flex-shrink: 0` on all brand/nav/action elements, removed both hover and active background fills on desktop nav links (hover changes text color to `#93c5fd`; active keeps white bold text + bottom underline) + added divider, hid subtitle at `<= 1180px`, and switched to the mobile drawer menu cleanly at `<= 1023px` (`down-lg`).
- Aligned `New Student Forms` filter bar, action row, and table UI (`new-student-forms.html`, `new-student-forms.scss`) to match the flat horizontal bar, `send-request` toolbar, and table styling concept of the `Applicants` page.
- Migrated subdomain from `new-student.fourthway.am` to `new-student-form.fourthway.am` and removed all old subdomain settings across Cloudflare DNS, Cloudflare WAF rules, server Nginx (`sites-available`/`sites-enabled`/`conf.d`), production `fourth-way-server/.env`, `fourth-way-server/src/config/app.config.ts`, `new-student-form/angular.json`, and `new-student-form/src/server.ts`.
- Verified: `fourth-way-server` 21/21 Jest suites (118 tests) + build; `new-student-form` 3/3 Vitest suites (12 tests) + `build:prod`; `fourth-way-admin` 12/12 Vitest suites (63 tests) + build; live `https://new-student-form.fourthway.am/` verified (`200` browser, `403` bots, `404` sitemap, old DNS removed).
