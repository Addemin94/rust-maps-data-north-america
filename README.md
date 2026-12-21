# rust-maps-data-north-america

Prebuilt map data of **North America, Central America, the Caribbean and Greenland** for **rust-maps**, a
compact OpenStreetMap backend (reverse and forward geocoding, routing, road snapping, map
matching) meant to serve a whole region, and one day the planet, from a Raspberry Pi.

One of the data repos of the hub [`Addemin94/rust-maps-data`](https://github.com/Addemin94/rust-maps-data),
which lists them in its `index.json` and holds the binaries, the shared pipeline and the planet
diffs.

| What | Where |
|---|---|
| **Map data** (ODbL) | releases `data-YYYY-MM-DD-r<run>` (daily), one set of files per region |
| **`latest.json`**, `graph/` | the newest build of every region and the patch graph; `rust-maps` reads them through the hub's index |
| **This repo's pipeline** | `pipeline/regions.json` (the regions), `pipeline/polys/`, and `.github/workflows/build-maps.yml`, `schedule.yml` (daily, 02:00 UTC) and `bases.yml`, calling the hub's at a pinned commit |

## Regions (101)

All cut from openstreetmap.fr's continent extracts, downloaded once per re-cut by `bases.yml`
(`rust-maps extract`, polygon in `pipeline/polys/`: osm.fr's extract polygon, or the boundary
where osm.fr has no extract); the schedule gate re-cuts every 35 days when an extract is newer,
and every build rolls the regions forward with the planet's hourly diffs.

- **From the north-america extract (67):** the US states and the District of Columbia,
  the Canadian provinces and territories, Mexico, Bermuda, Saint-Pierre-et-Miquelon: `alabama`, `alaska`, `alberta`, `arizona`, `arkansas`, `bermuda`, `british-columbia`, `california`, `colorado`, `connecticut`, `delaware`, `district-of-columbia`, `florida`, `hawaii`, `idaho`, `illinois`, `indiana`, `iowa`, `kansas`, `kentucky`, `louisiana`, `maine`, `manitoba`, `maryland`, `massachusetts`, `mexico`, `michigan`, `minnesota`, `mississippi`, `missouri`, `montana`, `nebraska`, `nevada`, `new-brunswick`, `new-hampshire`, `new-jersey`, `new-mexico`, `new-york`, `newfoundland-and-labrador`, `north-carolina`, `north-dakota`, `northwest-territories`, `nova-scotia`, `nunavut`, `ohio`, `oklahoma`, `ontario`, `oregon`, `pennsylvania`, `prince-edward-island`, `quebec`, `rhode-island`, `saint-pierre-and-miquelon`, `saskatchewan`, `south-carolina`, `south-dakota`, `tennessee`, `texas`, `us-georgia` (the US state; `georgia` is the country, in the europe repo), `utah`, `vermont`, `virginia`, `washington`, `west-virginia`, `wisconsin`, `wyoming`, `yukon`.
- **From the central-america extract (34):** `anguilla`, `antigua-and-barbuda`, `aruba`, `bahamas`, `barbados`, `belize`, `british-virgin-islands`, `cayman-islands`, `costa-rica`, `cuba`, `curacao`, `dominica`, `dominican-republic`, `el-salvador`, `grenada`, `guadeloupe`, `guatemala`, `haiti`, `honduras`, `jamaica`, `martinique`, `montserrat`, `nicaragua`, `panama`, `puerto-rico`, `saint-barthelemy`, `saint-kitts-and-nevis`, `saint-lucia`, `saint-martin`, `saint-vincent-and-the-grenadines`, `sint-maarten`, `trinidad-and-tobago`, `turks-and-caicos-islands`, `united-states-virgin-islands`.

`alaska` leaves out the Aleutians west of the 180th meridian (Attu, Shemya); American Samoa,
Guam and the Northern Mariana Islands are in the Oceania repo.

## Licence

The map data is © OpenStreetMap contributors, available under the Open Database License (ODbL
1.0); see [`LICENSE-DATA`](LICENSE-DATA).
