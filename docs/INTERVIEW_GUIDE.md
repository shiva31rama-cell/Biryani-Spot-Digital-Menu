# Biryani Spot Digital Menu — Project and Interview Guide

## 1. Explain it simply

This project turns a restaurant's printed menu into a mobile-friendly website that customers can open from a QR code. Customers can browse categories, search dishes, switch the display language, filter vegetarian/non-vegetarian items, see available price sizes, and prepare a selection/enquiry.

It is a static frontend application. Menu records are shipped with the website; there is no online ordering backend, payment gateway, owner admin panel, or server-side order processing in the documented version.

Interview introduction:

> “I built a mobile-first digital menu for a restaurant using React and TypeScript. I kept the menu data in one typed source file and separated restaurant configuration, language mappings, and special-dish selection. The browser handles search, filters and customer selection locally. I added installable PWA metadata and an offline app-shell service worker, and configured GitHub Actions to validate the menu and build before deployment.”

## 2. Technologies and roles

| Technology | What it does |
| --- | --- |
| React 19 | Renders the menu interface and interactive components |
| TypeScript | Defines menu structures and catches type errors during compilation |
| Vite | Development server and production build |
| Tailwind CSS tooling | Supports styling/build integration |
| lucide-react | Provides interface icons |
| Web App Manifest | Describes the installable web application |
| Service Worker | Caches the app shell and same-origin assets for repeat/offline access |
| Oxlint / TypeScript compiler | Static checks and build-time validation |
| Cloudflare Workers | Serves the configured static asset application through the Worker deployment setup |
| GitHub Actions | Runs menu validation, lint/build checks and deployment workflow |

## 3. Customer workflow

1. Customer scans the restaurant QR code and opens the menu URL.
2. The browser loads the static application and its menu data.
3. The customer selects a category or searches by dish/category name.
4. The UI filters the data without making a database request.
5. The language mapping displays the requested English/Telugu-script labels.
6. Dietary filters and Half/Full or other configured size choices help the customer understand the menu.
7. The customer may add items to the local selection and prepare an enquiry.
8. The WhatsApp handoff opens a message for the customer to review and send. It does not itself confirm an order or payment.

## 4. How the code is organised

- `src/data/menu.ts`: canonical source of dish categories, names, prices, dietary markers and IDs.
- `src/data/specials.ts`: list of dish IDs/names promoted as current specials; prices continue to come from the canonical menu.
- `src/config/restaurant.ts`: owner-confirmed restaurant contact and public business details.
- `src/i18n.ts`: bilingual display labels and mapping helpers.
- `src/App.tsx`: React application and main user interactions.
- `src/index.css`: visual and responsive layout rules.
- `src/main.tsx`: application entry point and service-worker registration.
- `public/manifest.webmanifest`: install metadata.
- `public/sw.js`: cache lifecycle and app-shell support.
- `scripts/validate-menu.mjs`: data, asset, metadata and service-worker checks.
- `.github/workflows/`: build and deployment automation.
- `wrangler.jsonc`: Cloudflare deployment configuration.

A key design decision is keeping the menu as the single source of truth. A special card should reference a menu item instead of defining a second copy of its price.

## 5. Local setup and verification

```bash
npm install
npm run dev
```

Before handoff, run:

```bash
npm run test:menu
npm run lint
npm run build
```

Use the GitHub Actions result to review the repository's automated checks. A successful build does not verify real restaurant prices, contact numbers, owner approvals, or visual behavior on every physical phone.

## 6. Data and business rules

- Keep dish IDs stable when only a name or price changes.
- Keep IDs unique.
- Keep the vegetarian marker accurate.
- Use the existing helper/data structure for single-price and size-based dishes.
- Specials should point to existing menu entries.
- Confirm every price and category with the restaurant owner before publication.
- Contact details and opening hours must be owner-confirmed.
- Do not put secrets or payment credentials in the frontend repository.

## 7. Interview questions

**Why keep menu data separate from the UI?**  
The content can be maintained without rewriting rendering components. It also gives validation scripts a clear source to inspect.

**Why TypeScript?**  
It makes the expected shape of categories and menu items explicit and catches many mistakes at build time.

**How does search work?**  
The app compares the query with the menu's searchable names/category labels and renders the matching records locally.

**Why use a service worker?**  
It can cache the app shell and same-origin assets after an initial successful load, so the menu can remain available during a temporary connection loss. It does not make every external service or first visit offline.

**Is this a full ordering system?**  
No. The current WhatsApp action is a customer-reviewed enquiry handoff. There is no payment flow or server-side order confirmation.

**Why not use a database?**  
The current menu changes through source updates and a new deployment. A database/admin panel would only be needed if the restaurant requires live owner editing or server-side order state.

## 8. Suggested live walkthrough

1. Open the QR destination on a phone-sized browser.
2. Browse categories and search a dish in both languages.
3. Demonstrate the dietary filter and a size-based price.
4. Show how a special references the canonical menu data.
5. Explain what the service worker caches and how to test repeat access.
6. Open the menu validation script and show how it checks content/assets.
7. Explain honestly that order submission, online payment, and owner live-editing are not part of this version.

## 9. Limitations to explain confidently

This version is a static customer menu. Menu content updates require a source change and redeployment. The WhatsApp action is not an integrated order system. Offline use depends on a prior successful load and cached assets. Restaurant prices, photos, hours and contact data still need owner verification.
