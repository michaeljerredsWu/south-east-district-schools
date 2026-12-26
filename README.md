# South East District schools

An interactive map of the schools and division offices in the ATA South East District (southern Alberta). Search by school, town or postal code, filter by division, type or address status, and open a pin for its mailing address, phone and notes.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page: layout, styles and map code |
| `schools.js` | One line per school or office: address, phone, division, notes and coordinates |
| `basemap.js` | Roads, streets, rivers, lakes and place names |

There is no build step. Open `index.html` in a browser; it needs an internet connection to load Leaflet and the font.

## Updating a school

Edit its line in `schools.js`. The main fields are `n` name, `a` mailing address, `t` town, `pc` postal code, `ck` address check, `d` division, `ty` type, `g` grades, `ph` phone, `no` notes, `u` source, and `y`/`x` latitude and longitude.

`p` says how exact the pin is: `exact`, `street`, `town` (centre of town), `colony` (at the colony, not the mailing address) or `none` (not on the map).

## Data

School details were compiled in December 2026 from division and school websites and a copy of the provincial directory. Entries marked "Partly confirmed" should be checked before mailing.

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the Open Database License.
