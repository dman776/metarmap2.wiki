# MetarMap2

A Raspberry Pi turns a wall map into a **live weather display**. A pixel at each airport shows its current conditions from [aviationweather.gov](https://aviationweather.gov): green for VFR, blue for MVFR, red for IFR, purple for LIFR. MetarMap2 Micro, the OLED screen, is optional: it cycles through the details of the airports you pick, or shows the visualizer. A web page on your phone sets everything up.

MetarMap2 is a family of five pieces: the Chart (the map on the wall), Micro, Web, the Cockpit and Copilot. See [Product names](Product-Names).

![A MetarMap2 Chart on a wall: an FAA sectional chart with a pixel at each airport](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/physical_map.jpg)

## What it does

- **Visualizers**: show flight category, wind, gusts, wind direction, temperature, pressure, precipitation, visibility, density altitude, ceiling, dewpoint spread, AIRMETs and SIGMETs, TFRs, or each airport's FAA status (closed, ground stop, delay) on the pixels. Flight Category Forecast and Precipitation Forecast step every airport through now and the forecast 3, 6 and 12 hours ahead. Switch between them on the web page, or let the Chart rotate through them.
- **MetarMap2 Web**: current conditions, a METAR list, and a live map that mirrors the Chart and the Micro, with an airport's weather in plain English, its raw METAR, or the METAR decoded line by line. Optional live aircraft traffic for the part of the map in view.
- **Spoken weather**: read an airport's METAR aloud, or its real ATIS where it publishes one, using a speech server you run yourself (see [Kokoro Setup](Kokoro-Setup)).
- **Time-of-day dimming and quiet hours**: the pixels dim at sunset, go nearly dark at dusk, and can be switched off overnight.
- **Chart Planner**: building a new Chart? It lays the airports out on your board so the strings of pixels need the fewest cuts, shows the plan on a real map, lists what to buy and the power you need, can print the plan to a PDF, and can put the plan on the Chart with a backup and an Undo (see [Chart Planner](Chart-Planner)).
- **Cockpit and Copilot**: the Cockpit is a page for a tablet in kiosk mode, and MetarMap2 Copilot is a small touchscreen that sits beside the Chart. There is also a Home Assistant integration, and an HTTP API for your own scripts.

**[Features](Features)** has everything MetarMap2 does, area by area. [Product names](Product-Names) explains the five pieces. The README has the same with screenshots: [MetarMap2 on GitHub](https://github.com/dman776/metarmap2#readme).

## Where to start

| I want to... | Go to |
|---|---|
| See it work first, with no hardware | [Try it on your computer](https://github.com/dman776/metarmap2#try-it-on-your-computer): runs on a Mac or Linux machine with live METARs, in a few commands |
| Build one | [What you need](https://github.com/dman776/metarmap2#what-you-need) (a Raspberry Pi, a strip of NeoPixel LEDs, a map), then [Install](https://github.com/dman776/metarmap2#install) |
| Set up my airports | [Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports) |
| Plan the strings and the airports for a new Chart | [Chart Planner](Chart-Planner) |
| Change a setting | [Config Reference](Config-Reference) here, or [Settings](https://github.com/dman776/metarmap2#settings) in the README |
| Update my Chart | [Updating](https://github.com/dman776/metarmap2#updating), or the Update button on Web's Home page |
| Hear METARs and ATIS read aloud | [Kokoro Setup](Kokoro-Setup) here, then [Spoken weather](https://github.com/dman776/metarmap2#spoken-weather) and [Spoken ATIS](https://github.com/dman776/metarmap2#spoken-atis) |
| Use a tablet or a touchscreen beside the Chart | [Cockpit and Copilot](Cockpit-and-Copilot) |
| Use Home Assistant or the API | [Home Assistant and API](Home-Assistant-and-API), then [Web API, Home Assistant and MetarMap2 Copilot](https://github.com/dman776/metarmap2#web-api-home-assistant-and-metarmap2-copilot) and [API.md](https://github.com/dman776/metarmap2/blob/master/API.md) |
| Fix something that isn't working | [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting) |
| Work on the code | [Development](https://github.com/dman776/metarmap2#development) |

## Guides on this wiki

- **[Product names](Product-Names)**: the Chart, Micro, Web, the Cockpit and Copilot, and how they fit together.
- **[Architecture](Architecture)**: how the Chart's code fits together, and where its data comes from, in two diagrams.
- **[Features](Features)**: everything MetarMap2 does at a glance, with where each is set up.
- **[Visualizers](Visualizers)**: all 18, with every color and threshold, and auto-rotate.
- **[Config Reference](Config-Reference)**: every setting on the five Config tabs.
- **[Chart Planner](Chart-Planner)**: plan the strings for a new Chart, see the plan on a real map, and apply it with a backup and an Undo.
- **[Cockpit and Copilot](Cockpit-and-Copilot)**: the tablet page and the touchscreen beside the Chart.
- **[Home Assistant and API](Home-Assistant-and-API)**: control the Chart from Home Assistant or your own scripts.
- **[Kokoro Setup](Kokoro-Setup)**: run a Kokoro speech server for the spoken weather and ATIS: with Docker, with uv, or in a Proxmox LXC container, including NVIDIA GPU passthrough.

## The pieces

| Project | What it is |
|---|---|
| [metarmap2](https://github.com/dman776/metarmap2) | The Chart itself: runs on the Raspberry Pi, drives the LEDs and the Micro, and serves Web, the Cockpit and the API |
| [metarmap2_ha](https://github.com/dman776/metarmap2_ha) | A Home Assistant integration that adds the Chart to Home Assistant |
| [metarmap2_remote](https://github.com/dman776/metarmap2_remote) | The firmware for MetarMap2 Copilot, a 2.8" ESP32-S3 touchscreen that sits beside the Chart and works like the Cockpit: pick a visualizer, locate an airport, hear its AWOS or ATIS |

## Versions

Releases are named by the date they're made: `v26.11.07` is November 7, 2026, and a second release the same day is `v26.11.07.1`. The [newest release](https://github.com/dman776/metarmap2/releases/latest) is the one the installer uses, and the Chart shows its own version in the page header and offers updates from Web's Home page. What changed in each is in [CHANGELIST.md](https://github.com/dman776/metarmap2/blob/master/CHANGELIST.md).

## Getting help

- Start with [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting) in the README: it covers a Chart that isn't running, LEDs that stay dark or show the wrong colors, a blank Micro, slow downloads or spoken weather (Wi-Fi power saving, which `./install.sh` now turns off), and an airport whose pixel is off.
- Ask a question or show off your map in [Discussions](https://github.com/dman776/metarmap2/discussions).
- Report a bug or ask for a feature in [Issues](https://github.com/dman776/metarmap2/issues). It helps to include the version (shown in the web page's header) and any `WARNING` or `ERROR` lines from `metarmap.log` in the `metarmap2` folder on the Pi. Say which piece you mean (the Chart, Web, the Cockpit, Copilot).

## Credits and license

MetarMap2 started from Philip Rueker's [METARMap](https://github.com/prueker/METARMap), with portions by [@lostlocalhost](https://github.com/lostlocalhost) and [John Marzulli](https://github.com/JohnMarzulli/categorical-sectional). It has since been rewritten from scratch, and shares little if any of their code. Live traffic comes from [adsb.fi](https://adsb.fi/)'s open data. Released under the MIT License.
