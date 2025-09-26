# RainAlert — Monsoon Safety App

**RainAlert** is a lightweight, client-side web app that helps users stay safe during monsoon season by showing current weather, flood-risk areas, emergency contacts, community updates, and quick safety resources.

This repository contains a simple, mobile-friendly HTML/CSS/JS implementation that uses Leaflet for maps, the OpenWeatherMap API for live weather, and browser features (geolocation and localStorage) for an interactive experience.

---

## Live demo

> *This is a static app — open `index.html` in a browser with internet access to load external libs (Leaflet, Font Awesome, jsPDF) and fetch weather data.*

(Optionally add a screenshot or demo GIF here)

---

## Features

- Interactive map with flood-risk overlays (high / medium)
- Marked emergency shelters and ability to plot a simple safe route
- Weather dashboard powered by OpenWeatherMap
- Emergency contacts list with quick "Call" and "View Map" actions
- Community posting feed (saved to `localStorage`)
- User login simulation using `localStorage` (no backend)
- Downloadable monsoon safety guide (PDF generated with jsPDF)
- Modal dialogs for alert preferences, safe routes, volunteer sign-up, and more
- Responsive layout and accessible UI affordances (sticky header, back-to-top button)

---

## Files

- `index.html` — main application (HTML, inline CSS, and JavaScript)
- (optional) `assets/` — place any local icons or images here if you want to remove external CDN dependencies

---

## Prerequisites

- A modern web browser (Chrome/Firefox/Edge/Safari) with JavaScript enabled
- Internet access to load CDN-hosted libraries and call the OpenWeatherMap API

Optional (for local development):

- Node.js + `http-server` / `serve` / VS Code Live Server **or** Python 3 (for a local static server)

---

## Quick start — run locally

### Option A — Open directly

1. Clone the repo or download the files.
2. Open `index.html` in your browser.

> Note: Some browsers restrict `navigator.geolocation` or cross-origin requests when opening HTML directly from `file://`. If you notice issues, run a simple static server (below).

### Option B — Use a simple static server

Using Python (built-in):

```bash
# from the project root
python3 -m http.server 8080
# then open http://localhost:8080 in your browser
```

Using npm `serve`:

```bash
npm install -g serve
serve -s .  # serves the current directory
```

### Option C — VS Code Live Server

Install the Live Server extension and click "Go Live" from the status bar.

---

## Configuration

### OpenWeatherMap API key

The app requires an OpenWeatherMap API key to fetch live weather. Edit the `OPENWEATHERMAP_API_KEY` constant in the `<script>` block inside `index.html`:

```js
const OPENWEATHERMAP_API_KEY = 'YOUR_API_KEY_HERE';
```

Get a free API key at: https://openweathermap.org/api

### External CDN dependencies

This project loads several libraries from CDNs. If you prefer to self-host them, download the libraries and update the `<link>` and `<script>` tags in `index.html`.

- Leaflet (maps)
- Font Awesome (icons)
- jsPDF (PDF export)

---

## How it works / Implementation notes

- **Maps**: Leaflet is initialized with a default view centered on Hyderabad. Flood-risk areas, shelters and markers are rendered using `L.circle`, `L.marker` and `L.layerGroup`.
- **Weather**: `loadWeather()` fetches data from OpenWeatherMap (current weather endpoint) and updates the dashboard.
- **Location**: Uses `navigator.geolocation` to detect the user’s coordinates; falls back to the default city if denied.
- **Community posts & Auth**: `localStorage` stores a simulated logged-in user and the community posts array for persistence.
- **Routing**: Route plotting is performed client-side by drawing a simple `L.polyline` between the user's current coordinates and a destination marker (advisory only — not turn-by-turn navigation).

---

## Known limitations & TODOs

- No backend — authentication and posts are simulated on the client using `localStorage`.
- Route plotting is simplistic and does not account for impassable roads; integrate a routing service (OSRM, Mapbox Directions) for accurate navigation.
- Flood-risk data is simulated. Replace with authoritative real-time data (government or hydrology APIs) for production.
- Improve accessibility (ARIA labels for interactive controls and better screen-reader support).
- Add unit tests and UI tests if this project is extended into a real product.

---

## Security & privacy notes

- The project stores a username and posts in `localStorage` — avoid storing sensitive personal data here.
- The app requests geolocation permission; users should be informed how their location is used.

---

## Deploying to GitHub Pages

1. Push your repository to GitHub.
2. In the repository settings, enable GitHub Pages from the `main` branch (root) or `gh-pages` branch.
3. After a few minutes, your app will be available at `https://<your-username>.github.io/<repo-name>/`.

---

## Contributing

Contributions are welcome! Typical ways to contribute:

- Fix bugs or improve responsive styles
- Replace simulated datasets with real APIs
- Add automated tests
- Improve accessibility and localization

Please open an issue or submit a PR.

---

## License

Choose a license for your project (e.g., MIT). Example:

```
MIT License
Copyright (c) 2025 <Your Name>
```

---

## Credits

- Built with Leaflet, jsPDF and Font Awesome
- Icon assets from Flaticon (CDN)

---

## Contact

If you want help improving the README, adding CI/CD, or converting this to a React/Vite app, ping me here or open an issue in the repo.

---

*Generated for the RainAlert static web app.*

