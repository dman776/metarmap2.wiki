# Config Reference

Every setting on the Web's **Config** page: what it does, its default, what it accepts, and its key. For the names used here (Chart, Micro, Web, Cockpit, Copilot, pixel) see [Product names](Product-Names). For what each visualizer shows see [Visualizers](Visualizers), and for the big picture see [Features](Features).

## Opening Config

Open the Web (for example `http://metarmap.local`) and choose **Config**. It asks for the Web login (the default is user `metar`, password `map`; change it under System > Access). Config has five tabs, in this order:

1. Physical display
2. Visualizers
3. Airports
4. Web map
5. System

**Changes save as you make them.** There is no Save button. Most changes take effect on the Chart straight away. A few say **Restart** next to the label: when you change one, a banner appears at the top with **Restart now**, because the Chart only reads that setting when it starts.

![Config with the restart banner after a Restart-tagged setting (here Color order) is changed: "Some changes take effect after the map restarts" and Restart now](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_restart_banner.png)

## Setting a value from the command line

Every setting has a key. The page and the URL do the same thing:

```sh
curl -u metar:map http://metarmap.local/config/edit/lightning.forecast/true
curl -u metar:map http://metarmap.local/config/edit/display_screen.delay/10
curl -u metar:map http://metarmap.local/config/edit/geo.map.chart/Dallas-Ft%20Worth
```

- Switches: `true` or `false`.
- Numbers: as they are, such as `5` or `0.25`.
- Text: URL-encode it (a space is `%20`). To clear a text setting, send `-`.
- A value that is not allowed is refused with the reason, and nothing changes.

In the tables below, **Applies** is *right away* or *restart*. Defaults come from the Chart's settings schema (`settings.py`) and are what you get with a new `config.json`.

---

## Physical display

![Config, Physical display: the Chart pixels (data pin, color order, startup sequence, brightness, quiet hours) and the Micro](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_physical_display.png)

*Config > Physical display: the Chart pixels card (data pin, color order, startup sequence, brightness, quiet hours) and the Micro card.*

### Chart pixels

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| Data pin | The Pi GPIO pin wired to the LED strip's data line. | GPIO 18 | GPIO 18, 12, 13, 21 or 10 | `led.pin` | restart |
| Color order | Change it if red and green are swapped on the LEDs. | GRB | GRB or RGB | `led.order` | restart |
| Startup sequence | Plays a light show when the Chart starts, and when quiet hours end. When quiet hours begin, the same sequence takes the Chart dark. Turning it on plays it once now. | on | on / off | `led.inittest` | right away |
| Sequence *(shown while Startup sequence is on)* | Which show to play. Comet runs a rainbow along the strip; the others fade the Chart in to the visualizer from where each airport is. Changing it plays it once now. **Play now** plays it again. | Comet | Comet, Center out, Edges in, Sweep, Radar, Sparkle (`comet`, `center_out`, `edges_in`, `sweep`, `radar`, `sparkle`) | `led.init_sequence` | right away |
| Sweep direction *(shown while Sequence is Sweep)* | Where Sweep starts on the Chart. W goes west to east. | W | W, NW, N, NE, E, SE, S, SW | `led.init_sweep_from` | right away |
| Dim while updating | The pixels fade down while new METARs download, a sign that an update is happening. They keep moving, and a forecast visualizer keeps its step. | on | on / off | `led.dim_on_refresh` | right away |

**Brightness.** The level in use now changes right away; the others take over at their time of day (the Chart works out sunrise and sunset for your city).

| Label | When | Default | Range | Key |
|---|---|---|---|---|
| Daytime | Sunrise to sunset | 50% | 0-100% | `led.brightness.normal` |
| Dawn / dusk | Dawn to sunrise, sunset to dusk | 10% | 0-100% | `led.brightness.dimmed` |
| Night | Dusk to dawn | 1% | 0-100% | `led.brightness.off` |

The sliders show percent; the key takes a fraction (`0.5` is 50%).

**Quiet hours.** Forces the pixels to 0% between two times, regardless of sunrise or sunset. The Micro is blank then too. It applies right away.

| Label | What it does | Default | Choices | Key |
|---|---|---|---|---|
| Quiet hours | Turns the quiet window on. | off | on / off | `led.quiet_hours.enabled` |
| Start quiet hours *(while on)* | Local Raspberry Pi time. | 23:00 | 24-hour `HH:MM` | `led.quiet_hours.start` |
| End quiet hours *(while on)* | Local Raspberry Pi time. Returns to the scheduled brightness. The window can cross midnight. | 05:00 | 24-hour `HH:MM` | `led.quiet_hours.end` |

### Micro

The Micro is the small OLED screen.

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| Enabled | Show the airports or the visualizer on the Micro. | on | on / off | `display_screen.enabled` | right away |
| Micro shows *(while Enabled)* | The airports in turn, or the active visualizer's name and icon. | Airports | Airports or Visualizer (`airports`, `visualizer`) | `display_screen.shows` | right away |
| Highlight active airport *(while Micro shows Airports)* | Pulses the pixel of the airport on screen. | on | on / off | `display_screen.locate_active` | right away |
| Delay per airport *(while Micro shows Airports)* | How long each airport stays on screen. | 5 s | 0-30 s | `display_screen.delay` | right away |

Which airports the Micro shows is chosen on the Airports tab.

---

## Visualizers

![Config, Visualizers: the Global, Flight Category, Forecast (with Hold a picked step) and TFR sections](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_visualizers.png)

*Config > Visualizers: the Global card (default visualizer, missing data blink, lightning, auto-rotate) and the cards below it.*

What each visualizer shows is on the [Visualizers](Visualizers) page.

### Global

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| Default visualizer | The visualizer shown when the Chart starts. Saving it does not change the one running now; use the buttons on the Web's Home page for that. | Flight Category | Any visualizer (by id, such as `flight_category` or `wind`) | `visualizer.active` | next start |
| Transition | How the pixels change from one visualizer to the next, over 0.5 s. Cut changes at once, Dissolve blends each pixel into the new color, Dip to black fades out and back up. The Map page always switches at once. | Cut | Cut / Dissolve / Dip to black | `visualizer.transition` | right away |
| Missing data blink | A slow red blink on an airport whose report lacks what the visualizer shows (no flight category, visibility or sky condition, for example). Off leaves its pixel dark. | on | on / off | `visualizer.missing_data_blink` | right away |
| Only show legend items in use | The legends on Home, Map and Cockpit list only what the pixels are showing now (just VFR and MVFR, say). Off lists everything the visualizer can show. | off | on / off | `visualizer.legend_in_use_only` | right away |
| Lightning animation | Two quick flashes on airports with lightning or a thunderstorm, in every weather visualizer. | on | on / off | `lightning.animation` | right away |
| Lightning color *(while Lightning animation is on)* | The color of the flashes, on the pixels and on the Map page. | Yellow | Yellow or White | `lightning.color` | right away |
| Auto-rotate visualizers | Cycles through the visualizers on a timer. Picking one by hand shows it for the whole delay before the next change. | off | on / off | `visualizer.auto_rotate.enabled` | right away |
| Auto-rotate delay *(while auto-rotate is on)* | Time on each visualizer. The new delay starts counting when it is saved. | 60 s | 10-600 s, in steps of 10 | `visualizer.auto_rotate.delay_seconds` | right away |
| Skip visualizers with nothing to show *(while auto-rotate is on)* | Leaves out a visualizer while every pixel would be off with it, such as Precipitation on a dry day. A red "METAR not available" blink counts as something to show. | off | on / off | `visualizer.auto_rotate.skip_dark` | right away |
| Visualizers in auto-rotate *(while auto-rotate is on)* | Untick the ones to leave out. Some visualizers are always left out (the page names them). The previous/next buttons still reach every visualizer. Pressing and holding a visualizer on the Cockpit or the Copilot edits this same list. | none left out | a tick box per visualizer | `visualizer.auto_rotate.skip` (a list of ids, for example `["wind","wind_gusts"]`, URL-encoded) | right away |

### Flight Category

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| Estimated flight category breathing | A station that reports visibility or clouds but no flight category gets an estimate, and its pixel breathes slowly. Off shows a steady color, like a reported one (the Micro still shows VFR*). | on | on / off | `visualizer.estimated_category_breathing` | right away |

### Forecast

For the Flight Category Forecast and Precipitation Forecast visualizers.

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| Forecast step time | How long each step (now, +3, +6 and +12 hours) is shown. | 6 s | 2-30 s | `visualizer.forecast_step_seconds` | right away |
| Hold a picked step | How long a step picked in a forecast legend (+3h, +6h or +12h) holds the Chart before it steps by itself again. Config offers 5, 10, 15 and 30 minutes, 1 and 2 hours. | 15 min | 1-120 min | `visualizer.forecast_pin_minutes` | the next step picked |
| Forecast counts TEMPO and PROB | A TEMPO or PROB group in the TAF counts when its flight category is worse (Flight Category Forecast) or its weather more significant (Precipitation Forecast) than the base forecast. Off follows the base forecast only. | on | on / off | `visualizer.forecast_include_tempo` | right away |
| Lightning on forecasts *(shown only while Lightning animation is on)* | Flashes on the two forecast visualizers. Off keeps them calm, with no lightning flashes and no lightning legend entry. | off | on / off | `lightning.forecast` | right away |

### TFR

| Label | What it does | Default | Choices | Key | Applies |
|---|---|---|---|---|---|
| TFR nearby distance | The TFR visualizer also shows a TFR this close to an airport, dimmed. | 10 NM | Inside only (0), 5, 10, 15, 20, 30 or 50 NM (any number from 0 to 50 is accepted by the key) | `tfr.nearby_nm` | right away |

---

## Airports

![Config, Airports: the pixel list with each pixel's airport, name, Micro switch and Hidden pixel switch (pixels 3 and 7 are hidden)](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_airports.png)

*Config > Airports: the airport on each pixel, in the order the pixels are wired. Pixels 3 and 7 are hidden pixels.*

The Airports tab is its own page (`/config/airports`). Changes save right away.

| Label | What it does | Default | Range | Key |
|---|---|---|---|---|
| Number of pixels | How many pixels are on the strip. New pixels are added at the end with no airport; lowering it removes the airports on the last pixels. A new count takes effect after a restart. | 50 | 0 up to 1000 (pixels and virtual airports together); 0 means no strip, so every airport is virtual | `led.count` |
| Virtual airports | Airports after the pixels, with no pixel of their own: shown on the Map page (in a dashed circle), in Home Assistant, and on the Micro if switched on (the code in a dashed box). Lowering it removes the last ones. | 0 | 0 up to 1000 minus the pixels | `led.virtual_count` |

The list below them has one row per pixel, in wiring order:

- **Pixel**: the pixel number (the first row is the first pixel on the strip).
- **ICAO**: the 3 or 4 character airport code. Leave it empty for a pixel with no airport. A new code fills in the airport's name and fetches its METAR.
- **Name**: shown next to the code in the Web. If you empty it, the airport's own name is filled in after the next METAR fetch.
- **Micro**: whether the airport is shown on the Micro.
- **Hidden**: the **Hidden pixel** switch, for a pixel that is wired into the string but shows nothing and is not an airport. See below.
- **Move**: move the airport up or down one pixel; the airports in between shift.

Airport rows are not set through `/config/edit`; they use `/config/airports/...` (see `API.md` in the repository). The city used for sunrise and sunset (`geo.city`, default Houston) is not on the page; change it in `config.json` or with `/config/edit/geo.city/<city>`.

### Hidden pixels

A **hidden pixel** bridges a gap in a string so no wire has to be cut: it is wired and keeps its number, but it shows nothing. Switch **Hidden** on for a pixel and its row goes quiet (a "hidden" badge under the number) and its ICAO, Name, Micro and mock METAR are locked. Two rules, and the page shows the Chart's sentence under the row when you break one:

- A pixel that still has an airport cannot be hidden: clear its code first.
- A hidden pixel cannot be given a code: switch **Hidden** off first.

Hidden pixels stay dark in Rainbow and Chase and Locate ignores them ([Visualizers](Visualizers#rainbow)). They are left out of `/api/status` and `/api/live` like any pixel with no airport, and every other pixel keeps its number ([Home Assistant and API](Home-Assistant-and-API)). The pixels at the end of the last string that you have not used are plain blank rows: leave **Hidden** off for those. The line above the list counts the pixels with an airport, without one, and hidden ("48 with an airport, 2 without (2 hidden)"). In `config.json` a hidden pixel is an airport row with `"skip": true` and an empty code (the key is only written when it is on).

### Plan a new chart

The **Plan a new chart** button above the list opens the [Chart Planner](Chart-Planner): it lays the airports out on a board for the fewest cuts, can plan hidden pixels, and can apply the plan to this Chart with a backup and an Undo.

---

## Web map

(Called "Virtual map" in older versions.)

![Config, Web map: background, chart type, sectional chart and starting view, then the Live traffic section](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_web_map.png)

*Config > Web map: how the Web's Map page looks and where it opens. The screenshot's file name still says "virtual map".*

These apply the next time the Map page is opened.

### Web map card

| Label | What it does | Default | Choices | Key |
|---|---|---|---|---|
| Default background | What the Map page shows behind the airports. Viewers can still switch on the Map page. | FAA chart | FAA chart, Satellite, Radar (`sectional`, `satellite`, `radar`) | `geo.map.background` |
| Chart type | Which FAA chart to use. Charts update with each FAA edition. | sectional | the types listed on the page (`sectional`, `terminal` for VFR Terminal Area, `ifr_low` for IFR Enroute Low) | `geo.map.chart_type` |
| Sectional chart | The chart printed on your Chart. Empty uses the sectional that covers the most of your airports. | empty (automatic) | the list of FAA sectionals, such as Houston | `geo.map.chart` |
| Starting view | Where the Map page opens: Fit to my airports, Whole sectional chart, or Custom center and zoom. | Fit to my airports | `airports`, `chart`, `custom` | `geo.map.view` |
| Latitude / Longitude | The center for the Custom view. | 30.603, -93.581 | decimal degrees | `geo.map.center` (a pair; set on the page) |
| Zoom | The zoom for the Custom view. | 7 | a number | `geo.map.zoom` |

### Live traffic card

Aircraft in the part of the map you are looking at, from [adsb.fi](https://adsb.fi/), shown when a viewer ticks Live traffic on the Map page (each browser remembers its own tick). The traffic follows the map view: pan or zoom and it loads the aircraft for the new view. Up to 250 NM from the center of the view to its corner is one adsb.fi request; from there to about 500 NM the Chart asks for a few areas side by side, about a second apart, so the outer parts fill in over a few seconds (the label reads "Live traffic, loading…" until they have). Zoomed out past 500 NM, adsb.fi isn't asked: the aircraft already drawn stay where they were (they stop moving within a minute) and the label reads "Live traffic, zoom in…"; a moment after the view moves into range it reads "Live traffic, loading…" until the aircraft arrive. The Chart only asks adsb.fi while a page shows traffic, and pages looking at about the same place share one request.

| Label | What it does | Default | Range | Key | Applies |
|---|---|---|---|---|---|
| Update every | How often the Chart asks adsb.fi again for the view being watched. adsb.fi allows one request a second, so there is a floor. | 5 s | 2-60 s | `geo.map.traffic_seconds` | right away |
| Ground traffic | Also show aircraft on the ground (parked and taxiing). | off | on / off | `geo.map.traffic_ground` | right away |

---

## System

The System tab has three cards: Software, Spoken weather and Access. (The Software card appears only when the Chart can check for updates.) A small dot on the System tab means an update is available.

### Software

![Config, System, Software: Update to, the running version with Check now, Install a release and Update](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_system_software.png)

| Label | What it does | Default | Choices | Key |
|---|---|---|---|---|
| Update to | What an update installs. **Releases**: the newest release. **Latest commit**: the newest code on GitHub, released or not, for testing. **Branch**: the newest commit of a branch on GitHub; offered only in dev_mode. **Changing Update to checks GitHub automatically**, so the status line is current without pressing Check now. | Releases | Releases, Latest commit, Branch (dev_mode only) | `update.channel` |
| Branch *(shown while Update to is Branch)* | Which GitHub branch to follow. The list comes from GitHub; push a new branch, then Check now to see it here. Changing the branch also checks GitHub automatically. | empty | a branch on GitHub | `update.branch` |
| Running v... | The version the Chart is running, with the update status ("Up to date", "v... is available", "Not checked for updates yet", or why GitHub could not be reached) and the running commit. **Check now** asks GitHub right away. | | | |
| Install a release | Install any release, older ones too, with **Install**. Your settings are kept. The Chart restarts when new code was installed. Shown whatever Update to says; empty and off when GitHub lists no releases. | the running release | the releases on GitHub | |
| Update | Installs what Update to says, then restarts the Chart. Your settings are kept. | | | |

While a check runs (after changing Update to or Branch, or with Check now), every control in this card is off until it ends, also if the check fails.

`dev_mode` is a switch you can only turn on by editing `config.json` by hand (`"dev_mode": true`); `/config/edit/dev_mode/...` is refused. It is for people developing the Chart: it adds the Branch choice here and mock METARs on the Airports page. Without it, a saved Branch choice acts as Releases.

### Spoken weather

Airports' METARs read aloud, as an AWOS reads them: the Cockpit's Info tab, the AWOS buttons on the METARs page, and `/api/speak/<code>.audio`. A speech server on another computer does the speaking; the Chart keeps each recording until the next METAR. To set up a Kokoro server see [Kokoro setup](Kokoro-Setup). Changes apply right away. Asking for the same text twice at once makes one recording.

![Config, System, Spoken weather: Enable speech, the Kokoro speech server, voice, speed, time limit, Pronunciation, Spoken ATIS and Test](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_system_spoken_weather.png)

| Label | What it does | Default | Choices | Key |
|---|---|---|---|---|
| Enable speech | Read METARs aloud. Off removes the AWOS buttons; the server settings below are kept. | off | on / off | `speech.enabled` |
| Speech server *(while enabled)* | Which server speaks. | Home Assistant (Piper) | Home Assistant (Piper) or Kokoro (`wyoming`, `kokoro`) | `speech.engine` |
| Home Assistant *(Piper)* | Its address, such as 192.168.0.14. It needs the Piper add-on with its port set to 10200 in the add-on's Configuration > Network. Empty means no spoken weather. | empty | host name or address | `speech.wyoming_host` |
| Port *(Piper)* | The Piper add-on's port. | 10200 | 1-65535 | `speech.wyoming_port` |
| Voice *(Piper)* | A Piper voice such as `en_US-lessac-medium`. Empty uses the add-on's own. Home Assistant downloads a new voice the first time, so the first report takes longer. | empty | a Piper voice name | `speech.wyoming_voice` |
| Kokoro server *(Kokoro)* | Its address and port, such as `http://192.168.0.164:8880` (`http://` is added if you leave it off). Empty means no spoken weather. | empty | an address | `speech.kokoro_url` |
| Voice *(Kokoro)* | A Kokoro voice: `af_` and `am_` are American (female, male), `bf_` and `bm_` British. | af_heart | a Kokoro voice name | `speech.kokoro_voice` |
| Speed *(Kokoro)* | How fast it reads; 1 is normal. | 1x | 0.5x-2x | `speech.kokoro_speed` |
| Pronunciation | Opens the Pronunciation page, where you tell the voice how to say airport names, local names, fixes and the FAA's odd spellings, in the AWOS and the ATIS. Saved as a list of `{text, say, airport}` (not through `/config/edit`). | empty list | | `speech.tunings` |
| Spoken ATIS | The real ATIS too, for airports that publish a digital one (about 75 large US airports), from atis.info, an unofficial service. Only asked when you play one. | off | on / off | `speech.atis` |
| Time limit | The most time a speech server has to make one clip, connecting and reading included. A Kokoro without a GPU may need more for a long ATIS. Past it the button says "Kokoro didn't answer in N s" (a 504), then the Chart leaves the server alone for 30 s, doubling up to 5 min, and answers at once "The speech server isn't answering; trying again in N s" (a 503). | 120 s | 5-300 s | `speech.timeout` |
| Test | Plays the first airport's weather in your browser, to check that speech works. It asks the server even while the Chart is leaving it alone, so you can try right after restarting the server. The Pronunciation page's speaker does the same. | | | |

![The Pronunciation page: words said another way, the words read as written, and Try it with an airport's ATIS line by line](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_pronunciation.png)

### Access

![Config, System, Access: map name, announce on the network, the web UI login and the Wi-Fi network](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_system_access.png)

| Label | What it does | Key |
|---|---|---|
| Map name | What this Chart is called when it tells the network it is there, so a Copilot can list it. No dots, at most 40 characters (and 56 bytes: accented letters count for 2 or more). Empty uses the computer's name. | `web_server.name` |
| Announce on the network | Tells the network (zeroconf) that this Chart is here. It needs the `zeroconf` Python package; a Chart updated from an older version shows an **Install network discovery** button on Home. On by default. | `web_server.announce` |
| Web UI login (User name, New password, Confirm password, **Save login**) | The user name and password for the Config pages (default `metar` / `map`). On a Raspberry Pi the Pi's own login gets the same password. Leave the password empty to change only the user name. The old login stops working at once. | `web_server.user`, `web_server.password` (saved by the form) |
| Wi-Fi (Network name, Password, **Switch network**) | Moves the Pi to another Wi-Fi network. Leave the password empty for an open network. If the Pi cannot join the new network, it goes back to the one it was on. The page shows the network it is on now. | |

The login and Wi-Fi are forms, not `/config/edit` keys; the API versions are `POST /config/login` and `POST /config/wifi`, described in `API.md`. The web server's port (`web_server.port`, default 80) is not on any page; change it in `config.json` or start the Chart with `--port`.
