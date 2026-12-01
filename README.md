# GTA VI Style Minimap Maker

Turn your real driving route into an animated, 3D, **GTA 6-inspired minimap overlay** for your videos. There's nothing to install and no account to make.

$$\color{red}\Large\textbf{Everything runs in your browser.}$$

### ▶ [Open the tool](https://mustafak50.github.io/GTA-VI-Style-Minimap-Maker/)

<table align="center">
  <tr>
    <td align="center" valign="bottom"><img src="demo-v2.gif" alt="Animated minimap in the day theme following a cyan waypoint route past parks and canals" width="400"><br><sub>Day drive with a waypoint route</sub></td>
    <td align="center" valign="bottom"><img src="demo-turn.gif" alt="Animated minimap with the next-turn box counting down to a right turn at the Kavacık interchange" width="400"><br><sub>Next-turn box at an interchange</sub></td>
  </tr>
</table>

> Fan-made tool. It isn't affiliated with or endorsed by Rockstar Games or Take-Two, and it doesn't use any game assets. The look is recreated from scratch with OpenStreetMap data.

> ☕ Enjoying the tool? It's free. If you'd like to say thanks, you can **[buy me a coffee](https://buymeacoffee.com/miki50)**. Upvote and Share means a lot too <3


## Features

- **3D perspective minimap**: wide rounded frame, extruded buildings, distance haze, heading-up camera
- **Day and night themes**
- **Dynamic camera**: zooms out and tilts down at speed, zooms back in when you slow down (all adjustable)
- **Real map data** from OpenStreetMap via OpenFreeMap tiles: roads, buildings with real heights, parks, rivers, lakes and the **sea**, loaded in about a second
- **Route styles**: story pink, waypoint cyan, yellow or any custom colour, fading in just ahead of the car
- **Game-style HUD**: distance to destination (m/km or ft/mi), north marker and destination blip on the frame edge
- **Create a route from two addresses**, or import GPX, KML, KMZ, GeoJSON, TCX, CSV or NMEA
- **Sync to your footage**: real timestamps from your file, or type a few `time → location` checkpoints
- **Fast export**: renders the whole video as MP4 frame by frame, usually several times faster than real time
- Optional extras: full-width next-turn box (game style), street name under the map, map opacity, building height, output size

## Quick start

1. Open the tool at **https://mustafak50.github.io/GTA-VI-Style-Minimap-Maker/** in Chrome or Edge on a computer. You can also download `index.html` and double-click it.
2. **Route**: on *Create Route*, type a start (1) and a destination (2) as addresses, place names or coordinates, then click *Create route*. Click the map to add stops along the way. Or use *Import Route* to load a GPX/KML/GeoJSON/… file.
3. **Map data**: click *Load roads & buildings*. Map tiles come from OpenFreeMap's fast servers, usually in under a second, and are cached in your browser. *Save map data* keeps a copy as a file.
4. **Timing**: if your file has timestamps, *Real timing* switches on automatically. Otherwise set the drive length, or add checkpoints.
5. **Look / Camera**: pick a theme, colour and units. Press ▶ Play to preview.
6. **Export**: click **Render full video**, choose where to save, and wait. Put the MP4 above your footage and key out the green.

## Supported route files

| Format | Versions / structure read | Timestamps | Typical source |
|---|---|---|---|
| **GPX** `.gpx` | GPX 1.0 and 1.1: `trk/trkseg/trkpt`, else `rte/rtept`, else `wpt` (as stops) | `<time>` | Strava, Garmin, Geo Tracker, GPX Logger, OsmAnd, dashcam and GoPro tools |
| **KML** `.kml` | KML 2.2: `gx:Track` (`when` + `gx:coord`), else all `LineString`s in order, else `Point`s (as stops) | `gx:Track` only | Google My Maps, Google Earth |
| **KMZ** `.kmz` | Zipped KML: the first `.kml` inside is read | as KML | Google My Maps, Google Earth |
| **GeoJSON** `.geojson` `.json` | RFC 7946: `FeatureCollection`, `Feature`, `GeometryCollection`, `LineString`, `MultiLineString`, `Point` (as stops) | `properties.coordTimes` or `properties.times` | geojson.io, QGIS, converters |
| **TCX** `.tcx` | Garmin Training Center Database v2 `Trackpoint` | `<Time>` | Garmin Connect, fitness apps |
| **CSV / TXT** `.csv` `.txt` | Header with latitude/longitude columns (`lat`, `latitude`, `lon`, `lng`, `longitude`); separator `,` `;` or tab | `time`/`timestamp`/`datetime` column, or `date` + `time`. ISO 8601 or Unix seconds/milliseconds | GPS logger apps, spreadsheets, dashcam viewers |
| **NMEA 0183** `.nmea` `.log` `.txt` | `$GPRMC`/`$GNRMC` (preferred) or `$GPGGA`/`$GNGGA` sentences | from RMC date + time | Dashcams, GPS receivers |

Notes:
- **Coordinates are WGS84** (normal GPS latitude/longitude). GeoJSON and KML use `longitude, latitude` order, as the standards say.
- **A file with only points** (waypoints or placemarks, up to 25) is treated as stops in order and connected along the roads.
- **Several tracks or lines** are joined in the order they appear in the file.
- **Not supported directly:**
  - **FIT** (Garmin binary): export GPX from Garmin Connect, or convert with [GPSBabel](https://www.gpsbabel.org): `gpsbabel -i garmin_fit -f ride.fit -o gpx -F ride.gpx`
  - **GoPro MP4**: extract the GPS track to GPX with GoPro Quik or a GPMF extractor, then import the GPX.
  - **Google Maps Timeline**: export that day's route with another app, or rebuild it with *Create Route*.

### How to get a file from popular apps

- **Strava**: open the activity → ⋯ → *Export GPX*.
- **Garmin Connect**: open the activity → ⚙ → *Export to GPX* (or TCX).
- **Google My Maps**: add directions or draw a line → ⋮ → *Export to KML/KMZ*. Tick "Export as KML instead of KMZ" if you like. Both work.
- **Google Earth**: right-click a path → *Save place as…* → KML/KMZ.
- **Phone loggers** (Geo Tracker, GPX Logger, OsmAnd): start recording before you drive, then share or export as GPX. This gives the best result, because it includes real timestamps.

## Syncing the minimap to your video

**If your file has timestamps**, the minimap moves at your real speed, stops included. Set *Wait before moving* if your video starts before the drive does. If you sped the clip up (for example 4×), set *Playback speed* to the same value.

**If it doesn't**, open *Sync to your video with checkpoints* and write one line per moment in your video:

```
00:00 41.107083, 29.014915
01:43 41.095465, 29.005631
03:20 41.084699, 29.011921
16:57 41.128730, 29.133641
```

- **Time formats:** `mm:ss`, `mm.ss` or `h:mm:ss`.
- **Getting coordinates:** in Google Maps, right-click a spot and click the coordinates to copy them.
- **How it works:** each checkpoint snaps to the nearest point of the route, and speed is spread evenly between checkpoints. Add more checkpoints where you were stuck in traffic.
- **Stopping:** two checkpoints at the same spot mean you stood still between them (parking, red light).
- **Reuse:** *Download timed GPX* saves the result so you can reuse it.

## Settings

| Section | Setting | What it does |
|---|---|---|
| Look | Theme | Night or Day palette |
| | Route colour | Story pink, Waypoint cyan, Yellow, or a custom colour |
| | Units | m / km or ft / mi for the distance readout |
| | Minimap width | Size of the overlay (height is width ÷ 1.8) |
| | Map opacity | Makes the map see-through. Keep 100% when using green screen |
| | Buildings | Flat, Low (game-like) or Tall |
| | North marker / Distance | Toggle the HUD elements |
| | Next-turn box | *Off*, *Always on*, or *Only within 1 km* (0.6 mi ≈ 3,200 ft in ft/mi mode): the panel fades in when the next turn gets that close and stays hidden otherwise. Also applies to rendered videos |
| | Street name | Current street name, centred below the map (off by default) |
| Camera | Dynamic zoom | Camera distance follows your speed |
| | Zoom when slow / fast | Camera distance in metres at ≈20 km/h and ≈100 km/h (defaults 170 m / 380 m) |
| | Tilt | Camera angle when slow (default 33°). It adds 15° at speed |
| Export | Background | Green, black, magenta, or transparent (real-time only) |
| | Frame rate | 30, 60, 25 or 24 fps. Match your project |
| | Quality / Bitrate | 1× or 2× resolution, 6–16 Mbps |

## Exporting

### Render full video (recommended)
Builds the whole MP4 (H.264) frame by frame with WebCodecs. You don't have to watch it, and on a normal computer it runs several times faster than real time.
- **Chrome and Edge** first open a **Save dialog**. Pick a folder and name: the video is written straight into that file while it renders, so even long drives work. When it's finished, the status line says *Done!* with the file name and size. Don't close the tab before that message appears. If you close the Save dialog, nothing is rendered.
- **Other browsers** keep the video in memory and download it to your Downloads folder at the end.
- **Background:** use **Green screen** (default), then key it out in your editor.

| Editor | How to remove the green |
|---|---|
| Premiere Pro | Effects → *Ultra Key* → pick the green |
| DaVinci Resolve | Color page → *3D Keyer*, or Fusion *Delta Keyer* |
| Final Cut Pro | Effects → *Keyer* |
| CapCut | Video → *Remove BG* → *Chroma key* |
| iMovie | *Green/Blue Screen* overlay |

### Record in real time (transparent WebM)
Only needed if you want a true alpha channel. Choose *Transparent*, click *Record in real time*, and keep the tab visible for the whole duration. Most editors don't import WebM alpha directly. Convert it to ProRes 4444 with [FFmpeg](https://ffmpeg.org):

```
ffmpeg -c:v libvpx-vp9 -i minimap.webm -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le minimap.mov
```

## Music

Songs from the game's soundtrack and radio are copyrighted and owned by their labels. Using them in a video usually triggers Content ID claims: the label takes the ad revenue, or the video gets muted or blocked. For a similar feel, use royalty-free retro or synthwave music (YouTube Audio Library, Epidemic Sound, Artlist), or the licensed music libraries inside Instagram and TikTok.

## Privacy

Your route file is read locally and never uploaded. The page only sends requests to public services:
- **OpenFreeMap**, for the map tiles around your route (the Overpass API is used as a backup)
- **OSRM**, for road snapping and turn detection
- **Nominatim**, for address search
- **Esri**, for the background tiles of the editing map

## Hosting it yourself

The whole tool is one `index.html`.
The official version runs at **https://mustafak50.github.io/GTA-VI-Style-Minimap-Maker/**. To host your own copy:
1. Fork this repo.
2. Go to **Settings → Pages**, set *Deploy from a branch* → `main` → `/ (root)`.
3. Share the `https://<user>.github.io/<repo>/` link.

You can also just double-click `index.html` locally.

## Known limitations

- **Map data:** OpenStreetMap coverage varies by area. Buildings without height data get a default height, and the tiles simplify very small details slightly.
- **Tunnels:** tunnel roads are hidden. The route line is still drawn through them.
- **Public servers:** map tiles come from OpenFreeMap, a free community service. If it is unreachable, the tool falls back to the shared Overpass servers, which are much slower when busy.

## Credits and licences

- **Map data:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the ODbL. **Please credit "Map data © OpenStreetMap contributors, OpenFreeMap" in your video description.**
- **Services:** [OpenFreeMap](https://openfreemap.org) tiles (© [OpenMapTiles](https://openmaptiles.org)), [Overpass API](https://overpass-api.de) (backup), [OSRM](https://project-osrm.org), [Nominatim](https://nominatim.org), Esri basemap tiles.
- **Libraries:** [three.js](https://threejs.org) (MIT), [Leaflet](https://leafletjs.com) (BSD-2), [JSZip](https://stuk.github.io/jszip/) (MIT), [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) and [webm-muxer](https://github.com/Vanilagy/webm-muxer) (MIT), Inter Tight font (OFL).
- **This project:** MIT License, see [LICENSE](LICENSE).
