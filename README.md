# Menyer

A single-file, mobile-first web app for planning your week of meals around calorie and macro targets, with a dynamic shopping list, batch cooking and freezer tracking.

## Features

- **Weekly meal plan** – breakfast, lunch and dinner plus 0–2 snacks per day; any meal can be skipped for a day ("Hoy no").
- **Macro targets with tolerance ranges** – calorie ring and protein/carb/fat bars per day, showing whether the day is within target.
- **Auto-fill** – fills a day or the whole week automatically, avoiding the same main protein or carb source at lunch and dinner.
- **Dish picker with feedback** – when you swap a dish it tells you how far over or under your targets you would be, and still lets you choose it.
- **Automatic complements** – if the dishes fall short on carbs or fat, the app adds simple foods (fruit, bread, nuts, oil, dark chocolate…) to close the gap.
- **Snack, bread and protein-shake suggestions** – suggests snacks from the recipe book that fit what is missing, a 40 g bread add-on when only carbs are missing, and the shake when protein is low.
- **Batch cooking planner** – choose how many days you want to cook in the next 7; the rest of the week is covered with leftovers and frozen portions.
- **Kitchen view** – what to cook in the next 7 days, grouped by recipe, with an estimated finish time that includes cleaning based on the utensils used.
- **Fridge and freezer tracking** – portions are added when you cook and subtracted when you mark a meal as eaten; each meal shows where it is and how many portions are left.
- **Dynamic shopping list** – generated from the plan minus what is already in the pantry, for a chosen date range; checked items move to the pantry. Recipes made as a whole batch (cakes, cookies…) buy the full batch.
- **Recipe book** – 115 built-in recipes (58 mains, 12 breakfasts, 18 snacks, 27 desserts) and 138 foods with nutrition per 100 g. Each recipe has steps, utensils and time; tap an ingredient to see its macro breakdown. You can add your own recipes and foods.
- **Calendar** – month view of planned days, cooking days, freezer days and shopping days.
- **Progress** – weight log and monthly adherence to targets.
- **Backup** – export/import all data as a JSON file or via the clipboard.
- **Responsive UI** – bottom navigation on phones, sidebar and two-column plan on desktop; swipe or arrow keys to change day; light/dark theme follows the system.

## Screenshots

| Day plan | Kitchen | Shopping list |
|---|---|---|
| ![Day plan](docs/screenshot-plan.png) | ![Kitchen](docs/screenshot-kitchen.png) | ![Shopping list](docs/screenshot-shopping.png) |

| Recipes | Calendar |
|---|---|
| ![Recipes](docs/screenshot-recipes.png) | ![Calendar](docs/screenshot-calendar.png) |

![Desktop layout](docs/screenshot-desktop.png)

## Tech stack

- Vanilla HTML, CSS and JavaScript in a single `index.html` – no framework, no dependencies, no build step.
- `localStorage` for persistence.
- Service Worker + Web App Manifest for offline use and installation.
- Modern CSS: grid, media queries, `light-dark()` / `color-scheme`, `content-visibility`.
- Clipboard API and Blob downloads for copying the shopping list and backups.
- Inline SVG icons; Figtree font from Google Fonts (falls back to the system font offline).

## Running it

**Locally:** you can open `index.html` directly in a browser. To test the service worker, serve the folder over HTTP:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

**GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root. The app is then available at `https://monica-salcudean.github.io/menyer/`. On a phone, use "Add to Home Screen" to install it.

## Offline mode and data storage

- All code and the recipe/food database are inside `index.html`; the app makes no API calls.
- `sw.js` caches the app shell (`index.html`, manifest and icons) on first visit. It uses network-first for the app's own files, so new versions arrive when online, and falls back to the cache offline. The web font is cached when available.
- All user data (plan, shopping list, pantry, fridge/freezer, custom recipes, weight log) is stored in the browser's `localStorage` under the key `mi-plan-comidas-v1`. Nothing is sent to a server.
- Data is per browser and device: use **Settings → Backup** to export a JSON file and import it elsewhere.

## Project structure

```
menyer/
├── index.html            # the whole app: markup, styles, logic and the recipe/food database
├── sw.js                 # service worker (offline cache)
├── manifest.webmanifest  # PWA metadata
├── icon-192.png
├── icon-512.png
├── docs/                 # screenshots
└── README.md
```

## Roadmap

1. **Cooking mode** – step-by-step view with built-in timers for timed steps and Screen Wake Lock so the screen stays on.
2. **Freezer expiry dates** – store the freeze date per portion and warn before it expires.
3. **Split data from code** – move recipes and foods to JSON files with a small build step, and add unit tests for the macro, auto-fill and shopping-list calculations.
4. **Calendar reminders** – export cooking days, thawing reminders and shopping days as an `.ics` file.
5. **English UI** – the interface is currently in Spanish; add i18n with an English locale.
