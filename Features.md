# Features

Everything MetarMap2 does, at a glance. Each area says where it's set up and links to more detail. Detailed guides for each area are being added to this wiki; until a guide exists, the link goes to the matching section of the [README](https://github.com/dman776/metarmap2#readme).

New here? [Home](Home) has a "where to start" table by goal.

## The LEDs

One LED per airport shows its current weather, fetched from [aviationweather.gov](https://aviationweather.gov) about every 10 minutes.

- **15 visualizers** decide what the LEDs show. Pick one on the Home page, or let the map rotate through them.
  - *Weather:* Flight Category (VFR green, MVFR blue, IFR red, LIFR purple), Wind, Wind Gusts, Wind Direction, Pressure, Precipitation, Temperature, Visibility, Density Altitude, Ceiling, Dewpoint Spread (fog risk)
  - *Hazards:* Advisories (the AIRMET over each airport: IFR, mountain obscuration, turbulence, wind shear, strong wind or icing, with SIGMETs such as thunderstorms blinking on top) and TFR (temporary flight restrictions in or near each airport, by type)
  - *Patterns:* Rainbow, and Chase (lights each LED in turn: the way to check your wiring order)
- **Auto-rotate** cycles through them on a timer. You choose which to skip, and it can skip any that would show nothing, such as Precipitation on a dry day.
- **Lightning**: an airport reporting lightning or a thunderstorm flickers yellow or white (a double flash every 2 seconds) in every weather visualizer. You can turn the animation off or change its color.
- **Estimated flight categories**: a station that doesn't report its flight category, but does report visibility or clouds, gets an estimate. Its LED breathes slowly so you can tell (or shows a steady color, if you prefer).
- **Missing data**: an airport whose report lacks what the visualizer shows blinks red, or stays dark. Your choice.
- **Locate**: a button next to each airport pulses its LED white, to find it on the map.

Set up in **Config > Visualizers**. More: [README, Features](https://github.com/dman776/metarmap2#features) and [Settings](https://github.com/dman776/metarmap2#settings).

## Brightness and time of day

- **Dimming by the sun**: the LEDs dim at sunset, go nearly dark at dusk, dim again at dawn and return to full brightness at sunrise, using the sun times for your city. You set the day, dawn-and-dusk and night levels.
- **Quiet hours** (optional): between a start and end time you choose, the LEDs go fully dark. The OLED screen goes blank too, and the Home page mutes sun events that fall inside the window.
- **Startup sequence** (optional): a short light show along the strip when the map starts. With quiet hours on, the same sequence takes the map dark when quiet hours begin and lights it up when they end.
- **Dim while updating**: the LEDs fade down for a moment while new METARs download.

Set up in **Config > Physical display**. More: [README, Settings](https://github.com/dman776/metarmap2#settings).

## The OLED screen (optional)

A small 128x64 screen that shows each airport you choose in turn: wind, visibility, pressure, temperature, dewpoint and the report time, with that airport's LED pulsing while it's shown. Pick the airports on the Airports page. The Home and Map pages show a live copy of the screen.

Set up in **Config > Physical display**. Wiring: [README, What you need](https://github.com/dman776/metarmap2#what-you-need).

## Your airports

- An airport (ICAO code) for each LED, in the order the LEDs are wired. A name fills itself in, and you can change it.
- Move an airport to another LED, leave an LED empty, and set how many LEDs the strip has.
- **Virtual airports**: airports after the strip's last LED, with no LED of their own. They show on the Map page (in a dashed circle), in Home Assistant, and optionally on the OLED.
- **Mock METARs** (for developers): with `dev_mode` on, an airport can show a METAR you type in place of the real one.

Set up in **Config > Airports**. More: [README, Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports).

## The web UI

Open the map's address in any browser (`http://metarmap.local`).

| Page | What it has |
|---|---|
| **Home** | Current conditions, the visualizer picker, a **Fetch METARs** button that counts down to the next fetch, and the Update and Restart buttons |
| **METARs** | Every airport's METAR with its flight category, filters and search, and buttons to **Locate** an airport, hear its **AWOS**, or hear its **ATIS** |
| **Map** | A live map that mirrors the LEDs, with a copy of the OLED screen, over an FAA chart, satellite imagery or live radar. Click an airport for its weather in plain English, its raw METAR, or the METAR decoded line by line. It draws wind barbs for the wind visualizers, the AIRMET and TFR areas for those visualizers, and optionally live aircraft traffic around your airports (from [adsb.fi](https://adsb.fi/)). It can go fullscreen. |
| **Config** | All the settings, in five tabs: Physical display, Visualizers, Airports, Virtual map, and System |
| **Remote** (`/remote`) | A remote control for a tablet in kiosk mode: see below |

The Config pages ask for a login. Every setting takes effect right away; none needs a restart.

More: [README, Screenshots](https://github.com/dman776/metarmap2#screenshots).

## Remote controls

- **The `/remote` page**: laid out for an iPad in kiosk mode (add it to the Home Screen to run it full screen). A **Visualizer** tab to pick a visualizer and see the legend, with auto-rotate and brightness controls; a **Map** tab; and an **Info** tab with every airport and a **Locate | AWOS | ATIS** selector for what a tap does.
- **The touchscreen remote**: [metarmap2_remote](https://github.com/dman776/metarmap2_remote) is firmware for a small 2.8" ESP32-S3 touchscreen that sits beside the map and works like the `/remote` page, with a speaker for the spoken weather. It updates itself from GitHub releases.

More: [README, Remote control](https://github.com/dman776/metarmap2#remote-control).

## Spoken weather

The map can read an airport's weather aloud, through a speech server you run on another computer (so even a Raspberry Pi Zero W can do it).

- **AWOS**: the airport's METAR read out as an AWOS reads it, in plain words ("wind two seven zero at one two"), with aviation pronunciation ("tree", "niner").
- **ATIS**: for the roughly 75 large US airports that publish a digital ATIS, its real ATIS: the information letter, the runways and approaches in use, the NOTAMs. The FAA's shorthand is written out as words so the voice reads it right.
- **Read along**: while an ATIS plays, the text shows line by line, the FAA's text over how it's said, with the line being said lit. A good way to learn to read an ATIS.
- **Pronunciation**: your own way of saying a fix, a local name, or a typo in the FAA's text, for every airport or one.
- **Speech servers**: Piper (in Home Assistant) or Kokoro (Kokoro-FastAPI).

Set up in **Config > System > Spoken weather**. Guides: [Kokoro Setup](Kokoro-Setup). More: [README, Spoken weather](https://github.com/dman776/metarmap2#spoken-weather) and [Spoken ATIS](https://github.com/dman776/metarmap2#spoken-atis).

## Automation and integrations

- **HTTP API**: everything the web UI does also works over HTTP, so scripts and home automation can use it. [API.md](https://github.com/dman776/metarmap2/blob/master/API.md) lists every endpoint.
- **Home Assistant**: the [metarmap2_ha](https://github.com/dman776/metarmap2_ha) integration adds the map to Home Assistant.

More: [README, Web API, Home Assistant and the touchscreen remote](https://github.com/dman776/metarmap2#web-api-home-assistant-and-the-touchscreen-remote).

## Keeping it running

- **Updates**: the map checks GitHub for a new release when it starts and every 6 hours. When there is one, every page says **Update available** and the Home page's button names the version; click it, then Restart. Your settings are kept. **Releases** (the default) installs only released versions; **Latest commit** installs the newest code, for a map you test on; and you can install any older release to go back.
- **Versions** are named by date: `v26.11.07`, and `v26.11.07.1` for a second one the same day. [What changed](https://github.com/dman776/metarmap2/blob/master/CHANGELIST.md) in each is in the changelist.
- **Settings** are saved in `config.json` in the `metarmap2` folder.
- **Access**: change the web login (on a Raspberry Pi the new password also becomes the Pi login's) and the Wi-Fi network from **Config > System**.
- **Logs**: `metarmap.log` in the `metarmap2` folder; problems are marked `WARNING` or `ERROR`. The map runs as the `metarmap` service.

Set up in **Config > System > Software**. More: [README, Updating](https://github.com/dman776/metarmap2#updating) and [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting).

## Try it without hardware

You don't need a Raspberry Pi, LEDs or an OLED to try MetarMap2. On a Mac or Linux computer it runs with in-memory stand-ins for the strip and the screen, with live METARs, and the Map page shows each airport's LED, colors and effects included. [README, Try it on your computer](https://github.com/dman776/metarmap2#try-it-on-your-computer).

## Where the data comes from

| Data | Source |
|---|---|
| METARs, and the AIRMETs and SIGMETs | [aviationweather.gov](https://aviationweather.gov) |
| TFRs | The FAA's TFR list |
| Live aircraft traffic | [adsb.fi](https://adsb.fi/)'s open data (personal, non-commercial use) |
| ATIS | [atis.info](https://atis.info), an unofficial copy of the FAA's digital ATIS |
| Sunrise and sunset | Calculated for the city you choose |
| The spoken audio | A speech server you run: Piper or Kokoro |

The spoken weather is for fun, not for flight planning.

## Guides

| Guide | |
|---|---|
| [Kokoro Setup](Kokoro-Setup) | Written: run a Kokoro speech server with Docker, uv, or a Proxmox LXC with GPU passthrough |
| Visualizers | In progress: what each of the 15 shows, its colors and thresholds |
| The web pages | In progress: Home, METARs, Map and Config, page by page |
| LEDs, brightness and quiet hours | In progress |
| The OLED screen | In progress |
| Airports | In progress: setup, virtual airports, mock METARs |
| Remote controls | In progress: the `/remote` page and the touchscreen remote |
| Spoken weather | In progress: AWOS, ATIS, read-along and Pronunciation |
| Updating and releases | In progress |
| Settings reference | In progress: every setting, its default and its range |
| API and Home Assistant | In progress |
