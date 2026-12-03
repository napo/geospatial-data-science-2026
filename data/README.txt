RASTER EXERCISE DATA — TRENTO 2024–2026

Unzip in the notebook working directory: the archive creates data/raster_2024_2026/.
For GitHub, upload the raster_2024_2026 folder INTO the existing data folder of napo/geospatial-data-science-2026. The resulting URL path must be data/raster_2024_2026/catalog.json. The notebook downloads those files over HTTP once published; before publication it can use the extracted local files.

One same-date optical/thermal pair per year:
2024: Sentinel-2 and Landsat on 31 July 2024.
2025: Sentinel-2 and Landsat on 12 August 2025.
2026: Sentinel-2 and Landsat on 15 August 2026.
Read the original STAC descriptions for exact acquisition times. Same date does not mean same instant or identical spatial support.

Files in each year folder:
- s2_B02/B03/B04/B08.tif: original-value optical band crops.
- s2_SCL.tif: original categorical quality layer crop.
- sentinel_item.json and sentinel_product_metadata.xml: original metadata.
- sentinel_calibration.json: quantification and per-band DN offsets read from that XML.
- landsat_lwir11.tif: original-value Level-2 surface temperature crop.
- landsat_qa_pixel.tif: QA_PIXEL flags for clouds, shadows, snow and fill.
- landsat_st_qa.tif: ST_QA estimated temperature uncertainty, NOT QA_PIXEL flags.
- landsat_item.json: original metadata describing those assets.
- raster_sources.json: source URLs, operation and checksums.
- selection.json: acquisition selection and local coverage record.
- ndvi.tif and lst_celsius.tif: derived teaching products; values and masks can be recalculated by notebook 08 or generate_indicators.py.

All crops retain original stored values, cell spacing, CRS and transform for their crop extent. No synthetic measurements are included. Bounding box: 11.08,46.04,11.16,46.09 WGS84.

SOURCE CREDIT
Copernicus Sentinel-2 L2A data, distributed through Microsoft Planetary Computer.
NASA/USGS Landsat Collection 2 Level-2 data, distributed through Microsoft Planetary Computer.
Terrain in the notebook is downloaded separately from Mapterhorn, with its regional attribution. OSM basemaps: OpenStreetMap contributors; HOT style; OpenStreetMap France tiles.

CALCULATIONS
Sentinel reflectance = (DN + BOA_ADD_OFFSET) / BOA_QUANTIFICATION_VALUE, read from original XML. These selected products use offset -1000 and quantification 10000. NDVI uses calibrated B08/B04, finite values and a positive denominator. SCL is resampled by nearest-neighbour; retain classes 4,5,6.
LST Celsius = DN * ST metadata scale + ST metadata offset - 273.15; exclude fill (DN=0) and QA_PIXEL bits 0-5. ST_QA remains an uncertainty estimate and is not used as a cloud bitmask.

NoData in derived rasters is -9999. See derived_summary.json for numerical checks. The observations are snapshots, not annual means or evidence of a climatic trend. Numerical pixel comparisons need common grids, comparable valid support and acquisition-condition assessment.

The HTML maps are display derivatives using fixed legends. Their basemaps require internet access, while the raster overlays are embedded. Original GeoTIFF values remain the analytical data.
