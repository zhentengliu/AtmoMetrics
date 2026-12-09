# AtmoMetrics

[![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=222)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Hosted on Netlify](https://img.shields.io/badge/hosted%20on-Netlify-00C7B7?logo=netlify&logoColor=white)](https://www.netlify.com/)

AtmoMetrics is a browser-based environmental monitoring dashboard for exploring temperature and relative-humidity readings from public ThingSpeak channels. It presents source-channel data, comparisons, browser-calculated statistics, project-channel output, and CSV export in a responsive single-page interface.

**Live dashboard:** [atmometrics.netlify.app](https://atmometrics.netlify.app/)

## Objectives

- Retrieve public environmental readings from two source channels.
- Compare their temperature and humidity records while preserving timestamps.
- Present the project's designated output channel alongside source monitoring.
- Make the data, calculations, and project methodology accessible through a web dashboard.

## Features

- Nine hash-routed views: Overview, Our Channel, Channel A, Channel B, Comparison, MATLAB analysis, Data explorer, Methodology, and Settings.
- Direct ThingSpeak feed retrieval for three configured public channels.
- ThingSpeak-hosted charts embedded alongside lightweight SVG comparisons rendered in the browser.
- Browser statistics for mean, sample standard deviation, difference of means, and linear trend per day.
- Channel A temperature conversion from Fahrenheit to Celsius for comparisons and browser statistics; source records and CSV exports retain their original values.
- A data table and CSV export for the selected channel.
- Selectable 1-, 7-, 14-, or 30-day windows; optional 1-, 5-, or 15-minute polling; and light/dark themes. Preferences are stored in the browser's local storage.
- Responsive layout for narrow screens.

## Technologies

- HTML5, CSS3, and plain JavaScript (no framework, package manager, or build step).
- ThingSpeak's public channel feeds and embedded charts.
- Netlify static hosting.

## System architecture

The browser fetches public ThingSpeak JSON feeds, prepares records and calculations locally, and renders the dashboard. ThingSpeak-hosted chart pages are embedded separately. Netlify serves the static site; no application server or MATLAB runtime is included in this repository.

![AtmoMetrics system architecture](docs/system-architecture.png)

The dashboard labels channel 3573437 as the project's MATLAB-processed output channel. The browser code only reads and displays that channel; it does not run MATLAB or verify how those values were generated.

## Project structure

```text
AtmoMetrics/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
├── netlify.toml
├── style.css
├── js/
│   ├── api.js
│   ├── app.js
│   ├── components.js
│   ├── config.js
│   ├── state.js
│   ├── utils.js
│   └── pages/
│       ├── analysis.js
│       ├── comparison.js
│       ├── data-explorer.js
│       ├── methodology.js
│       ├── our-channel.js
│       ├── overview.js
│       ├── settings.js
│       └── source-channels.js
├── screenshots/
│   ├── 1. Overview.png
│   ├── 2. Our Channel.png
│   ├── 3. Channel A.png
│   ├── 4. Channel B.png
│   ├── 5. Comparison.png
│   ├── 6. Data explorer.png
│   ├── 7. MATLAB analysis.png
│   ├── 8. Methodology.png
│   ├── 9. Settings.png
│   ├── 10. Light interface.png
│   └── README.md
└── docs/
    ├── architecture.md
    ├── methodology.md
    └── system-architecture.png
```

### JavaScript file guide

- `js/config.js` contains the three channel IDs, display metadata, and navigation entries.
- `js/api.js` retrieves feeds, schedules refreshes, and exports CSV files.
- `js/state.js` and `js/utils.js` hold shared state, browser preferences, formatting, unit conversion, and statistics.
- `js/components.js` builds shared cards, ThingSpeak embeds, SVG plots, and comparative statistics.
- `js/app.js` handles navigation, event wiring, rendering, and startup.
- `js/pages/` contains the individual dashboard views.

Scripts are loaded in dependency order from `index.html` using deferred classic scripts. They are not ES modules and there is no `main.html` compatibility entry point in this checkout.

## Run locally

There are no dependencies to install or build commands to run. Serve the project root over HTTP so browser requests to ThingSpeak work:

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Start Python's static file server:

   ```powershell
   py -m http.server 8000
   ```

   Alternatively, use the VS Code Live Server extension.
4. Visit [http://localhost:8000](http://localhost:8000).

Internet access is needed for ThingSpeak API responses and embedded charts. The dashboard can still render its interface when the service is unreachable, but live readings and embedded plots may be unavailable.

## Connect or change ThingSpeak channels

The current public channel IDs and display descriptions are defined in `js/config.js`:

| Dashboard label | Channel ID | Use in this project |
| --- | ---: | --- |
| Channel A | `290421` | Source station; field 1 is treated as Fahrenheit and field 2 as humidity |
| Channel B | `3217660` | Source station; field 1 is treated as Celsius and field 2 as humidity |
| Our Channel | `3573437` | Project output channel; fields 1–4 are displayed as temperature/humidity for A and B |

To use different **public** channels, update the corresponding IDs and descriptive metadata in `js/config.js`, then verify the source field meanings and units against each channel's ThingSpeak metadata. The current API code reads the standard `field1`–`field4` properties; it does not discover or validate field names or units.

The feed requests use ThingSpeak's public read endpoint without an API key. Do not put a private read or write key in these client-side files: anything shipped to a browser is public. Supporting private channels would require a server-side proxy that keeps credentials out of the static site. The project does not currently include such a service.

## Data retrieval and processing

On startup and when refreshed, the dashboard requests `feeds.json` for each of the three configured channel IDs, using the selected day window and a maximum of 8,000 records per channel. Requests have a 20-second timeout. Successful feeds are sorted by `created_at`; browser calculations use available numeric values and their timestamps. The default window is 14 days and the default polling interval is 60 seconds.

Channel A field 1 is retained in Fahrenheit in the source table and CSV, and is converted to Celsius for the comparison plot and browser statistics. Other displayed measurements are used as supplied. The comparison statistics are calculated independently for each channel: mean differences are **not** timestamp-paired. See [the methodology](docs/methodology.md) for formulas and constraints.

Each channel request is handled independently. If a refresh fails, the interface reports that retrieval problem and may continue showing previously loaded records. Treat displayed data as potentially stale when an error is shown.

## Screenshots

The `screenshots/` directory contains captured dashboard views in dark mode and a light-interface example. See [screenshots/README.md](screenshots/README.md) for the image inventory and capture notes.

## Limitations and known issues

- The dashboard depends on public ThingSpeak availability and network access. Requests are capped at 8,000 records per channel, so a selected window can be incomplete.
- The code assumes channel field mappings and units described above; it does not validate them against channel metadata.
- A failed refresh can leave older readings visible. The displayed error is generic and does not expose detailed response diagnostics.
- Browser statistics are independent of any MATLAB analysis. The repository contains no MATLAB scripts, TimeControl configuration, or evidence that scheduled processing or a collection period has been completed.
- The project output channel's field labels and units are assumptions shown by the dashboard; verify them against its ThingSpeak configuration and upstream MATLAB code.
- The plotted date labels use the viewer's local time zone. Cross-channel means and trends are not timestamp-aligned causal comparisons.
- The interface expects a modern browser with support for `fetch`, `AbortSignal.timeout`, SVG, and local storage.

## Future improvements

- Validate channel field metadata and units, and make channel mappings explicit.
- Add a secure server-side proxy if private ThingSpeak channels are required.
- Surface actionable network/API error details and distinguish stale data from current data.
- Align readings by timestamp or a documented sampling interval before adding paired comparisons.
- Add automated checks for the calculations, CSV output, routing, and responsive layout.
- Capture and maintain real dashboard screenshots and document the MATLAB/TimeControl workflow separately if it is part of the deployment.

## Author and contributors

**Owner:** Liu Zhen Teng

Additional contributors can be added here as the project is extended.

## Publish on GitHub

Create an empty repository on GitHub, then run these commands from the project directory (replace the URL with your repository URL):

```powershell
git init
git add .
git commit -m "Prepare AtmoMetrics for publication"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/AtmoMetrics.git
git push -u origin main
```

Review the staged files before committing, especially if you add credentials or local configuration later. Never commit ThingSpeak private keys.

## Create the `AtmoMetrics-v1.0.0.zip` release archive

From the project directory, create a ZIP that contains the website and its documentation but not the `.git` directory:

```powershell
Compress-Archive -Path .\index.html, .\README.md, .\LICENSE, .\.gitignore, .\netlify.toml, .\style.css, .\js, .\docs, .\screenshots -DestinationPath .\AtmoMetrics-v1.0.0.zip -Force
```

Push a version tag and publish a GitHub Release:

```powershell
git tag -a v1.0.0 -m "AtmoMetrics v1.0.0"
git push origin v1.0.0
```

On GitHub, open **Releases → Draft a new release**, select `v1.0.0`, and attach `AtmoMetrics-v1.0.0.zip`. The archive is generated locally by the command above; it is not checked into this repository.
