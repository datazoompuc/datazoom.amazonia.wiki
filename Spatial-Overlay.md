# Spatial overlay: polygons × municipalities

This page describes how `datazoom.amazonia` relates source polygons (alerts, degradation scars, mining processes) to municipalities. There is one procedure for every dataset; the section [Source-specific notes](#source-specific-notes) lists each deviation and the reason for it.

All figures were measured on 2026-12-08, on the files the sources published on that date.

## Rules

1. **One row per polygon–municipality pair.**
2. **Two area columns, always with the same name, unit and method**: `source_area_m2` (the whole polygon) and `intersection_area_m2` (the part inside the municipality of that row). Both are in m², measured on the geometry, in IBGE's equal-area Albers projection.
3. **No source value is apportioned between municipalities.** A declared area, a production figure or any other attribute stays whole on every row of the polygon. Whoever uses the data decides whether and how to apportion it, because only they know the rule that applies (for instance, the contract between a mining company and each municipality). For that reason, whole-polygon values are **not additive across municipalities**.
4. **No polygon disappears.** A polygon that falls in no municipality (at sea, outside the country, outside the Legal Amazon for DEGRAD) is kept in one row, with missing municipality fields.
5. **The source's own overlay takes priority.** If the source already publishes its polygons cut by municipality, the package uses that cut and intersects nothing. It only overlays with the package's mesh when the source carries no municipality.

## Architecture

The whole procedure lives in [`R/municipal_overlay.R`](https://github.com/datazoompuc/datazoom.amazonia/blob/master/R/municipal_overlay.R). The `load_*()` functions only prepare what is specific to their source and call one of the two entry functions.

| Function | Role |
|---|---|
| `municipal_overlay_crs()` | The projection used in every overlay. Defined in one place. |
| `municipal_overlay_prepare()` | Drops Z/M, projects and repairs invalid geometries, in that order. |
| `municipal_overlay()` | Source **without** municipalities: cuts each polygon at the municipal boundaries. |
| `municipal_fields_from_code()` | Source **already cut** by municipality: keeps the source's cut and only attaches the municipality fields by IBGE code. |
| `municipal_overlay_columns()` | The seven municipality fields every source gets: `code_muni`, `name_muni`, `code_state`, `abbrev_state`, `name_state`, `code_region`, `name_region`. |

Both entry functions return the same columns, so the rest of each `load_*()` does not depend on which one was used.

```
source ──► source-specific treatment ──► does the source carry the municipality?
                                           │
                       no  ──► municipal_overlay()             ┐
                                                               ├─► source_area_m2, intersection_area_m2,
                       yes ──► municipal_fields_from_code()    ┘   municipality fields
```

## Step by step

What `municipal_overlay()` does, in order:

| # | Step | `sf` function | Why |
|---|---|---|---|
| 1 | Validate the input | — | Defined CRS, polygon identifier with no repeats or missing values, municipality code with no repeats. Without this, a polygon–municipality pair could yield more than one row. |
| 2 | Drop Z/M | `st_zm(drop = TRUE)` | Some sources (ANM) carry a Z coordinate. GEOS works on the plane, and the third coordinate plays no part in the area. |
| 3 | Project | `st_transform()` | To IBGE's equal-area Albers projection (below). |
| 4 | Repair geometries | `st_make_valid()` | After projecting, never before: a geometry repaired in degrees can come out of the projection invalid again, and the intersection stops with a `TopologyException`. This is what used to break SIGMINE. |
| 5 | Measure the whole polygon | `st_area()` | `source_area_m2`, before any cut. |
| 6 | Cut | `st_intersection()`, `st_collection_extract(..., "POLYGON")` | Cuts each polygon at the boundaries and extracts polygon components from any mixed `GEOMETRYCOLLECTION` produced by boundary touches. Because polygons and municipalities are unique, each pair yields one row; a piece made of several parts stays as one multi-part geometry. |
| 7 | Measure the piece | `st_area()` | `intersection_area_m2`. |
| 8 | Drop zero areas and flag slivers | — | Contact along a boundary only (a line or a point, zero area) creates no row. Remaining pieces smaller than 1,000 m² or smaller than 0.1% of `source_area_m2` are flagged with `is_sliver = TRUE` (kept, not dropped). |
| 9 | Return the unmatched | `rbind()` | Polygons that produced no piece come back in one row, with missing municipality fields and missing `intersection_area_m2`. |

`municipal_fields_from_code()` does steps 2 to 4, attaches the municipality fields by code and measures the area of the row as `intersection_area_m2`. There is no step 6.

### Projection

Every overlay and area uses the **equal-area Albers conic projection defined by IBGE**, the one IBGE itself uses to compute official territorial areas:

```
+proj=aea +lat_0=-12 +lon_0=-54 +lat_1=-2 +lat_2=-22 +x_0=5000000 +y_0=10000000 +ellps=GRS80 +towgs84=0,0,0 +units=m +no_defs
```

- **Why project:** the sources come in geographic coordinates (degrees). Areas and intersections need a plane in metres.
- **Why an equal-area projection:** it preserves area across the whole country. UTM would need several zones, and IBGE's polyconic projection (EPSG:5880) does not preserve area. The package once used a variant of the polyconic by mistake: it inflated areas by up to 5% west of 70°W, with no visible error.
- **Check:** on DEGRAD, the area measured in this projection differs from the geodesic area on the ellipsoid by less than 0.001%.
- **Why a string and not an EPSG code:** the matching code (EPSG:10857, registered in 2025) is not recognized by PROJ versions still in use.
- **Datum:** `+towgs84=0,0,0` binds the SIRGAS 2000 / GRS80 datum so inputs in other datums (e.g. SAD69) are transformed automatically instead of shifting by 60 to 75 m.

Treated geometries are returned in this projection.

## Municipal mesh

The package uses a single mesh, `data-raw/geo_municipalities.rds`: IBGE's 2020 municipal mesh, as distributed by `geobr`, **simplified while preserving topology**. It is built by [`data-raw/build_geo_municipalities.R`](https://github.com/datazoompuc/datazoom.amazonia/blob/master/data-raw/build_geo_municipalities.R).

### Comparison of the alternatives

| | `geobr`'s simplified mesh (previous) | Full mesh | Topology-preserving simplification (**adopted**) |
|---|---|---|---|
| File size | 15 MB | 205 MB | 14.7 MB |
| Pairs of neighbouring municipalities that overlap | 13,642 of 16,284 | 0 | 0 of 16,472 |
| Total overlapping area | 1,115 km² | 0 | 0 |
| DEGRAD¹: area counted in two municipalities | 2.29 km² | 0 | 0 |
| DEGRAD¹: polygons whose pieces add up to more than the whole | 96 | 0 | 0 |
| SIGMINE²: area counted in two municipalities | 239.7 km² | 0 | 0 |
| SIGMINE²: polygons whose pieces add up to more than the whole | 2,473 | 0 | 0 |
| Area assigned to a different municipality than with the full mesh, DEGRAD¹ | 0.038% | — | 0.038% |
| Same, SIGMINE² | 0.065% | — | 0.068% |
| Overlay time, SIGMINE² | 2.2 min | 3.6 min | 2.4 min |

¹ 2007, 2010 and 2016 editions. ² Active processes.

### Why this mesh

- **`geobr`'s simplified mesh counts area twice.** It simplifies each municipality on its own. The two sides of one boundary become two different lines that cross each other: along some stretches the municipalities overlap, along others a gap is left. A polygon lying on an overlapping strip is counted in both municipalities.
- **The full mesh solves it, but does not fit in the repository.** It weighs 205 MB, and GitHub refuses files above 100 MB. The alternatives were hosting it outside the repository or downloading it from IPEA's server on every use, which would make the package depend on a third-party server that fails often.
- **The topology-preserving simplification has the size of the first and the consistency of the second.** There is no overlap, hence no double counting. The cost is the one that already existed: a boundary can sit up to 100 m away from the original. In assigned area, that moves less than 0.1% relative to the full mesh, the same as the previous mesh.

### How it is built

1. The boundaries of all municipalities are merged into one network of lines (`st_cast("MULTILINESTRING")` + `st_union()`). The union creates nodes at the crossings, and a boundary shared by two municipalities comes to exist only once.
2. The segments between two nodes are joined into arcs (`st_line_merge()`).
3. Each arc is simplified once, with Douglas-Peucker and a 100 m tolerance (`st_simplify(preserveTopology = TRUE, dTolerance = 100)`), in Albers, because the tolerance is a distance.
4. The municipalities are rebuilt as the faces of the simplified network (`st_polygonize()`). Each face is assigned to the municipality of the full mesh that contains a point inside it (`st_point_on_surface()`).

Processing is done one state at a time, including the neighbouring municipalities of other states, so that an interstate boundary is simplified into the same line from both sides. The network of the whole country does not fit in memory.

Result: 5,570 of 5,570 municipalities rebuilt. The area of each municipality differs from the full mesh by 0.04% at the median, 0.44% at the 99th percentile and 2.5% at most; 3 municipalities change by more than 1%.

The mesh is the same for the whole package, which includes `load_climate()` and the PRODES raster. The results of those functions change slightly near the boundaries.

## Standard columns

| Column (`language = "eng"`) | `language = "pt"` | Content |
|---|---|---|
| `source_area_m2` | `area_fonte_m2` | Area of the whole polygon, in m². Repeats on every row of the polygon; not additive across municipalities. |
| `intersection_area_m2` | `area_intersecao_m2` | Area of the part of the polygon inside the municipality of that row, in m². Additive. |
| `is_sliver` | `e_lasca` | `TRUE` when `intersection_area_m2 < 1000` or `< 0.001 * source_area_m2`; `NA` for unmatched rows or `municipal_fields_from_code()`. |
| `municipality_code` | `cod_municipio` | 7-digit IBGE code. Missing if the polygon reaches no municipality. |

Both areas are plain numbers (not `units` objects) and are always measured on the geometry. When the source declares an area of its own, it stays in a separate column, under the source's name, and is not mixed with the geometric measures.

## Source-specific notes

| Source | Municipality at the source? | Path | Polygon identifier | Deviations from the standard |
|---|---|---|---|---|
| DETER Amazon and Cerrado | Yes (`GEOCODIBGE`) | `municipal_fields_from_code()` | `alert_id` = source row | `source_area_m2` missing |
| DETER Pantanal and non-forest | No | `municipal_overlay()` | `alert_id`; the source's `source_uuid` | — |
| DEGRAD | No | `municipal_overlay()` | generated `source_feature_id` | Legal Amazon municipalities only; CRS harmonized per year |
| SIGMINE | No (state only) | `municipal_overlay()` | `process` (process number) | Polygons of one process merged first; output without geometry; declared `area_m2` kept |
| PRODES polygons | No | Moving to `municipal_overlay()` | `uuid` | See below |
| IBAMA (embargoed areas) | Yes (`COD_MUNICIPIO`) | To be defined | — | See below |

### DETER

**Amazon and Cerrado (`deter_amz`, `deter_cerrado`).** INPE publishes these alerts already cut by municipality: each row is the part of an alert inside one municipality, with the IBGE code (`GEOCODIBGE`) and the area of the part (`AREAMUNKM`). The package keeps that cut.

- The geometry area matches `AREAMUNKM` in 473,412 of 473,414 rows for the Amazon and in all 137,268 for the Cerrado.
- **Deviation: `source_area_m2` is missing.** Nothing in the files links the parts of one alert (there is no `UUID` or `AREATOTKM`; `FID` is unique per row). The whole alert cannot be rebuilt, and adding up neighbouring parts would be a guess.
- For the same reason, `alert_id` identifies an alert–municipality part, not an alert.
- INPE's boundaries are not exactly the package's. Cutting the Cerrado again with IBGE's 2020 mesh, 0.6% of the area (290 of 49,300 km²) would fall in a municipality other than the declared one. We keep INPE's, by rule 5.

**Pantanal and non-forest (`deter_pantanal`, `deter_non_forest`).** They carry no municipality. Each alert is cut with the package's mesh.

- `source_area_m2` matches the area the source declares (`AREA_KM`) for every alert.
- `alert_id` identifies the alert. An alert that crosses a boundary becomes one row per municipality: count alerts by `alert_id`, not by row.

The `area` column (a `units` object) is kept for compatibility and repeats `intersection_area_m2`.

### DEGRAD

- **No identifier at the source.** `source_feature_id` is generated from the edition year and the row's position in the file. It is stable as long as INPE keeps the files as they are (DEGRAD was discontinued in 2016).
- **A different CRS per year.** The 2007 to 2009 editions have no CRS, those from 2010 to 2014 are in SAD69, and 2015 and 2016 are in SIRGAS 2000. Each year is transformed to SIRGAS 2000 (EPSG:4674) before the overlay.
- **Legal Amazon only.** The mesh is filtered to the Legal Amazon municipalities. Polygons outside it get a missing municipality.
- The `area` column (a `units` object) is kept for compatibility and repeats `intersection_area_m2`.

### SIGMINE

- **The unit is the process, not the polygon.** A process can have several polygons (1.5% of the active ones, 1.1% of the inactive ones). They are merged (`st_union()`) before the overlay, so that each process–municipality pair is one row and the overlap between polygons of one process is not counted twice. `source_polygon_count` tells how many polygons the process had.
- **Declared area kept apart.** `area_m2` is the area ANM declares (`AREA_HA` converted), summed over the polygons of the process and repeated in each municipality. `source_area_m2` is the geometric measure of the union. The two agree: their ratio lies between 0.998 and 1.002 for 98% of the active processes.
- **Output without geometry**, as it is a table by process–municipality.
- The overlay only happens with `geo_level = "municipality"`. With `"state"`, the package returns the polygons with the source's own state, without any overlay.

### IBAMA

- **Source:** `load_ibama(dataset = "embargoed_areas")` reads IBAMA's open-data CSV (`termo_de_embargo.csv`, `;`-delimited, UTF-8) instead of the offline shapefile archive. Polygons are stored as WKT in `GEOM_AREA_EMBARGADA` (EPSG:4674 / SIRGAS 2000). `collected_fines` and `distributed_fines` remain tabular.
- **Geometry repair:** each WKT polygon is parsed (`sf::st_as_sfc`) and repaired (`sf::st_make_valid`) individually inside `tryCatch()`. Unrepairable geometries (such as unclosed `LinearRing`s) are treated as having no valid polygon so they do not abort the full load.
- **Overlay and fallback:** valid polygons are crossed with the package's municipal mesh via `municipal_overlay()`, returning `source_area_m2`, `intersection_area_m2` and `is_sliver`. Terms without a valid polygon (or with no positive-area intersection) keep their source-declared `COD_MUNICIPIO` as fallback, with `NA` for the geometric area columns.
- **Source code and divergence:** every row preserves the source-declared municipality in `code_muni_source` (`cod_municipio_fonte`) and flags discrepancies against the geometric `code_muni` in `muni_divergent` (`divergencia_municipio`).

### PRODES (raster)

Vector PRODES polygons (`deforestation_polygons`) were removed from PR #388; `load_prodes()` remains raster-only (`deforestation`, `residual_deforestation`, `native_vegetation`, `hydrography`, `non_forest`, `clouds`). Unlike the vector sources, PRODES is already aggregated to municipalities via `terra`:

- **How it works:** for each requested year/code, `load_prodes()` builds a binary mask (`dat == code`), coarsens the full-resolution GeoTIFF into `< 1 km²` cells with `terra::aggregate(fact = c(40, 20), fun = "mean")`, computes cell areas with `terra::cellSize(df, unit = "km")`, and sums weighted cell areas per municipality with `terra::extract(df * pixel_areas, terra::vect(munic), fun = sum, weights = TRUE, na.rm = TRUE)`. Because it uses `geo_municipalities.rds`, it automatically inherits the topology-preserving mesh.
- **Reference year:** the PRODES `year` runs from **August of the previous year to July of the indicated year** (not the calendar year).

| Aspect | `load_prodes()` (`terra::extract()`) | Vector sources (`municipal_overlay()`) |
|---|---|---|
| Unit of observation | Municipality × year (already aggregated) | Polygon × municipality pair |
| Source format | GeoTIFF raster | Vector polygons (`.shp` / WKT) |
| Spatial operator | `terra::extract(..., weights = TRUE)` | `sf::st_intersection()` + `st_collection_extract()` |
| Area calculation | `terra::cellSize()` in `km²` (`units` object) | IBGE Albers `sf::st_area()` in `m²` (plain numeric) |
| Boundary handling | Fractional pixel weights across borders | Exact geometric clip + `is_sliver` flag |
| Geometry in output | Dropped | Optional / source-dependent |

**Pros and cons of the PRODES raster path:**
- **Pros:** returns a clean, additive municipality-year panel with no non-additive `source_area_m2` column; uses one pipeline for all 6 PRODES classes; automatically benefits from the overlap-free municipal mesh.
- **Cons:** loses polygon-level identifiers (`uuid`) and event counts; coarsening (`fact = c(40, 20)`) introduces a small boundary approximation compared to native vector polygons; reports areas in `km²` (`units`) rather than plain `m²`; writes large temporary raster files to disk during full-resolution processing.

## Validation on real data

A complete run of each function, with the adopted mesh:

| Dataset | Polygons at the source | Output rows | Without municipality | Repeated pairs | Pieces add up to more than the whole |
|---|---|---|---|---|---|
| DETER Amazon | 473,414 rows | 473,414 | 0 | 0 | not applicable |
| DETER Cerrado | 137,268 rows | 137,268 | 0 | 0 | not applicable |
| DETER Pantanal | 24,545 alerts | 25,058 | 2 | 0 | 0 |
| DETER non-forest | 97,375 alerts | 99,241 | 0 | 0 | 0 |
| DEGRAD 2007–2016 | 227,218 polygons | 231,599 | 34 | 0 | 0 |
| SIGMINE active | 262,446 processes | 333,329 | 2,245 | 0 | 0 |
| SIGMINE inactive | 652,902 processes | 849,055 | 10,490 | 0 | 0 |

"Pieces add up to more than the whole" counts polygons where the sum of `intersection_area_m2` exceeds `source_area_m2` by more than 0.1%. It is the symptom of double counting, and it is zero for every dataset.

The opposite (pieces adding up to **less** than the whole) does happen and is expected: it is the part of the polygon outside every municipality. For SIGMINE active, the pieces add up to 99.3% of the total area of the processes; the rest lies outside the municipal mesh (processes at sea, for instance).

The automated tests (`tests/testthat/test-deter.R`, `test-degrad-crs.R`, `test-sigmine.R`) run offline, on synthetic polygons, and cover: a polygon inside one municipality, a polygon crossing a boundary, a polygon outside all of them, and a source already cut by municipality.

## Known limitations

- **Tiny pieces.** A polygon that touches a boundary can leave a piece of a few m² in the neighbouring municipality. DEGRAD has about 5,160 pieces under 100 m² (in three editions), and the number does not depend on the mesh. They are kept today: there is no minimum area. Setting a threshold is an open decision.
- **2020 mesh.** Municipalities created later are not in the mesh. For sources already cut by municipality, a code missing from the mesh keeps its `code_muni` and gets no name or state. No such case occurs in the current DETER files.
- **Boundary precision.** The simplification moves a boundary by up to 100 m. Less than 0.1% of the area changes municipality relative to the full mesh.
- **Third-party boundaries.** For sources already cut by municipality (DETER Amazon and Cerrado), the boundary is the source's, which may come from another edition of IBGE's mesh.

## Adding a new source

1. Does the source come already cut by municipality, with an IBGE code? Use `municipal_fields_from_code(pieces, municipalities, code_muni = ...)`.
2. Otherwise, make sure there is a unique identifier per polygon and use `municipal_overlay(polygons, municipalities, id_column = "...")`. If the source has no identifier, generate one and document where it comes from.
3. If the source is in a datum other than SIRGAS 2000, transform it to EPSG:4674 first.
4. Keep `source_area_m2` and `intersection_area_m2` in the output, under those names. An area declared by the source stays in a separate column.
5. Do not apportion any attribute.
6. Document any deviation on this page and in the code comment.

## References

- IBGE. *Malha Municipal Digital e Áreas Territoriais 2024: notas metodológicas* (01/2025), Appendix B: parameters of the equal-area Albers projection used to compute official areas. [IBGE territorial meshes](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/15774-malhas.html).
- IBGE. [BC250 technical documentation, 2023 version](https://geoftp.ibge.gov.br/cartas_e_mapas/bases_cartograficas_continuas/bc250/versao2023/informacoes_tecnicas/documentacao_tecnica__bc250_2023.pdf): recommends the Albers projection for area calculations.
- [EPSG:10857](https://epsg.io/10857), SIRGAS 2000 / Brazil Albers.
- `sf`: [`st_intersection()`](https://r-spatial.github.io/sf/reference/geos_binary_ops.html), [`st_make_valid()`](https://r-spatial.github.io/sf/reference/valid.html), [`st_simplify()`, `st_polygonize()`, `st_line_merge()`](https://r-spatial.github.io/sf/reference/geos_unary.html), [`st_area()`](https://r-spatial.github.io/sf/reference/geos_measures.html).
- Pebesma, E.; Bivand, R. [*Spatial Data Science: With Applications in R*](https://r-spatial.org/book/): valid geometries, operations on the plane and on the sphere.
- [`geobr`](https://ipeagit.github.io/geobr/) (IPEA): origin of the 2020 municipal mesh.
- INPE. [DETER metadata](https://terrabrasilis.dpi.inpe.br/geonetwork/srv/eng/catalog.search#/metadata/f2153c4a-915b-48a6-8658-963bdce7366c).
- GitHub. [File size limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
