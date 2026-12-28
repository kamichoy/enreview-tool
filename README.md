# EnReview Tool

A single-file web app for reviewing historic properties (buildings, bridges, cemeteries, National Register sites/districts) near a project location in Indiana. It pulls live data from DNR and INDOT GIS services and helps you build a reviewed property list.

**Live app: [enreviewtool.pages.dev](https://enreviewtool.pages.dev/)**

**Use `public/index.html` — that is the current version.** See [Which file do I open?](#which-file-do-i-open) below.

> **For personal / educational use only.** This is an independent hobby project, not an official DNR, INDOT, or state of Indiana tool. It is not affiliated with or endorsed by those agencies. Data is pulled live from public GIS services "as-is" with no guarantee of accuracy or completeness — always verify findings against official sources before relying on them for a real project submission. See [LICENSE](LICENSE) for the MIT license terms (no warranty).

## Quick start

**Easiest:** just open **[enreviewtool.pages.dev](https://enreviewtool.pages.dev/)** in a browser. Nothing to install.

**New here?** Click **▶ Try an example** at the top right. It runs a real search around Samara, a Frank Lloyd Wright house in West Lafayette, and walks through the tool in 8 short steps. At the end you can keep the results or clear them and go back to the search you had before.

Or run it locally:

1. Open `public/index.html` by double-clicking it (or right-click → Open with → your browser). No installation needed.
2. You need an internet connection — the map, imagery, and property data all load live from Indiana state GIS servers.
3. Set your area of interest (search an address, pin the map, draw a polygon or box, pick a parcel, use an INDOT APE, or capture the current map view) — the Results panel on the right fills in with nearby historic properties.

## How it works

### 1. Search (left sidebar)
Type an address, lat/lon, or an ID and press Enter or click 🔍. While you type an address, suggestions drop down from the State of Indiana's own address geocoder (IGIO). Click one, or use ↑/↓ and Enter, to jump straight to it. Pressing Enter without picking a suggestion runs a normal search, which handles city and place names better (e.g. just `Lafayette`).

| Input | Matches |
|---|---|
| `123 Main St, Anytown` | Address (Indiana only) |
| `39.77, -86.15` | Lat/lon coordinates |
| `40.486497°N, 085.950136°W` | Lat/lon with degree symbol and compass letter (e.g. pasted from Google Maps) |
| `HB-####` | Historic Bridge |
| `CR-####` | Cemetery |
| `NR-####` | National Register site |
| `###-###-#####` | IHSSI county survey number |
| `NBI:#####` | INDOT bridge by NBI number |
| `DES:#######` | INDOT project by DES number |

### 2. Buffer Tool
This sets the area you're reviewing. Seven ways to set it:
- **Use Search Result** — center on whatever you just searched for
- **Pin on Map** — click a point on the map
- **Draw Polygon** — click multiple points to trace an area of potential effect
- **Pick Parcel** — for "is there anything on this one property?" Light yellow parcel lines appear (zoom to 16+ to see them); click inside a parcel and the area becomes exactly that parcel's boundary. Parcels come from the statewide parcel layer published by the Indiana Geographic Information Office (county data, updated yearly), so a recent lot split or merge may not show yet.
- **Draw Box** — press, drag, and release on the map, like cropping a screenshot. The box is the area. (Map panning is paused while this mode is on.)
- **Capture Map Extent** — use whatever's currently on screen as the area, no radius needed. Pan/zoom to the area you care about, click the button, and the results are queried directly against that view.
- **Pick INDOT APE** — turns on the Area of Potential Effect Live Layer (zoom to 14+ to see it). Click an APE on the map, then **Search This APE** in its popup. The area becomes exactly that APE's boundary, including every part of an APE that's in several pieces. NR Districts and INDOT Eligible/Not Eligible boundaries that only partly overlap it are listed too.

For the first three, set a radius (Feet / Meters / Miles) — Pick Parcel, Draw Box, Capture Map Extent, and Pick INDOT APE skip this since the shape itself is the area.

For a single location (Use Search Result, Pin on Map, or Pick Parcel), the summary box also shows the **City**, **Township**, and **County** at that spot, looked up from IGIO's statewide municipal and township boundary layers. City reads "Unincorporated" outside any city or town. Polygons, boxes, APEs, and captured map views can cross several, so they don't show these. A **Street View** button in the same box opens Google Street View at that spot, so for a parcel, click near the road side you want to see. Everything in the Results panel and the map's colored dots is filtered to this buffer. **Clear Filter** resets it.

Clicking a dot on the map scrolls the Results panel to that record's card (and rings both); clicking a card does the same in reverse, panning the map to its marker. Either direction keeps the selection ring until you pick something else. NR Districts and INDOT eligibility boundaries (Determined Eligible / Not Eligible) are drawn as shaded polygons rather than a single dot — hovering or selecting one highlights its outline instead of ringing a marker. NR Districts have no centroid marker at all (a dot there would be indistinguishable from an individual NR site's star) — click the boundary itself, or its card, to select it.

**Buttons at the top left of the map**, below the zoom buttons:
- **🏠** — back to the whole of Indiana
- **◀ / ▶** — previous / next map view
- **🧍 Pick Street View** — click it, then click any spot on the map, and Google Street View opens there in a new tab. Handy for areas like NR Districts. Your search area and results don't change.

### 3. Live Layers
Toggle on raw GIS layers from **DHPA** (NR Sites, County Survey points, Historic Bridges, Cemeteries, NR Districts) and **INDOT** (Select/Non-Select Bridges, and the CRO Survey project polygons: Determined Eligible, Determined Not Eligible, Project Area, Area of Potential Effect). These only load once you're zoomed to 14+ (a warning banner tells you if you need to zoom in). Where areas overlap (say, an APE and an NR District), the popup has ‹ › arrows at the bottom to page through all of them.

**DNR Managed Land** (state parks, forests, wildlife areas, nature preserves, etc.) works differently — it's not a Live Layer, so it isn't zoom-gated or opt-in. If it overlaps your buffer, it shows up automatically as a light-green shaded polygon on the map and a notice at the top of the Results panel (see below). It's a site-condition flag, not a historic property, so it has no filter pill and can't be hidden.

### 4. Results panel (right side)
If your buffer overlaps **DNR Managed Land**, a fixed notice is pinned to the top of the panel — "⚠️ This project area overlaps DNR Managed Land" — listing the Unit Name, Subunit, Manager, and Owner for each overlapping unit. It's a reminder, not a result: no checkbox, no SHAARD/Street View buttons, and it stays put above the scrollable list regardless of filters or sorting.

Every property found in your buffer shows as a card with:
- **Rating badge** — Outstanding, Notable, Contributing, Non-Contributing, Listed (NR), Demolished, Other, Cemeteries, Select Bridges, Non-Select Bridges (colored to match the map dots). Cemeteries (real Cemeteries-layer records and County Survey points that read as a cemetery by name) carry no RATING field on file, so "Cemeteries" is shown directly instead of a fabricated rating. Historic Bridges keep their real NR rating badge and additionally get a **Historic Bridge** tag next to it (see Filter pills below).
- **In Historic District** toggle — hides/shows County Survey points that fall inside an NR Historic District (bridges and Eligible/Not-Eligible determinations always show regardless)
- **Possible duplicate flag** — records that sit close together and likely describe the same physical site across two unrelated GIS layers get flagged against each other (⚠ tag on both cards): a Cemeteries-layer record and a County Survey record that both read as the same cemetery, or a Historic Bridge/Select Bridge/Non-Select Bridge record and a County Survey record that reads as a bridge by name. It's a data-quality gap between the source layers, not a real second site. Confirm it, mark it not a duplicate, or manually link a pair the app missed (only offered when something plausible is actually nearby); nothing is ever auto-merged or hidden on the map or in the results list. Confirming a pair also tags the County Survey side with the matched record's **Cemeteries**/**Historic Bridge** tag (its own rating badge is untouched), so it shows up under that filter pill too — see Export below for what confirming one does there.
- **Filter pills** — click a category to show/hide it. Only categories that are in your results or in the Live Layers on screen are listed. **Historic Bridge** is its own pill alongside the rating categories, separate from Select/Non-Select Bridges — it covers actual Historic Bridge records (which keep their own rating pill too) plus any County Survey record confirmed as a duplicate of one.
- **Sort** by survey number or rating
- **Mark as reviewed** checkbox — dims the card once you've checked it off (this is a personal working list, not shared — see note below)
- **Add Data** — fill in an address or listed date if the source record is missing one, used when building the export list
- **✅ Eligible / 🚫 Not Eligible / 🏚 Demolished** — your own call when the source rating is out of date, e.g. a site the survey still rates Notable but that has since been torn down, or one an internal file shows was determined NRHP-eligible or not eligible. Clicking one moves the record into that category everywhere: badge color, map dot, filter pill, sort order, and Export group. The card then reads "Marked Eligible/Not Eligible/Demolished by reviewer" with an **Undo** link to restore the original rating. Offered on SHAARD records only, not on INDOT Eligible/Not Eligible boundaries (those already carry a determination).
- **SHAARD / Street View buttons** — open the property's official DHPA record and a Google Street View panorama at its coordinates, each in its own new tab, so you can pick one instead of always getting both at once. Bridges with no HB/IHSSI record on file only get the Street View button (there's nothing to link to on SHAARD). NR Districts and INDOT Eligible/Not Eligible boundaries have no Street View button, since an area has no single spot to open. Use the map's **🧍 Pick Street View** button for those.

### 5. Export
Click **📤 Export** to build a letter-ready list. Results are grouped into collapsible categories — Outstanding, Notable, Eligible (records you marked ✅ Eligible), Determined NRHP Eligible, NR Sites, NR Districts, and Select Bridges start expanded and checked by default; Contributing, Non-Contributing, Not Eligible, Demolished, Other, Non-Select Bridges, and Cemeteries start collapsed and unchecked, but everything found in the buffer stays selectable. Click a category header to expand/collapse it, or use the checkbox next to it to select/deselect every row in that category at once; edit names/addresses inline as needed, then **Copy to Clipboard** and paste.

County Survey points that fall inside an NR Historic District are left out of the export entirely (same reasoning as the **In Historic District** toggle above, but always applied here regardless of that toggle's state) — the district listing already covers them.

A **confirmed duplicate** pair (see Results panel above) still exports as two separate rows rather than dropping one — safer than guessing which side to keep. Each row gets a note under it ("Confirmed duplicate of …") and its exported line cites the other record's ID in parentheses, e.g. `Oak Hill Cemetery, CR-1234 (#123-456-7890)`.

### 6. My Data (left sidebar)
- **⬇️ Export Backup** — downloads everything you've entered in this browser (Add Data entries, Eligible/Not Eligible/Demolished marks, duplicate and merge decisions) as one `.json` file.
- **⬆️ Import Backup** — loads a backup file into this browser, e.g. on another computer. It merges rather than replaces: an entry for the same property takes the imported value, and anything only in this browser is kept. The current results refresh right away.
- **🏚 Export Demolished List** — downloads a `.csv` (opens in Excel) of every property you've marked 🏚 Demolished, including ones outside the current buffer, to send to SHAARD staff so they can update the record. Columns: SHAARD ID, Name, Address, Rating on file, Latitude, Longitude, Marked demolished on, SHAARD link. Once SHAARD updates a property to demolished, your mark clears itself the next time that property shows up in results, and it drops off this list.

## Good to know
- **Reviewed checkmarks, Add Data entries, Eligible/Not Eligible/Demolished marks, and duplicate confirm/reject/link decisions are saved in your browser only** (localStorage), tied to this specific file/browser/computer. They are not shared with coworkers and won't survive clearing browser data or switching computers — use **My Data → Export Backup** to keep a copy or move it to another computer.
- Address search only works within Indiana.
- All property/GIS data is fetched live — nothing is stored in this repo, so the tool always reflects current DHPA/INDOT records.

## Which file do I open?

**`public/index.html`.** It's what's deployed at [enreviewtool.pages.dev](https://enreviewtool.pages.dev/). Earlier development versions (`v4`, `v5`, `v9`, `v10`, `v11`, `v12.html`) are kept for reference in [`archive/`](archive/) — they still work, but they're outdated and can produce different/incomplete results, so there's no need to open them for normal work.
