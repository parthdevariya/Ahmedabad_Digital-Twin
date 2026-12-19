# Ahmedabad Digital Twin · AMDAVAD·TWIN

**An interactive 3D twin of the Ahmedabad metro region that runs in a single HTML file. No install, no build, no server.**

▶ **[Open the live twin](https://parthdevariya.github.io/Ahmedabad_Digital-Twin/)**

![three.js](https://img.shields.io/badge/three.js-r128-black)
![single file](https://img.shields.io/badge/single%20file-HTML-orange)
![license](https://img.shields.io/badge/license-CC0-green)

Thirty real districts, from the Old City and Kalupur to SG Highway, Shela and the GIDC belts. Each has its own traffic, air quality, power-grid load and an analyst note. You can orbit, zoom, scrub the time of day and watch the city react.

## What you can do

- **Fly the city.** Orbit, pan with glide, and zoom across a stylised-realistic metro region with the river, metro lines, major and minor streets.
- **Watch live traffic.** Animated cars, auto rickshaws, scooters, bikes and trucks, each type styled from the *Vehicle Garage*.
- **Switch data layers.** Traffic, air quality, grid-load heat, metro lines, minor streets and district labels.
- **Scrub the clock.** A time slider moves the day from dawn to night. Lighting, traffic and pulse indicators follow it.
- **See the weather.** Fog, haze, rain and monsoon conditions change the atmosphere and visibility, synced to live Ahmedabad weather when an API backend is available.
- **Inspect any district.** Click a zone for population, traffic index, AQI, grid load, service coverage and a short planning note (for example "EW metro terminus; park-and-ride demand exceeds capacity").
- **Check the City Pulse.** Region-wide KPIs (AQI, traffic, grid, vehicles on road) plus a live ticker.
- **Ask the ops assistant** questions such as *"Which district needs attention right now and why?"* or *"Compare air quality: industrial east vs residential west."*

> The 3D twin, simulation, layers and inspector run entirely in the browser. The ops assistant and live-weather sync call an LLM API and only work where that API is reachable. Without it, the twin falls back to estimated weather.

## Districts modelled

Old City · Bhadra, Kalupur · Saraspur, Bapunagar, Nikol, Vastral, Odhav GIDC, Naroda GIDC, Kathwada, Hansol · SVPI Airport, Maninagar, Ramol · Hathijan, Vatva GIDC, Narol, Motera · Sabarmati, Chandkheda, Zundal · Adalaj, Ranip, Gota, SG Highway · Thaltej, Bodakdev, Vastrapur, Navrangpura · CG Road, Ashram Road, Paldi · Vasna, Vejalpur, Juhapura, Sarkhej, Bopal · South Bopal, Shela · Ghuma and Sanand GIDC.

District figures are illustrative indicators for simulation and demonstration. They are not official statistics.

## Run it locally

```bash
git clone https://github.com/parthdevariya/Ahmedabad_Digital-Twin
open Ahmedabad_Digital-Twin/ahmedabad-digital-twin.html   # or double-click it
```

That's it. Everything is in one file: three.js from a CDN, and the rest is plain HTML, CSS and JavaScript.

## Where this could go

- 🏙️ Smart-city planning: test a new metro station, flyover or BRTS change before building it
- 🚦 Traffic: congestion, event surges (Motera match days) and signal priority
- 🌳 Environment: AQI gradients, heat islands and green cover
- 🚨 Emergency response: evacuation routes and resource placement
- 🛰️ GIS: real road networks (OpenStreetMap), building footprints and satellite layers
- 📡 IoT: live feeds from traffic, air-quality and grid sensors
- 🤖 AI research: a realistic Indian city sandbox for simulation, agents and autonomous-vehicle testing

## Contributing

Ideas, issues and pull requests are welcome, especially real open data (OSM roads, ward boundaries, CPCB air-quality stations), performance work, and new simulation layers.

## License

[CC0 1.0](LICENSE). Use it for anything.

---

Created by [Parth Devariya](https://parthdevariya.com).
