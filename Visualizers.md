# Visualizers

A **visualizer** is a way of showing the weather on the LEDs. MetarMap2 has 15. One is on at a time: the LEDs show it, the Map page mirrors it, and the legend on every page explains its colors. Switch between them whenever you like, or let the map rotate through them.

This page lists them all, with every color and threshold. For where the settings are, see [Features](Features).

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
| 13 | [Rainbow](#rainbow) | A rainbow across the whole strip | `rainbow` |
| 14 | [Chase](#chase) | One LED at a time along the strip | `chase` |

The number and the id are what the [API](https://github.com/dman776/metarmap2/blob/master/API.md) and Home Assistant use. The id never changes; the number moves if a visualizer is added before it.

## Choosing one

- **On the map's pages:** the Home page's visualizer picker, or the **Visualizer** tab of the `/remote` page.
- **On the touchscreen remote:** a chip for each visualizer on its Visualizer tab.
- **From a script:** `http://metarmap.local/visualizer/wind`, with the id or the number. `next` and `previous` step through them.
- **At startup:** the one set in **Config > Visualizers** (Flight Category to start with).

### Auto-rotate

Auto-rotate moves to the next visualizer on a timer. Set it in **Config > Visualizers**:

- **On or off**: off to start with.
- **Delay**: 10 to 600 seconds on each (60 to start with). One you pick by hand gets the whole delay before the rotation moves on.
- **Skip**: tick the visualizers you don't want in the rotation.
- **Skip visualizers with nothing to show** (off to start with): leaves out a visualizer while every airport would be dark with it, such as Precipitation on a dry day or Advisories with none in effect. A red "METAR not available" blink counts as something to show. If every other visualizer is dark, the current one stays. The previous and next buttons still reach all of them.

Rainbow and Chase are never part of the rotation.

### The legend

Every page that shows a visualizer has its legend: each color and what it means. **Only show legend items in use** (off to start with, in **Config > Visualizers**) trims it to what the LEDs are showing right now, such as just VFR and MVFR.

## What every weather visualizer shares

The first 13 give each airport's LED its own look from its METAR. They share these behaviors:

- **Missing data**: an airport whose report lacks what the visualizer shows (no wind in the Wind visualizer, say) blinks **red**, slowly (a 2-second cycle). Turn **Missing data blink** off and it stays dark instead.
- **No METAR**: an airport with no recent report has its LED off. It hasn't reported in the last 5 hours, or its code is wrong. The METARs page shows which airports have no data.
- **Lightning**: an airport whose report has lightning (`LTG`) or a thunderstorm (`TS`, `TSRA`, `VCTS`...) flashes twice, quickly, every 2 seconds over its normal color, in **yellow** or **white**. Turn it off or change the color in **Config > Visualizers**.
- **Brightness**: all colors below are at full brightness. The day, dawn-and-dusk and night levels, and quiet hours, apply on top.
- **Locate**: the Locate button pulses an airport's LED white over whatever it's showing.
- **Virtual airports** (airports with no LED) show on the Map page in the same colors.

**Rainbow** and **Chase** are different: they're "exclusive". Each takes the whole strip, so Locate is paused while one runs (the Remote pages say so).

---

## Flight Category

Each airport in its flight category's color. The category comes from the METAR; the worse of the ceiling and the visibility decides it.

| Color | Category | Ceiling | Visibility |
|---|---|---|---|
| 🟢 Green | **VFR** | above 3,000 ft | over 5 miles |
| 🔵 Blue | **MVFR** (marginal) | 1,000 to 3,000 ft | 3 to 5 miles |
| 🔴 Red | **IFR** | 500 to 999 ft | 1 to under 3 miles |
| 🟣 Purple | **LIFR** (low) | below 500 ft | under 1 mile |

- **Estimated**: a station that doesn't report a category, but does report visibility or clouds, gets one worked out from them. Its LED **breathes slowly** in that category's color, so you can tell it's an estimate. (Turn **Estimated flight category breathing** off for a steady color.) On the OLED it shows as `VFR*`.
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

A **SIGMET** takes over: the LED **blinks fast, bright and dim, in its hazard's color**.

| Color | SIGMET |
|---|---|
| 🔴 Red | Thunderstorms (convective) or a tropical cyclone |
| Cyan | Severe icing |
| 🟡 Yellow | Severe turbulence or mountain wave |
| 🟠 Orange | Volcanic ash, dust or a sand storm |

Missing: the G-AIRMETs haven't loaded yet, or the airport's position isn't known.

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
| Dim | **Nearby**: within 10 nautical miles of one (you can change the distance, 0 to 50 NM; 0 means inside only) |
| Breathing | A TFR **starting within 24 hours** |
| Dim white | No TFR within that distance |

Missing: the TFR list hasn't loaded yet, or the airport's position isn't known. The Map page draws the TFR areas.

## Rainbow

A rainbow cycling across the **whole strip**, one cycle every 5 seconds. It ignores the airports, so it's a way to see every LED work. It's exclusive (Locate is paused while it runs), and the Map page's virtual airports show it too.

## Chase

**One blue LED at a time** moves along the strip, a tenth of a second per LED, then starts over, whatever the length of your strip. The way to check your wiring: if they light in the order you expect, the airports are in the right order (see [Setting up your airports](https://github.com/dman776/metarmap2#setting-up-your-airports)), and if one is dark, check its connection. It's exclusive, and virtual airports stay dark.

---

## See also

- [Features](Features): everything MetarMap2 does
- [README, Settings](https://github.com/dman776/metarmap2#settings)
- [API.md](https://github.com/dman776/metarmap2/blob/master/API.md): switching visualizers from scripts
