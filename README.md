# Atmosphere

**A glassmorphic weather dashboard that adapts its look to the sky.**
Built with vanilla JavaScript, Tailwind CSS and Chart.js. No build step, no API key, one file.

![Status](https://img.shields.io/badge/build-none%20required-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![API](https://img.shields.io/badge/data-Open--Meteo-orange)

<!-- Add a screenshot or GIF here: ![Atmosphere screenshot](docs/screenshot.png) -->

---

## Highlights

- **Weather-adaptive themes**: backgrounds shift with live WMO weather codes and the day/night cycle across six moods: Clear Day, Partly Cloudy, Rain, Storm, Clear Night and Partly Cloudy Night.
- **Live data with offline fallback**: real-time forecasts from Open-Meteo, plus bundled presets (Chennai, Coimbatore, Madurai, Bengaluru, London, Tokyo) that load instantly and work offline.
- **Global city search**: debounced autocomplete via the Open-Meteo Geocoding API. Pin favorites to a quick-access bar that persists between visits.
- **24-hour outlook**: a scrollable hourly strip with icons and temperatures, plus an interactive chart that toggles between temperature (spline line) and precipitation probability (bars).
- **7-day forecast**: daily rows with min/max range bars. Click a day for max UV index, wind speed, rain probability and a condition summary.
- **Atmospheric widgets**:
  - *Wind & Gusts*: speed, gust peaks and an animated compass needle.
  - *Sun & Daylight*: a custom SVG arc showing sunrise, sunset and daylight progress.
  - *Air & Comfort*: color-coded UV meter, pressure, visibility and dew point.
- **One-click units**: switch between Metric (°C, km/h, hPa, km) and Imperial (°F, mph, inHg, mi). Your choice is remembered.

## Quick Start

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

Then either:

| Method | How |
| --- | --- |
| Open directly | Double-click `index_3.html` |
| Local server | `npx serve .` or VS Code Live Server |

## Usage

1. **Refresh** (top-right) pulls live data for the active city.
2. **Search** for any city worldwide and pin it to your saved bar.
3. **Toggle** °C/°F in the header, or switch the hourly chart between Temperature and Precipitation.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5, inline SVG |
| Logic | Vanilla JavaScript (ES6+) |
| Styling | Tailwind CSS 3.4.17 (CDN) and custom glassmorphism CSS |
| Charts | Chart.js 4.4.1 (CDN) |
| Data | Open-Meteo Forecast API and Geocoding API (no key needed) |
| Storage | `localStorage` |

**Stored keys:** `atmosphere_unit`, `atmosphere_saved_ids`

## Project Structure

```
├── index_3.html   # Entire app: markup, styles, SVG widgets, charts, API logic
└── README.md
```

## Roadmap: Cloud Sync with Supabase (optional)

Sync preferences and saved cities across devices using the Supabase JS client. Suggested schema:

| Table | Purpose |
| --- | --- |
| `profiles` | User metadata and default unit (`metric` / `imperial`) |
| `cities` | Directory of searched and pinned cities with coordinates |
| `saved_cities` | Join table linking users to pinned cities |
| `weather_snapshots` | Historical logs and cached forecast payloads |

## Data Attribution

Weather data by [Open-Meteo](https://open-meteo.com/), used under their free non-commercial terms. Check their licensing if you plan commercial use.

## License

MIT. Add a `LICENSE` file to the repository.
