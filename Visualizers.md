# Visualizers

A **visualizer** is a way of showing the weather on the Chart's pixels (the light at each airport). MetarMap2 has 18: 15 weather visualizers, FAA Delays (the FAA's airport status) and 2 patterns. One is on at a time: the pixels show it, the Web's Map page mirrors it, and the legend on every page explains its colors. Switch between them whenever you like, or let the Chart rotate through them.

This page lists them all, with every color and threshold. For where the settings are, see [Features](Features) and the [Config reference](Config-Reference); for what Chart, Micro, Web, Cockpit and Copilot mean, see [Product names](Product-Names).

## At a glance

| # | Name | Shows | Id |
|---|---|---|---|
| 0 | [Flight Category](#flight-category) | VFR, MVFR, IFR or LIFR | `flight_category` |
| 1 | [Wind](#wind) | Wind speed | `wind` |
| 2 | [Wind Gusts](#wind-gusts) | How much stronger the gusts are than the wind | `wind_gusts` |
| 3 | [Wind Direction](#wind-direction) | The direction the wind blows from | `wind_direction` |
| 4 | [Pressure](#pressure) | The altimeter setting | `pressure` |
| 5 | [Precipitation](#precipitation) | The weather: what it is, and how heavy | `precipitation` |
| 6 | [Temperature](#temperature) | Temperature in °F | `temperature` |
| 7 | [Visibility](#visibility) | Visibility in miles | `visibility` |
| 8 | [Density Altitude](#density-altitude) | How much higher the airport "feels" | `density_altitude` |
| 9 | [Ceiling](#ceiling) | The height of the lowest broken or overcast layer | `ceiling` |
| 10 | [Dewpoint Spread](#dewpoint-spread) | Fog risk | `dewpoint_spread` |
| 11 | [Advisories](#advisories) | The AIRMET or SIGMET over each airport | `advisories` |
| 12 | [TFR](#tfr) | Temporary flight restrictions in or near each airport | `tfr` |
| 13 | [FAA Delays](#faa-delays) | Each airport's worst status on the FAA's NAS Status: closed, ground stop or delay | `faa_delays` |
| 14 | [Flight Category Forecast](#flight-category-forecast) | The flight category now, then as the TAF forecasts it 3, 6 and 12 hours ahead | `flight_category_forecast` |
| 15 | [Precipitation Forecast](#precipitation-forecast) | The weather now, then as the TAF forecasts it 3, 6 and 12 hours ahead | `precipitation_forecast` |
| 16 | [Rainbow](#rainbow) | A rainbow across the whole strip | `rainbow` |
| 17 | [Chase](#chase) | One pixel at a time along the strip | `chase` |

The number and the id are what the [API](https://github.com/dman776/metarmap2/blob/master/API.md) and Home Assistant use. The id never changes; the number moves if a visualizer is added before it (the two forecast visualizers moved Rainbow from 13 to 15 and Chase from 14 to 16, and FAA Delays then moved them to 16 and 17), so scripts should use the id.

## Choosing one

- **On the Web:** the Home page's visualizer picker. On the Map page, the arrows step to the previous or next one, and the name between them opens a grid of icon tiles to pick any (also in fullscreen).
- **On the Cockpit** (the kiosk page at `/cockpit`): its **Visualizer** tab, or the name between the arrows on its **Map** tab.
- **On the Copilot** (the ESP32 touchscreen): a chip for each visualizer on its Chart panel.

More on the last two in [Cockpit and Copilot](Cockpit-and-Copilot).
- **From a script:** `http://metarmap.local/visualizer/wind`, with the id or the number. `next` and `previous` step through them.
- **At startup:** the one set in **Config > Visualizers** (Flight Category to start with).

### Transition

When the visualizer changes (a button, auto-rotate, the Micro, the Cockpit, the Copilot, Home Assistant), the pixels can fade over half a second. Set **Transition** in the **Global** card of **Config > Visualizers**: **Cut** (at once, to start with), **Dissolve** (each pixel blends into its new color) or **Dip to black** (each fades out, then up). Only the Chart's pixels change this way; the Map page switches at once.

### Auto-rotate

Auto-rotate moves to the next visualizer on a timer. Set it in the **Global** card of **Config > Visualizers**:

- **On or off**: off to start with.
- **Delay**: 10 to 600 seconds on each (60 to start with). One you pick by hand gets the whole delay before the rotation moves on.
- **Skip**: tick the visualizers you don't want in the rotation.
- **Skip visualizers with nothing to show** (off to start with): leaves out a visualizer while every airport would be dark with it, such as Precipitation on a dry day or Advisories with none in effect. A red "METAR not available" blink counts as something to show. If every other visualizer is dark, the current one stays. The previous and next buttons still reach all of them.

Rainbow and Chase are never part of the rotation.

### The legend

Every page that shows a visualizer has its legend: each color and what it means. **Only show legend items in use** (off to start with, in **Config > Visualizers**) trims it to what the pixels are showing right now, such as just VFR and MVFR.

For the two forecast visualizers, the legend on the Map page, Home and the Cockpit also lists the steps (Now, +3h, +6h, +12h) with the one the pixels are on lit; see [What the forecast visualizers share](#what-the-forecast-visualizers-share).

### On the Micro

The Micro (the small OLED screen) normally shows each airport in turn. Set **Micro shows** to **Visualizer** (in **Config > Physical display**, the **Micro** section) and it shows the visualizer instead: its short name on the top (yellow) rows and its icon below, redrawn as soon as the visualizer changes (from the buttons, auto-rotate or Home Assistant). In this mode no pixel pulses for the airport on screen; quiet hours still blank it. With a forecast visualizer on, the title is the step instead (`FC +3h`, `PF +6h`). With **Auto-rotate visualizers** on, a thin 2-pixel bar along the bottom of the Micro starts full width and shrinks to nothing over the auto-rotate delay, counting down to the next visualizer; it is hidden while a forecast step is held. The Map page's copy of the Micro does the same, bar included.

## What every weather visualizer shares

The 15 weather visualizers (all but FAA Delays, Rainbow and Chase) give each airport's pixel its own look from its report. They share these behaviors:

- **Missing data**: an airport whose report lacks what the visualizer shows (no wind in the Wind visualizer, say) blinks **red**, slowly (a 2-second cycle). Turn **Missing data blink** off and it stays dark instead.
- **No METAR**: an airport with no recent report has its pixel off. It hasn't reported in the last 5 hours, or its code is wrong. The METARs page shows which airports have no data.
- **Lightning**: an airport whose METAR has lightning (`LTG`) or a thunderstorm (`TS`, `TSRA`, `VCTS`...) flashes twice, quickly, every 2 seconds over its normal color, in **yellow** or **white**, and the legend lists it. Advisories, TFR and FAA Delays don't flash it: they aren't about the weather at the airport, and a flash would hide a TFR or a ground stop. In the **Global** card of **Config > Visualizers**, **Lightning animation** turns it on or off everywhere (on to start with) and **Lightning color** picks the color.
- **Lightning on the forecasts**: Flight Category Forecast and Precipitation Forecast **don't flash lightning to start with**, since a flash over the changing steps is distracting. Turn on **Lightning on forecasts** (in the **Forecast** card of **Config > Visualizers**; it's only shown while Lightning animation is on) and they flash it too, over all the steps, from the METAR's lightning. Lightning animation still wins: with it off there is no lightning anywhere. The setting is `lightning.forecast`, off by default.
- **Brightness**: all colors below are at full brightness. The day, dawn-and-dusk and night levels, and quiet hours, apply on top.
- **Locate**: the Locate button pulses an airport's pixel white over whatever it's showing, once (about a second), while the other pixels keep animating; the pixel then returns to its own look. A [hidden pixel](Config-Reference#airports) has no airport, so Locate ignores it.
- **Virtual airports** (airports with no pixel on the Chart) show on the Map page in the same colors.

**Rainbow** and **Chase** are different: they're "exclusive". Each takes the whole strip, so Locate is paused while one runs (the Cockpit and the Copilot say so). Both leave [hidden pixels](Config-Reference#airports) dark. The **Comet** startup sequence (**Config > Physical display**) is not masked: it runs along every pixel, hidden ones too, because it is there to check the hardware.

---

## Flight Category

Each airport in its flight category's color. The category comes from the METAR; the worse of the ceiling and the visibility decides it.

| Color | Category | Ceiling | Visibility |
|---|---|---|---|
| 🟢 Green | **VFR** | above 3,000 ft | over 5 miles |
| 🔵 Blue | **MVFR** (marginal) | 1,000 to 3,000 ft | 3 to 5 miles |
| 🔴 Red | **IFR** | 500 to 999 ft | 1 to under 3 miles |
| 🟣 Purple | **LIFR** (low) | below 500 ft | under 1 mile |

- **Estimated**: a station that doesn't report a category, but does report visibility or clouds, gets one worked out from them. Its pixel **breathes slowly** in that category's color, so you can tell it's an estimate. (Turn **Estimated flight category breathing** off, in the **Flight Category** card of Config > Visualizers, for a steady color.) On the Micro it shows as `VFR*`.
- **Missing**: no category, visibility or sky condition at all: slow red blink.

## Wind

The current wind speed.

| Color | Speed |
|---|---|
| Dim white | Calm |
| 🔵 Blue | 1 to 9 kt |
| 🟡 Yellow | 10 to 14 kt |
| 🟠 Orange | 15 to 24 kt |
| 🔴 Red | 25 kt and over |

Missing: no wind speed in the report. The Map page draws each airport's **wind barb**.

## Wind Gusts

How much stronger the gusts are than the wind (the gust speed minus the wind speed).

| Color | Gusts |
|---|---|
| Dim white | No gusts |
| 🔵 Blue | 1 to 9 kt above the wind |
| 🟡 Yellow | 10 to 14 kt above |
| 🟠 Orange | 15 to 19 kt above |
| 🔴 Red | 20 kt or more above |

Missing: no wind speed in the report. The Map page draws wind barbs.

## Wind Direction

The direction the wind blows **from**, around the compass.

| Color | From | Degrees |
|---|---|---|
| 🔴 Red | North | 338 to 22 |
| 🟠 Orange | Northeast | 23 to 67 |
| 🟡 Yellow | East | 68 to 112 |
| 🟢 Green | Southeast | 113 to 157 |
| Cyan | South | 158 to 202 |
| 🔵 Blue | Southwest | 203 to 247 |
| 🟣 Purple | West | 248 to 292 |
| Magenta | Northwest | 293 to 337 |
| Dim white | Calm | |
| Breathing white | Variable (`VRB`) | |

Missing: no wind direction in the report. The Map page draws wind barbs.

## Pressure

The altimeter setting, in inches of mercury.

| Color | Pressure |
|---|---|
| 🔴 Red | below 29.80 inHg (low) |
| Light red | 29.80 to 29.91 |
| Light blue | 29.92 to 30.19 |
| 🔵 Blue | 30.20 and over (high) |

Missing: no altimeter setting in the report.

## Precipitation

The weather the airport is reporting right now. The **color is what it is**; the **effect is how heavy**.

| Color | Weather |
|---|---|
| 🔵 Blue | Rain |
| Dim blue | Drizzle |
| ⚪ White | Snow |
| Cyan | Freezing rain or drizzle, ice pellets, hail |
| 🟡 Yellow | Thunderstorm without other precipitation (dim yellow if it's nearby). With rain or snow, it shows their color. |
| Magenta | Squalls, funnel cloud, sand or dust storm, volcanic ash |
| 🟠 Orange | Unknown precipitation |
| Gray | Fog, smoke |
| Dark gray | Haze, dust, sand |
| Dark blue | Mist |

| Effect | Meaning |
|---|---|
| Breathing | **Light** (for example, light rain) |
| Fast blink, bright and dim | **Heavy** |
| Dim | **In the vicinity** (not at the airport) |
| Alternating their two colors | **Two kinds at once**, for example rain and snow |
| Steady | Moderate |

No weather reported: off. Weather codes the map doesn't know: slow red blink.

## Temperature

The temperature, in degrees Fahrenheit.

| Color | Temperature |
|---|---|
| ⚪ White | below 32°F (freezing) |
| 🟣 Purple | 32 to 49°F |
| 🔵 Blue | 50 to 64°F |
| Cyan | 65 to 79°F |
| 🟡 Yellow | 80 to 89°F |
| 🟠 Orange | 90 to 99°F |
| 🔴 Red | 100°F and over |

Missing: no temperature in the report.

## Visibility

| Color | Visibility |
|---|---|
| 🔴 Red | under 1 mile (LIFR) |
| 🟠 Orange | 1 to under 3 miles (IFR) |
| 🟡 Yellow | 3 to 5 miles (MVFR) |
| ⚪ White | over 5 miles (VFR) |

Missing: no visibility in the report.

## Density Altitude

How much higher the airport "feels" to an aircraft: the density altitude above the field's own elevation. It's worked out from the temperature and the altimeter setting, so it grows on hot days and at low pressure.

| Color | Density altitude above the field |
|---|---|
| Cyan | less than 1,000 ft |
| 🟡 Yellow | 1,000 to 1,999 ft |
| 🟠 Orange | 2,000 to 2,999 ft |
| 🔴 Red | 3,000 ft or more |

Missing: no temperature or altimeter setting in the report.

## Ceiling

The height of the lowest broken or overcast layer.

| Color | Ceiling |
|---|---|
| 🔴 Red | below 500 ft (LIFR) |
| 🟠 Orange | 500 to 999 ft (IFR) |
| 🟡 Yellow | 1,000 to 3,000 ft (MVFR) |
| ⚪ White | above 3,000 ft (VFR) |
| Dim white | no ceiling: clear, few or scattered clouds |

Missing: no sky condition in the report.

## Dewpoint Spread

The gap between the temperature and the dewpoint, a quick read of **fog risk**: the smaller it is, the closer the air is to saturated.

| Color | Spread |
|---|---|
| 🔴 Red | 1°C or less: fog or low clouds likely |
| 🟠 Orange | 2°C: fog or low clouds can form |
| 🟡 Yellow | 3 to 4°C: humid |
| ⚪ White | more than 4°C: dry |

Missing: no temperature or dewpoint in the report.

## Advisories

The advisory over each airport, below 18,000 ft, from aviationweather.gov. The Map page draws the advisory areas too.

**G-AIRMETs** (the graphical AIRMETs) show in steady colors:

| Color | G-AIRMET |
|---|---|
| 🟠 Orange | **Sierra**: IFR (ceiling below 1,000 ft or visibility below 3 mi) |
| Magenta | **Sierra**: mountain obscuration |
| 🟡 Yellow | **Tango**: moderate turbulence |
| 🔴 Red | **Tango**: low-level wind shear |
| 🔵 Blue | **Tango**: strong surface wind, sustained 30 kt or more |
| Cyan | **Zulu**: moderate icing |

Two at once (IFR and icing, say) alternate their colors. No advisory: dim white.

A **SIGMET** takes over: the pixel **blinks fast, bright and dim, in its hazard's color**.

| Color | SIGMET |
|---|---|
| 🔴 Red | Thunderstorms (convective) or a tropical cyclone |
| Cyan | Severe icing |
| 🟡 Yellow | Severe turbulence or mountain wave |
| 🟠 Orange | Volcanic ash, dust or a sand storm |

Waiting: until the first G-AIRMETs and SIGMETs arrive, every airport slowly breathes dim white (a failed first fetch is tried again every minute). Missing: an airport whose position isn't known blinks slowly red (off with **Missing data blink** off).

## TFR

The temporary flight restriction each airport is in or near, from the FAA's TFR list. The color is the type of TFR; the effect says how close it is.

| Color | Type |
|---|---|
| 🔴 Red | **VIP**: presidential and other VIP movements |
| 🟠 Orange | **Hazards**: wildfires, disasters, rocket launches |
| Magenta | **Security** |
| 🔵 Blue | **Special** |
| 🟡 Yellow | **Air shows and sports events** |
| Cyan | **Drone (UAS) restrictions** over public gatherings |

| Effect | Meaning |
|---|---|
| Steady | The airport is **inside** the TFR |
| Dim | **Nearby**: within 10 nautical miles of one (you can change the distance, 0 to 50 NM, in the **TFR** card of Config > Visualizers; 0 means inside only) |
| Breathing | A TFR **starting within 24 hours** |
| Dim white | No TFR within that distance |

Waiting: until the first TFR list arrives, every airport slowly breathes dim white. Missing: an airport whose position isn't known blinks slowly red (off with **Missing data blink** off). The Map page draws the TFR areas.

## FAA Delays

Each airport's worst status on the FAA's [NAS Status](https://nasstatus.faa.gov/) right now.

| Color | Status |
|---|---|
| Magenta | **Closed** (a full closure, between its NOTAM's start and end) |
| 🔴 Red, blinking (bright and dim) | **Ground stop** |
| 🟡 Yellow | **Delay** under 30 minutes |
| 🟠 Orange | **Delay** of 30 to 59 minutes |
| 🔴 Red | **Delay** of an hour or more |
| Dim white | No delay |
| Slow dim white breath | Waiting for the FAA's first status |
| 🔴 Slow red blink | A status the Chart can't read for that airport (off with **Missing data blink** off) |
| Off | No METAR for the airport |

- **Minutes**: a Ground Delay Program's average delay, or the middle of an arrival or departure delay's range.
- **Only full closures count**: a NOTAM that closes an airport only to some aircraft (`TO NON SKED`, `EXC` or `PPR`, such as LAX, SAN and LAS closed to transient general aviation) is left out.
- **Fetching**: the status is fetched in the background every 5 minutes, and the pixels are redrawn only when something changed.
- **US airports only**: the FAA names airports by its own id (SAN, HNL). The Chart matches them to your airports through its station lookup, so Hawaii, Alaska and the territories match once it has run. An airport the FAA doesn't list (outside the US, say) is dim white, as with no delay.
- **Waiting**: before the first status arrives, every airport slowly breathes dim white ("Waiting for the FAA status"). A failed first fetch is tried again every minute.
- **The Map page's popup**: click an airport the FAA lists as closed, under a ground stop or delayed, and its **Summary** tab starts with a line such as "Closed by the FAA until 14 Nov 22:30Z", then the FAA's own text (a closure's NOTAM, or the reason for a ground stop or delay, such as "thunderstorms"). It shows with any visualizer.

## What the forecast visualizers share

Flight Category Forecast and Precipitation Forecast look ahead with each airport's **TAF** (terminal aerodrome forecast), from aviationweather.gov. They work the same way:

- **Four steps**: **Now** (from the METAR), then the TAF's forecast **+3h**, **+6h** and **+12h** from now. Every airport steps through them **together**, fading into the next step (the fade takes a second), and after +12h starts over at Now.
- **Step time**: each step shows for 6 seconds to start with (2 to 30), plus the second of fade. Set it with **Forecast step time** in the **Forecast** card of **Config > Visualizers** (`visualizer.forecast_step_seconds`).
- **TEMPO and PROB**: a TAF has groups for temporary changes (`TEMPO`) and possible ones (`PROB30`, `PROB40`). With **Forecast counts TEMPO and PROB** on (to start with), such a group in effect at a step counts when it's worse (Flight Category Forecast) or more significant (Precipitation Forecast) than the base forecast. Off follows the base forecast only (with its `FM` and `BECMG` changes).
- **No forecast**: only about 700 US stations issue a TAF. An airport without one shows its weather now, then **dim white** for the forecast steps. Dim white also marks a step past the end of a TAF. It isn't a category or "dry": it mustn't look like good weather. The legend calls it "No forecast".
- **Same all day**: an airport whose four steps look the same just stays steady.
- **Step indicator**: the pages and screens show which step the pixels are on. The Map page's legend, Home and the Cockpit list Now, +3h, +6h and +12h with the current one lit; the Copilot shows the same row of steps, as chips; the Micro (when it shows the visualizer) puts it in its title, `FC +3h` or `PF +3h`. They follow the pixels, not the page: the steps count from when the pixels were last rebuilt (a fetch, a setting or a different visualizer). The API has it as `visualizer.step` in `/api/live`.
- **Pick the time**: the steps in the legend are buttons. Click or tap **+3h**, **+6h** or **+12h** (on the Map page, Home or the Cockpit, or the Copilot's step chips) and every pixel holds that time. The held step turns yellow, with a note under the buttons saying "Holding +6h, back to auto in 12:34"; when the count ends, or when you click **Now**, the Chart steps through the four again. A visualizer without steps doesn't show the buttons.
- **A held step on the pixels**: every airport shows its look for that step, steadily. In Flight Category Forecast that is the step's category color; in Precipitation Forecast the step's own look, as [Precipitation](#precipitation) shows it (a light rain keeps breathing, a heavy one blinking). An airport with no TAF, or one whose TAF doesn't reach that far, shows the dim white; one whose four steps are the same stays as it is. Lightning still flashes over it when it's on for the forecasts, and the legend keeps every entry of the whole forecast. The Micro's title says the held step (`FC +6h`). The hold lasts 15 minutes to start with; set it with **Hold a picked step** in the **Forecast** card of **Config > Visualizers** (`visualizer.forecast_pin_minutes`, 1 to 120 minutes). New METARs and settings changes keep it, and auto-rotate waits while a step is held (it rotates again once the hold ends); picking another visualizer yourself lets go of it, and **Now** (held or not) or the end of the hold starts the steps over at Now. The API is `POST /api/forecast-step` ([Home Assistant and API](Home-Assistant-and-API#controlling-the-chart-no-login)).
- **Lightning**: off on these two to start with; see [Lightning on the forecasts](#what-every-weather-visualizer-shares).
- **Fetching**: the TAFs are fetched in the background, at most every 30 minutes (they're issued about every 6 hours), so the Chart never waits for them. Until they arrive, the forecast steps are dim white.

## Flight Category Forecast

Each airport's flight category **now** (from the METAR), then as its TAF forecasts it **3, 6 and 12 hours** ahead, in the colors of [Flight Category](#flight-category):

![The Map page on Flight Category Forecast with +6h held: the legend's +6h button is yellow, a note counts down to auto and the Micro's copy says FC +6h](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/map_forecast_step.jpg)

![Home with Flight Category Forecast: the legend with its step bar holding +6h](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/page_home_forecast.png)

| Color | Meaning |
|---|---|
| 🟢 Green | **VFR** |
| 🔵 Blue | **MVFR** |
| 🔴 Red | **IFR** |
| 🟣 Purple | **LIFR** |
| Dim white | **No forecast**: the station issues no TAF, or its TAF doesn't reach that far |

- The thresholds are Flight Category's: the worse of the ceiling and the visibility decides it, at each step.
- **TEMPO and PROB**: when counted, a group in effect at a step counts if its category is worse; the worst category in effect shows.
- Each step is a **steady** color (fading into the next); an estimated category now doesn't breathe here.
- **Missing**: nothing to tell the category now from (no category, visibility or sky condition in the METAR): slow red blink.

## Precipitation Forecast

Each airport's weather **now** (from the METAR), then as its TAF forecasts it **3, 6 and 12 hours** ahead. Each step looks as it does in [Precipitation](#precipitation): the **color is what it is**, the **effect is how heavy** (light breathes, heavy blinks fast, in the vicinity is dim, two kinds alternate), and an effect keeps going through its step.

![The Map page on Precipitation Forecast with +6h held: the legend's step bar (Now, +3h, +6h, +12h) with +6h lit yellow](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/map_precipitation_forecast.jpg)

| Color | Meaning |
|---|---|
| Precipitation's colors | Rain, drizzle, snow, ice, thunderstorm, squalls, fog... as in [Precipitation](#precipitation) |
| Off | **Dry**: no weather now, or none forecast |
| Dim white | **No forecast**: the station issues no TAF, or its TAF doesn't reach that far |

- **TEMPO and PROB**: when counted, the **most significant** weather of a group in effect and the forecast it changes shows. Thunderstorms come first, then hazards (squalls, ash...), ice, snow, rain and the rest, as Precipitation ranks them; of two of one kind, the heavier.
- **Missing**: weather codes now that the map doesn't know: slow red blink.

## Rainbow

A rainbow cycling across the **whole strip**, one cycle every 5 seconds. It ignores the airports, so it's a way to see every pixel on the strip work. The exception is a [hidden pixel](Config-Reference#airports) (a pixel that is wired but not an airport): it stays dark, and the rainbow carries on around it. It's exclusive (Locate is paused while it runs), and the Map page's virtual airports show it too.

## Chase

**One blue pixel at a time** moves along the strip, a tenth of a second per pixel, then starts over, whatever the length of your strip. The way to check your wiring: if they light in the order you expect, the airports are in the right order (see [Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports)), and if one is dark, check its connection. A [hidden pixel](Config-Reference#airports) is dark on purpose: the blue pixel takes one step in the dark there, so a pause at a hidden pixel is right. It's exclusive, and virtual airports stay dark.

---

## See also

- [Features](Features): everything MetarMap2 does
- [Config reference](Config-Reference): every setting named on this page
- [Cockpit and Copilot](Cockpit-and-Copilot): choosing visualizers from a tablet or the touchscreen
- [Product names](Product-Names): Chart, Micro, Web, Cockpit and Copilot
- [README, Settings](https://github.com/dman776/metarmap2#settings)
- [README, Web API, Home Assistant and MetarMap2 Copilot](https://github.com/dman776/metarmap2#web-api-home-assistant-and-metarmap2-copilot)
- [API.md](https://github.com/dman776/metarmap2/blob/master/API.md): switching visualizers from scripts
