# Unified application (egységes kérelem) → AgOpen KML converter

**English** · [Magyar](README.md) · [Русский](README.ru.md)

A single standalone HTML file that extracts parcel boundaries (in EOV
coordinates, the Hungarian map projection) from the response of the **e-kérelem /
MePAR** map service (the Hungarian farm-subsidy application site and its parcel
map), converts them to WGS84, and gives them back as a downloadable **KML** or
**Shapefile**, so you can then import them into **AgOpenGPS**, for example, or
into any GIS or navigation software.

No server, installation or build step is needed: it is one `.html` file that you
can use right away by opening it in any browser.

## Why it was made

The official e-kérelem interface offers no direct KML/Shapefile export of field
boundaries, only its own map view. This tool takes the geometry out of the raw
server response, which you can copy with the browser's developer tools, and turns
it into usable file formats.

## Main features

- **Local coordinate conversion**: the EOV (EPSG:23700) → WGS84 conversion is
  done in the browser with the `proj4js` library, without calling any external
  server. This is orders of magnitude faster than calling an API for every point,
  and the processing also works offline, without an internet connection.
- **Polygons with holes (inner boundaries)**: it correctly reads not only the
  outer boundary but also any inner cut-outs (for example a farmstead or a patch
  of woodland).
- **Automatic area calculation** in hectares, per parcel and in total.
- **Warnings about faulty or suspicious geometry** (for example too few points or
  zero area).
- **Map preview** with free OpenStreetMap tiles (MapLibre GL), with no
  registration or API key.
- **Export options**:
  - a separate KML for each parcel
  - all parcels in a single KML file
  - a separate Shapefile (.zip) for each parcel
  - all parcels in a single Shapefile (.zip)
- Parcel names can be edited before downloading.

## Usage

1. Open the `ekerelem.html` file in a browser (a double click is enough, no
   server is needed).
2. Open the map view of your own data in e-kérelem MePAR, and with the browser's
   developer tools (F12 → Network tab) copy the full response of the
   `BizonylatElovalasztoMekirSajatAdat` request.
3. Paste the response into the converter's input box, then click the
   **Feldolgozás** (Process) button.
4. Check the recognised parcels (area, number of points) and rename them if
   needed.
5. Download the format you want (KML or Shapefile), or look at the parcels on the
   built-in map.

A detailed guide with screenshots is in the **„Útmutató”** (Guide) drop-down
panel inside the file.

## Technical background

| Component | Role |
|---|---|
| [`proj4js`](https://github.com/proj4js/proj4js) | Local EOV (EPSG:23700) → WGS84 coordinate transformation |
| [`maplibre-gl`](https://maplibre.org/) | Map display with free OSM raster tiles |
| [`shp-write`](https://github.com/mapbox/shp-write) + [`JSZip`](https://stuk.github.io/jszip/) | Shapefile generation and packing into `.zip`, in the browser |

The EOV projection parameters are based on the official EPSG:23700 (HD72 / EOV)
definition.

## Limitations

- The user has to copy the input text by hand from the browser's developer tools
  (there is no automatic login or query to the official system).
- The map preview and the fonts need an internet connection (they are loaded from
  a CDN); the coordinate conversion and the export themselves do not.
- Recognition is based on the currently known format of the server response
  (`addFeatureToVectorLayer('tter', 'POLYGON (...)', ...)`); if the portal
  changes the response, the pattern matching has to be updated.

## License

It may be freely used, modified and redistributed under the
[Apache License 2.0](LICENSE).

The libraries loaded from a CDN (proj4js, MapLibre GL, shp-write, JSZip) and the
fonts remain under their own licenses, and the OpenStreetMap terms apply to the
map tiles. This is an independent tool, not an official part of e-kérelem.
