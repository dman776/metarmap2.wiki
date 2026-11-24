# Architecture

How the Chart's code fits together, for anyone working on it. Two diagrams: what runs inside the Chart, then where its data comes from and who talks to it. The code is in [src/metarmap](https://github.com/dman776/metarmap2/tree/master/src/metarmap).

## Inside the Chart

`main()` in `app.py` builds one `App` that holds every part, then `run()` loops. The web server, the scheduled jobs and the renderer all reach each other through it.

```mermaid
flowchart TD
    entry["controller.py / __main__.py"] --> main["app.py: main() > build() > schedule_jobs() > run()"]
    main --> app{{"App"}}

    subgraph config["Config"]
        cfg["config.py + settings.py<br/>config.json, airports.json"]
    end

    subgraph data["Weather data"]
        metars["metar.py: Reports<br/>METARs, station lookup, mocks<br/>(rawparse.py reads a typed METAR)"]
        feeds["advisories.py, tfr.py, forecast.py, delays.py<br/>G-AIRMET/SIGMET, TFRs, TAFs, FAA status"]
        sun["sun.py: SunTimes"]
        speech["speech.py, atis.py, spoken.py<br/>spoken METAR and ATIS"]
        traffic["traffic.py<br/>aircraft, only while a page asks"]
    end

    subgraph out["Outputs"]
        renderer["renderer.py: Renderer<br/>render() every loop"]
        viz["visualizers/<br/>18 looks, auto-rotate"]
        strip["leds/: NeoPixel strip<br/>(in memory off the Pi)"]
        display["display.py + oled/<br/>Micro: airport pages or visualizer"]
    end

    subgraph web["Web (Bottle)"]
        pages["pages.py, views.py<br/>Home, METARs, Map, Remote (the Cockpit), Config"]
        api["api.py<br/>/api/status, /api/live, /api/speak ..."]
        control["control.py<br/>visualizer, brightness, fetch, update"]
        planner["planner.py + planner/<br/>Chart Planner"]
    end

    subgraph upkeep["Upkeep"]
        releases["releases.py: ReleaseCheck"]
        update["update.py<br/>install a release, restart"]
        discovery["discovery.py<br/>zeroconf announcement"]
    end

    app --> cfg
    app --> data
    app --> out
    app --> web
    app --> upkeep

    cfg -. "airport codes, settings change" .-> metars
    metars --> renderer
    feeds --> renderer
    sun --> renderer
    renderer --> viz
    renderer --> strip
    renderer -. "visualizer changed" .-> display
    metars --> display
    control --> cfg
    control --> renderer
    control --> metars
    releases --> update
    control --> update
```

### The loop and its jobs

`run()` starts the web server, then loops: `renderer.render()` and `scheduler.run_pending()`. The jobs are set in `schedule_jobs()`:

| Job | Every | What it does |
|---|---|---|
| fetch | 10 minutes | METARs, then advisories, TFRs and forecasts, in a background thread (one at a time) |
| retry | 60 seconds | tries again after a failed fetch or lookup, and stops once everything has loaded |
| FAA delays | 5 minutes | ground stops and delays change faster than METARs |
| sun times | daily at 00:00 | new sunrise and sunset for dimming |
| brightness, quiet hours | at the sun times and quiet hours | dims or blanks the LEDs |
| rotate visualizer | auto-rotate delay | next visualizer, restarted whenever one is picked by hand |
| watchdog | 15 seconds | checks the OLED loop |
| release check | 6 hours | what's newest on GitHub, for "Update available" |
| discovery | 5 minutes | re-announces the Chart if its address changed |

`shutdown()` clears the scheduler, then stops the display, the renderer and the web server.

## Where the data comes from, and who talks to the Chart

```mermaid
flowchart LR
    subgraph feeds["Outside feeds (fetched by the Chart)"]
        awc["aviationweather.gov<br/>METARs, stations, TAFs,<br/>G-AIRMETs, SIGMETs"]
        faa["FAA<br/>nasstatus (delays), tfr.faa.gov (TFRs)"]
        atisinfo["atis.info<br/>digital ATIS"]
        adsb["adsb.fi<br/>aircraft traffic"]
        gh["GitHub<br/>releases, update downloads"]
    end

    subgraph chart["The Chart (Raspberry Pi)"]
        core["metarmap2<br/>fetch, render, serve"]
        leds["LED strip"]
        oled["Micro (OLED)"]
        http["Web, Cockpit, API"]
        zc["zeroconf announcement<br/>_metarmap2._tcp"]
    end

    subgraph others["Your own services"]
        tts["Speech server<br/>Piper or Kokoro"]
    end

    subgraph clients["Clients"]
        browser["Browser / phone / tablet"]
        copilot["Copilot<br/>ESP32 touchscreen"]
        ha["Home Assistant<br/>metarmap2_ha"]
        scripts["Your scripts"]
    end

    awc --> core
    faa --> core
    atisinfo --> core
    adsb --> core
    gh --> core
    core --> leds
    core --> oled
    core --> http
    core --> zc
    core <--> tts

    http <--> browser
    http <--> copilot
    http <--> ha
    http <--> scripts
    zc -. "found without an address" .-> copilot
```

- The map never waits for a feed: advisories, TFRs, forecasts, delays and the station lookup load in the background, and the LEDs show them when they arrive.
- Traffic is fetched only while a page (the Map) is asking for it.
- Speech and ATIS are optional. The Chart sends the text to your speech server and passes the audio on to the page.
- The Copilot and Home Assistant read `/api/status` and `/api/live` and use the same control routes as the web pages. The Copilot can also find a Chart by its zeroconf announcement. The routes are in [API.md](https://github.com/dman776/metarmap2/blob/master/API.md).
- Updating: the Update button (or `install.sh`) installs the newest release over the code, keeps `config.json` and `airports.json`, and restarts the service.

See also: [Product names](Product-Names), [Cockpit and Copilot](Cockpit-and-Copilot), [Home Assistant and API](Home-Assistant-and-API).
