# Home Assistant and the HTTP API

Two ways to control the Chart (the physical map) from something other than a browser: the **MetarMap2 integration for Home Assistant**, and the Chart's plain **HTTP API** for your own scripts. Both talk to the same web server that runs the Web (the main web UI).

New to the names used here? See [Product names](Product-Names). For what the visualizers and settings do, see [Features](Features) and the [Config reference](Config-Reference). For the touchscreen remote and the iPad remote page, see [Cockpit and Copilot](Cockpit-and-Copilot).

---

## Part 1: Home Assistant

The integration is called **MetarMap2**. It lives in its own repository, [dman776/metarmap2_ha](https://github.com/dman776/metarmap2_ha), and has releases with date-based versions (`YY.MM.DD`, like MetarMap2 itself). The current one is v26.11.10.

### What you need first

The Chart must run a MetarMap2 version that has the read-only `GET /api/status` endpoint. If yours is older, update it: press **Update** on the Web Home page (or **Config > System > Software**), then restart.

### Install with HACS

1. In HACS, open **Integrations**, then the three-dot menu, then **Custom repositories**.
2. Add `https://github.com/dman776/metarmap2_ha` with the category **Integration**.
3. Install **MetarMap2**, then restart Home Assistant.

### Install by hand

Copy the `custom_components/metarmap` folder from the repository into your Home Assistant `config/custom_components/` folder, then restart Home Assistant.

### Add the integration

Go to **Settings > Devices & services > Add integration > MetarMap2** and fill in:

| Field | Default | Notes |
|---|---|---|
| Host | | The IP address or hostname of the Chart's Pi |
| Port | `80` | `web_server.port` in `config.json` |
| Username | `metar` | The Web login: **Config > System > Access** on the Chart |
| Password | `map` | The password for that same login |

Home Assistant then asks the Chart for its state every 30 seconds.

### What you get

The device is named **MetarMap2** (model "MetarMap2 Chart").

**Important about entity IDs:** because of that name, a new install gets IDs like `light.metarmap2_leds`. Installs made before v26.11.10 keep their old `metarmap_` IDs, for example `light.metarmap_leds`. If you installed earlier, use your own IDs wherever this page says `metarmap2_`.

| Entity | Kind | What it does |
|---|---|---|
| LEDs | light | The Chart's strip. Brightness only (colors belong to the visualizer). Turning it off sets brightness to 0 |
| Visualizer | select | Pick the running visualizer. Has attributes `exclusive`, and `description` and `legend` on Chart software 2.1 or later |
| Default visualizer | select | The saved startup visualizer |
| Next / Previous visualizer | buttons | Step through the visualizers |
| Fetch METARs | button | Fetch the weather now |
| Restart | button | Restart the Chart (needs the login) |
| Update software | button, disabled by default | Update the Chart; press Restart afterwards |
| OLED screen | switch | Turn the Micro on or off right now. Not saved: it comes back on when the Chart restarts. Unavailable while the OLED screen is switched off in Config |
| Lightning animation, Highlight active airport, OLED screen enabled, Auto-rotate visualizers, Test pattern on startup | switches | Saved settings |
| Display delay, Auto-rotate delay, Daytime / Dawn-dusk / Night brightness | numbers | Saved settings |
| VFR / MVFR / IFR / LIFR airports | sensors | How many airports are in each flight category |
| Last METAR fetch, Missing stations | diagnostic sensors | |
| Dawn / Sunrise / Sunset / Dusk | diagnostic sensors, disabled by default | The Chart's dimming schedule |
| One sensor per airport, e.g. `sensor.metarmap2_kiah` | sensors, disabled by default | State is the flight category; the raw METAR, wind, visibility, temperature and name are attributes. An airport on more than one pixel still has one sensor, and `pixels` lists them |

Notes:

- Brightness set from the LEDs light is not saved, and the Chart's own schedule overrides it at dawn, sunrise, sunset and dusk. To change what each time of day uses, set the Daytime, Dawn-dusk and Night numbers; the Chart loads new levels at midnight or on restart.
- The per-airport sensors are off until you enable them (**Settings > Devices & services > MetarMap2 > entities**).

### Service: `metarmap.locate`

Pulses one airport's pixel so you can find it on the Chart. Choose the airport by ICAO code (or by pixel number with `pixel:` instead):

```yaml
action: metarmap.locate
target:
  entity_id: light.metarmap2_leds
data:
  airport: KIAH
```

The Chart ignores this while an exclusive visualizer (Rainbow or Chase) is running, and for a [hidden pixel](Config-Reference#airports) (a pixel with no airport).

### Dashboard example: show the legend

On Chart software 2.1 or later, the Visualizer select carries a `description` and a `legend` (label, detail, colors, effect). This Markdown card lists them:

```yaml
type: markdown
content: >
  **{{ states('select.metarmap2_visualizer') }}**:
  {{ state_attr('select.metarmap2_visualizer', 'description') }}

  {% for item in state_attr('select.metarmap2_visualizer', 'legend') or [] %}
  - <font color="{{ item.colors[0] if item.colors else 'gray' }}">●</font> **{{ item.label }}**: {{ item.detail }}
  {% endfor %}
```

---

## Part 2: The HTTP API

The Chart's web server answers plain `GET` requests, so you can drive it from `curl`, a shell script, Node-RED, a cron job and so on. Replace `metarmap.local` below with your Chart's address (add `:port` if it isn't port 80).

The full contract (every field and endpoint) is in [API.md on GitHub](https://github.com/dman776/metarmap2/blob/master/API.md). This is the short tour.

### Reading the Chart (no login)

| Endpoint | What you get |
|---|---|
| `/api/status` | JSON snapshot: software version, the Chart's address (`ip`), its network `name` and whether it is `announcing`, brightness, the running visualizer (with its legend), the list of all visualizers, saved config values, the Micro's state (`display`), today's dimming schedule (`suntimes`), what is running (`build`) and what GitHub has newer (`update`), `lastFetchTime`, `missingStations`, and every airport with its flight category and METAR details. This is what Home Assistant uses |
| `/api/live` | JSON of what the Chart is doing right now (the Map page polls it every second). The JSON is compact, and `/api/live` and `/api/status` are gzipped when the request has `Accept-Encoding: gzip` |
| `/api/version` | The software version and the commit as JSON (`{"version": "26.11.12", "commit": "682f7e9"}`; `commit` is 7 characters, or `null` without git info), no login, never cached. Every web page checks it when you return to it and about every 5 minutes, and reloads when either differs |
| `/api/icon/<name>` | A visualizer's icon (e.g. `/api/icon/hourglass`) as a 20x20 mask, 400 bytes, for a client that draws it in its own colors |

`/api/status` lists every visualizer under `visualizers`, each with its `id` and `index`, its `icon` name and an `iconRev` that changes only when that icon's drawing does (so a client that saved an icon from `/api/icon/<name>` knows when to fetch it again). `/api/live` also has `speechOk` and `speechError`, how the last spoken clip went (`null` before any clip; `false` with the reason after a failure). Other read-only endpoints, none needing a login:

| Endpoint | What you get |
|---|---|
| `/api/metar/<code>` | One airport's METAR as JSON: the raw text, a line-by-line decoding, a plain-English summary, and what the FAA's NAS Status says about the airport (`faa`) |
| `/api/speak/<code>`, `/api/speak` | The airport's weather as text to be read aloud, as an AWOS reads it; `/api/speak` gives every airport as `{code: text}` |
| `/api/speak/<code>.audio` | The same, spoken, as WAV, by the speech server. 404 for an airport not on the Chart, 503 when speech is off or the server is being left alone after it didn't answer, 504 when it took longer than `speech.timeout`, 502 when it couldn't be reached |
| `/api/atis/<code>`, `/api/atis/<code>.audio`, `/api/atis` | The FAA's own digital ATIS (from atis.info) as text or WAV, for airports that publish one; `/api/atis/<code>/lines` gives it line by line (the FAA's text and how it is said); `/api/atis` lists which airports have one. Needs `speech.atis` on |
| `/api/advisories` | The G-AIRMET and SIGMET areas the Advisories visualizer shows |
| `/api/tfrs` | The TFR areas the TFR visualizer shows |
| `/api/traffic` | Aircraft from adsb.fi. With `?lat=...&lon=...&nm=...` (all three) it answers for that view of the map: `nm` is the radius from the center to a corner, and over 500 (`max_view`) the answer has `too_wide: true` and no aircraft; optional `dlat` and `dlon` (half the view's height and width in degrees, both or neither) lay a view over 250 NM out as a few adsb.fi circles, listed in `circles`, with `loading` true until each has an answer. With no query it covers the Chart's airports. A missing or bad value is a 400. The Chart asks adsb.fi only when this is requested |

A pixel with no airport, including a [hidden pixel](Config-Reference#airports), is left out of `/api/status` and `/api/live`, and every other pixel keeps its number. So Home Assistant, the Cockpit and the Copilot see nothing different when a Chart has hidden pixels. The [Chart Planner](Chart-Planner)'s routes (`/config/planner/...`) are Config routes behind the login, described in [API.md](https://github.com/dman776/metarmap2/blob/master/API.md#chart-planner-auth); they are not part of what Home Assistant or the Copilot use.

```sh
curl http://metarmap.local/api/status
```

With `jq`, to see each airport's flight category:

```sh
curl -s http://metarmap.local/api/status | jq -r '.airports[] | "\(.code) \(.flightCategory)"'
```

### Controlling the Chart (no login)

These take effect immediately but are **not saved**: a restart forgets them. (Auto-rotate on/off and skip/unskip are the exceptions; they are saved.)

| Endpoint | What it does |
|---|---|
| `/brightness/<0.0-1.0>` | Set pixel brightness. The dimming schedule overrides it at the next dawn, sunrise, sunset or dusk |
| `/visualizer/<id>` | Switch visualizer by id (for example `wind_direction`) or by number |
| `/visualizer/next`, `/visualizer/previous` | Step through the visualizers |
| `/visualizer/auto_rotate/on`, `/visualizer/auto_rotate/off` | Auto-rotate |
| `/visualizer/<id>/skip`, `/visualizer/<id>/unskip` | Leave a visualizer out of auto-rotate, or put it back. **Saved** (in `visualizer.auto_rotate.skip`), and answers JSON, unlike the others: `{"id": "wind", "skipped": true, "skip": ["wind"]}`. A 400 with a JSON `reason` (`unknown`, `exclusive` or `last`) when it can't. It doesn't restart the auto-rotate countdown |
| `POST /api/forecast-step` | The forecast time picker: with the JSON body `{"index": 2}`, holds Flight Category Forecast or Precipitation Forecast at that step (1 is +3h, 2 is +6h, 3 is +12h) for `visualizer.forecast_pin_minutes`; `{"index": 0}` (Now) lets it step by itself again, starting over at Now. Auto-rotate waits while a step is held. Answers JSON, `{"ok": true, "step": {...}}`, the step as in `/api/live`'s `visualizer.step` (with `pinned`, `pinnedIndex` and `pinSecondsLeft`). A 400 with a JSON `reason` of `invalid` for a body that isn't JSON or a step the visualizer doesn't have, a 409 with `no_steps` when the visualizer running has no steps. Picking another visualizer lets go of it |
| `/display/on`, `/display/off` | Turn the Micro on or off |
| `/locate/<pixel>` | Pulse one pixel white, once (about a second); the other pixels keep animating, the pixel returns to its own look, and the request returns when the pulse is over. A second locate of the same pixel takes over. Ignored by Rainbow and Chase and for hidden pixels |
| `/led/init_sequence/play` | Play the startup sequence (`led.init_sequence`) once now, whether or not the startup sequence is switched on. Returns at once |
| `/fetch` | Fetch METARs now. The request waits until done. If a fetch is already running (the regular one, a retry or a new airport's) it waits up to 20 seconds for it first, so the whole call can take up to about 80 seconds. If that fetch is still running after 20 seconds the answer is HTTP 503 (`A METAR fetch is already running; try again in a moment`) and nothing is fetched. If the fetch fails with an unexpected error the answer is HTTP 500 with the reason (`The METAR fetch failed: ...`). If aviationweather.gov simply does not answer, the answer is still 200, the old data stays and the fetch is tried again after a minute |

Except skip, unskip and `/api/forecast-step`, these return a web page; ignore the body. Use the visualizer's `id` in scripts, since numbers shift when new visualizers are added.

```sh
curl http://metarmap.local/brightness/0.25
curl http://metarmap.local/visualizer/wind
curl http://metarmap.local/locate/5
curl -X POST -H 'Content-Type: application/json' -d '{"index": 2}' http://metarmap.local/api/forecast-step   # hold the forecast at +6h
```

### Changing saved settings (login needed)

`/config/edit/<key>/<value>` saves one setting to `config.json`. The key is the dotted name from the [Config reference](Config-Reference). Send booleans as `true` or `false`, numbers as-is, and URL-encode text. A setting that does not exist, or a value of the wrong type, comes back as a 400 with the reason.

```sh
curl -u metar:map http://metarmap.local/config/edit/lightning.animation/true
curl -u metar:map http://metarmap.local/config/edit/display_screen.delay/5
```

The other routes behind the login (all in API.md):

| Endpoint | What it does |
|---|---|
| `/config/airports/<pixel>/code/<code>`, `/name/<name>`, `/display/<true\|false>`, `/skip/<true\|false>` | Set a pixel's airport, its name, whether the Micro shows it, and its Hidden pixel switch. Pixels count from 0, and `-` stands for an empty code or name |
| `/config/airports/move/<from>/<to>` | Move an airport from one pixel to another; the airports in between shift |
| `POST /config/airports/mock` | `dev_mode` only: set a mock METAR for a pixel |
| `POST /config/login`, `POST /config/wifi` | Change the Web login (JSON `user` and `password`), or move the Pi to another Wi-Fi network (JSON `ssid` and `password`) |
| `POST /config/tunings` | Save the Pronunciation list (`speech.tunings`) |
| `/config/speak/<code>.audio`, `/config/say.audio?text=...` | Spoken weather, or any words, for Config's Test and the Pronunciation page; they ask the speech server even while the Chart is leaving it alone |
| `/update`, `POST /update/start`, `/update/progress`, `/update/check` | Update the Chart from GitHub, and see its progress. `POST /update/start` with `{"version": "v2.7.0"}` installs that release |
| `POST /update/packages`, `/update/packages/progress` | Install the `zeroconf` package (Home's **Install network discovery** button) |
| `/restart` | Restart the Chart |
| `/config/planner/...` | The [Chart Planner](Chart-Planner) |

### The login

Endpoints marked **auth** in API.md use HTTP Basic authentication with the same Web login as the browser (**Config > System > Access**; defaults `metar` / `map`, which you should change). That covers `/config/edit/...`, the other `/config/...` pages, `/update...` and `/restart`. Pass it to curl with `-u`:

```sh
curl -u metar:map http://metarmap.local/restart
```

Keep the username lowercase in `config.json`: the Chart compares it ignoring the case the client sends. Basic authentication sends the password with every request, so keep the Chart on a network you trust.
