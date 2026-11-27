# Chart Planner

Building a new Chart? The Chart Planner lays the airports out on your board so the strings of pixels need the fewest cuts, shows the plan on a real map, tells you what to buy, and can put the plan on the Chart for you.

Pixels come on strings with a fixed wire between them (80 mm is typical, 50 pixels a string). Where two neighbouring airports are further apart than the wire reaches, you would have to cut the string and splice in an extension. The planner picks the order of the airports, nudges crowded pixels apart, and can bridge a gap with a [hidden pixel](#hidden-pixels), so you cut as little as possible.

![Plan a new chart: step 2, Which airports, with Recommended chosen, a number of strings, Even coverage, Start fresh, the Must keep ticks and the More airports to keep box, then step 3, Board size](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_planner.png)

## Open it

In Web, go to **Config > Airports** and press **Plan a new chart** (the page is `/config/planner`). Like the rest of Config it asks for the Web login. Planning alone never changes the Chart: you only change it when you press **Apply** at the end.

You can run it on any computer, with no strip: [try MetarMap2 on your computer](https://github.com/dman776/metarmap2#try-it-on-your-computer), plan, and copy the result into the Chart you build.

## The form

Five steps, top to bottom. Every box has a default, so a first plan is two choices: the chart and the airports.

| Step | What you choose |
|---|---|
| **1. Which chart** | The chart printed on your board: one of the 55 FAA sectionals, or the **US Wall Planning** chart (the whole US). It starts on the Web map's chart, or the sectional that covers most of your airports. |
| **2. Which airports** | **My current airports**, **Paste a list of codes**, or **Recommended** (picked from the METAR stations on the chart: the most important first, or spread evenly with **Even coverage**). For Recommended you choose **How many**: **A number of strings** (it starts at the strings your kept airports already fill, so raise it to add airports), **A number of airports**, or **As many as fit**. **Start fresh** leaves your own airports unticked. Every airport you have is ticked under **Must keep** (in alphabetical order): a ticked airport is never dropped. With Recommended, type more codes, such as `KBOS KJFK`, in **More airports to keep** under the ticks to keep airports that are not listed there (the box shows only for Recommended); a malformed code is refused with an error, and one with no known position or outside the chart is left out and listed in the result. |
| **3. Board size** | **Width** and **Height** in inches. The chart's margins are taken off for you. Only Houston's and the wall chart's shapes are measured, so check the height for any other sectional. |
| **4. Pixels and wire** | **Pitch** (the wire between two pixels, 80 mm), **Minimum spacing** (the closest two pixels can sit, 18 mm), **Maximum move** (how far a pixel may sit from its airport's true place, 18 mm), **String length** (50) and **Tolerance** (how much longer than the pitch a gap may be and still fit, 5%). |
| **5. Options and power** | **Suggest a nearby board size**, **Allow skipped pixels** (see [Hidden pixels](#hidden-pixels)), **Start near this corner** (where the first pixel, the power and the Pi go), and for the power advice the **Brightness** and the **current per pixel** at 5 V and at 12 V. |

Planning runs in the background and can be cancelled; reload the page and it picks up where it was. A recommended plan first downloads the airports from aviationweather.gov: that takes minutes for a whole-US chart, the page shows its progress ("Downloading stations: tile 87 of 270"), and the airports are kept for a day so the next plan skips it. The download is also kept in pieces (the stations of each 2.5 degree tile for a day, each airport's details for 30 days), so after you move or resize the chart only the new tiles and airports are downloaded, and the bar may start partway through ("tile 40 of 90") with the saved tiles already done. The details count covers only the airports not saved yet. With no internet, a plan can still use the whole-answer copy from the last day, but never an expired tile. A plan made partly from saved tiles is dated by the oldest saved tile it used, so it is not kept longer than those tiles; saved airport details do not change that date. A plan answered entirely from the saved copies is not a download, and its notes say the airports came from the copy saved some minutes ago.

## Reading the plan

![The plan's build map: each pixel numbered, the wire green where it fits and red where an extension is needed, a dashed join cable and the start; Background is None](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_planner_map.png)

The map is the same kind of map as the Web's Map page (Leaflet): **drag** to move, **scroll, pinch or double-click** to zoom. Every pixel is a numbered circle; tap one for its airport, its string and position, how far it moved and its true position.

| You see | It means |
|---|---|
| Green wire | The wire reaches |
| Amber wire | It reaches with a lot of wire to tuck away |
| Red wire, with "+20 mm / 0.8 in" | A gap too long for the wire: cut it and splice in an extension of that length |
| Dashed blue line, "join cable 237 mm / 9.3 in" | The join between two strings. It costs no cut: use a cable of that length |
| **START** | The first pixel, nearest the corner you chose |
| Dashed purple line | From a pixel that was moved to its airport's true place |
| Hollow dashed pin, "hidden" | A [hidden pixel](#hidden-pixels) |
| Dashed outline | The usable area of the chart, inside its margins |

Airport codes show beside the pixels from zoom 8 up, or always on a plan of fewer than 40 pixels. With 60 pixels or fewer you can Tab to the pixels and open one with the keyboard.

Above the map, **Background** picks what is under the plan: **None** (it starts on this), **Sectional** (the FAA's VFR Sectional, so you can see the plan on the real chart), **Satellite** (Esri) or **Street** (OpenStreetMap), with an **Opacity** slider. The browser remembers your choice, and the map credits its source. Only the tiles you are looking at load. The FAA's tiles are scaled down below their own range but not below zoom 5, so on the whole-US chart the page says "Zoom in to see the sectional" until you do. **Map | Board | Back** switches to the board's own drawing in millimetres, with its own Fit, - and + buttons. **Back** is the same board seen from behind, flipped left to right: use it once the holes are drilled in the front and you place the pixels from the back. Numbers, strings and cuts are unchanged; only the left and right are swapped.

![The same kind of plan on the Sectional background: drag, scroll or pinch to zoom](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_planner_sectional.jpg)

The map comes from Leaflet, loaded from unpkg.com like the Map page. On a Chart with no internet the page shows the Board view with a note, and everything below still works.

Under the map are cards:

- **Shopping list**: pixels, strings (and the spare pixels at the end of the last one), extensions with the wire and splices they need, join cables, slack gaps, hidden pixels and moved pixels.
- **Cut list**: each cut, in string order, with the extension to splice in. "Nothing to cut" when every wire reaches.
- **Joins between strings**: each join cable and its length.
- **Power**: see below.
- **Problems**: airports too close together to space out (with what to do: drop one, or use a bigger board), and how many hidden pixels would remove the extensions that are left.
- **Board sizes to try**: widths from 90% to 115% of yours, keeping its shape, with the extensions each leaves. Set the width and height and plan again to try one.
- **config.json airports**: the airports in the new pixel order, to copy into another Chart's `config.json`.

### Power

The Power card recommends a voltage from the pixel count: **5 V** up to 100 pixels (one supply is enough), **12 V** above that (the same power at under half the current, so the strings dim less), and for a long chain of more than 300 pixels, 12 V with power fed at every string join. It gives the current at your brightness, a supply with 25% to spare, and where to feed power. 24 V is not recommended: few 50-pixel strings are sold at 24 V. These are rules of thumb: the current per pixel is a box you can change, so check the strings you buy. The Pi's 3.3 V data pin usually needs a level shifter for 5 V and 12 V strings alike.

## Download PDF

The **Build map** card's **Download PDF** button (on once there is a plan, a loaded saved plan too) opens your browser's print dialog on a printable plan: choose **Save as PDF** there (on an iPhone or iPad, tap Share, then Save to Files). The file is suggested as "MetarMap plan - Houston - 2026-11-26". It holds the settings and counts, the board map on one page, then the same map as the Back view (flipped, with X measured from the top-right corner) (wires differ by line style as well as colour, so it reads in grayscale), a table of every pixel in wired order for marking the board (a tick box, airport code and name, string, pixel in string, Status, where a cut or join falls, and X and Y from the board's top-left corner; hidden pixels are marked skipped), and the shopping, cut, join and power lists with the problems. Status is On target or Moved with the distance and direction; a moved pixel's row is shaded with a thick left rule and its Status is bold. No internet is needed for it.

![One printed page of the plan: the table of pixels in wired order, with a tick box, code, name, string, status, wire marker and X and Y, moved rows shaded](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/planner_pdf_page.png)

## Hidden pixels

A **hidden pixel** is a pixel that is wired into the string, keeps its number, and shows nothing: it is not an airport. It bridges a gap: put one in a long gap and the wire reaches from airport to pixel to airport, so no cut or extension is needed.

With **Allow skipped pixels** on, a plan uses a spare pixel of the last string for each hidden pixel (the strings stay full, and a hidden pixel is never the first or last pixel of a string). It draws them as hollow dashed pins, counts them in the shopping list, and when you apply the plan they become rows on **Config > Airports** with the **Hidden pixel** switch on ([Config Reference](Config-Reference#airports)). With it off, the Problems card tells you how many hidden pixels would remove the extensions left.

Hidden pixels stay dark in Rainbow and Chase, and Locate ignores them ([Visualizers](Visualizers#rainbow)).

## Apply and Undo

When a plan has finished, **Apply to this Chart...** (above the lists) puts it on the Chart that serves the page. It first shows what would change: how many airports move, which are added, which of your airports the plan dropped (they become virtual airports), the pixel count before and after, a warning that **the strip must be wired in the plan's order** (with the pixel numbers), and the name of the backup it will make. You must tick **My strip is wired in this order** before **Apply** works.

![Apply this plan to this Chart: the Save this plan card above it, then the confirmation with what changes, the wiring warning, the backup name and the tick box before Apply](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_planner_apply.png)

Apply makes the airport list exactly the plan:

- the plan's airports, in the plan's order. An airport the Chart already had keeps its name, Micro switch and mock METAR;
- blank pixels for the spare ones at the end of the last string;
- the airports the plan dropped as **virtual airports**: Apply never deletes an airport;
- hidden pixels as Hidden pixel rows;
- the **Number of pixels** becomes the number of strings times the string length. When the strip has to restart to run the new count, a **Restart now** button appears.

Before it writes, Apply copies `config.json` to `config.json.before-plan-<time>` (UTC; the newest five are kept). It then changes only the airports, the pixel count and the virtual airports, so your other settings stay. If the write fails, the backup is taken away again and nothing changes. A plan the Chart already has says "Nothing to apply".

**Undo last apply** (it asks first) puts those three things back from the newest backup. It sits in its own card at the top of the page, so it is still there after a reload or a restart. Other settings stay, but airport edits you made since the apply (including virtual airports you added) are lost.

Apply changes the Chart that serves the page. To carry a plan to another Chart, copy the **config.json airports** snippet.

## Saved plans

The **Saved plans** card at the top of `/config/planner` keeps plans on the Chart, so you can come back to one later without planning it again.

![Saved plans: the card above the form with three saved plans, each with its chart, airports, strings, board size and date, and Load, Rename and Delete](https://raw.githubusercontent.com/dman776/metarmap2/master/docs/images/config_planner_saved.png)

- **Save**: when a plan has finished, the **Save this plan** card (above Apply) keeps it under a name you type. The name starts as the chart and today's date, such as `Houston 2026-11-25`. The plan is saved with its settings **and** its finished result.
- **List**: the Saved plans card lists them, newest first, with the chart, airports, strings and board of each.
- **Load**: shows the saved plan at once (the build map, the lists and the snippet) with no download and no new plan, and fills the form with the settings it was planned with. Change one and press plan to plan again with fresh airports. A note over the result says which plan was loaded and when it was saved.
- **Rename** and **Delete** change only the saved plan, never the Chart. Delete asks first, on the page (no browser dialog).

Save and Load are not offered while a plan is running, and Save needs a finished plan (not a cancelled or failed one).

**Apply of a loaded plan** is the same as for a new one: the same preview, the same backup and the same Undo. A loaded plan counts as a new plan, so a preview made earlier is stale. The preview is checked against the Chart's airports as they are when you ask for it (a plan saved when the Chart had other airports is applied against the Chart as it is now), and Apply is refused as stale if the Chart changes after the preview. Loading never changes the Chart; only Apply does.

Limits: at most **50** saved plans; a name is **1 to 60** characters, with no slashes or control characters; a name already taken (capitals ignored) is refused, nothing is overwritten (delete or rename the old one); a plan over 8 MB is not saved (a 1000-airport plan is about 1 MB).

Where they live: one file per plan, `planner-saves/<id>.jsonl`, in the folder with `config.json` (next to `planner-cache/` and the plan backups), so they survive a restart and an update. The file is named by an id, never by the name you typed. A file that is damaged, too big or edited by hand is ignored (a Load of one the page cannot show says so). To carry a plan to another Chart, copy the **config.json airports** snippet.

## Limits

| | |
|---|---|
| Pitch | 20 to 1000 mm |
| String length | 10 to 1000 pixels |
| Minimum spacing and maximum move | 0 to 25 mm |
| Board | up to 400 in wide or high |
| Pixels and virtual airports together | 1000 at most |
| A pasted list | up to 10,000 entries, 1000 airports once duplicates are gone |
| Board sizes to try | only for a plan of 400 airports or fewer |
| A plan | stopped after 15 minutes |
| The airport download | gives up after 15 minutes; a whole-US chart takes minutes |

## See also

- [Config Reference, Airports](Config-Reference#airports): the Hidden pixel switch and the pixel count
- [Features](Features): everything MetarMap2 does
- [Visualizers](Visualizers): Rainbow and Chase
- [API.md, Chart Planner](https://github.com/dman776/metarmap2/blob/master/API.md#chart-planner-auth): the planner's routes and every field
- [README, Plan a new chart](https://github.com/dman776/metarmap2#plan-a-new-chart)
