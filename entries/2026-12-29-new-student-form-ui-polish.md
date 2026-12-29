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
- Verified: `fourth-way-server` 21/21 Jest suites (118 tests) + build passed; `new-student-form` 3/3 Vitest suites (11 tests) + `build:prod` passed.
