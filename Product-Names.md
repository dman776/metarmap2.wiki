# Product names

MetarMap2 is the name of the whole family. It has five pieces, and each has a short name that this wiki, the README and the web pages all use.

| Name | What it is |
|---|---|
| **MetarMap2 Chart** (the Chart) | The map on your wall: the Raspberry Pi, the strip of LEDs behind the chart, and the software that runs them |
| **MetarMap2 Micro** (Micro) | The small OLED screen that cycles through your airports, or shows the visualizer |
| **MetarMap2 Web** (Web) | The main web UI: Home, METARs, Map and Config |
| **MetarMap2 Cockpit** (the Cockpit) | The kiosk page at `/remote`, laid out for a tablet such as an iPad |
| **MetarMap2 Copilot** (Copilot) | The small ESP32 touchscreen that sits beside the Chart |

## How they fit together

The Chart is the center. The Raspberry Pi runs the MetarMap2 software, fetches the weather, lights a pixel for each airport and drives the Micro. Everything else is a way to look at the Chart or control it:

- **Web** is served by the Chart. Open its address in any browser.
- **Cockpit** is a page of Web, made for a tablet in kiosk mode.
- **Copilot** is a separate device with its own firmware. It talks to the Chart over your network.
- **Home Assistant** and the **HTTP API** let other software control the Chart. Web, the Cockpit and the Copilot all use the same API.

## Wording

The pages here follow a few rules, so the names stay clear:

| Say | Not |
|---|---|
| **the Chart** (capitalized) for the device on the wall | the map, the board, the unit (the *Map page* of Web is a different thing: a live copy of the Chart) |
| **pixel** for the light at an airport | LED |
| **LED** only for the hardware: the strip, its wiring, its data pin | LED for what an airport shows |
| The full name (MetarMap2 Copilot) in titles and on first mention, the short name (Copilot) after | MetarMap2 Copilot over and over |
| **MetarMap2 Micro, the OLED screen** on first mention, then **Micro** | the OLED |
| **Cockpit** for the `/remote` page | the remote page, the remote |
| **Copilot** for the touchscreen | the touchscreen remote |
| **Web map** for the Config tab that sets the Map page | Virtual map (its old name) |

Only the names changed. Web addresses (`/remote`), setting names in `config.json` and API fields are the same as before.

Config has five tabs: **Physical display**, **Visualizers**, **Airports**, **Web map** and **System**.

## The projects

| Piece | Where its code lives |
|---|---|
| Chart, Micro, Web and Cockpit | [metarmap2](https://github.com/dman776/metarmap2) |
| Copilot | [metarmap2_remote](https://github.com/dman776/metarmap2_remote), the Copilot's firmware |
| Home Assistant | [metarmap2_ha](https://github.com/dman776/metarmap2_ha), the integration |

## More on this wiki

- [Home](Home) and [Features](Features): what MetarMap2 does, and where to start
- [Visualizers](Visualizers): what the pixels can show
- [Config Reference](Config-Reference): every setting
- [Cockpit and Copilot](Cockpit-and-Copilot): the tablet page and the touchscreen
- [Home Assistant and API](Home-Assistant-and-API): controlling the Chart from other software
