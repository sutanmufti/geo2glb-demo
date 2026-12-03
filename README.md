# Cikudapateuh Digital Twin

A 3D urban model of Cikudapateuh, Bandung, built from GeoJSON with [geo2glb](https://pypi.org/project/geo2glb/) and viewed in the browser with three.js.

**Live model: https://sutanmufti.github.io/geo2glb-demo/**

![Cikudapateuh model in the geo2glb viewer](demo.png)

The model covers about 3.6 × 1.3 km: roughly 1,450 buildings, 130 roads with junctions and markings, the railway with a level crossing, and 140 trees.

## Data

The source data lives in [`cik_geojson/`](cik_geojson/), one GeoJSON file per geometry type, each with a matching QGIS style (`.qml`):

| File | Contents |
| --- | --- |
| `points.geojson` | trees (with height and size) |
| `lines.geojson` | roads (class, width, lanes, median, one-way) and the railway |
| `polygons.geojson` | buildings (height, levels, base height) and parking |

Coordinates are in EPSG:4326 (longitude/latitude), which geo2glb requires.

## Workflow

1. Edit the GeoJSON files in QGIS.
2. Commit and push to `main`.
3. GitHub Actions ([`.github/workflows/pages.yml`](.github/workflows/pages.yml)) installs geo2glb, compiles `cik_geojson/` into `default.glb`, generates the viewer `index.html`, and deploys both to GitHub Pages.

The viewer loads `default.glb` from its own folder, so the live page always shows the latest build. The build only runs when `cik_geojson/` or the workflow changes. The build output is not committed.

## Build locally

```sh
pip install "geo2glb==0.1.1"

mkdir -p _site
geo2glb cik_geojson -o _site/default.glb --log build.log
geo2glb --create-viewer -o _site

cd _site && python -m http.server 8000   # open http://localhost:8000
```

## License

[MIT](LICENSE)
