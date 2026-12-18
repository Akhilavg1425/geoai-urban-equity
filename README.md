# GeoAI Urban Equity Analyzer: Madison, WI

**[Live demo](https://akhilavg1425.github.io/geoai-urban-equity/)** · Geog 573 (Advanced Geocomputing and Geospatial Big Data Analytics), UW–Madison, 2026

![Summary figure from the notebook](images/summary_dashboard.png)

## Question

Do AI scores that rate neighborhoods from street photos measure real conditions, or do they mostly track wealth and race? Perception models like these are proposed for property valuation, insurance and city planning. If they encode demographics, they can repeat old patterns of disinvestment.

## What this repo contains

- `notebooks/geoai_neighborhood_equity.ipynb`: the full pipeline, from tract data and road-network sampling to segmentation features, a Neighborhood Quality Index (NQI), correlation and OLS tests, a bias index and Folium maps.
- `index.html`: an interactive Leaflet dashboard of five Madison neighborhoods (the live demo).
- `outputs/maps/`: three Folium maps exported by the notebook ([AI composite](https://akhilavg1425.github.io/geoai-urban-equity/outputs/maps/map_ai_composite.html), [NQI](https://akhilavg1425.github.io/geoai-urban-equity/outputs/maps/map_nqi.html), [income vs AI score](https://akhilavg1425.github.io/geoai-urban-equity/outputs/maps/map_income_vs_ai.html)).
- `images/`: figures exported from the notebook.

## Important: demonstration data

The notebook runs in demonstration mode. Tract attributes, Mapillary image records, segmentation pixel fractions and perception scores are generated inside the notebook (the cells marked `# Simulate …`). This lets the whole pipeline run without API keys or a GPU. The production code paths it describes (`src/census_fetch.py`, `src/mapillary_fetch.py`, Segformer inference) are not included here. Read the results below as a test of the method, not as findings about Madison.

## Methods

1. **Sampling.** 8 points per tract along the OpenStreetMap drive network.
2. **Imagery.** Nearest Mapillary image within 80 m of each point.
3. **Segmentation.** Segformer (Cityscapes classes) gives pixel fractions for vegetation, sidewalk, sky, cars, buildings and road.
4. **NQI.** z(vegetation) + z(sidewalk) + 0.5·z(sky) − 0.5·z(car), averaged by tract.
5. **Perception scores.** Place Pulse–style safety, walkability, greenery and building-condition scores combined into a weighted composite.
6. **Bias tests.** Pearson and Spearman correlations against ACS income, % people of color, home value and education, plus a crime-based safety measure. OLS of NQI on demographics. Bias index = |r(AI, income)| − |r(actual safety, income)|.

## Results (demonstration run, n = 8 neighborhoods)

- AI composite × median income: r = +0.91 (p = 0.002)
- AI composite × % people of color: r = −0.96 (p < 0.001)
- AI safety × crime-based safety: r = +0.68 (p = 0.06, not significant)
- Bias index: +0.21
- OLS of NQI on income, % POC and education: R² = 0.94, but no coefficient is significant at p < 0.05

In this run, AI scores follow income and race more closely than they follow the safety measure. With eight neighborhoods and simulated scores, this does not show that real perception models behave this way in Madison. The next step would be to run the full pipeline on real Mapillary imagery across all Dane County tracts.

![NQI choropleth](images/nqi_choropleth.png)

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/geoai_neighborhood_equity.ipynb
```

The notebook runs top to bottom in about a minute on a laptop. Figures and Folium maps are written to the working directory. To open the dashboard, open `index.html` in a browser (it loads Leaflet and the CARTO basemap from the web).

## Tools

Python (pandas, GeoPandas, Shapely, SciPy, statsmodels, PySAL/esda, seaborn, Folium), Leaflet, JavaScript, HTML/CSS.

## Team and credits

- **Akhila Vattaluri Gangireddigari:** data collection plan (Census ACS, Mapillary, OpenStreetMap), image sampling, Segformer feature extraction and NQI, the perception vs. equity comparison, statistical analysis (Pearson, Spearman, OLS), Folium maps and the HTML dashboard.
- **Aradhya Gupta:** TIGER/Line boundary download, choropleth maps of Madison in the notebook, and the first half of the class presentation.

Course: Geography 573, University of Wisconsin–Madison, taught by Prof. Song Gao. Basemap © OpenStreetMap contributors © CARTO.
