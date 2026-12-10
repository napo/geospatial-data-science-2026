# Geospatial Analysis and Representation for Data Science

**University of Trento — Academic Year 2026/2027**  
Teaching materials by Maurizio Napolitano

How do we turn spatial data into meaningful information?

This course explores how to find, inspect, integrate, analyse and represent geospatial data. Practical examples introduce spatial concepts through Python notebooks, maps and discussion.

The focus is on understanding the data: their origin, structure, coordinate reference system, quality and limitations. AI-assisted coding is used critically: generated code and results must be inspected, explained and checked.

## Lecture schedule

Maurizio Napolitano’s lectures take place on Fridays, with four hours per session.

The schedule describes the main themes. Some practical activities continue across sessions.

| Date | Topic | Slides |
|---|---|---|
| 16 October 2026 | Understanding and Inspecting Spatial Data | [Slides](https://docs.google.com/presentation/d/e/2PACX-1vT6BpGAjXPvI5jgWpVdxIuoSVUgEuXL5tOcJC5YqMqF7_nIr5AmzDCEU2UxjpjQESzv2XKuP4oBHRva/pub?start=false&loop=false&delayms=3000) |
| 23 October 2026 | Integrating Data through Spatial Relationships | |
| 30 October 2026 | Spatial Data Sources, OpenStreetMap and Network Analysis | [Slides](https://docs.google.com/presentation/d/e/2PACX-1vSOzuO4VBASctsQpIUxo6zH_w-GnEH8mYzKieVo7vsLFq8obJE8l9x3JTqnjj3iRzCYk5YGxxkR5yMp/pub?start=false&loop=false&delayms=3000) |
| 6 November 2026 | From Routes to Movement and Raster Analysis | |
| 13 November 2026 | From Analysis to Maps and Web Publishing | |

## Additional slides

- [Cartographic choices, thematic maps and web formats](https://docs.google.com/presentation/d/1vlsa7tRsxwf_-Gg1jHKh8QUgeKC_izPLh9F8S7mYW08/edit).
- [Final exam project: requirements and suggested topics](https://docs.google.com/presentation/d/1COlPyOAnK_3L0R_O7n3DcZ9AD6VURVkbASiGY_46Cmo/edit).

## Notebooks

The notebooks follow the practical activities. They are not in a one-to-one relationship with the lectures.

| Notebook | Main topics |
|---|---|
| [01 — Geospatial Vector Data](code/01_geospatial_vector_data_2026.ipynb) | Geometries, attributes, coordinate reference systems and inspecting spatial datasets. |
| [02 — Inspecting and Transforming Spatial Data](code/02_exercise_lecture_gis_introduction_2026.ipynb) | Practical exercises on reading data, transforming coordinates and converting formats. |
| [03 — Spatial Relationships and Operations](code/03_spatial_relationships_and_operations_2026_pharmacies.ipynb) | Spatial predicates, joins and overlays, using administrative boundaries and pharmacies. |
| [04 — Retrieving Spatial Data and Understanding Sources](code/04_retrieving_spatial_data_2026.ipynb) | Downloading data, accessing web services, geocoding and comparing official sources with OpenStreetMap. |
| [05 — Distance, Networks and Accessibility](code/05_distance_networks_accessibility_2026.ipynb) | Straight-line and network distances, walking networks, shortest paths and accessibility, starting from Sanbapolis and BUC. |
| [06 — Routing and Map Matching with GraphHopper](code/06_graphhopper_map_matching_2026.ipynb) | OpenStreetMap PBF extracts, routing and matching GPS observations to a network. |
| [07 — GPX and Movement Analysis with MovingPandas](code/07_gpx_movingpandas_incident_2026.ipynb) | Reconstructing a journey from recorded positions: timestamps, sampling intervals, speed, stops and changes in movement. |
| [08 — Raster Data: Terrain, Vegetation and Surface Temperature](code/08_raster_pixels_indicators_2026.ipynb) | Understanding raster grids, analysing visibility from Sardagna and deriving indicators from satellite observations. |
| [09 — Cartographic Choices and Visual Explanation](code/09_cartographic_choices_and_visual_explanation_2026.ipynb) | Point overlap, hexagonal aggregation, density estimates, clustering and choosing a representation. |
| [10 — Thematic Maps and Comparison](code/10_thematic_maps_and_comparison_2026.ipynb) | Municipal indicators, counts and density, classification, colours, labels and comparison across dates. |
| [11 — Web Tiles, Vector Tiles and 3D Terrain](code/11_web_tiles_vector_tiles_and_3d_terrain_2026.ipynb) | AGEA orthophotos, WMS and WMTS, XYZ and TMS, vector styling, COG, PMTiles and terrain visualisation. |

## Working with the notebooks

Open the notebooks in Jupyter or Google Colab and run the cells in order. Installation and data access instructions are provided within each notebook. Some notebooks also include AI prompts to help reproduce individual steps. Inspect the generated code and check its output before using it.

The notebooks are learning activities, not templates to copy unchanged for the final project.

Before interpreting an output, check:

- Where do the data come from, and when were they collected?
- What does each feature, observation or pixel represent?
- Which coordinate reference system and measurement units are used?
- Are there missing values, duplicate records or suspicious coordinates?
- Which assumptions does the analysis introduce?
- What can the result support, and what remains uncertain?

For movement data, distinguish recorded observations from inferred events. For satellite comparisons, consider acquisition dates, cloud cover, spatial resolution and processing choices.

## Final exam project

The final assessment is an **individual project** answering a geographical research question. You may replicate an existing study in a different geographical context, using relevant literature to frame the question.

Submit three connected outputs:

- A **report**, as a PDF or notebook, explaining the question, data, analysis, map design, interpretation and conclusions.
- At least one **interactive web map** that helps readers investigate the results.
- **Code and instructions** that allow the work to be reproduced, including library versions and data access or preparation steps.

Use at least two independent data sources and explain why their integration is needed. A basemap provides context; it does not count as an independent analytical source.

The report should explain:

- What each observation represents, the geographical and temporal coverage, missing values and other data limitations.
- How the data were acquired, cleaned, transformed and integrated, including exclusions and unmatched records.
- Why the chosen spatial units, indicators, methods and parameters fit the research question.
- Whether a relevant change in scale, threshold or assumption changes the conclusions.
- Why the maps use particular symbols, colours and class boundaries, and how they show missing or uncertain values. Compare two representations of one result and justify the final choice.
- What the findings support, what remains uncertain and what additional evidence would be needed for stronger claims.

### Suggested topics

The project slides provide six starting proposals and links to data sources:

1. Fuel prices and local alternatives.
2. Public charging and territorial inequalities.
3. Food businesses and neighbourhood inequalities.
4. Industrial facilities and nearby communities.
5. Access to healthcare.
6. Visibility from streets, using terrain and surface models.

**Students may propose other topics. Alternative topics must be agreed with the lecturers well before submission.** Contact us early to discuss the question, available data and planned analysis.

The proposed questions leave the choice of analytical methods to the student. Select suitable methods from the course and explain their assumptions and limitations.

### Use of generative AI

Generative AI tools, including LLM-based chatbots, are allowed. If you use them, the written report must include a **detailed declaration specifying exactly how they were used and for which purposes**.

Identify the tools, the tasks and the affected parts of the work. Explain what you retained, changed or rejected, and how you checked the code, extracted data, claims and references. You remain responsible for understanding and verifying the submitted work.

## Publishing a map or dashboard

The publishing exercise takes an analysis from a notebook to a static web page. The notebook generates the HTML and supporting files; GitHub Pages serves them without running Python.

For a project organised with a `docs/` folder:

1. Generate `docs/index.html` and any relative data or asset files from the notebook.
2. Upload the complete `docs/` folder to your project repository, preserving its internal paths.
3. Open **Settings → Pages → Deploy from a branch**.
4. Select **main** and **/docs**, then save.
5. Open the URL GitHub provides after deployment and check the exported page and its interactions.

To update the site, rerun the analysis and export, then commit the regenerated files. Interactive dashboards must export the required browser-side behaviour; Python callbacks need a running Python service and do not execute on GitHub Pages.

[GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Repository contents

- [`code/`](code/) — teaching notebooks.
- [`data/`](data/) — datasets and supporting files used in the exercises.
- [`data/raster_2024_2026/`](data/raster_2024_2026/) — raster data and metadata for the satellite examples.

The year in the repository name identifies the course edition. Individual datasets may refer to different observation periods.

## Data sources and documentation

Sources and dataset-specific links are provided in the notebooks.

Main resources include:

- [ISTAT](https://www.istat.it/) — administrative boundaries and statistical data.
- [Trentino Open Data](https://dati.trentino.it/) — local public datasets.
- [APSS pharmacy dataset](https://servizi.apss.tn.it/opendata/FARM001.csv) — pharmacies in Trentino.
- [OpenStreetMap](https://www.openstreetmap.org/) — collaboratively maintained geographic data.
- [Geofabrik downloads](https://download.geofabrik.de/) — regional OpenStreetMap extracts.
- [Mapterhorn](https://mapterhorn.com/) — tiled elevation data.
- [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/) — access to Copernicus satellite data.
- [USGS Landsat](https://www.usgs.gov/landsat-missions) — Landsat imagery and documentation.

Software documentation:

- [GeoPandas](https://geopandas.org/)
- [OSMnx](https://osmnx.readthedocs.io/)
- [GraphHopper](https://github.com/graphhopper/graphhopper)
- [MovingPandas](https://movingpandas.org/)
- [Rasterio](https://rasterio.readthedocs.io/)
- [WhiteboxTools](https://www.whiteboxgeo.com/manual/wbt_book/intro.html)
- [Panel](https://panel.holoviz.org/) — composing dashboards and tables.
- [Bokeh](https://docs.bokeh.org/) — interactive plots and browser callbacks.
- [Axis Maps guide](https://www.axismaps.com/guide) — cartographic design.

## Attribution

Datasets retain their original licences and attribution requirements. Refer to the source documentation before reusing or redistributing them.

OpenStreetMap data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

