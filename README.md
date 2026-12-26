<h1 align="center">Comic Fiesta Booking</h1>
<p align="center"><strong>Make time for every frame.</strong><br>A compact photography session booking experience for Comic Fiesta 2026.</p>

<p align="center"><img src="https://img.shields.io/badge/event-2026-8c526e?style=flat" alt="2026 event"> <img src="https://img.shields.io/badge/status-past%20event-98989f?style=flat" alt="Past event"> <a href="https://github.com/okkyuii/comic-fiesta-booking/actions/workflows/build-check.yml"><img src="https://github.com/okkyuii/comic-fiesta-booking/actions/workflows/build-check.yml/badge.svg" alt="Build check"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-616161?style=flat" alt="MIT code license"></a></p>

<p align="center"><a href="https://okkyuii.github.io/comic-fiesta-booking/"><strong>View original project ↗</strong></a></p>

---

## A simpler way to plan a shoot.

A personal photography tool for choosing a convention day and time slot, entering shoot details, and sending a booking request. Built for the 19–20 December 2026 Comic Fiesta edition.

| | |
| :--- | :--- |
| **Choose a day** | Browse the convention schedule and time slots. |
| **Plan the session** | Request a one-hour cosplay photography shoot. |
| **Send a request** | Share character, contact, and optional shoot details via an email form. |

The event has passed. The original site is retained for reference; please do not submit new bookings for the past event.

## Built for the web.

React · Vite · Tailwind CSS · Lucide · Web3Forms · GitHub Pages

The booking interface remembers locally submitted slots in the current browser. It sends requests through Web3Forms; it **does not** maintain a shared booking database or guarantee global slot availability across devices. Confirmation and availability must be managed by the photographer.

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

Use fictional data for development and screenshots. Do not submit real client information while testing, or commit bookings, contact details, credentials, or original client photographs. The form's Web3Forms access key identifies its email destination; it is intended for public frontend use, but abuse protection should be considered before reopening bookings.

---

<p align="center"><sub>Comic Fiesta Booking · 2026 event edition</sub></p>
<p align="center"><sub>Independent photography project by Yui. Not an official Comic Fiesta service.</sub></p>

Original software code is licensed under the [MIT License](LICENSE). Photographs, client data, branding and third-party assets are excluded.
