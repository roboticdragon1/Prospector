# Prospector — setup (about 2 minutes)

A field web app that shows whether the ground under your GPS is **open**, **claimed**, or under an **active mining operation**, with geology, USGS/OSM basemaps, photo note-pins, and offline support. Data comes live from the BLM's official Mineral & Land Records System (MLRS) — the same source The Diggings uses.

## Using it in the field
- **🔍 Search** — tap the magnifying glass in the right-side button stack to find roads, towns, trails, peaks, and other places, plus mine sites and claims by name. Local layers (claims, operations, mine sites) match instantly and work offline; roads/places/POIs (OpenStreetMap Nominatim) and named trails/tracks (Overpass) need a connection and are biased to the area on screen. Tap a result to jump there — trails highlight their full path.
  - **Find a mineral** — search a mineral or commodity (`beryl`, `gold`, `galena`, `turquoise`, `rare earth`) and the top result is **🔦 Highlight mines with …**. Tap it (or press Enter) to grey out the USGS mine dots that don't list it; matching sites stay blue/orange and draw a little larger. A chip under the banner shows how many sites in view match; tap its **×** to show all sites again. USGS MRDS records *commodities*, not every mineral, so minerals without their own code are matched through their commodity (beryl → Beryllium + Emerald; opal/turquoise/agate → any gemstone site). A grey dot doesn't prove the mineral is absent.
  - **GPS coordinates** — type or paste a coordinate to drop a 📌 on that exact spot (works offline). Accepted: decimal degrees (`39.5296, -119.8138` or `39.5296 N 119.8138 W`), degrees + decimal minutes as Garmin units show them (`N39 31.776 W119 48.828`), degrees/minutes/seconds (`39°31'46.6"N 119°48'49.7"W`), and UTM (`11S 258156 4379331`). Latitude comes first unless N/S/E/W letters say otherwise. If you leave the minus sign off the longitude, the top result assumes west (the US) and the literal reading is offered second.
- **Crosshair (◎)** — start/stop GPS. The top banner turns green (open), amber (active claim), or red (active operation) based on the claim polygons loaded for your area. **Tap the banner** to verify the exact spot at the BLM.
- **⟳ Claims** — refresh claims for the area on screen. Claims auto-load when you pan while zoomed in and online.
- **📍** — drop-pin mode: tap the map to log a note + photos.
- **⤓** — **Save this area offline** *before* you lose signal. Stay zoomed to your trip area, then save. Afterward the map, ownership, and claims still work with no service.
- **▤** — layers & legend: toggle claims, active operations, **land ownership**, geology, and your pins. This sheet also has **Verify this spot at the BLM**.
- **Long-press the crosshair** — back up / restore your notes.

## Land ownership layer (new)
Toggle **Land ownership** in the layers sheet to shade the map by who manages the surface — BLM (yellow), US Forest Service (green), Park Service, Fish & Wildlife, Tribal/BIA, State, DoD, and **Private or unknown** (no federal fill). Source: BLM's National Surface Management Agency (SMA) dataset. Treat the boundaries as a guide, not a survey — it shows *surface* management and does not resolve split-estate (where someone else owns the minerals under federal surface, or vice versa).

## Important limits (please read)
- Claim **squares are approximate** — they cover the claim's PLSS section area and are often larger than the actual claimed ground. The app's status check is only as precise as those polygons.
- The BLM data can lag real status changes. **Before doing anything that depends on a claim being open or closed, verify directly with the BLM** (MLRS / the local field office). This app is for situational awareness, not a legal determination of where you may go.
- "Open ground" here only means *no active BLM mining claim at your point*. It does **not** account for private land, wilderness, withdrawals, special closures, or other restrictions. Cross-check land status separately.
- Geology overlay is generalized, good for context, not for precise contacts. Two interchangeable sources: **Macrostrat** (USGS-derived) and the **USGS State Geologic Map Compilation (SGMC)**; pick one in the layers sheet. With the Macrostrat layer on, tapping one of its lines (fault, dike/vein, fold axis, scarp) names it in the popup; those lines are read from Macrostrat's vector tiles and are as generalized as the source maps (often 1:100,000).

## Swapping data sources (optional, for later)
In `index.html`, the `ENDPOINTS` object holds the BLM claim/plans query URLs, and `BASE` holds the basemaps. The geology overlays are the `geoLayer` (Macrostrat) and `sgmcLayer` (USGS SGMC) tile lines; tapping a Macrostrat line reads its vector tiles from `GEO_MVT`. You can point these at other WMS/WMTS or ArcGIS services if you'd rather — XYZ/`GoogleMapsCompatible` tile services drop straight into `L.tileLayer`. If you add a new tile host, also add it to `TILE_HOSTS` in `sw.js` so saved areas render offline.
