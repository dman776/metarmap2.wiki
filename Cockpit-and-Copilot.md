# Cockpit and Copilot

Besides MetarMap2 Web, the Chart has two remote controls:

- **MetarMap2 Cockpit**: a page on the Chart's own web server, laid out for a tablet in kiosk mode. You don't install anything. Open it on an iPad (or any tablet) and leave it by the Chart.
- **MetarMap2 Copilot**: firmware for a small 2.8" ESP32-S3 touchscreen that sits beside the Chart. It's a separate, optional project: [metarmap2_remote](https://github.com/dman776/metarmap2_remote).

Both of them only control the Chart. The Chart still fetches the weather and drives the pixels; the Cockpit and the Copilot read its state and send it the same controls as the Web. For what Chart, Micro, Web, Cockpit and Copilot each mean, see [Product names](Product-Names).

---

## The Cockpit

### Opening it

Click **Cockpit** in the Web's top menu, between Map and Config. Or go straight to its address: `http://metarmap.local/cockpit`. Use your Chart's IP address instead if `metarmap.local` doesn't work on your network.

The Cockpit has no top menu of its own. It has a bar with the MetarMap2 plane and the name "Cockpit", three tabs (**Visualizer**, **Map** and **Info**), the Chart's address and, if the browser supports it, a **Fullscreen** button.

### Full screen on an iPad: add it to the Home Screen

To run the Cockpit full screen like an app, open it in Safari, tap **Share**, then **Add to Home Screen**. Its Home Screen icon is the MetarMap2 plane, with the name "Cockpit". Opened from there, it fills the screen with no Safari address bar, which suits a tablet that stays by the Chart. The same works on an iPhone, which has no fullscreen button in Safari.

If you added the Cockpit to your Home Screen before version 26.11.10, its icon stays a blank page thumbnail. Remove it and add it again to get the plane.

### Updates reach the page by themselves

Every MetarMap2 web page, the Cockpit included, checks the Chart's version when you come back to it (switch back to the app or Safari tab) and about every 5 minutes while it is open. If the Chart was updated, the page reloads itself, so a Home Screen app on an iPhone or iPad picks up a new version without being closed and reopened. That includes a branch install that keeps the same version number. A page never reloads while you are typing in a text field.

### Dimming in quiet hours

While the Chart's quiet hours are active (**Config > Physical display > Quiet hours**) the Cockpit dims itself to about 15% brightness with a black cover, so a tablet on the wall doesn't light the room. Touch it once to wake it: that first touch only wakes the page and presses nothing underneath. It dims again 30 seconds after your last touch while quiet hours last, and the cover goes at once when they end.

### Older iPads

The Cockpit is built to work in the Safari of older iPads too. Its spacing works on Safari before 14.1. Since 26.11.10, the Map tab's background (the sectional, satellite or radar) shows again on older Safari, and the Info tab's buttons are no longer covered by the airports.

### The Visualizer tab

![The Cockpit's Visualizer tab on an earlier version: the Flight Category visualizer, its description, a chip for each visualizer and the legend](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/cockpit_visualizer.png)

*This screenshot is from an earlier version. The tabs are now Visualizer, Map and Info, the legend says "What the pixels mean", the chips have icons, and the controls along the bottom (below) aren't shown.*

- **The running visualizer** in large type with its description, and **◀ / ▶** to step to the previous or next one. It follows the Chart, so it changes when auto-rotate, the Web or Home Assistant switches the visualizer.
- **A chip for every visualizer**, each with its icon. Tap one to switch the Chart to it. **Press and hold** one for about half a second to leave it out of auto-rotate: its icon dims, a small **skip** badge shows and a message says "skipped". Hold it again to put it back ("back in rotation"). It's the same list as **Config > Visualizers > Visualizers in auto-rotate**, kept on the Chart, so a change made on the Web, the Copilot or here shows everywhere. Rainbow and Chase can't be skipped, and neither can the last visualizer still in rotation. All the visualizers are on the [Visualizers](Visualizers) page.
- **The legend**, "What the pixels mean", for the running visualizer.
- **The step indicator** on the forecast visualizers: Flight Category Forecast and Precipitation Forecast step every airport through **Now**, **+3h**, **+6h** and **+12h**, and the legend lists those four steps with the current one lit. It follows the pixels on the Chart, not the page. The four are buttons: tap **+3h**, **+6h** or **+12h** to hold the Chart on that time (yellow, with a countdown back to automatic stepping), or **Now** to release it.
- **Along the bottom:**
  - **Auto-rotate**, a switch. While it's on, a small clock counts down to the next visualizer.
  - **Pixel brightness**, a slider. It holds until the next sunrise, sunset, dawn or dusk, which sets the brightness again.
  - **Micro**, a switch to turn the Micro (the OLED screen) off or on, if you have one. It comes back on when the Chart restarts.

### The Map tab

This is the Web's live Map page inside the Cockpit, with pixels that mirror the Chart over a sectional, satellite or radar background. The visualizer's name sits between **◀ / ▶** arrows, in the map itself (also in fullscreen): the arrows step to the previous or next visualizer, and tapping the name (it has a small caret) opens a grid of tiles, one per visualizer with its icon, the running one lit. Tap a tile to switch the Chart to it; Escape or a tap outside closes the grid. Ones left out of auto-rotate are dimmed with a "skipped" tag but can still be picked. Tap an airport for its popup. The **Live traffic** box shows aircraft in the part of the map you are looking at, and follows as you pan and zoom; its label says "zoom in…" when the view is wider than about 500 NM and "loading…" while the aircraft arrive. With spoken weather on, the popup's **Listen** tab plays the airport's AWOS, and its ATIS where it publishes one. Leaving the Map tab stops it.

![The Cockpit's Map tab: the map with the background switcher, Live traffic, the visualizer name between arrows and the Micro's copy](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/cockpit_map.jpg)

### The Info tab: locate an airport, hear its AWOS or ATIS

![The Cockpit's Info tab: a button for each airport with its flight category's dot, and the search box](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/cockpit_info.png)

*With spoken weather on, the Locate, AWOS and ATIS choices show above the airports.*

The Info tab has a button for each of your airports, with a dot in its flight category's color. Above them you pick what a press does:

- **Locate**: the airport's pixel pulses white on the Chart, so you can find it. While Rainbow or Chase runs (they use the whole strip), locating is paused and a badge says so.
- **AWOS**: the Chart reads the airport's METAR aloud, the way an AWOS does. A bar shows the raw METAR being read, so you can learn to read one, with **Stop**.
- **ATIS**: the airport's real ATIS, read aloud. Only about 75 large US airports publish a digital one, so only those are offered. While it plays, the ATIS appears line by line in the FAA's text, with the line being read lit and kept in view, so you can learn to read one. Tap a line to jump the audio to it.

**AWOS** shows only when spoken weather is on at the Chart, and **ATIS** only when Spoken ATIS is on too (both in **Config > System > Spoken weather**; see [Config reference](Config-Reference), and [Kokoro setup](Kokoro-Setup) for a speech server). With more than 12 airports there's a **Search airports** box.

For a kiosk, `/cockpit#locator`, `/cockpit#awos` and `/cockpit#atis` open the Info tab in that mode. Otherwise the Cockpit comes back on the tab and mode you used last on that tablet.

---

## The Copilot

### What it is

MetarMap2 Copilot is a small touchscreen that sits beside the Chart and works like a small Cockpit. You can pick the visualizer, see what the pixels mean, set the pixels' brightness, turn auto-rotate on or off, find an airport's pixel, and hear an airport's weather through a small speaker. Everything is a tap, with big buttons and as little scrolling as possible.

It talks to the Chart over your Wi-Fi, using only the Chart's API endpoints that need no login. It doesn't know the Web's username or password and can't change the Chart's saved settings, except auto-rotate and which visualizers auto-rotate skips. The Cockpit's Map tab, the visualizer's description and the Micro switch aren't on the Copilot.

### Hardware

The firmware runs on one board, the LCDwiki **ES3C28P** ([LCDwiki page](https://www.lcdwiki.com/2.8inch_ESP32-S3_Display)), which PlatformIO calls `es3c28p`:

- ESP32-S3 with 16 MB flash and 8 MB PSRAM. Its Wi-Fi is **2.4 GHz only**.
- A 2.8" 320×240 LCD with a capacitive touchscreen, used in landscape with the USB-C port on the right.
- An audio chip and amplifier for a small speaker (up to 2 W into 4 Ω, per the LCDwiki page) on its 2-pin 1.25 mm socket. The speaker is optional; without one the Copilot is simply silent.
- An RGB LED on the back, which the Copilot uses as a status light (below).

Power it from USB-C.

### Installing it

**On a new (blank) board**, all you need is Python 3 and a USB-C cable that carries data. Plug the board in, download [`install.py`](https://github.com/dman776/metarmap2_remote/blob/main/install.py) from the metarmap2_remote repository, and run:

```sh
python3 install.py              # the newest release
python3 install.py --latest     # the newest build of the main branch (may be unfinished)
```

It downloads the release's **factory image** (the whole flash in one file), checks it against the checksum GitHub gives for it, and writes it to the board. It uses your esptool if you have one, or sets one up just for that run and removes it afterwards. If it can't reach the board, it shows the boot-mode steps (hold **BOOT**, tap **RESET**, release **BOOT**) and tries again.

Other options: `--port PORT` if it doesn't find the board's serial port, `--file FILE` to flash a `factory.bin` you built yourself, and `--yes` to skip the "Go ahead?" question.

Releases from **v26.11.08** on have a factory image, and `install.py` skips older ones.

A factory image replaces everything on the board, saved settings included, so the Copilot starts in **Wi-Fi setup**. To update a Copilot that's already set up, don't use `install.py`. Update it over the air from its own update screen or its web page (see *Updates* below), which keeps its settings.

To change the code or build it yourself with PlatformIO, see the [metarmap2_remote README](https://github.com/dman776/metarmap2_remote#setup). A `factory.bin` you build yourself contains your Wi-Fi password and other secrets, so don't share it.

### Wi-Fi setup

A Copilot that isn't set up yet opens its own open Wi-Fi network, named **MetarMap2-Copilot-** followed by four characters from the board (for example `MetarMap2-Copilot-8160`). Its screen shows the network's name and a QR code that a phone's camera scans to join it.

1. Join that network from your phone.
2. The setup page opens by itself, like a hotel's Wi-Fi sign-in page (a "captive portal"). If it doesn't, go to **http://192.168.4.1/**.
3. Pick your Wi-Fi from the list (2.4 GHz networks only), or **Other network...** for a hidden one, and enter its password.
4. Enter the Chart's address (`metarmap.local` unless you gave the Pi another hostname) and port.
5. Tap **Save and connect**. The Copilot restarts on your Wi-Fi.

There's no login on this page, since you have to be at the Copilot to use it. If a Copilot that was set up can't join its Wi-Fi any more (a new router, a changed password), its startup screen shows a **Wi-Fi setup** button once it says "Can't join" or "Can't find". The same network and page come up. Wi-Fi setup closes when you tap **Cancel**, after 10 minutes with no phone joined, or when the saved Wi-Fi comes back.

### The Copilot's own web page

The Copilot has its own web page at **http://metarmap-copilot.local/**, or at its IP address (the startup screen shows it as "Settings: http://..."). Log in as **metar** with the password **map**, the same defaults as the Web, and change the password on the page. The page reminds you while it's still `map`.

![The Copilot's web page: the Screen card with a picture of the Copilot's screen, Firmware with the installed and available versions and the update channel, and Maps on the network](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/copilot_web_page.png)

- **Screen**: a picture of the Copilot's screen, refreshed when you ask or live (about once a second), with **Download PNG**.
- **Firmware**: the installed and available versions, the update channel and branch, **Check now** and **Install**.
- **Maps on the network**: the same list as the globe on the startup screen (see *Several maps* below). **Find maps** scans the network once (about 3 seconds, and only when you press it), then lists each Chart that announces itself with its name, its address (`host:port`) and its version, the one in use marked **In use**. Click another to switch the Copilot to it at once, with no Save and no restart. Only a map the scan found can be picked here; for any other Chart, type its address in **Settings**.
- **Settings**: the Wi-Fi network and password and the Chart's address and port. **Save and restart** restarts the Copilot with them. The status light's brightness is here too, and **Sounds** (on at first), which covers the airplane chime and the pops, not the touch click.
- **Remote control (for screenshots)**, off at first: see *Remote control* below.
- **Log**: the latest part of the Copilot's log, which you can follow live or download. It starts with why the last run ended (power-on, software restart, panic, task watchdog, brownout) and, after a crash, the crash's task and backtrace.

Live control of the Chart stays on the touchscreen, the Web and the Cockpit.

#### Remote control (for screenshots)

With **Remote control (for screenshots)** on, a script that has the page's login can show the Copilot's screens and take PNGs of them over HTTP (`GET /api/ui/state`, `POST /api/ui/show`, `/api/ui/card` and `/api/ui/visualizer`; the repository's `tools/shoot.py` does it for you). It really acts: switching a visualizer, locating an airport and playing AWOS or ATIS work on the Chart and the speaker. It is off until you turn it on, and the checkbox refuses to turn on while the web password is still the default `map`, so change the password first.

Whatever the setting, every POST to the Copilot's web server needs the header `X-Copilot: 1` (its own page sends it), and the address in the request must be the Copilot's IP or `metarmap-copilot.local`. A name your router gives it, such as `metarmap-copilot.lan`, is refused, so use the IP. The details are in the [metarmap2_remote README](https://github.com/dman776/metarmap2_remote#screenshots-over-http).

### Several maps

With more than one Chart on the network, the Copilot can switch between them. Tap the logo, then the **globe** at the top left of the startup screen. **Maps on the network** scans for about 3 seconds, then lists each Chart that announces itself: its name, its address and its version. The one in use is lit and says **In use**. Tap another to switch to it at once, with no restart. The Copilot saves the choice as the Chart's address (the web page's **Settings** show it), and keeps it through restarts and firmware updates. A Copilot with no Chart address set looks for one itself the first time it's on Wi-Fi: it uses a single Chart it finds, and opens this list if it finds several.

A Chart appears in the list only when it has network discovery installed. If one is missing, update it, then tap **Install network discovery** on its Home page. Any other Chart still works if you type its address in **Settings** on the Copilot's web page.

### The status light

The board's RGB LED on the back glows on the wall behind the Copilot, so you can tell its state from across the room:

| Color | Meaning |
|---|---|
| **Blue**, blinking | Joining the Wi-Fi |
| **Blue**, steady | Can't join the Wi-Fi (the screen says "Can't join" at the same moment) |
| **Green**, fading out after 10 s | Reached the Chart. After that the light stays dark while all is well |
| **Red** | The Chart stopped answering (Wi-Fi still up). The screen goes back to the startup screen |
| **Purple**, breathing slowly | In Wi-Fi setup |
| **Yellow**, blinking | Installing a firmware update |

Set its brightness with the slider in **Settings** on the Copilot's web page. It starts at **5%**, and 0 turns it off.

### The screens

A rail down the left has three buttons: **Chart**, **Airports** and the **logo**. They open the Chart panel and the Airports panel; the logo opens the startup screen. Screenshots of each screen are at the top of the [metarmap2_remote README](https://github.com/dman776/metarmap2_remote#readme).

**Chart** (the visualizer)

- The running visualizer, large, with its icon, and **◀ / ▶** on either side to step through them. It follows the Chart when something else changes the visualizer. A name too long for the header shows its short name (for example "FC Forecast").
- Tap the visualizer for the **picker**: every visualizer at once, a tile each with its icon and short name, the running one lit. Tap one to switch the Chart to it. Rainbow and Chase have a purple border because they take over the whole strip.
  With a Chart newer than 26.11.12 and a Copilot firmware newer than v26.11.12, the icons come from the Chart (`/api/icon/<name>`): the Copilot fetches the ones it lacks, one at a time in the background, and saves them, so a visualizer newer than the firmware (such as FAA Delays) gets its icon, and a changed icon follows the Chart within a minute. The icons built into the firmware are the fallback, with an older Chart or before the Chart has answered. Erasing the Copilot's flash clears the saved icons; a firmware update doesn't.
- **Press and hold** a tile (about 600 ms) to leave that visualizer out of auto-rotate, and hold it again to put it back, as on the Cockpit. A skipped visualizer's icon is dimmed, with a small **SKIP** badge. A tap still switches the Chart to it; the hold doesn't. A hold that works shows only the mark and a pop (high to skip, low to put back, with **Sounds** on); a message shows for a moment only when something's wrong. Rainbow and Chase are always left out, and the last visualizer still in rotation can't be skipped. The skip list is the Chart's (the same as **Config > Visualizers > Visualizers in auto-rotate**), so a change made there or on the Cockpit shows here within a couple of seconds. This needs a Chart newer than 26.11.10 and a Copilot firmware newer than v26.11.10; with an older Chart a hold says "Update the Chart to skip visualizers".
- **Step chips** on the forecast visualizers: Flight Category Forecast (its icon is a clock) and Precipitation Forecast (an umbrella) step every airport through Now, +3h, +6h and +12h, and a row of four chips under the name shows which step the Chart is on. These need a Chart newer than 26.11.08.
  The chips are also the forecast time picker: tap **+3h**, **+6h** or **+12h** to hold the Chart at that time. The held chip turns yellow with dark text, and the caption over the visualizer's name counts down to when the Chart steps by itself again ("BACK TO AUTO IN 12:34"). Tap **Now** to let it step again from Now, or the held chip again to start its time over. If the Chart refuses a tap (the visualizer changed meanwhile) or doesn't answer, a message says "Couldn't pick +6h" and the chips show the Chart's step again. Holding a step needs a Chart newer than 26.11.26 and a Copilot firmware newer than v26.11.16; with an older Chart a tap says "Update the Chart to pick a time".
- **The legend**, showing only what the Chart is showing right now. If every airport is VFR, it lists just VFR. A long legend glides slowly up and down by itself, or you can scroll it with a finger.
- Along the bottom: **Auto** (auto-rotate, lit while on, counting down to the next visualizer) and **Pixels**, the pixels' brightness. **Pixels** opens a sheet with a slider, **-** and **+** (5% a press), and 10%, 25%, 50% and 100%.

**Airports**

- A tile for every airport in its flight category's color, alphabetical, twelve to a page. Swipe left or right, or tap the strip below, to change pages.
- Tap an airport and its pixel pulses white on the Chart, and its **card** opens with its code, flight category, name and METAR, and three big buttons:
  - **Locate**: pulse the pixel again. For 2 seconds after a locate, the card says "Pixel pulsing on the Chart".
  - **AWOS**: read the METAR aloud through the speaker.
  - **ATIS**: read the airport's real ATIS aloud, where it publishes one. As it plays, the card shows the ATIS line by line in the FAA's text, with the line being said lit (**read-along**). Tap the text to stop.
- While audio plays, its button turns into **Stop**, and a volume slider appears on the card. Closing the card stops the audio. The splash has the same volume (see **The logo**).
- One press counts once: the card's **Locate**, **AWOS** and **ATIS** buttons ignore a second press within 0.7 s, so a finger the touchscreen loses for a moment can't stop and start the audio again. A press on **AWOS** or **ATIS** while it is still "Getting..." or playing stops it.
- A slow or silent Chart ends as "no answer" on the card (after 2 minutes, or at once if the Chart closes the connection) instead of restarting the Copilot. **Stop**, closing the card, or another AWOS or ATIS ends the wait at once.
- A tile also flashes when the Chart pulses that airport from anywhere else. While Rainbow or Chase runs, the tiles are dimmed and the card says locating is paused.
- AWOS and ATIS work only while the Chart can speak: spoken weather on (and Spoken ATIS, for the ATIS) in the Chart's **Config > System > Spoken weather**, with a speech server set. Otherwise they're dimmed. If the Chart can't read something, the Copilot shows why, in the Chart's words.

**The logo**

- Its dot shows the connection to the Chart: green, or red while the Chart doesn't answer (and the screen dims). A yellow star on it means a firmware update is available.
- Tap it for the startup screen, with the versions and the Chart's address, and a **Firmware** button (**Update v...** when there's an update).
- On that screen (not the one at startup), a speaker button at the top right opens a **volume slider**: the speaker's volume, the same as the airport card's. Its symbol shows the level, crossed out at 0%, which is mute. Letting go plays a short pop at the new level. A tap beside the slider, or 4 seconds without a touch, closes it.

The Copilot clicks quietly from its speaker once per touch. It also plays an airplane chime when it first reaches the Chart (not again within a minute, so a flaky Wi-Fi doesn't keep ringing), and a short pop when you hold a visualizer to skip it (high) or put it back (low), or let go of the volume slider. The **Sounds** checkbox on the Copilot's web page turns the chime and the pops off; the touch click stays.

### Dimming and silence in quiet hours

While the Chart's quiet hours are active (**Config > Physical display > Quiet hours**) the Copilot dims its screen to about 10% brightness, and its touch click, connect chime and the pops go silent (the spoken weather and the radio still play if you start them). Touch it once to wake it: that first touch only wakes the screen and presses nothing, and makes no sound. While it is awake the sounds work as usual, and 30 seconds after your last touch it dims and goes silent again for as long as quiet hours last. When quiet hours end it returns to full brightness at once. The **Sounds** setting still applies on top: with it off, the sounds stay off.

If the Chart restarts or can't be reached, the Copilot keeps what it last knew, so a dimmed screen stays dimmed. It also remembers the Chart's quiet hours when it restarts itself, so a restart in the middle of the night comes up dimmed and without the chime instead of at full brightness; the Chart's first answer then settles it. Wi-Fi setup and a Copilot with no Chart chosen yet always use full brightness. This needs a Chart that sends `quiet` in `/api/live` (newer than 26.11.18); with an older one the Copilot never dims or mutes.

### Updates

The Copilot checks the metarmap2_remote repository's GitHub releases for new firmware when it starts and every 6 hours. When there's an update, a yellow star appears on the logo.

To install it, tap the logo, then **Update v...** (or **Firmware**), then **UPDATE**. Or use **Install** on the Copilot's web page. The Copilot downloads the firmware, checks it against GitHub's checksum, installs it and restarts, keeping its settings. The status light blinks yellow while it installs. The new firmware goes into a spare slot while the running one carries on, so a failed or interrupted download leaves the Copilot as it was.

There are four update channels, the first three the same as the Chart's:

- **Releases**: the newest release, if it's newer than the installed one.
- **Latest commit**: the newest build of the main branch.
- **Branch**: the newest build of a branch you pick.
- **Pick release**: choose any published release, older ones too, and install it. It lists the 15 newest releases that have the firmware file, newest first, on the update screen and on the Copilot's web page. The screen says whether the one you picked is older, newer or the same as the installed one. Your settings are kept. While the channel is Pick release no update star shows, so the Copilot doesn't tell you about new releases. To get back, choose **Releases**, **Latest commit** or **Branch** on the update screen of the old firmware (on the logo's splash screen, **Firmware** or **Update v...**). The oldest releases on offer, v26.11.05 to v26.11.07, have no Wi-Fi setup and no web page, and ATIS first shipped in v26.11.08.

Some Copilot features need a recent Chart, such as the step chips (newer than 26.11.08) and spoken weather (newer than 26.11.07). Keep the Chart updated as well. See [Features](Features).

### The 3D-printed bezel

The metarmap2_remote repository has a bezel you can print to mount the screen in your Chart: [`bezel/Metarmap Remote es3c28p_bezel_and_frame.3mf`](https://github.com/dman776/metarmap2_remote/blob/main/bezel/Metarmap%20Remote%20es3c28p_bezel_and_frame.3mf), a bezel and frame for the ES3C28P. It's a Bambu Studio / OrcaSlicer project in two parts, a black bezel and a yellow logo, so it prints in two colors (or in one if you leave the logo out). It was sliced for a Flashforge AD5X, so pick your own printer and filament in the slicer and slice it again.
