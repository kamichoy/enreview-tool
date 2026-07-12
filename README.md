# EnReview Dashboard

A single-file web app for reviewing historic properties (buildings, bridges, cemeteries, National Register sites/districts) near a project location in Indiana. It pulls live data from DHPA and INDOT GIS services and helps you build a reviewed property list for a project letter.

**Use `v13.html` — that is the current version.** See [Which file do I open?](#which-file-do-i-open) below.

## Quick start

1. Open `v13.html` by double-clicking it (or right-click → Open with → your browser). No installation needed.
2. You need an internet connection — the map, imagery, and property data all load live from Indiana state GIS servers.
3. Set a buffer center (search an address, pin the map, or draw a polygon), set a radius, and the Results panel on the right fills in with nearby historic properties.

## How it works

### 1. Search (left sidebar)
Type an address, lat/lon, or an ID and press Enter or click 🔍:

| Input | Matches |
|---|---|
| `123 Main St, Anytown` | Address (Indiana only) |
| `39.77, -86.15` | Lat/lon coordinates |
| `HB-####` | Historic Bridge |
| `CR-####` | Cemetery |
| `NR-####` | National Register site |
| `###-###-#####` | IHSSI county survey number |
| `NBI:#####` | INDOT bridge by NBI number |
| `DES:#######` | INDOT project by DES number |

### 2. Buffer Tool
This sets the area you're reviewing. Three ways to set the center:
- **Use Search Result** — center on whatever you just searched for
- **Pin on Map** — click a point on the map
- **Draw Polygon** — click multiple points to trace an area of potential effect

Then set a radius (Feet / Meters / Miles). Everything in the Results panel and the map's colored dots is filtered to this buffer. **Clear Filter** resets it.

### 3. Live Layers
Toggle on raw GIS layers from **DHPA** (NR Sites, County Survey points, Historic Bridges, Cemeteries, NR Districts) and **INDOT** (Select/Non-Select Bridges, and the CRO Survey project polygons: Determined Eligible, Determined Not Eligible, Project Area, Area of Potential Effect). These only load once you're zoomed to 14+ (a warning banner tells you if you need to zoom in).

### 4. Results panel (right side)
Every property found in your buffer shows as a card with:
- **Rating badge** — Outstanding, Notable, Contributing, Non-Contributing, Listed (NR), Demolished, Other (colored to match the map dots)
- **In Historic District** toggle — hides/shows County Survey points that fall inside an NR Historic District (bridges and Eligible/Not-Eligible determinations always show regardless)
- **Filter pills** — click a category to show/hide it
- **Sort** by survey number or rating
- **Mark as reviewed** checkbox — dims the card once you've checked it off (this is a personal working list, not shared — see note below)
- **Add Data** — fill in an address or listed date if the source record is missing one, used when building the export list

### 5. Export
Click **📤 Export** to build a letter-ready list. Results are grouped into collapsible categories — Outstanding, Notable, Determined NRHP Eligible, NR Sites, and NR Districts start expanded and checked by default; Contributing, Non-Contributing, Demolished, and Other start collapsed and unchecked, but everything found in the buffer stays selectable. Click a category header to expand/collapse it, edit names/addresses inline as needed, then **Copy to Clipboard** to paste into a project letter.

County Survey points that fall inside an NR Historic District are left out of the export entirely (same reasoning as the **In Historic District** toggle above, but always applied here regardless of that toggle's state) — the district listing already covers them.

## Good to know
- **Reviewed checkmarks and Add Data entries are saved in your browser only** (localStorage), tied to this specific file/browser/computer. They are not shared with coworkers and won't survive clearing browser data or switching computers — export anything you need to keep.
- Address search only works within Indiana.
- All property/GIS data is fetched live — nothing is stored in this repo, so the dashboard always reflects current DHPA/INDOT records.

## Which file do I open?

**`v13.html`.** It's the only version file at the top level of the folder. Earlier development versions (`v4`, `v5`, `v9`, `v10`, `v11`, `v12.html`) are kept for reference in [`archive/`](archive/) — they still work, but they're outdated and can produce different/incomplete results, so there's no need to open them for normal work.
