# MetarMap2

A Raspberry Pi turns a wall map into a **live weather display**. An LED at each airport shows its current conditions from [aviationweather.gov](https://aviationweather.gov): green for VFR, blue for MVFR, red for IFR, purple for LIFR. An optional small OLED screen cycles through the details of the airports you pick, and a web page on your phone sets everything up.

![A MetarMap2 on a wall: an FAA sectional chart with an LED at each airport](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/physical_map.jpg)

## What it does

- **Visualizers**: show flight category, wind, gusts, wind direction, temperature, pressure, precipitation, visibility, density altitude, ceiling, dewpoint spread, AIRMETs and SIGMETs, or TFRs on the LEDs. Switch between them on the web page, or let the map rotate through them.
- **A web UI**: current conditions, a METAR list, and a live map that mirrors the LEDs, with an airport's weather in plain English, its raw METAR, or the METAR decoded line by line. Optional live aircraft traffic around your airports.
- **Spoken weather**: read an airport's METAR aloud, or its real ATIS where it publishes one, using a speech server you run yourself (see [Kokoro Setup](Kokoro-Setup)).
- **Time-of-day dimming and quiet hours**: the LEDs dim at sunset, go nearly dark at dusk, and can be switched off overnight.
- **Remote controls**: a `/remote` page for a tablet in kiosk mode, a small touchscreen that sits beside the map, a Home Assistant integration, and an HTTP API for your own scripts.

**[Features](Features)** has everything MetarMap2 does, area by area. The README has the same with screenshots: [MetarMap2 on GitHub](https://github.com/dman776/metarmap2#readme).

## Where to start

| I want to... | Go to |
|---|---|
| See it work first, with no hardware | [Try it on your computer](https://github.com/dman776/metarmap2#try-it-on-your-computer): runs on a Mac or Linux machine with live METARs, in a few commands |
| Build one | [What you need](https://github.com/dman776/metarmap2#what-you-need) (a Raspberry Pi, a string of NeoPixel LEDs, a map), then [Install](https://github.com/dman776/metarmap2#install) |
| Set up my airports | [Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports) |
| Change a setting | [Settings](https://github.com/dman776/metarmap2#settings) |
| Update my map | [Updating](https://github.com/dman776/metarmap2#updating), or the Update button on the map's Home page |
| Hear METARs and ATIS read aloud | [Kokoro Setup](Kokoro-Setup) here, then [Spoken weather](https://github.com/dman776/metarmap2#spoken-weather) and [Spoken ATIS](https://github.com/dman776/metarmap2#spoken-atis) |
| Use Home Assistant, the touchscreen remote, or the API | [Web API, Home Assistant and the touchscreen remote](https://github.com/dman776/metarmap2#web-api-home-assistant-and-the-touchscreen-remote), and [API.md](https://github.com/dman776/metarmap2/blob/master/API.md) |
| Fix something that isn't working | [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting) |
| Work on the code | [Development](https://github.com/dman776/metarmap2#development) |

## Guides on this wiki

- **[Features](Features)**: everything MetarMap2 does at a glance, with where each is set up. Detailed guides for each area are being added.
- **[Visualizers](Visualizers)**: all 15, with every color and threshold, and auto-rotate.
- **[Kokoro Setup](Kokoro-Setup)**: run a Kokoro speech server for the spoken weather and ATIS: with Docker, with uv, or in a Proxmox LXC container, including NVIDIA GPU passthrough.

## The pieces

| Project | What it is |
|---|---|
| [metarmap2](https://github.com/dman776/metarmap2) | The map itself: runs on the Raspberry Pi, drives the LEDs and the OLED, and serves the web UI and API |
| [metarmap2_ha](https://github.com/dman776/metarmap2_ha) | A Home Assistant integration that adds the map to Home Assistant |
| [metarmap2_remote](https://github.com/dman776/metarmap2_remote) | Firmware for a 2.8" ESP32-S3 touchscreen that sits beside the map and works like the `/remote` page: pick a visualizer, locate an airport, hear its AWOS or ATIS |

## Versions

Releases are named by the date they're made: `v26.11.07` is November 7, 2026, and a second release the same day is `v26.11.07.1`. The [newest release](https://github.com/dman776/metarmap2/releases/latest) is the one the installer uses, and the map shows its own version in the page header and offers updates from its Home page. What changed in each is in [CHANGELIST.md](https://github.com/dman776/metarmap2/blob/master/CHANGELIST.md).

## Getting help

- Start with [Troubleshooting](https://github.com/dman776/metarmap2#troubleshooting) in the README: it covers a map that isn't running, LEDs that stay dark or show the wrong colors, a blank OLED screen, and an airport whose LED is off.
- Ask a question or show off your map in [Discussions](https://github.com/dman776/metarmap2/discussions).
- Report a bug or ask for a feature in [Issues](https://github.com/dman776/metarmap2/issues). It helps to include the version (shown in the web page's header) and any `WARNING` or `ERROR` lines from `metarmap.log` in the `metarmap2` folder on the Pi.

## Credits and license

MetarMap2 started from Philip Rueker's [METARMap](https://github.com/prueker/METARMap), with portions by [@lostlocalhost](https://github.com/lostlocalhost) and [John Marzulli](https://github.com/JohnMarzulli/categorical-sectional). It has since been rewritten from scratch, and shares little if any of their code. Live traffic comes from [adsb.fi](https://adsb.fi/)'s open data. Released under the MIT License.
