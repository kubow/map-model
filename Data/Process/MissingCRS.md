#process #crs #vector

# Handling data with a missing or wrong CRS

Coordinates are only numbers until you know their coordinate reference system (CRS). Files often lose it: MIKE+ / MIKE URBAN models store SRID `-1` ("Undefined - Cartesian"), CSV/GPS exports have none, and some files declare the *wrong* one. The rule: **never assume silently; resolve the CRS from evidence and record where it came from.**

## Resolution order (first hit wins)

| # | Evidence | Confidence | Example |
|---|---|---|---|
| 1 | Explicit user choice | certain | layer setting `EPSG:5514` |
| 2 | CRS declared by the layer | certain* | GeoPackage `gpkg_spatial_ref_sys`, Shapefile `.prj`, FileGDB |
| 3 | Sidecar file next to the dataset | certain | `model.prj` (WKT), QGIS `model.qmd` (`<authid>`) |
| 4 | Same CRS declared by the dataset's other layers | high | one layer of a GeoPackage lacks its SRID |
| 5 | Coordinate-range detection, **unambiguous ranges only** | guess, show it | both axes negative, x −950k…−150k, y −1.4M…−0.9M → S-JTSK / Krovak East North |
| 6 | Nothing | – | ask the user, do not draw |

\* A declared CRS can still be wrong. After reprojecting to WGS 84, check that the coordinates fall within lon/lat; if they don't, reject the layer with a clear message. Example: `Flat/Cannon/pisek/body_pisek.gpkg` holds NMEA `ddmm.mmmm` values (4859.27 = 48°59.27′) labelled EPSG:4326.

### Ranges: unambiguous vs. only a hint

- **S-JTSK / Krovak East North (EPSG:5514)**: negative x and y, CZ + SK. Nothing else in common use looks like that, so it can be applied automatically and flagged as *detected*.
- **WGS 84 (EPSG:4326)**: |x| ≤ 180, |y| ≤ 90. Usually right, but small local engineering grids (0…100 m) also fit, so flag it.
- **Krovak with positive axes (EPSG:5513)**: overlaps e.g. the British National Grid. Offer it as a suggestion only.
- **UTM (x 166k…834k, y 0…9.3M)**: the zone cannot be inferred from the numbers. Ask.

## Assign ≠ transform

- *Assign* (`set_crs`, `ogr2ogr -a_srs`) only labels the coordinates. Use it when the CRS is missing or wrong.
- *Transform* (`to_crs`, `ogr2ogr -t_srs`) changes the numbers. Use it only once the source CRS is correct.

Transforming data with a wrong label produces confident nonsense.

## Accuracy note: S-JTSK → WGS 84

PROJ's default path from EPSG:5514 to EPSG:4326 is a Helmert transformation with about 1 m accuracy (one variant is 6 m; list them with `pyproj.transformer.TransformerGroup("EPSG:5514", "EPSG:4326")`). That's fine for web maps. For survey-grade work, use ČÚZK's official transformation.

## Fixing the data permanently

```shell
# assign the CRS (no coordinate change) while copying a MIKE+ model into a GeoPackage
ogr2ogr -a_srs EPSG:5514 Model_test.gpkg Database/SpatiaLite/Model_test.sqlite mw_Pipe mw_Junction
# or write a sidecar that tools such as PlanetarySystemObserver pick up
gdalsrsinfo -o wkt1_esri EPSG:5514 > Model_test.prj
```

## Python sketch (pyogrio + pyproj)

```python
import pyogrio, pyproj

def resolve(path, layer, override=None):
    if override:
        return override, "user"
    info = pyogrio.read_info(path, layer=layer)
    if info["crs"]:
        return info["crs"], "declared"
    minx, miny, maxx, maxy = info["total_bounds"]
    if -950_000 <= minx <= maxx <= -150_000 and -1_400_000 <= miny <= maxy <= -900_000:
        return "EPSG:5514", "detected (S-JTSK range)"
    return None, "unknown - ask the user"

crs, why = resolve("Database/SpatiaLite/Model_test.sqlite", "mw_Pipe")
gdf = pyogrio.read_dataframe("Database/SpatiaLite/Model_test.sqlite", layer="mw_Pipe")
gdf = gdf.set_crs(crs).to_crs(4326)  # assign, then transform
```

A full implementation, with sidecars, dataset-level fallback and tests, is in `PlanetarySystemObserver/observer/geodata.py` (`resolve_crs`). The EpaNET add-ons (`epanet_addons/crs.py`) follow the same conservative approach for EPANET/MIKE URBAN models.

## Other practical rules

- Hide empty layers by default. MIKE+ databases contain dozens of empty template tables (`Model_test.sqlite`: 45 layers, 3 with features), and some rows have no geometry at all (`m2d_Boundary`).
- Drop Z/M for web maps, and store styling separately from the data (QGIS `.qml`, or a JSON layer definition).
- Show the CRS **and its source** wherever a layer is listed, so a detected guess is visibly different from a declared fact.

## Links

- [GDAL: ogr2ogr `-a_srs` / `-s_srs` / `-t_srs`](https://gdal.org/en/stable/programs/ogr2ogr.html)
- [GeoPackage spec: undefined SRS ids -1 and 0](https://www.geopackage.org/spec/#spatial_ref_sys)
- [QGIS: CRS handling for layers without CRS](https://docs.qgis.org/latest/en/docs/user_manual/working_with_projections/working_with_projections.html)
- [epsg.io/5514 – S-JTSK / Krovak East North](https://epsg.io/5514)
