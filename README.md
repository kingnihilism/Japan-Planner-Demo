# JPN//DEMO — Japan Travel Planner

A local-first travel planning app built with vanilla JavaScript, HTML, and CSS. Organize research, build daily itineraries, compare lodging, and keep travel logistics in one place.

**[Try the live demo](https://kingnihilism.github.io/Japan-Planner-Demo/)** · **[Browse the source](https://github.com/kingnihilism/Japan-Planner-Demo)**

> **Portfolio demonstration:** The November 2031 trip, hotels, providers, prices, and saved destinations are fictional. They are not reservations, confirmed rates, or travel recommendations.

## Take a quick tour

1. Open **Today in Japan** and choose a sample trip day to preview its hotel, transfers, and activities.
2. In **Places**, schedule a fictional destination into the itinerary without retyping it.
3. Add a **Research** find, assign tags, and mark the source verified before scheduling it.
4. Open **Logistics** to expand hotel cards, edit a backup accommodation estimate, or check off transfer tasks.
5. Explore **Travel Ops** for connectivity, luggage forwarding, disruption plans, departure preparation, and offline-reference checklists.
6. Switch the theme to try the red, yellow, and blue palettes.

Changes are saved in your current browser. You do not need an account.

## Features

| Area | What you can do |
| --- | --- |
| Dashboard | Track the departure countdown, sample trip fund, upcoming deadlines, and route |
| Research & social finds | Capture links and notes, filter categories and tags, and verify finds |
| Places & itinerary | Schedule saved places, add activity costs, and switch to backup activities |
| Budget & bookings | Track estimates, actual costs, payments, currencies, and linked booking expenses |
| Logistics | Review hotel details, nearby transit, backup hotels, baggage, and transfer checklists |
| Travel Ops | Manage readiness checklists, forwarding records, document references, and contingency notes |
| Packing & tips | Organize items by bag, mark packed items, and save categorized advice |
| Backups | Export demo data as JSON and restore a compatible demo backup |

The interface includes responsive layouts, collapsible accommodation cards, page shortcuts, preserved note formatting, and three Persona-inspired color palettes.

## Data and privacy

- Data is stored in this browser using `localStorage`; it is not synced across devices.
- The app has no application server, account system, or analytics code. GitHub Pages provides the hosting.
- The public demo uses its own storage keys and accepts only its compatible demo backups.
- Do not enter sensitive information or import personal travel records into this public demonstration.
- Export JSON before clearing site data or changing browsers. Exported files contain whatever you entered; keep them out of public repositories.
- **Restore sample records** restores the seeded collections while retaining user-created records. It does not erase all local data.

An already-loaded page can display locally saved information while disconnected. A fresh visit or reload without internet is not guaranteed to work. The Offline Access checklist is a manual preparation aid.

## Run locally

No build step or package installation is required.

```sh
git clone https://github.com/kingnihilism/Japan-Planner-Demo.git
cd Japan-Planner-Demo
python3 -m http.server 8080 --bind 127.0.0.1
```

On Windows, use `py -m http.server 8080 --bind 127.0.0.1` if needed. Open **http://127.0.0.1:8080** in a browser.

## Project structure

```text
index.html       Views, navigation, and forms
styles.css       Responsive layouts and theme palettes
app.js           Core planner, fictional seed data, and local persistence
travel-ops.js    Operational checklists and backup integration
```

## Implementation highlights

- Event-driven forms and shared rendering functions without a frontend framework
- Local persistence with backup validation and migration
- Escaped user text and HTTP/HTTPS source-link validation
- Separate Travel Ops module storage and coordinated backup restoration
- Date-aware itinerary previews using Japan local time

This repository is a standalone demonstration with fictional seed data.
