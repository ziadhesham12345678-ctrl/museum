# Kemet — Premium Ancient Egyptian UI Redesign

## What changed
- Added a shared design system (`css/kemet-design-system.css`) and linked it after the legacy stylesheets on all eight pages.
- Unified the palette around charcoal, Egyptian gold, papyrus, sand, and dark brown.
- Increased navigation, typography, buttons, cards, form controls, image areas, and section spacing.
- Added responsive layouts for desktop, tablet, and mobile, plus reduced-motion support and visible keyboard focus.
- Refined the Home, Places, Gallery, Contact, Booking, Login, Sign-up, and Profile page presentation.
- Repointed broken image references to the seven images included in `pic/`.
- Corrected the sign-up page's login link and normalized local script paths.
- Hardened the shared profile/theme script so profile-only elements are optional on pages that do not contain them; this prevents stored login/booking state from causing null-element errors on other pages.
- Made the gallery's legacy theme button listener optional because that button is not present in the current gallery markup.

## Pages redesigned
1. `index.html` — Home / Egypt landing page
2. `places.html` — destination search, category filters, destination cards, detail popup
3. `booking.html` — destination selector, date and guest fields, live pricing, booking confirmation
4. `gallery.html` — destination image gallery
5. `contact.html` — contact information and message form
6. `logIn.html` — login
7. `sign-up.html` — account registration
8. `profile.html` — profile details, preferences, booking history

## Files modified
- All 8 HTML pages.
- Three JavaScript files: `profile (1).js`, `gallery.js`, and `script.js` (small compatibility/path fixes only; existing business logic and localStorage data shapes were retained).
- Existing CSS asset paths in `index.css`, `style.css`, and `sign-in.css`.
- Added `css/kemet-design-system.css`.

## Functionality retained
- Page navigation and theme toggles.
- Destination search and category filters.
- Destination detail modal and Google Maps links.
- Booking destination selection, nationality/guest-based price calculation, date validation, booking confirmation, and localStorage booking records.
- Login, registration, remembered email, and logged-in user localStorage flow.
- Profile editing, notification/newsletter preferences, logout, and booking history.
- Contact form's existing client-side validation/confirmation behavior.

## Validation performed
- All eight pages reference the shared design system.
- All local HTML `href` and `src` references resolve within the project.
- All local CSS image references resolve within the project.
- All seven JavaScript files pass `node --check`.
- All CSS files parse without syntax errors.

## Remaining limitations
- The project has no backend/API or database files in the supplied archive. Authentication, profile preferences, and bookings continue to use browser `localStorage`, exactly as in the supplied project.
- The existing YouTube video source is retained; it is supplied as a YouTube watch URL inside a native `<video>` element, which may not play in browsers. This was not changed to avoid altering the original media implementation.
- A live visual browser regression test could not be run in this environment because a Chromium browser executable is not installed. Static asset, CSS, and JavaScript checks passed.
- Some original external image-search links and third-party embeds depend on those external services remaining available.
