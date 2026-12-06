# QuickCart 🛒

**Know what you owe before you reach the till.**

QuickCart is a mobile shopping assistant: scan items as you shop, watch a live running total against your budget, get an alert before you overspend, and pay from your phone.

> **Course:** Applied Human Computer Interaction (CS3014), Fall 2026
> **Phase 4:** High-Fidelity Figma Design and Working Application
> **University:** FAST-NUCES, Chiniot-Faisalabad Campus

---

## Links

| What | Link |
|---|---|
| Figma design file | https://www.figma.com/design/NI2684SwpCfD9VxSriOVKW |
| Figma prototype (view-only) | _add the Share → Prototype link here_ |
| Live app | _add the shared artifact / hosted URL here_ |
| Demo video (3–5 min) | _add the Google Drive / unlisted YouTube link here_ |

---

## The three core tasks

| Task | What the user does | Screens |
|---|---|---|
| **T1 Scan an item** | Scan or type a barcode, see the item and running total, swap to a cheaper option, remove with Undo | S-06, S-07, S-08 |
| **T2 Review and pay** | Review the cart, confirm, pick a payment method, pay, get a receipt with an Exit QR code | S-09, S-10, S-11 |
| **T3 Set a budget** | Set a budget and alert level (70/80/90%), get a warning at the chosen level, track spending by category | S-12, S-13 |

Supporting screens: Splash (S-01), Onboarding (S-02), Login and Sign Up (S-03, S-22), Reset PIN (S-04), Select Store (S-05), Purchase History (S-14), Profile (S-15), Help (S-16), and six app-wide states (offline, server error, session expired, camera, location and notification permission denied).

---

## Run it

No build step and no dependencies. It is a single HTML file.

**Option 1:** open `index.html` in Chrome or Edge.

**Option 2:** serve it locally:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

On a laptop the phone frame (360 × 800) scales to fit the window. On a phone it opens full screen.

### Test login

| Field | Value |
|---|---|
| Phone number | `03001234567` |
| PIN | `1234` |

Other things to try:

- **Sign Up** with any new `03XXXXXXXXX` number to see the empty states (no budget, no purchases).
- **Forgot PIN?** → the demo verification code is `482913` (any other code shows the error state).
- On **Payment**, tick *Demo: make this payment fail* to see the failed-payment state.
- On **Scan & Cart**, type `8961001` (or use *Scan next item*) to add items. An unknown number shows the scan error.
- Turn the network off to see the offline state.

---

## Features

- Live running total with a budget bar that turns amber at your alert level and red when over budget (colour is always paired with an icon and words).
- Cheaper-option suggestions with one-tap Swap, and a Deals list built from the items in your cart.
- Remove with **Undo**, quantity steppers at checkout, discounts and budget remaining shown before paying.
- Confirmation dialog before every payment, failed-payment recovery, and a digital receipt with an Exit QR code.
- Budget tracker with spending by category, and a setup screen with validation.
- Purchase history grouped by month with All / This week / This month filters.
- Loading, empty, error and offline states, with plain-language messages that say what went wrong and how to fix it.
- Accessibility: 48 × 48 px touch targets, labels above fields, WCAG 2.2 AA contrast, `aria` roles on radio groups and switches, reduced-motion support.

---

## Feature status (honest)

| Feature | Status | Notes |
|---|---|---|
| Login, Sign Up, Reset PIN | Working | Front end only, accounts stored in `localStorage` |
| Select store | Working | Three mock stores, search, loading and empty states |
| Scan item | **Partly** | Barcode is typed or simulated. There is no live camera in this build |
| Running total, budget alert, swap, undo | Working | |
| Checkout and payment | **Partly** | Payment is simulated. No real card, QR or wallet gateway |
| Receipt and Exit QR | **Partly** | The QR is a generated pattern, not a verified code. *Download PDF* shows a toast only |
| Budget setup and tracker | Working | |
| Purchase history, profile, help | Working | |
| Store-owner screens (S-17 to S-21) | Not built | Designed in Figma only |
| Back end / database | Not built | All data is local mock data |

---

## Tech stack

| Layer | Choice |
|---|---|
| Front end | HTML, CSS and vanilla JavaScript (one file, no framework) |
| Data | Mock product catalogue in code, `localStorage` for the user, cart, budget and receipts |
| Fonts | [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts, SIL OFL) |
| Icons | Outline icons in the [Lucide](https://lucide.dev) style (ISC) |
| Design | Figma (design system with variables and components, hi-fi screens, prototype) |

---

## Design system

Built in Figma on the **Design System** and **Components** pages:

- **Variables:** Primitives, Color (22 semantic tokens), Spacing (4 to 48 px, multiples of 8), Radius.
- **Type:** Inter, 6 text styles (Display, Heading 1, Heading 2, Body, Caption, Button).
- **Components with variants:** Button, Input field, Tab bar, App bar, Card / list item, Toast, Dialog, Empty state, Loading indicator, Budget meter.

| Role | Token | Hex |
|---|---|---|
| Main buttons | `color/primary` | `#06322F` |
| Links, outlines, active tab | `color/secondary` | `#0B4F4A` |
| Screen background | `color/background` | `#F6EEDF` |
| Cards, inputs | `color/surface` | `#EADFC8` |
| Warning (budget alert) | `color/warning` | `#F59E0B` |
| Error | `color/error` | `#B42318` |
| Success | `color/success` | `#1E7B45` |

---

## Project structure

```
quickcart-ahci/
├── index.html     # the whole app (markup, styles, logic)
├── README.md
├── .gitignore
└── docs/          # put exported Figma screens / screenshots here
```

---

## Team

| Roll number | Name | Main contribution |
|---|---|---|
| 24-0648 | _name_ | _e.g. design system, Figma screens_ |
| 24F-0572 | _name_ | _e.g. prototype, documentation_ |
| 24F-0556 | _name_ | _e.g. front-end app, README_ |

---

## Generative AI declaration

Claude (Anthropic) was used to help build the Figma design system, screens and prototype wiring, to write the front-end code in `index.html`, and to draft this README. Every member can explain any screen, design decision and line of code.

## Credits

Inter font (Google Fonts), Lucide icon style, all store names, prices and products are made-up sample data.

## Notes

- All data stays in your browser. Clearing site data resets the app.
- PINs are stored in `localStorage` for this course demo only. A real version must hash and verify them on a server.
