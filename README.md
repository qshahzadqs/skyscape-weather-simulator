# SkyScape — Global Landmark Weather Simulator

A single-file, zero-build web application featuring real-time atmospheric relighting, Three.js 3D precipitation & landmarks, procedural Web Audio soundscapes, and 5-day hourly weather forecasts for 26+ iconic landmarks and any city on Earth.

## Features
- **Dual Visual Modes:** Seamless switching between **Real Photo + 3D Weather** (Wikimedia Commons / Wikipedia photography with live relighting) and **Full 3D Scene** (Three.js PBR landmarks, atmospheric sky dome, and night starfield).
- **Live Weather & 5-Day Timeline:** Powered by Open-Meteo (free, no API key required) with automatic offline climate fallback.
- **Global Search & Geolocation:** Search any city worldwide or click **Near Me** to load local weather.
- **Sandbox Mode:** Override condition, temperature, time of day, cloud cover, wind speed, humidity, and haze in real time.
- **Procedural Soundscape:** Web Audio API synthesized wind, rain, and distance-delayed thunder.
- **Shareable Links:** Deep-linking via `?city=paris&mode=photo&unit=C`.

## Publishing

Because `index.html` is 100% self-contained with no build step, you can publish it anywhere in seconds:

- **Netlify Drop:** Drag and drop the `skyscape/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **GitHub Pages:** Push `index.html` to a GitHub repository and enable **Settings → Pages → Deploy from branch (`main`)**.
- **Cloudflare Pages / Vercel:** Deploy the `skyscape/` directory as a static site (no build command needed).
