# Mana Ooru – Smart Community Platform (prototype)

A clickable front-end prototype for reporting civic problems (garbage, potholes, drainage, water, streetlights), tracking how they get fixed, and managing them from a ward office.

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript, with no framework and no build step. All the data is sample data.

## Run it
- **Locally:** double-click `index.html`, or run `python -m http.server` in this folder and open http://localhost:8000
- **GitHub Pages:** push this folder to a repository, then go to Settings → Pages → Deploy from branch → `main` / root.

## Screens (switch between them with the bar at the bottom right)
| Route | Screen |
|---|---|
| `#/` | Landing page: hero, how it works, features, section for authorities |
| `#/app/home` | Citizen dashboard: stats, nearby issues, "me too" votes |
| `#/app/report` | 3-step report flow: category → photo & details → location & review → submit |
| `#/app/track` | My reports, with a status timeline and before/after verification |
| `#/app/map` | Issue map with status filters and clickable pins |
| `#/app/community` | Clean-up drives (join/leave), ward leaderboard, badges |
| `#/authority` | Ward officer panel: filterable queue, assign team, update status, charts |
| `#/mobile` | Mobile app home screen |

## How the code is organised
- **CSS (top of the file):** design tokens in `:root`, the glass style (`.g`), buttons, animations and responsive rules.
- **Data:** `CATS`, `ST` (statuses), `ISSUES`, `EVENTS`, `BOARD`. Change these to change what the screens show.
- **State:** the `S` object holds everything the user changes (votes, report steps, status updates).
- **Views:** `Landing()`, `CitizenApp()`, `Authority()` and `Mobile()` each return HTML strings. `render()` redraws the current route.
- **Events:** a single click handler reads `data-act` / `data-id` attributes on buttons.

## Next steps toward a real app
Replace the sample arrays with API calls to a backend (Flask or Spring Boot) and a MySQL database with tables such as `users`, `wards`, `issues`, `issue_photos`, `status_history`, `upvotes` and `events`. Replace the drawn map with Leaflet + OpenStreetMap, and connect the photo upload to storage and a YOLO model for auto-categorisation.
