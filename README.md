ATMOSPHERE — WEATHER FORECAST DASHBOARD

Atmosphere is a modern, glassmorphic weather forecast web application built with vanilla HTML5, JavaScript, Tailwind CSS, and Chart.js. It delivers real-time global weather updates via the Open-Meteo API alongside pre-grounded regional datasets for instant offline fallback.

1. ✨ KEY FEATURES

🎨 Dynamic Weather-Adaptive Themes

Automatically transitions background gradients based on live WMO weather codes and day/night cycles.

Supports six distinct visual moods: Clear Day, Partly Cloudy, Rain, Storm, Clear Night, and Partly Cloudy Night.

🌐 Live Forecasts & Offline Fallback

Integrates directly with the Open-Meteo Forecast API for real-time global meteorological updates.

Ships with grounded preset datasets (Chennai, Coimbatore, Madurai, Bengaluru, London, and Tokyo) for zero-latency loading and offline resilience.

🔍 Global City Search & Saved Locations

Features debounced autocomplete city search powered by the Open-Meteo Geocoding API.

Allows users to pin, switch, and manage favorite locations in a persistent quick-access bar via localStorage.

⏱️ 24-Hour Outlook & Interactive Charts

Displays a horizontally scrollable 24-hour forecast strip with hourly icons and temperatures.

Paired with an interactive Chart.js canvas that toggles smoothly between Temperature (spline line chart) and Precipitation Probability (bar chart).

📅 7-Day Extended Forecast

Presents interactive daily forecast rows complete with visual min/max temperature range bars.

Clicking any day reveals a detailed summary card highlighting Max UV Index, Wind Speed, Rain Probability, and a Condition Overview.

🧭 Atmospheric Bento Widgets

Wind & Gusts: Displays live wind speed, gust peaks, and an animated directional compass needle.

Sun & Daylight: Renders a custom SVG solar arc tracking sunrise, sunset, and real-time daylight progression.

Air & Comfort: Tracks UV index with a color-coded progress meter, barometric pressure, visibility distance, and dew point.

🌡️ Instant Unit Conversion

Seamless one-click switching between Metric (°C, km/h, hPa, km) and Imperial (°F, mph, inHg, mi) units.

Automatically remembers user unit preferences across browser sessions.

2. 🛠️ TECH STACK

Frontend Architecture:

HTML5 — Semantic structure and custom SVG graphics

Vanilla JavaScript (ES6+) — State management, API orchestration, and dynamic DOM rendering

Styling & UI Design:

Tailwind CSS (CDN v3.4.17) — Utility-first responsive layout grid

Custom Glassmorphism CSS — Frosted backdrop blurs, translucent borders, and smooth theme transitions

Data Visualization:

Chart.js (CDN v4.4.1) — Responsive hourly temperature curves and precipitation probability bars

External APIs (Zero API Key Required):

Open-Meteo Weather Forecast API — Hourly & 7-day meteorological forecasts

Open-Meteo Geocoding API — Global city search and coordinate lookup

Client-Side Persistence:

Browser localStorage — Persists atmosphere_unit and atmosphere_saved_ids

3. 📁 PROJECT STRUCTURE

├── index_3.html      # Complete single-file application (HTML, CSS, and JS)
└── README.md         # Project documentation


index_3.html: Self-contained production file bundling markup, glassmorphic styles, SVG widgets, Chart.js logic, and Open-Meteo API handlers.

README.md: Structured GitHub documentation covering features, setup, and optional database integration.

4. 🚀 GETTING STARTED

Step 1 — Clone or Download the Repository

git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>


Step 2 — Launch the Application

Direct Open: Double-click index_3.html to launch it immediately in any modern browser.

Local Server: Serve with VS Code Live Server or run npx serve . in your terminal.

Step 3 — Explore & Customize

Click Refresh in the top-right bar to pull live Open-Meteo data for the active city.

Use the Search bar to look up any city worldwide and pin it to your saved locations bar.

Toggle between °C and °F in the header, or switch the 24-hour chart view between Temperature and Precipitation.

5. 🗄️ OPTIONAL BACKEND INTEGRATION (SUPABASE)

Cloud Persistence Upgrade:

Pair this frontend with Supabase using the Supabase JS client to sync user preferences and weather logs across devices.

Recommended Relational Schema:

profiles: Stores user account metadata and default unit preferences (metric / imperial).

cities: Master directory of searched and pinned cities with latitude/longitude coordinates.

saved_cities: Join table linking authenticated users to their pinned quick-access locations.

weather_snapshots: Stores historical weather logs and cached API forecast payloads.
