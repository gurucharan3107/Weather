Atmosphere — Weather Forecast Dashboard

Atmosphere is a modern, glassmorphic weather forecast web application built with vanilla HTML5, JavaScript, Tailwind CSS, and Chart.js. It delivers real-time global weather updates via the Open-Meteo API alongside pre-grounded regional datasets for instant offline fallback.

✨ Key Features

Dynamic Weather-Adaptive Themes: Automatically transitions the background gradient based on live WMO weather codes and day/night cycles (Clear Day, Partly Cloudy, Rain, Storm, Clear Night, and Partly Cloudy Night).

Live Forecasts & Offline Fallback: Integrates with the Open-Meteo Forecast API for live weather updates while maintaining grounded preset datasets (Chennai, Coimbatore, Madurai, Bengaluru, London, and Tokyo) for instant loading.

Global City Search & Saved Locations: Features debounced autocomplete city search powered by the Open-Meteo Geocoding API, allowing users to pin and manage favorite cities in a persistent quick-access bar via localStorage.

24-Hour Outlook & Interactive Charts: Displays a horizontally scrollable 24-hour forecast strip paired with a Chart.js visualization that toggles between Temperature (smooth spline line chart) and Precipitation Probability (bar chart).

7-Day Extended Forecast: Interactive daily forecast rows with visual temperature range bars and a detailed summary card (Max UV, wind speed, rain probability, and condition overview) when any day is selected.

Atmospheric Bento Widgets:

Wind & Gusts: Live wind speed, gust metrics, and an animated directional compass needle.

Sun & Daylight: Custom SVG solar arc tracking sunrise, sunset, and daylight progression.

Air & Comfort: UV index progress meter, barometric pressure, visibility distance, and dew point.

Unit Conversion: Instant switching between Metric (°C, km/h, hPa, km) and Imperial (°F, mph, inHg, mi) units, saved automatically across sessions.

🛠️ Tech Stack

Frontend: HTML5, Vanilla JavaScript (ES6+)

Styling: Tailwind CSS (CDN v3.4.17) + Custom Glassmorphism CSS

Data Visualization: Chart.js (CDN v4.4.1)

APIs:

Open-Meteo Weather Forecast API (No API key required)

Open-Meteo Geocoding API

Storage: Browser localStorage (atmosphere_unit, atmosphere_saved_ids)

📁 Project Structure

├── index_3.html      # Complete single-file application (HTML, CSS, and JS)
└── README.md         # Project documentation


🚀 Getting Started

Clone or Download the repository files to your local machine:

git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>


Open the Application:

Double-click index_3.html to open it directly in any modern web browser, or

Serve it using a local development server (e.g., VS Code Live Server or npx serve .).

Usage:

Click Refresh in the top-right bar to fetch live Open-Meteo data for the active city.

Use the Search bar to look up any city worldwide and pin it to your saved bar.

Toggle between °C and °F in the header or switch the 24-hour chart between Temperature and Precipitation.

🗄️ Optional Backend Integration (Supabase)

If you wish to persist user profiles, saved city lists, and historical weather snapshots in a cloud database, you can pair this frontend with Supabase using the Supabase JS client across four relational tables:

profiles — User preferences and default unit settings

cities — Master directory of searched/pinned locations and coordinates

saved_cities — Join table linking users to their pinned quick-access cities

weather_snapshots — Historical weather logs and cached forecast payloads
