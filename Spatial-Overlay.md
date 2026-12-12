# Spatial overlay: municipalities

The package relates spatial environmental data to Brazilian municipalities through two distinct pipelines, depending on whether the source is vector or raster:

- **Vector sources** (`IBAMA`, `DETER`, `DEGRAD`, `SIGMINE`): each source polygon is **clipped** at municipal boundaries (`sf::st_intersection()`), keeping one row per polygon–municipality pair with its identifier and measured area.
- **Raster sources** (`PRODES`, `TerraClimate`): grid cells falling inside each municipality are **summarized** (zonal statistics via `terra::extract(..., weights = TRUE)`), returning a municipality × period panel.

---

## Part 1 — Vector sources

### Rules

1. **One row per polygon–municipality pair.** If a polygon crosses three municipalities, it yields three rows.
2. **Two geometric area columns, plain numbers in m² (IBGE Albers):** `source_area_m2` (`area_fonte_m2`) for the whole polygon, repeated on every row (not additive across municipalities); `intersection_area_m2` (`area_intersecao_m2`) for the part inside that row's municipality (additive).
3. **No apportionment of source attributes.** Declared areas or production figures stay in their own column, repeated whole on every row.
4. **No silent drops.** A polygon that reaches no municipality is kept once with missing municipality fields and missing `intersection_area_m2`.
5. **One geography for every source.** Every polygon is cut against `geo_municipalities.rds` via `municipal_overlay()`, including polygons whose source declares a municipality. The declared municipality is kept apart, in `code_muni_source` (`cod_municipio_fonte`), and `muni_divergent` marks the rows where it differs from the one found with the mesh. It never replaces it.
6. **Slivers are flagged, not dropped.** `is_sliver` marks pieces too small to count as an occurrence in a municipality.

### Architecture

The vector helpers live in `R/municipal_overlay.R`:

- `municipal_overlay(polygons, municipalities, id_column)`: clips `polygons` against `municipalities`, computes `source_area_m2`, `intersection_area_m2`, and `is_sliver`, and preserves unmatched polygons.
- `municipal_divergence(code_muni, code_muni_fonte)`: for a source that declares a municipality, `TRUE` where the overlay municipality differs from the declared one, `FALSE` where they agree, `NA` where either is missing.

### Step by step

What `municipal_overlay()` does, in order:

| # | Step | `sf` function | Why |
|---|---|---|---|
| 1 | Validate the input | — | Defined CRS, unique non-missing polygon ID, unique municipality code. |
| 2 | Drop Z/M | `st_zm(drop = TRUE)` | Drops unused Z/M coordinates (e.g. ANM) because GEOS operates in 2D. |
| 3 | Project | `st_transform()` | Projects to IBGE's equal-area Albers projection (below). |
| 4 | Repair geometries | `st_make_valid()` | Runs after projecting (never before), preventing re-projection from re-introducing invalidities (`TopologyException`). |
| 5 | Measure the whole polygon | `st_area()` | `source_area_m2`, before any cut. |
| 6 | Cut and extract polygons | `st_intersection()`, `st_collection_extract(..., "POLYGON")` | Clips at municipal boundaries and extracts polygon components from any mixed `GEOMETRYCOLLECTION` produced by boundary touches. |
| 7 | Measure the piece | `st_area()` | `intersection_area_m2`. |
| 8 | Drop zero areas and flag slivers | — | Boundary-only touches (zero area) create no row; pieces `< 1,000 m²` or `< 0.1%` of `source_area_m2` are flagged `is_sliver = TRUE` (kept, not dropped). |
| 9 | Return the unmatched | `rbind()` | Unmatched polygons return once with missing municipality fields and `NA` area/sliver flags. |

### Projection

Vector overlays and areas use **IBGE's equal-area Albers conic projection** (matching EPSG:10857):

```
+proj=aea +lat_0=-12 +lon_0=-54 +lat_1=-2 +lat_2=-22 +x_0=5000000 +y_0=10000000 +ellps=GRS80 +towgs84=0,0,0 +units=m +no_defs
```

- **Why equal-area:** preserves area across all of Brazil (unlike UTM zones or polyconic projections). On `DEGRAD`, areas match ellipsoidal geodesic areas within 0.001%.
- **Datum:** `+towgs84=0,0,0` binds the SIRGAS 2000 / GRS80 datum so inputs in other datums (such as SAD69 — embedded in `DEGRAD` 2010–2014 and assumed for `DEGRAD` 2007–2009, whose files carry no CRS, before harmonizing to SIRGAS 2000) are transformed automatically.
- **CRS string:** written as a proj4 string because EPSG:10857 (registered in 2025) is not yet recognized by all PROJ versions in use.

### Standard columns

The functions in `R/municipal_overlay.R` work with internal IBGE/`geobr`-style column names (such as `code_muni`, `name_muni`, and `code_muni_fonte`), and each `load_*()` function renames them in its output according to `language` (for example, `municipality_code` / `cod_municipio`). The table below maps these internal names to the output names in `load_deter()`, `load_degrad()`, `load_sigmine()` (`geo_level = "municipality"`), and `load_ibama()` (`dataset = "embargoed_areas"`):

| Internal name | `language = "eng"` | `language = "pt"` | Sources | Content |
|---|---|---|---|---|
| `code_muni` | `municipality_code` | `cod_municipio` | All | 7-digit IBGE code (`NA` if unmatched). |
| `code_muni_fonte` | `code_muni_source` | `cod_municipio_fonte` | `load_deter()`, `load_ibama()` | 7-digit IBGE code declared by the source (`NA` when absent). |
| `source_area_m2` | `source_area_m2` | `area_fonte_m2` | All | Area of the whole polygon, in m² (not additive across municipalities). |
| `intersection_area_m2` | `intersection_area_m2` | `area_intersecao_m2` | All | Area of the piece inside the row's municipality, in m² (additive). |
| `is_sliver` | `is_sliver` | `e_lasca` | `load_deter()`, `load_degrad()`, `load_sigmine()`, `load_ibama()` | `TRUE` when `intersection_area_m2 < 1000` or `< 0.001 * source_area_m2`; `NA` for unmatched rows. |
| `muni_divergent` | `muni_divergent` | `divergencia_municipio` | `load_deter()`, `load_ibama()` | `TRUE` when the overlay municipality differs from the source-declared municipality; `NA` when either is missing. |

### Source-specific notes

| Source | Municipality at the source? | Path | Polygon identifier | Deviations from the standard |
|---|---|---|---|---|
| DETER Amazon and Cerrado | Declared (`GEOCODIBGE`), on polygons INPE already cut by its own boundaries | `municipal_overlay()` | `alert_id` = source `FID` | Source polygon is an INPE alert–municipality part; adds `code_muni_source`, `muni_divergent` |
| DETER Pantanal and non-forest | No | `municipal_overlay()` | `alert_id` = source `UUID` | None |
| DEGRAD | No | `municipal_overlay()` | `source_feature_id` (year + row) | `area` kept alongside `intersection_area_m2` |
| SIGMINE (`geo_level = "municipality"`) | No | `municipal_overlay()` | `PROCESSO` (unioned per process) | `area_m2` (declared) kept separately |
| IBAMA (`embargoed_areas`) | Declared (`COD_MUNICIPIO`) | 3-tier: `municipal_overlay()` -> point-in-polygon -> `COD_MUNICIPIO` | `ibama_row_id` | Adds `code_muni_source`, `muni_divergent`, `muni_method` |

- **DETER:** `deter_amz` and `deter_cerrado` are published already cut by INPE's own municipal boundaries: each source row is the part of an alert inside one municipality, with its IBGE code in `GEOCODIBGE`, and nothing links the parts of one alert (no `UUID` or `AREATOTKM`). The source polygon is therefore that part: `source_area_m2` is its area, and cutting it with the package's mesh splits it only where INPE's boundaries and the mesh disagree. `alert_id` is the source `FID`, unique per row but shaped like `10000_hist` or `9_curr` (a partition of INPE's database), so it may change when INPE moves an alert to its historical partition. `deter_pantanal` and `deter_non_forest` publish whole alerts with a `UUID`, used as `alert_id`, and declare no municipality.
- **DEGRAD:** Annual shapefiles (2007–2016), harmonized per year to SIRGAS 2000 (EPSG:4674) before binding and overlay: 2007–2009 carry no CRS and are assigned an assumed SAD69 geographic CRS (`+proj=longlat +ellps=aust_SA +towgs84=-66.8700,4.3700,-38.5200,0.0,0.0,0.0,0.0 +no_defs`) before transformation to SIRGAS 2000; 2010–2014 embed SAD69 (EPSG:4618) and are likewise transformed to SIRGAS 2000; 2015–2016 are already in SIRGAS 2000.
- **SIGMINE:** Polygons of the same `PROCESSO` are unioned before `municipal_overlay()`; `geo_level = "state"` returns source attributes without overlay.
- **IBAMA (`embargoed_areas`):** Reads IBAMA's open-data CSV (`termo_de_embargo.csv`, `;`-delimited, UTF-8). Across 117,609 rows, 51.5% (60,517) have WKT polygons (`GEOM_AREA_EMBARGADA`, EPSG:4674), repaired individually inside `tryCatch()`. Of the 57,092 rows without WKT, 66.1% (37,735) have valid `NUM_LONGITUDE_TAD`/`NUM_LATITUDE_TAD` coordinates and are matched via point-in-polygon (`st_within`) before falling back to `COD_MUNICIPIO`. Every row records `muni_method` (`intersection` / `point` / `declared`), `code_muni_source`, and `muni_divergent`. `collected_fines` and `distributed_fines` remain tabular.

### Validation on real data

All figures below come from one run of the current code with the adopted mesh, on 2026-12-12.

| Source | Input | Output rows | No municipality | Repeated pairs | Pieces > whole |
|---|---|---|---|---|---|
| DETER Amazon | 474,499 alert–municipality parts | 484,797 | 14 | 0 | 0 |
| DETER Cerrado | 137,718 alert–municipality parts | 141,138 | 0 | 0 | 0 |
| DETER Pantanal | 24,549 alerts | 25,062 | 2 | 0 | 0 |
| DETER non-forest | 97,432 alerts | 99,301 | 0 | 0 | 0 |
| DEGRAD 2007–2016 | 227,218 polygons | 231,599 | 34 | 0 | 0 |
| SIGMINE active | 262,655 processes | 333,591 | 2,245 | 0 | 0 |
| SIGMINE inactive | 652,943 processes | 849,111 | 10,490 | 0 | 0 |

"Pieces > whole" counts source polygons whose pieces add up to more than `source_area_m2` by over 0.1%, the symptom of double counting.

Declared vs. mesh municipality (`muni_divergent`), DETER Amazon and Cerrado:

| Source | Output rows | Divergent rows | Of them slivers | Divergent area | Share of the area |
|---|---|---|---|---|---|
| DETER Amazon | 484,797 | 18,421 | 2,684 | 5,131 km² | 1.89% |
| DETER Cerrado | 141,138 | 4,436 | 1,625 | 301 km² | 0.61% |

Almost all of the divergent area is in pieces that are not slivers: for these rows, INPE's boundary and IBGE's 2020 boundary put a real part of the alert in different municipalities. This is why the declared municipality is kept apart instead of being used.

### Known limitations

- Boundary-edge slivers (`< 1,000 m²` or `< 0.1%` of `source_area_m2`) are flagged with `is_sliver = TRUE` rather than dropped; users counting events per municipality should filter `!is_sliver`.
- The municipal mesh is IBGE's 2020 mesh for every year: municipalities created or split at other dates are not followed (see the Municipal mesh section).

### Adding a new vector source

1. Ensure the `sf` object has a defined CRS and a unique non-missing ID column.
2. Call `municipal_overlay()`. If the source declares a municipality, keep it as `code_muni_fonte` and add `muni_divergent` with `municipal_divergence()`.
3. Keep any source-declared area/production column separate and never apportion it.

---

## Part 2 — Raster sources

### Rules

1. **One row per municipality × period.** Output is a tabular panel (no repeated geometry).
2. **Fractional cell weights.** Cells cut by a municipal boundary contribute proportionally to the fraction of cell area inside each municipality (`weights = TRUE`).
3. **Aggregation matches variable type.** Extensive variables (area) are summed; intensive variables (temperature, precipitation) use weighted means.
4. **No missing border municipalities.** Download bounding boxes are derived from `sf::st_bbox()` of the target mesh.

### Architecture

Shared raster extraction helpers live in `R/raster_overlay.R`:

- `raster_municipal_extract(raster, municipalities, fun = c("sum", "mean"), weights = TRUE, na.rm = TRUE)`: transforms `municipalities` to `terra::crs(raster)`, runs `terra::extract(..., weights = TRUE)`, and joins values back to `municipalities` explicitly by `ID`.
- `raster_cell_shares(raster, municipalities)`: runs `terra::extract(..., cells = TRUE, exact = TRUE)` and returns `code_muni`, `cell_id`, and `cell_share`.

### Step by step

1. Load `geo_municipalities.rds` and filter to the target region (e.g., Legal Amazon).
2. Derive the download bounding box from `sf::st_bbox()` (when applicable, as in `load_climate()`).
3. Build class masks / aggregate blocks if required (`PRODES` only).
4. Compute cell areas (`terra::cellSize(..., unit = "km")` for `PRODES`) or extract directly (`TerraClimate`).
5. Run `raster_municipal_extract()` (`fun = "sum"` for `PRODES`, `fun = "mean"` for `TerraClimate`) and join by `ID`.

### Projection

Extraction runs in the **native CRS of each raster** (geographic WGS84/SIRGAS 2000), transforming `municipalities` to match `terra::crs(raster)`. For `PRODES`, cell areas are computed on the ellipsoid in `km²` via `terra::cellSize(df, unit = "km")`.

### Standard columns

- **PRODES:** `code_muni`, `name_muni`, `year`, and `<dataset>_km2` (as a `units` object in `km²`, unlike the plain-numeric `m²` vector standard).
- **TerraClimate:** `municipality_code` (`cod_municipio`), `municipality` (`municipio`), `date`, and `<dataset>` in native units; `raw_data = TRUE` returns `code_muni`, `cell_id`, and `cell_share`.

### Source-specific notes

| Source | Resolution | Variable type | Aggregation | Boundary rule | Output unit |
|---|---|---|---|---|---|
| PRODES | 30 m (aggregated to ~1.2 × 0.6 km blocks) | Area (extensive) | Sum | Block fraction (`weights = TRUE`) | `km²` (`units`) |
| TerraClimate | 1/24° (~4.6 km) | Mean (intensive) | Weighted mean | Cell fraction (`weights = TRUE`) | Native variable unit |

- **PRODES (`load_prodes()`):** filters `geo_municipalities.rds` to Legal Amazon (`legal_amazon == 1`) before `raster_municipal_extract()`. Coarsens binary masks with `terra::aggregate(fact = c(40, 20), fun = "mean")` before `terra::cellSize()`. Reference `year` runs from **August of the previous year to July of the indicated year**. Mapped annual increments differ from INPE's official PRODES rate (which adjusts for cloud cover; obscured deforestation appears in later years or in `residual_deforestation`).
- **TerraClimate (`load_climate()`):** computes the download bounding box from `sf::st_bbox()` of the target mesh (+0.05° buffer) and extracts monthly weighted means without `aggregate()`.

### Comparison with vector overlay (pros and cons)

| Aspect | Raster (`terra::extract()`) | Vector (`municipal_overlay()`) |
|---|---|---|
| Unit of observation | Municipality × period (already aggregated) | Polygon × municipality pair |
| Source format | GeoTIFF / NetCDF raster | Vector polygons (`.shp` / WKT) |
| Spatial operator | `terra::extract(..., weights = TRUE)` | `sf::st_intersection()` + `st_collection_extract()` |
| Area / value calculation | `terra::cellSize()` in `km²` (`units`) for PRODES; weighted mean for TerraClimate | IBGE Albers `sf::st_area()` in `m²` (plain numeric) |
| Boundary handling | Fractional block/cell weights across borders | Exact geometric clip + `is_sliver` flag |
| Geometry in output | Dropped (clean tabular panel) | Optional / source-dependent |

**Pros and cons of keeping PRODES on the raster (`terra::extract()`) path:**
- **Pros:** returns a clean, additive municipality–year panel with no non-additive `source_area_m2` column; uses one pipeline across all 6 PRODES classes; automatically benefits from the overlap-free municipal mesh.
- **Cons:** loses polygon-level identifiers (`uuid`) and event counts; block coarsening (`fact = c(40, 20)`) introduces a boundary approximation (~1.2 × 0.6 km blocks) compared to native vector polygons; reports areas in `km²` (`units`) rather than plain `m²`; writes large temporary raster files to disk during full-resolution processing.

### Validation on real data

- **PRODES:** municipal sums across Legal Amazon municipalities match the raster class totals up to boundary block-fraction approximations; filtering `legal_amazon == 1` before `extract()` eliminates edge artifacts outside the Legal Amazon.
- **TerraClimate:** `cell_share` sums to `1` per cell across interior municipalities (and `< 1` along coastlines and international borders).

### Known limitations

- **PRODES block aggregation:** `terra::aggregate(fact = c(40, 20))` groups 30 m pixels into ~1.2 × 0.6 km blocks before `extract()`, assuming uniform deforestation within boundary blocks.
- **PRODES units:** output is `km²` (`units`) rather than plain `m²`.
- **TerraClimate resolution:** ~4.6 km cells exceed the area of the smallest Brazilian municipalities, which receive fractional cell weights.

### Adding a new raster source

1. Choose `fun = "sum"` for extensive quantities (area, counts) or `fun = "mean"` for intensive quantities (temperature, indices).
2. Avoid `terra::aggregate()` unless memory/runtime requires it, and document any coarsening factor.
3. Call `raster_municipal_extract()` (and `raster_cell_shares()` if exposing cell-level weights).

---

## Municipal mesh

All spatial operations use `data-raw/geo_municipalities.rds`: IBGE's 2020 municipal mesh (5,570 municipalities; see `data-raw/build_geo_municipalities.R` and `data-raw/build_sysdata.R`), simplified with shared topology at a 100 m tolerance so neighbouring municipalities share a single boundary line without overlaps.

The same 2020 mesh is used across all years (for data from 2007 onward). Municipalities created after 2020 do not exist in the mesh, and for years before a municipality in the 2020 mesh was created, area in its territory falls in that newer municipality rather than the municipality it was split from (for example, Mojuí dos Campos, PA, installed in 2013 after splitting from Santarém, receives area from earlier years under the 2020 mesh). Users building long panels across municipal boundary changes should consider aggregating to IBGE's *Áreas Mínimas Comparáveis* (AMC).

### Choice of mesh

| Metric | `geobr` simplified (`simplified = TRUE`) | Unsimplified | Topology-preserving simplified (adopted) |
|---|---|---|---|
| File size | 15 MB | 205 MB (above GitHub's 100 MB file limit) | 14.7 MB |
| Overlapping neighbour pairs | 13,642 of 16,284 | 0 | 0 of 16,472 |
| Overlapped area | 1,115 km² | 0 | 0 |
| Gaps between municipalities | not measured | 0 | 0 |
| SIGMINE active: area counted in two municipalities | 239.7 km² | 0 | 0 |
| Municipal area vs. unsimplified: median / max difference | not measured | — | 0.04% / 2.5% |

`geobr`'s simplified mesh simplifies each municipality on its own, so the two sides of a shared boundary become two different lines that cross: a polygon lying where they overlap is counted in both municipalities. The adopted mesh simplifies each shared boundary once, so neighbours keep one common line: no overlaps and no gaps, at the size of the `geobr` simplified file.

Gaps are measured as interior holes of the union of all municipalities. The union of the adopted mesh covers 8,497,323 km², 47 km² more than the unsimplified one (8,497,276 km²); the difference lies on the outer edge (coast and international border), where the simplification moves the line. Because there are no gaps, the part of a source polygon outside every municipality (0.7% of SIGMINE active area) lies outside the area the mesh covers, not between municipalities.

### Error per municipality

The simplification moves a boundary by up to 100 m, which is of the order of the smallest source polygons (DETER's minimum mapped area is about 3 ha). To check that this does not hide a large error in some municipalities, each source was overlaid with both the adopted and the unsimplified mesh, and the area attributed to each municipality was compared.

| | DEGRAD (2007, 2010, 2016) | SIGMINE active |
|---|---|---|
| Municipalities with area | 599 | 5,419 |
| Area attributed to a different municipality | 0.015% | 0.017% |
| Relative difference per municipality: median | 0.016% | 0.070% |
| p90 | 0.37% | 0.71% |
| p99 | 3.0% | 5.6% |
| max | 13.2% | 164% |
| Municipalities above 1% / above 5% | 22 / 2 | 410 / 65 |
| Absolute difference per municipality: median | 0.005 km² | 0.08 km² |
| p99 | 0.29 km² | 0.87 km² |
| max | 0.53 km² | 4.8 km² |

"Area attributed to a different municipality" is half the sum, over municipalities, of the absolute difference between the two meshes, divided by the total. Large relative differences occur only where a municipality receives very little area: the SIGMINE maximum is Anori (AM), with 0.008 km² on the unsimplified mesh and 0.021 km² on the adopted one, and 2 municipalities with under 0.005 km² get no area at all on the adopted mesh. Where a municipality receives a meaningful area, the difference is small: the largest absolute difference, 4.8 km² in Rio Maria (PA), is 0.11% of its 4,275 km². Per-municipality results for a municipality with very little area should be read with this in mind.

## References

- IBGE (2025). *Malha Municipal Digital e Áreas Territoriais 2024 — Notas Metodológicas 01/2025*, Appendix B (Albers Equal-Area Conic parameters).
- INPE / TerraBrasilis. *PRODES — Projeto de Monitoramento do Desmatamento na Amazônia Legal por Satélite*.
- IBAMA. *Dados Abertos — Termos de Embargo* (`termo_de_embargo.csv`).
- Climatology Lab. *TerraClimate: Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces*.
