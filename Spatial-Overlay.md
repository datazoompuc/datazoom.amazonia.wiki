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
5. **Source-declared cuts vs. package mesh.** When a source publishes its polygons already cut by municipality (`DETER` Amazon and Cerrado), the source's cut is kept via `municipal_fields_from_code()`. Otherwise, polygons are cut against `geo_municipalities.rds` via `municipal_overlay()`.

### Architecture

Both vector helpers live in `R/municipal_overlay.R`:

- `municipal_overlay(polygons, municipalities, id_column)`: clips `polygons` against `municipalities`, computes `source_area_m2`, `intersection_area_m2`, and `is_sliver`, and preserves unmatched polygons.
- `municipal_fields_from_code(pieces, municipalities, code_muni)`: projects pre-cut pieces to IBGE Albers, attaches municipality fields by `code_muni`, and computes `intersection_area_m2` (`source_area_m2 = NA_real_`, `is_sliver = NA`).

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
- **Datum:** `+towgs84=0,0,0` binds the SIRGAS 2000 / GRS80 datum so inputs in other datums (such as SAD69 in `DEGRAD` 2007–2014) are transformed automatically.
- **CRS string:** written as a proj4 string because EPSG:10857 (registered in 2025) is not yet recognized by all PROJ versions in use.

### Standard columns

| Column (`language = "eng"`) | `language = "pt"` | Content |
|---|---|---|
| `source_area_m2` | `area_fonte_m2` | Area of the whole polygon, in m² (not additive across municipalities). |
| `intersection_area_m2` | `area_intersecao_m2` | Area of the piece inside the row's municipality, in m² (additive). |
| `is_sliver` | `e_lasca` | `TRUE` when `intersection_area_m2 < 1000` or `< 0.001 * source_area_m2`; `NA` for unmatched rows or `municipal_fields_from_code()`. |
| `municipality_code` | `cod_municipio` | 7-digit IBGE code (`NA` if unmatched). |

### Source-specific notes

| Source | Municipality at the source? | Path | Polygon identifier | Deviations from the standard |
|---|---|---|---|---|
| DETER Amazon and Cerrado | Yes (`GEOCODIBGE`) | `municipal_fields_from_code()` | `alert_id` = source row | `source_area_m2` missing |
| DETER Pantanal and non-forest | No | `municipal_overlay()` | `alert_id` = source row | None |
| DEGRAD | No | `municipal_overlay()` | `source_feature_id` (year + row) | `area` kept alongside `intersection_area_m2` |
| SIGMINE (`geo_level = "municipality"`) | No | `municipal_overlay()` | `PROCESSO` (unioned per process) | `area_m2` (declared) kept separately |
| IBAMA (`embargoed_areas`) | Declared (`COD_MUNICIPIO`) | 3-tier: `municipal_overlay()` -> point-in-polygon -> `COD_MUNICIPIO` | `ibama_row_id` | Adds `code_muni_source`, `muni_divergent`, `muni_method` |

- **DETER:** `deter_amz` and `deter_cerrado` are published pre-cut by INPE (`GEOCODIBGE`) without a shared alert ID across pieces, so `source_area_m2` is `NA`. `deter_pantanal` and `deter_non_forest` carry no municipality and go through `municipal_overlay()`.
- **DEGRAD:** Annual shapefiles (2007–2016; 2007–2009 lack a `.prj` and are assigned SIRGAS 2000 / EPSG:4674; 2010–2014 are in SAD69 / EPSG:4618).
- **SIGMINE:** Polygons of the same `PROCESSO` are unioned before `municipal_overlay()`; `geo_level = "state"` returns source attributes without overlay.
- **IBAMA (`embargoed_areas`):** Reads IBAMA's open-data CSV (`termo_de_embargo.csv`, `;`-delimited, UTF-8). Across 117,609 rows, 51.5% (60,517) have WKT polygons (`GEOM_AREA_EMBARGADA`, EPSG:4674), repaired individually inside `tryCatch()`. Of the 57,092 rows without WKT, 66.1% (37,735) have valid `NUM_LONGITUDE_TAD`/`NUM_LATITUDE_TAD` coordinates and are matched via point-in-polygon (`st_within`) before falling back to `COD_MUNICIPIO`. Every row records `muni_method` (`intersection` / `point` / `declared`), `code_muni_source`, and `muni_divergent`. `collected_fines` and `distributed_fines` remain tabular.

### Validation on real data

| Source | Input | Output rows | No municipality | Repeated pairs | Pieces > whole |
|---|---|---|---|---|---|
| DETER Amazon | 473,414 rows | 473,414 | 0 | 0 | n/a |
| DETER Cerrado | 137,268 rows | 137,268 | 0 | 0 | n/a |
| DETER Pantanal | 24,545 alerts | 25,058 | 2 | 0 | 0 |
| DETER non-forest | 97,375 alerts | 99,241 | 0 | 0 | 0 |
| DEGRAD 2007–2016 | 227,218 polygons | 231,599 | 34 | 0 | 0 |
| SIGMINE active | 262,446 processes | 333,329 | 2,245 | 0 | 0 |
| SIGMINE inactive | 652,902 processes | 849,055 | 10,490 | 0 | 0 |

### Known limitations

- Boundary-edge slivers (`< 1,000 m²` or `< 0.1%` of `source_area_m2`) are flagged with `is_sliver = TRUE` rather than dropped; users counting events per municipality should filter `!is_sliver`.
- The municipal mesh is IBGE 2020 for all years (including 2007–2019); areas before 2013 fall into municipalities created later (e.g., Mojuí dos Campos–PA).

### Adding a new vector source

1. Ensure the `sf` object has a defined CRS and a unique non-missing ID column.
2. Call `municipal_overlay()` (or `municipal_fields_from_code()` if pre-cut by the source).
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

All spatial operations use `data-raw/geo_municipalities.rds`: IBGE's 2020 municipal mesh, simplified with shared topology (`data-raw/build_geo_municipalities.R`) so neighbouring municipalities share a single boundary line without overlaps.

| Metric | Unsimplified mesh | Topology-preserving simplified mesh (adopted) |
|---|---|---|
| File size | 205 MB | 14.7 MB |
| Overlapping neighbour pairs | 0 | 0 of 16,472 |
| Overlapped area | 0 | 0 |
| SIGMINE active: area double-counted | 0 | 0 |
| Median municipal area difference vs. unsimplified | — | 0.04% (max 2.5%) |

## References

- IBGE (2025). *Malha Municipal Digital e Áreas Territoriais 2024 — Notas Metodológicas 01/2025*, Appendix B (Albers Equal-Area Conic parameters).
- INPE / TerraBrasilis. *PRODES — Projeto de Monitoramento do Desmatamento na Amazônia Legal por Satélite*.
- IBAMA. *Dados Abertos — Termos de Embargo* (`termo_de_embargo.csv`).
- Climatology Lab. *TerraClimate: Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces*.
