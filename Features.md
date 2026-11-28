# Features

Everything MetarMap2 does, at a glance. Each area says where it's set up and links to more detail. Where a guide on this wiki doesn't exist yet, the link goes to the matching section of the [README](https://github.com/dman776/metarmap2#readme).

New here? [Home](Home) has a "where to start" table by goal, and [Product names](Product-Names) explains what the Chart, Micro, Web, the Cockpit and Copilot are.

## The pixels

One pixel (one LED on the strip) per airport shows its current weather, fetched from [aviationweather.gov](https://aviationweather.gov) about every 10 minutes.

- **18 visualizers** decide what the pixels show. Pick one on the Home page, or let the Chart rotate through them.
  - *Weather:* Flight Category (VFR green, MVFR blue, IFR red, LIFR purple), Wind, Wind Gusts, Wind Direction, Pressure, Precipitation, Temperature, Visibility, Density Altitude, Ceiling, Dewpoint Spread (fog risk)
  - *Hazards:* Advisories (the AIRMET over each airport: IFR, mountain obscuration, turbulence, wind shear, strong wind or icing, with SIGMETs such as thunderstorms blinking on top) and TFR (temporary flight restrictions in or near each airport, by type), and FAA Delays (each airport's worst status on the FAA's NAS Status: closed, ground stop, or a delay by its length). Click an airport the FAA lists on the Map page and its Summary tab says why.
  - *Forecast:* Flight Category Forecast and Precipitation Forecast. Every airport steps through its weather now and as its TAF forecasts it 3, 6 and 12 hours ahead, fading from one step to the next, all airports together. A step indicator on the Map page, Home, the Cockpit and the Micro shows which step is lit. An airport with no TAF shows a dim white for the forecast steps.
  - *Patterns:* Rainbow, and Chase (lights each pixel in turn: the way to check your wiring order)
- **Auto-rotate** cycles through them on a timer. You choose which to skip (in Config, or by pressing and holding a visualizer on the Cockpit or the Copilot), and it can skip any that would show nothing, such as Precipitation on a dry day.
- **Lightning**: an airport reporting lightning or a thunderstorm flickers yellow or white (a double flash every 2 seconds) in every weather visualizer. You can turn the animation off or change its color. On the two forecast visualizers lightning is off by default, because a flash over the steps can distract; a switch in Config > Visualizers > Forecast turns it back on.
- **Estimated flight categories**: a station that doesn't report its flight category, but does report visibility or clouds, gets an estimate. Its pixel breathes slowly so you can tell (or shows a steady color, if you prefer).
- **Missing data**: an airport whose report lacks what the visualizer shows blinks red, or stays dark. Your choice.
- **Locate**: a button next to each airport pulses its pixel white, to find it on the map.

Set up in **Config > Visualizers**, which has a card for each visualizer with settings of its own. Every visualizer, with its colors and thresholds, is on the **[Visualizers](Visualizers)** page.

## Brightness and time of day

- **Dimming by the sun**: the pixels dim at sunset, go nearly dark at dusk, dim again at dawn and return to full brightness at sunrise, using the sun times for your city. You set the day, dawn-and-dusk and night levels.
- **Quiet hours** (optional): between a start and end time you choose, the pixels go fully dark. The Micro goes blank too, and the Home page mutes sun events that fall inside the window.
- **Startup sequence** (optional): a short light show along the strip when the Chart starts. With quiet hours on, the same sequence takes the Chart dark when quiet hours begin and lights it up when they end.
- **Dim while updating**: the pixels fade down while new METARs download, a sign that an update is happening. They keep moving: the fetch runs in the background.

Set up in **Config > Physical display**. More: [README, Settings](https://github.com/dman776/metarmap2#settings).

## MetarMap2 Micro, the OLED screen (optional)

A small 128x64 screen with two modes, picked with **Micro shows** in Config > Physical display:

- **Airports**: each airport you choose in turn: wind, visibility, pressure, temperature, dewpoint and the report time, with that airport's pixel pulsing while it's shown. Pick the airports on the Airports page.
- **Visualizer**: the visualizer's short name and its icon, like the startup splash, redrawn as soon as the visualizer changes. For Flight Category Forecast the title shows the step ("FC +3h").

At startup it shows "MetarMap2" and the airplane logo for a few seconds while the Chart starts. The Home and Map pages show a live copy of the screen.

Set up in **Config > Physical display**. Wiring: [README, What you need](https://github.com/dman776/metarmap2#what-you-need).

## Your airports

- An airport (ICAO code) for each pixel, in the order the LEDs are wired. A name fills itself in, and you can change it.
- Move an airport to another pixel, leave a pixel empty, and set how many LEDs the strip has.
- **Virtual airports**: airports after the strip's last LED, with no pixel of their own. They show on the Map page (in a dashed circle), in Home Assistant, and optionally on the Micro.
- **Hidden pixels**: a pixel that is wired into the string but shows nothing and is not an airport. It bridges a gap so a string needs no cut, keeps its number, and stays dark in every visualizer, Rainbow and Chase included.
- **Plan a new chart**: a button that opens the [Chart Planner](#plan-a-new-chart) (below).
- **Mock METARs** (for developers): with `dev_mode` on, an airport can show a METAR you type in place of the real one.

Set up in **Config > Airports**. More: [README, Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports).

## Plan a new chart

Building a new Chart? The Chart Planner works out how to lay the airports out on your board so the strings of pixels need the fewest cuts.

- **Pick the chart and the airports**: any of the 55 FAA sectionals or the whole-US wall chart, with your current airports, a list you paste, or airports recommended from the METAR stations on the chart.
- **See the plan on a real map**: drag and zoom it like the Map page, over the FAA sectional, satellite imagery or a street map. The wire is green where it reaches and red where it needs an extension, with the length.
- **Know what to buy**: a cut list, the join cables, a shopping list, the voltage (5 V or 12 V), the supply and where to feed power, and nearby board sizes that need fewer cuts.
- **Hidden pixels** can bridge a gap instead of a cut.
- **Download PDF**: print the plan (settings, board map, a pixel-by-pixel table to mark the board by, and the lists) with your browser's **Save as PDF**.
- **Apply it**: put the plan on the Chart that serves the page, after a confirmation, with a timestamped backup of `config.json` and an **Undo**. Or copy the `config.json` airports to another Chart.

Open it from **Config > Airports**. Guide: [Chart Planner](Chart-Planner). More: [README, Plan a new chart](https://github.com/dman776/metarmap2#plan-a-new-chart).

## MetarMap2 Web, the web UI

Open the Chart's address in any browser (`http://metarmap.local`).

| Page | What it has |
|---|---|
| **Home** | Current conditions, the visualizer picker (with the legend and, for a forecast visualizer, its step), a **Fetch METARs** button that counts down to the next fetch, and the Update and Restart buttons |
| **METARs** | Every airport's METAR with its flight category, filters and search, and buttons to **Locate** an airport, hear its **AWOS**, or hear its **ATIS** |
| **Map** | A live map that mirrors the Chart, with a copy of the Micro, over an FAA chart, satellite imagery or live radar. Click an airport for its weather in plain English, its raw METAR, or the METAR decoded line by line. It draws wind barbs for the wind visualizers, the AIRMET and TFR areas for those visualizers, and optionally live aircraft traffic for the part of the map you are looking at (from [adsb.fi](https://adsb.fi/); it follows as you pan and zoom, and asks you to zoom in when the view is wider than about 500 NM; past 250 NM the outer parts fill in over a few seconds). Click an aircraft for its details and to follow it. It can go fullscreen. The visualizer's name between the arrows opens a grid of icons to pick any visualizer. |
| **Config** | All the settings, in five tabs: Physical display, Visualizers, Airports, Web map, and System |
| **Cockpit** (`/cockpit`) | A remote control for a tablet in kiosk mode: see below |

The Config pages ask for a login. Most settings take effect right away. The data pin and the color order (tagged **Restart**) and the number of pixels wait for a restart: a banner offers **Restart now**. [Config Reference](Config-Reference) lists every setting.

More: [README, Screenshots](https://github.com/dman776/metarmap2#screenshots).

![An airport's popup on the Map page, on its Decoded tab: the report line by line, with the variable ceiling, pressure tendency and precipitation totals](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/map_decoded_tab.jpg)

*The Decoded tab of an airport's popup on the Map page.*

## Cockpit and Copilot

- **MetarMap2 Cockpit** (the `/cockpit` page): laid out for an iPad in kiosk mode (add it to the Home Screen to run it full screen; it has its own icon there). A **Visualizer** tab to pick a visualizer and see the legend, with auto-rotate and brightness controls; a **Map** tab (with the same visualizer picker as the Map page); and an **Info** tab with every airport and a **Locate | AWOS | ATIS** selector for what a tap does.
- **MetarMap2 Copilot**: [metarmap2_remote](https://github.com/dman776/metarmap2_remote) is the firmware for a small 2.8" ESP32-S3 touchscreen that sits beside the Chart and works like the Cockpit, with a speaker for the spoken weather. A status light on the back glows on the wall behind it so you can tell its state from across the room (blue joining Wi-Fi, red when the Chart stops answering, yellow while a firmware update installs). It can switch between Charts on the network (the globe on its startup screen). It updates itself from GitHub releases, and can install any older release too (**Pick release**).

More: [Cockpit and Copilot](Cockpit-and-Copilot), and [README, Cockpit](https://github.com/dman776/metarmap2#cockpit).

## Spoken weather

The Chart can read an airport's weather aloud, through a speech server you run on another computer (so even a Raspberry Pi Zero W can do it).

- **AWOS**: the airport's METAR read out as an AWOS reads it, in plain words ("wind two seven zero at one two"), with aviation pronunciation ("tree", "niner").
- **ATIS**: for the roughly 75 large US airports that publish a digital ATIS, its real ATIS: the information letter, the runways and approaches in use, the NOTAMs. The FAA's shorthand is written out as words so the voice reads it right.
- **Read along**: while an ATIS plays, the text shows line by line, the FAA's text over how it's said, with the line being said lit. Click a line to jump the audio to it. A good way to learn to read an ATIS.
- **Pronunciation**: your own way of saying a fix, a local name, or a typo in the FAA's text, for every airport or one.
- **Speech servers**: Piper (in Home Assistant) or Kokoro (Kokoro-FastAPI). A slow or stuck server ends in a clear message instead of a long wait (the **Time limit** setting, 120 s at first), and the Chart then leaves it alone for a short while.

Set up in **Config > System > Spoken weather**. Guides: [Kokoro Setup](Kokoro-Setup). More: [README, Spoken weather](https://github.com/dman776/metarmap2#spoken-weather) and [Spoken ATIS](https://github.com/dman776/metarmap2#spoken-atis).

![The METARs page reading an ATIS: the panel at the bottom shows each line as the FAA wrote it, then as it is said, with the line being read lit](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/atis_read_along.png)

*Read along: the ATIS line by line, the one being read lit.*

## Automation and integrations

- **HTTP API**: everything the web UI does also works over HTTP, so scripts and home automation can use it. [API.md](https://github.com/dman776/metarmap2/blob/master/API.md) lists every endpoint.
- **Home Assistant**: the [metarmap2_ha](https://github.com/dman776/metarmap2_ha) integration adds the Chart to Home Assistant.

More: [Home Assistant and API](Home-Assistant-and-API), and [README, Web API, Home Assistant and MetarMap2 Copilot](https://github.com/dman776/metarmap2#web-api-home-assistant-and-metarmap2-copilot).

## Keeping it running

- **Updates**: the Chart checks GitHub for a new release when it starts and every 6 hours. When there is one, every page says **Update available** and the Home page's button names the version; click it, then Restart. Your settings are kept. In Config > System > Software, **Update to** picks **Releases** (the default, only released versions), **Latest commit** (the newest code, for a Chart you test on) or **Branch** (a branch you pushed to GitHub); you can also install any older release to go back. Changing **Update to** or **Branch** checks GitHub right away.
- **Fast start**: the pixels light as soon as the Chart starts. The airport lookup (names, and where stations without a report are) finishes in the background.
- **Versions** are named by date: `v26.11.07`, and `v26.11.07.1` for a second one the same day. [What changed](https://github.com/dman776/metarmap2/blob/master/CHANGELIST.md) in each is in the changelist.
- **Settings** are saved in `config.json` in the `metarmap2` folder.
- **Access**: change the web login (on a Raspberry Pi the new password also becomes the Pi login's) and the Wi-Fi network from **Config > System**.
- **Logs**: `metarmap.log` in the `metarmap2` folder; problems are marked `WARNING` or `ERROR`. The Chart runs as the `metarmap` service.

Set up in **Config > System > Software**. More: [README, Updating](https://github.com/dman776/metarmap2#updating) and [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting).

## Try it without hardware

You don't need a Raspberry Pi, LEDs or a Micro to try MetarMap2. On a Mac or Linux computer it runs with in-memory stand-ins for the strip and the screen, with live METARs, and the Map page shows each airport's pixel, colors and effects included. [README, Try it on your computer](https://github.com/dman776/metarmap2#try-it-on-your-computer).

## Where the data comes from

| Data | Source |
|---|---|
| METARs, and the AIRMETs and SIGMETs | [aviationweather.gov](https://aviationweather.gov) |
| TFRs | The FAA's TFR list |
| Airport closures, ground stops and delays | The FAA's [NAS Status](https://nasstatus.faa.gov/) |
| Live aircraft traffic | [adsb.fi](https://adsb.fi/)'s open data (personal, non-commercial use) |
| ATIS | [atis.info](https://atis.info), an unofficial copy of the FAA's digital ATIS |
| Sunrise and sunset | Calculated for the city you choose |
| The spoken audio | A speech server you run: Piper or Kokoro |

The spoken weather is for fun, not for flight planning.

## Guides

| Guide | |
|---|---|
| [Product names](Product-Names) | Written: the Chart, Micro, Web, the Cockpit and Copilot |
| [Kokoro Setup](Kokoro-Setup) | Written: run a Kokoro speech server with Docker, uv, or a Proxmox LXC with GPU passthrough |
| [Visualizers](Visualizers) | Written: what each of the 18 shows, its colors and thresholds, auto-rotate |
| [Config Reference](Config-Reference) | Written: every setting on the five Config tabs |
| [Chart Planner](Chart-Planner) | Written: plan the strings and the airports for a new Chart, see the plan on a map, apply it with an Undo |
| [Cockpit and Copilot](Cockpit-and-Copilot) | Written: the tablet page and the touchscreen beside the Chart |
| [Home Assistant and API](Home-Assistant-and-API) | Written: the integration and the HTTP API |
| The web pages | In progress: Home, METARs and Map, page by page |
| Pixels, brightness and quiet hours | In progress |
| MetarMap2 Micro | In progress |
| Airports | In progress: setup, virtual airports, mock METARs |
| Spoken weather | In progress: AWOS, ATIS, read-along and Pronunciation |
| Updating and releases | In progress |
