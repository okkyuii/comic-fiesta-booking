<h1 align="center">Comic Fiesta Booking</h1>
<p align="center"><strong>Make time for every frame.</strong><br>A compact photography session booking experience for Comic Fiesta 2026.</p>

<p align="center"><img src="https://img.shields.io/badge/event-2026-8c526e?style=flat" alt="2026 event"> <img src="https://img.shields.io/badge/status-archive-98989f?style=flat" alt="Read-only archive"> <a href="https://github.com/okkyuii/comic-fiesta-booking/actions/workflows/build-check.yml"><img src="https://github.com/okkyuii/comic-fiesta-booking/actions/workflows/build-check.yml/badge.svg" alt="Build check"></a> <img src="https://img.shields.io/badge/revision-10-98989f?style=flat" alt="Revision 10"> <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-616161?style=flat" alt="MIT code license"></a></p>

<p align="center"><a href="https://okkyuii.github.io/comic-fiesta-booking/"><strong>View original project ↗</strong></a></p>

<p align="center"><img src="assets/thank-you.svg" width="100%" alt="Thank you to everyone who visited, booked or shared Comic Fiesta 2026. You made every frame matter. With gratitude, Yui." /></p>

---

## A simpler way to plan a shoot.

A personal photography tool for choosing a convention day and time slot, entering shoot details, and sending a booking request. Built for the 19–20 December 2026 Comic Fiesta edition.

| | |
| :--- | :--- |
| **Choose a day** | Browse the convention schedule and time slots. |
| **Plan the session** | Request a one-hour cosplay photography shoot. |
| **Send a request** | Share character, contact, and optional shoot details via an email form. |

The event has passed. The 2026 booking workflow is now closed. Existing records are retained in a private, read-only archive for the organizer, with both a dashboard and the original four-step booking layout (date, time slot, meetup map, and read-only booking details).

## Built for the web.

React · Vite · Tailwind CSS · Lucide · Web3Forms · GitHub Pages

The `main` branch preserves the original browser-local prototype. Its booking flow sends Web3Forms email requests; it is not a shared booking database. The separately deployed 2026 event build uses Google sign-in and Firebase Firestore. Its closed-event archive is now restricted to the verified organizer account; new bookings and client-side record changes are disabled.

## Run locally.

```sh
npm ci
npm run dev
```

```sh
npm run build
npm run preview
```

The build check runs on GitHub Actions. The live site is hosted independently on the `gh-pages` branch.

## Client privacy.

Use fictional data for development and screenshots. Do not submit real client information while testing, or commit bookings, contact details, credentials, or original client photographs. Do not run development submission tests against the production form or database. Existing booking records are not included in this repository. See [revision history](CHANGELOG.md).

---

<p align="center"><sub>Comic Fiesta Booking · 2026 event archive · Revision 10</sub></p>
<p align="center"><sub>Independent photography project by Yui. Not an official Comic Fiesta service.</sub></p>

Original software code is licensed under the [MIT License](LICENSE). Photographs, client data, branding and third-party assets are excluded.
