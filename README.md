# Where can I get to?

Live: https://wherecanigetto.com/ · Code: MIT licence (see LICENSE and NOTICE)

# Reach: where can I get to by public transport?

A single-page site: choose any city, and the map shows everywhere you can reach by public transport within a time limit, drawn as a glowing cloud of reachable stops plus the walking area around each one.

## Run it

- **Quickest:** double-click `index.html`. It opens in your browser and talks to the public services directly.
- **If the map stays empty when opened that way**, serve the folder locally instead:
  `python -m http.server 8000` in this folder, then open http://localhost:8000
- **To put it online for free:** drag the folder onto https://app.netlify.com/drop, or push it to a GitHub repo and turn on GitHub Pages.

## How it works

| Piece | Service | Notes |
|---|---|---|
| Transit routing | [Transitous](https://transitous.org) `one-to-all` API (MOTIS) | Free, community-run, worldwide GTFS timetables. Returns every stop reachable from a point, with travel time and number of rides. |
| City search | [Photon](https://photon.komoot.io) (OpenStreetMap) | Autocomplete for cities and addresses. |
| Places (beach, museum…) | [Overpass API](https://overpass-api.de) mirrors, plus [Photon](https://photon.komoot.io) for instant previews | The reachable zone is split into ~20 km squares (0.2° grid); only squares with reachable stops are requested. Squares on screen load first, then the rest by distance from the view; panning re-orders the queue and frees slots held by off-screen squares. Photon shows the nearest places around the view immediately. Each square is saved in the browser for 14 days and reused by any trip that covers it. Failed squares retry once automatically. |
| Basemap | Esri World Street Map (greyed), or Esri World Imagery for Satellite | |
| Map library | Leaflet 1.9.4 | From cdnjs. |

**Starting point**
- Full addresses work, e.g. "Via Camozzi 14 Bergamo" or "10 Downing Street London"; numbers are shown in the local order. Results near the area you're looking at come first. If OpenStreetMap doesn't have that house number, the suggestion says so and starts on the street instead, and you can drag the pin to the exact door.
- Search for a city or address, click the map (with the search box empty), drag the pin, or press the **location button** in the search box to start from where you are. The browser asks permission first; the position is only used in the page and never sent anywhere except the timetable and address lookups. This needs the site on `https://` (GitHub Pages and Netlify are) or opened as a local file in a browser that allows it; Chrome and Firefox do, Safari may refuse on local files.

**Filters**
- *Max trip duration*: 10 min to 4 h. Lowering it filters instantly; raising it asks the router again.
- *Max changes*: 0 (direct only) to 6+.
- *Walk after last stop*: how far you're willing to walk from the final stop; this sets the size of each glow and which places count as reachable.
- *Show places*: beach, museum/gallery, attraction/theme park, viewpoint, park/nature reserve, zoo/aquarium, castle/monument/ruins, theatre, mountain peak.
- *Departure* is read as local time in the chosen city (the time zone is detected automatically).

A place's travel time = time to the best stop + walking time (straight line × 1.25 at 4.8 km/h).

## Map styles

Top-right of the map, saved in the browser:

- **Map / Satellite**: Esri's street map at every zoom level (sharp down to street level, labels included), greyed with a CSS filter to suit the light or dark theme; or Esri World Imagery with road and place labels on top.
- **Glow / Outline** for the reachable area. *Glow* (the default) is the soft dot cloud, which reads best zoomed out. *Outline* is a light tint with a crisp coloured edge, so streets stay readable. From zoom 13 the stop dots get bigger with a ring, and from zoom 15 each stop shows its travel time; labels that would overlap are skipped, quickest stops first.

## Data policy: Transitous only

All transport data (stops, lines, travel times, departures, live delays, operators) comes from Transitous, which republishes the official timetables operators release. The site adds nothing of its own: no lines estimated from OpenStreetMap, no typical frequencies, no hand-made fare tables. Where Transitous has no data, the map simply shows less.

Fares: Transitous has no prices, so directions say "Fare not included in the timetable data" and link the operator's own fare page when the timetable data provides one.

OpenStreetMap is still used for things that aren't transport data: finding cities and addresses (Photon) and the places to visit (Overpass).

## Filters and search extras

- **Dropdowns**: transport types and place types are dropdowns that open inside the side panel (no floating layer), with tick boxes in two columns, longer names on the left. Only one is open at a time; a click elsewhere or Esc closes it. The closed dropdown shows what's selected ("All transport types", or e.g. "Museum · Park +2 more"). Places have Select all / Clear; transport types have Select all.
- **Transport types**: Train, Metro, Tram, Bus & coach, Ferry, Cable car & funicular, Other (planes and anything unclassified). They map to Transitous's own mode names (`MODE_GROUPS` in `index.html`) and apply to both the reachable area and directions. At least one stays on.
- **Recent searches**: the last 6 places picked from the search suggestions, shown when the search box gets focus while empty or still showing the current place. Kept in this browser only; "Clear recent searches" at the bottom of the list, or "Delete saved data" in About & privacy.

## Going easy on Transitous

- The trip-time slider redraws live from what's already loaded and only asks Transitous for more when it's released.
- Each search asks for the next step of 30 / 60 / 90 / 120 / 180 / 240 minutes, so lowering the limit, or raising it a little, needs no new request.
- Results from this visit (up to 12 reach searches and 30 directions) are reused when you go back to an earlier start, time or filter. The city's time zone is looked up once per area.
- Transport-type changes wait until you've stopped clicking (0.8 s), so changing several types makes one search.
- The map only zooms to the reachable area when the starting point changes, not when a filter, the time or the transport types change, so the places layer doesn't look up a new map area each time.
- The check for nearby stops (for the coverage note) runs once per starting point, and not at all while some transport types are switched off. Fewer results are expected then, so the only note is "Nothing reachable with the selected transport types" when nothing is.
- At most one reach search every 2 seconds and 30 every 10 minutes per open page. Beyond that, the next search waits and the page says so.

## Suggestions

Tapping the empty "Going to" box shows **Suggested destinations**: up to 5 well-known places among those reachable. Picking one opens directions to it.

- Places in OpenStreetMap often carry a `wikidata` tag. The site keeps it with each place (saved places use the key `reach.ptiles.v2`, so older saved copies without it are loaded again once).
- For the quickest 150 reachable places that have one, the site asks Wikidata (free, no key, CC0 data) in how many languages Wikipedia has an article about each place. That number ranks them: the Eiffel Tower has 178, a small local museum a handful. Places with fewer than 2 are left out. It's one request per 50 places, about 0.5 s. The answers are kept in the browser for 30 days (`reach.wd.v1`), so repeat searches cost nothing.
- Each suggestion shows its colour dot, the travel time, Wikidata's English description (e.g. "Art and archeology museum in Paris, France") and the number of languages. The list updates by itself if it's open while places finish loading.
- Suggestions come from the place types selected under "Show places". With none selected, the box says to tick some, or to type an address.
- Credited in the footer; About & privacy says Wikidata receives only place IDs, never your location or searches.

## Address search fallback

Address search uses Photon (komoot), which suggests places as you type. When Photon doesn't answer within 3 seconds, the same search goes to OpenStreetMap's Nominatim automatically, and Nominatim stays in use for 5 minutes before Photon is tried again. Nominatim's usage policy doesn't allow search-as-you-type, so in that mode a search is only sent after a 1.2 s pause in typing (`NOM_PAUSE`), at most one per second. Naming a clicked or dragged spot also uses Nominatim then (one lookup per spot). The places-to-visit preview is skipped while Photon is down; places still load from Overpass.

## Destination search

- **Going to** (under the starting point): type an address or place and pick it to get directions. Results near the starting point come first. Choosing "Directions" on a place on the map fills it in too; × in the directions empties it.
- Walking the whole way counts as an option. Transitous's planner returns it separately from transit trips; it's listed first when it's at least as quick as any transit trip (and then no wider searches are made), otherwise last. Google Maps then opens walking directions.
- **Unreachable map points**: some places' map point sits where the planner can't reach on foot, e.g. the middle of Castelul Cantacuzino's grounds in Bușteni, whose paths aren't joined to the public streets in the walking map. Then no route works, not even a walk from the nearest station. When the normal searches find nothing, the site tries nearby points: about 100 m away towards the start, then to the sides and behind, then about 200 m. That's at most 6 extra requests, and only in this case. It uses the first that works and says the directions end at the nearest reachable point, about N m away.
- Directions always try to show the best option. They look within your limits first, then with a longer walk, then with any number of changes. When the best option takes longer than the trip limit or needs more changes than allowed, a note says so ("Too far for your trip limits… it takes 1 h 20 min, more than your 45 min limit"). If there's no connection at all, it says so, mentioning the distance when it's over 300 km.
- **Return trip**: the ⇄ button under the directions heading swaps start and destination ("Back to Bergamo FS, from Milano Centrale"), using the same departure time and filters. Press it again for the outward trip, which reuses the earlier answer. Copy steps and Google Maps follow the direction shown. The reachable area on the map stays centred on the starting point.
- Changing the starting point or the transport types while directions are open recalculates them for the same destination.

## Files to upload

Upload the whole folder, keeping this layout:

```
index.html
og-image.jpg            link preview picture
favicon.svg             browser tab icon (+ favicon-32.png for older browsers)
apple-touch-icon.png    icon when saved to an iPhone/iPad home screen
fonts/                  Inter font, 5 weights (+ LICENSE-Inter.txt, SIL Open Font License)
leaflet/                the map library: leaflet.js and leaflet.css (download them, see below)
CNAME                   custom domain for GitHub Pages (wherecanigetto.com); keep it
README.md
LICENSE                 MIT licence for the site's code (plain text, so GitHub recognises it)
NOTICE                  licences of the bundled font and map library, and data credits
```

### The map library (Leaflet), served by the site itself

The page loads `leaflet/leaflet.js` and `leaflet/leaflet.css` from its own folder, so visitors' browsers don't contact a third-party CDN. Download version 1.9.4 once and put both files in a `leaflet` folder next to `index.html`:

- https://unpkg.com/leaflet@1.9.4/dist/leaflet.js
- https://unpkg.com/leaflet@1.9.4/dist/leaflet.css

(or the "Leaflet 1.9.4" zip from https://leafletjs.com/download.html, keeping only those two files). Leaflet is BSD-2-Clause licensed; its copyright notice is at the top of `leaflet.js`. If the folder is missing, the page falls back to Cloudflare's cdnjs copy so it keeps working, and About & privacy then lists Cloudflare.

### Font

Inter (SIL Open Font License, licence in `fonts/LICENSE-Inter.txt`), cut down to Latin letters, including Romanian ș/ț and the accents used in Western and Central European languages, in weights 400–800. It's 196 KB in total and served from `fonts/`, so nothing is fetched from Google Fonts. If a font file is missing, the system font is used.

### Older browsers

Colours are plain CSS variables with a `prefers-color-scheme` dark variant, without `light-dark()` or `color-mix()`, so browsers older than 2024 show both themes correctly.

## Sharing

- **Share this map** (under the results): on phones it opens the phone's share sheet (WhatsApp, Messages…); on computers it copies the link. The link holds the starting point and its name, trip time, changes, walk, transport types (if not all) and place types, e.g. `#45.69000,9.67000,60,1,8,m=rail.tram,p=museum.park,n=Bergamo%20FS`. Older 5-number links still work.
- **Link preview**: `og-image.jpg` (1200 × 630, 72 KB, under WhatsApp's 300 KB limit) is the picture shown when the link is posted in WhatsApp, Facebook, X, Slack, Discord etc., with the title and description from the page's `<meta>` tags. The tags use the full address of the published site (https://wherecanigetto.com/). If the address changes, update `og:url`, `canonical` and the two image tags at the top of `index.html`, and the `CNAME` file. The old address https://andreitrifu.github.io/reachwherecanigetto/ forwards to the domain automatically. Keep `og-image.jpg` next to `index.html`.

## Visitor statistics (GoatCounter)

Off until you switch it on:

1. Sign up at https://www.goatcounter.com (free for reasonable public use) and pick a code, e.g. `wherecanigetto` → `wherecanigetto.goatcounter.com`.
2. In `index.html`, set `const GOATCOUNTER='wherecanigetto';`.
3. Optional: to show the visit count in the footer, set `SHOW_VISITS=true` and turn on "Allow adding visitor counts on your website" in GoatCounter's site settings.

GoatCounter shows visits, where visitors came from (referring sites and campaigns, e.g. `?ref=facebook`), browsers, screen sizes and countries. It uses no cookies and keeps no personal data, so no consent banner is needed. It only runs on the published `https://` site, never on a copy opened as a file. When switched on, the About & privacy section shows a paragraph explaining it.

## When things go wrong

- **A service doesn't answer:** the reach search, directions and address search give up after 60, 45 and 12 seconds and say which service failed and why, in plain words (offline, too slow, too many requests, server error). The reach search tries once more by itself after 5 seconds, and all of them have a **Try again** button. The old reachable area is cleared, so a failed search never shows the previous start's results. Places already worked this way.
- **Little or no timetable data:** when a search finds fewer than 15 reachable stops, or fewer than 2 within 1.5 km, the site asks Transitous which stops it knows within about 3 km and explains the result: no data at all here, stops exist but no departures with these settings, only a few known stops (possibly an operator that doesn't publish timetables), or just few connections. Each note links Transitous's timetable sources.

## About & privacy

A fold-out "About & privacy" section in the footer (no pop-up) explains where the data comes from, that the site has no cookies, ads or tracking, which services receive which requests (Transitous, which logs IP addresses per its privacy policy; Photon; Overpass; Esri), that location is only read when the button is pressed, and that settings are kept in the browser only. It has a **Delete saved data** button that clears everything the site stored in the browser.

## Publishing: Transitous's conditions

Transitous may be used only by projects that are open source, non-commercial and light on resources (https://transitous.org/api/). So:

- No ads or paid features while using Transitous.
- Publish the source code under an open-source licence (e.g. MIT or GPL) before going public, e.g. in the GitHub repository you host the site from.
- The footer links Transitous's timetable sources (https://transitous.org/sources/), as required, plus the OpenStreetMap attribution.
- The footer has a "Support this site on Ko-fi" link (https://ko-fi.com/andreitrifu), set by `DONATE_URL` in `index.html`; empty it to hide the link. Check with Transitous (Matrix channel #transitous:matrix.spline.de) that a donation link is fine for them.
- More than about 720 route or reach searches a day, or many users, counts as heavy use: contact Transitous first.

## Limits worth knowing

- Coverage is only as good as the official timetable data Transitous has for that region. Europe and North America are strong; some cities miss operators entirely (e.g. Bergamo's ATB buses and T1 tram, most of Istanbul beyond İETT buses and TCDD trains), and those lines don't appear.
- Long trips (2 h+) in dense regions return several MB of data and take a few seconds.
- The free Overpass servers are often busy: each new square can take 10–30 seconds, two at a time, so a 4-hour zone can take several minutes to fill in completely. What's on screen comes first and the nearest places show at once; squares loaded before open instantly. For a fast public site, run your own Overpass instance or use a paid places API.
- These are free community services: please keep usage reasonable, and keep the attribution in the footer if you publish the site.
