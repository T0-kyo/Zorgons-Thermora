# Thermora

Thermora shows how much fire the long-term satellite record has been missing, and whether the fires in an area are more likely to have been lit by people or by nature.

It was built by Team Zorgons for the NASA Space Apps Challenge, Cairo 2026.

## The problem

NASA has two satellite fire records:

- **MODIS** (Terra and Aqua, since late 2000) has the long history, but its pixels are about 1 km wide, so it misses many small fires such as crop and field burning.
- **VIIRS** (since 2012) has 375 m pixels and sees many of those small fires, but only covers the last decade or so.

Read as one story, the long record undercounts fire, and neither record says who lit a fire.

## What Thermora does

1. **Harmonizes** MODIS and VIIRS detections into one record of fires on a common grid.
2. **Measures the gap**: for each country and year, how many more fires the harmonized record finds than MODIS alone.
3. **Scores human vs natural**: the data science team gives each scored fire a 0 to 1 human-association score with a 95% interval and a confidence level. The app shows the average for an area, never a verdict on a single fire.
4. **Shows it on a 3D globe**: countries, any searched place within a radius, fire activity over the years, a day-by-day calendar, the science team's 2018 to 2024 trend test, and a guided tour.

The app shows real data only. If a value is missing, the interface says "no score" or "unavailable"; it never fills in a placeholder number.

## Repository layout

```
Backend/            ASP.NET Core API (.NET 10) that queries the dataset with DuckDB
  api/
    Controllers/    HTTP routes (DataController)
    Repositories/   SQL queries (DataRepository)
    Services/       DuckDB connection, country catalog, cache, warm-up
    DTOs/           response shapes
    Dockerfile
  TEMB_BACK.md      notes on the latest data-layer changes
frontend/           React + TypeScript + three.js web app
  src/globe/        globe rendering, fire embers, camera moves
  src/ui/           panels, menus, tour
  src/charts/       charts
  src/shared/       API client, types, state
  dev/standin/      local stand-in backend with synthetic data, for testing
Thermora Who lit it.pdf   pitch deck
```

## How it fits together

```
NASA FIRMS (MODIS, VIIRS)
        |
Data engineering: fuse detections into fire records per ~0.01 degree pixel, date and pass
        |                                   -> countries/<Country>.parquet
Data science: human-association score, 95% interval, confidence per fire
        |                                   -> countries/<Country>_human_likelihood.parquet
        |                                   -> Vegetation_Fire_Trend_Analysis_2018_2024.parquet
Cloud storage: the Parquet files above
        |
Backend (ASP.NET Core + DuckDB): reads the Parquet files over HTTPS, joins scores to fires by fire_id,
        |                        aggregates per country, grid cell, place, year and day, caches results
Frontend (React + three.js): globe, panels and charts, deployed as a static site
```

There is no database server. DuckDB reads the Parquet files directly from cloud storage using HTTP range requests, reading only the parts of each file a query needs. The same code can also read the files from a local folder.

## Data

**Fire records** (`countries/<Country>.parquet`, one file per country):

| Column | Meaning |
|---|---|
| `fire_id` | Stable id for a pixel, date and pass |
| `country` | Country with most detections in the pixel |
| `latitude`, `longitude` | Centre of the common ~0.01 degree pixel |
| `date` | Local solar date |
| `daynight` | `D` or `N` pass |
| `modis_detections`, `viirs_detections`, `n_detections` | Detections per sensor and in total |
| `frp_mw` | Fire radiative power (MW) |
| `confidence` | Satellite detection confidence (not the human score) |
| `fire_type` | 0 vegetation, 1 volcano, 2 static land source, 3 offshore. Only vegetation fires (0) are used. |

**Human scores** (`countries/<Country>_human_likelihood.parquet`): `fire_id`, `human_association_score` (0 to 1), `human_association_level`, `ci_lower`, `ci_upper` (95% interval), `confidence_score`, `confidence_level` (Low, Medium, High: confidence in the human score). Not every fire is scored, and not every country has a score file. Countries without one report `hasScores: false` and null scores.

**Trend analysis** (`Vegetation_Fire_Trend_Analysis_2018_2024.parquet`): yearly vegetation fire counts per country for 2018 to 2024 with Sen's slope, trend direction, significance and p-value.

Coverage as served on 20 December 2026: full years 2001 to 2024, about 114.6 million fire observations, for 37 countries:

Angola, China, Croatia, Cuba, Egypt, France, Germany, Greece, Hungary, India, Indonesia, Iran, Iraq, Italy, Japan, Kenya, Kuwait, Libya, Madagascar, Malawi, Malaysia, Maldives, Mali, Mexico, Mozambique, Oman, South Africa, South Sudan, Spain, Sudan, Thailand, Togo, United Arab Emirates, United Kingdom, United States, Yemen, Zambia.

The human-score analysis and the trend analysis exist for 8 of them: Angola, China, Egypt, Greece, Oman, United Kingdom, United States and Yemen. The other 29 have fire counts and the MODIS/VIIRS comparison only.

### Definitions used in the API

- **Fires** are fire records (one per `fire_id`), not raw detections. Border pixels that appear in two country files are counted once.
- **Legacy** fires are those MODIS detected. **Harmonized** fires are all fires from MODIS and VIIRS.
- **Undercount** = (harmonized - legacy) / legacy x 100. It is null when MODIS saw no fire but VIIRS did.
- **Human score** for an area = the average score of its scored fires. The range is the average of those fires' 95% interval bounds, which describes a typical fire's interval rather than a formal interval for the area average.

## API

Base path `/api`, JSON in camelCase. `GET /health` (no prefix) returns `{"status":"Healthy"}`. Swagger UI is at `/swagger`.

| Method and route | Parameters | Returns |
|---|---|---|
| `GET /api/countries` | | Every country: `id`, `name`, `iso3`, `hasScores`, `firstDate`, `lastDate`, and all-years `undercountPct`, `humanScore`, `confidence` counts (null until computed in the background) |
| `GET /api/meta` | | Date range, `firstFullYear`, `lastFullYear`, number of countries and scored countries, `datasetVersion`, `checkedUtc`, `skippedFiles` |
| `GET /api/cells` | `year` (required), `regionId` | 0.5 degree grid cells: `lat`, `lng`, `regionId`, `legacy`, `harmonized`, `human`, `humanLow`, `humanHigh`, `confidence`, `scoredFires`. Up to 3000 cells; each country keeps its busiest cells first. |
| `GET /api/countries/{id}/summary` | `year` | `firesLegacy`, `firesHarmonized`, `totalFires`, `undercountPct`, `weekdayCounts` (Sunday first), `humanScoreLegacy`, `humanScoreHarmonized`, `humanScoreLow`, `humanScoreHigh`, `confidence` counts, `scoredFires`, `hasScores`, `trend` (series, slope, direction, significance, pValue) |
| `GET /api/summary` | `year` | The same for all countries together, without `trend` |
| `GET /api/progress` | `region`, or `lat` + `lng` + `radiusKm` | Fires per year, baseline and recent window averages (`baselineYears`, `recentYears`), `changePct`, `direction` (worse, better, stable), `humanLikelihood` with range, confidence and `scoredFires` |
| `GET /api/daily` | `year`, plus `region` or `lat` + `lng` + `radiusKm` | Fires per day (`date`, `legacy`, `harmonized`), days with fires only |
| `GET /api/day` | `date` (YYYY-MM-DD), plus `region` or `lat` + `lng` + `radiusKm` | Fires on one day |
| `POST /api/catalog/refresh` | | Checks the dataset for new or changed country files now (at most once every 10 seconds) and returns the meta |

Country ids are the file names (`United_States`); the API also accepts `united states` and ISO3 codes (`USA`). An unknown country returns 404; a bad year, date or radius returns 400.

## Getting the data

The dataset is not stored in this repository. To run the backend you need the Parquet files, laid out like this:

```
<data location>/
  countries/
    <Country>.parquet                      fire records, one file per country (required)
    <Country>_human_likelihood.parquet     human scores (only for scored countries)
    _manifest.json                         list of country ids (needed when the files are served over HTTPS)
  Vegetation_Fire_Trend_Analysis_2018_2024.parquet
```

`<Country>` is the country id with underscores for spaces, for example `United_States`. Ask the data team for access to the files, then either:

- copy them to a local folder and set `DataSettings__BaseUrl` to that folder, or
- serve them over HTTPS (for example from cloud storage) and set `DataSettings__BaseUrl` to that address.

The backend reads each country file's footer at start-up to learn its columns, date range and area, so a file that is missing or lacks the required columns (`fire_id`, `latitude`, `longitude`, `date`, `modis_detections`, `n_detections`) is left out and listed in `GET /api/meta` under `skippedFiles`.

## Running locally

### Backend

Requires the .NET 10 SDK and the data (see above).

```bash
cd Backend/api
DataSettings__BaseUrl=/path/to/data dotnet run    # http://localhost:5042, Swagger at /swagger
```

With Docker:

```bash
cd Backend/api
docker build -t thermora-api .
docker run -p 8080:8080 -e ASPNETCORE_HTTP_PORTS=8080 \
  -e DataSettings__BaseUrl=https://<your data location> thermora-api
```

The first queries after start-up read file footers from the data location and are slower; later answers come from the cache.

### Frontend

Requires Node 22.

```bash
cd frontend
npm install
npm run dev           # http://localhost:5173
npm run build         # type-check and production build into dist/
```

The app calls the deployed backend by default. To use another one:

```bash
VITE_API_URL=http://localhost:5042 npm run dev
```

With Docker:

```bash
cd frontend
docker compose up --build web            # production build on http://localhost:8080
docker compose --profile dev up dev      # dev server with hot reload on http://localhost:5173
```

### Testing the frontend without the real backend

`frontend/dev/standin/` contains a small Python server that answers with the same JSON shapes using synthetic data. It is for testing only; its numbers are not results.

```bash
pip install duckdb
cd frontend/dev/standin
python3 makedata.py
python3 server.py     # http://127.0.0.1:5098
cd ../.. && VITE_API_URL=http://localhost:5098 npm run dev
```

## Configuration

### Backend (`Backend/api/appsettings.json`, section `DataSettings`)

Every setting can also be set as an environment variable, for example `DataSettings__MemoryLimit=4GB`.

| Setting | Default | Purpose |
|---|---|---|
| `BaseUrl` | see note below | Where the Parquet files are read from: an HTTPS address or a local folder. Required. |
| `HfToken` | none | Only used when `BaseUrl` is a Hugging Face address |
| `TrendFile` | `Vegetation_Fire_Trend_Analysis_2018_2024.parquet` | Trend analysis file |
| `MemoryLimit` | `1GB` | DuckDB memory limit; about 60% of the server's RAM is a good value |
| `Threads` | 4 | DuckDB threads |
| `MaxConcurrentQueries` | 2 | Queries run at the same time; others wait |
| `TempDirectory` | `/tmp/duckdb_spill` | Where DuckDB spills to disk |
| `CacheMinutes`, `CacheEntries` | 30, 2000 | Result cache |
| `CatalogRefreshSeconds` | 300 | How often the dataset is checked for new country files |
| `CellLimit`, `CellsPerCountry` | 3000, 40 | Grid cell limits for `/api/cells` |
| `ProgressBaselineStart`, `ProgressWindowYears` | 2018, 3 | Windows compared by `/api/progress` |
| `PrecomputeCountryStats` | true | Compute the all-years country stats in the background |

The `BaseUrl` value committed in `appsettings.json` is a Hugging Face address used during development. The deployed backend reads from cloud storage instead, set through `DataSettings__BaseUrl` in the deployment's environment. Set your own location the same way.

### Frontend

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend base URL. Defaults to the deployed backend. |
| `VITE_API_PREFIX` | Path of the data endpoints. Defaults to `/api`. |

## Adding a country

No code change or restart is needed:

1. Add `countries/<Name>.parquet` to the data location, and `countries/<Name>_human_likelihood.parquet` if the country is scored. `<Name>` becomes the id, for example `South_Africa`.
2. When the files are served over HTTPS (cloud storage), also add the id to `countries/_manifest.json`, which is how the backend finds countries there. In a local folder the files are found by listing the folder.
3. The backend picks the country up within `CatalogRefreshSeconds`, or at once after `POST /api/catalog/refresh`.
4. A file that cannot be read, or lacks the required columns, is skipped and listed in `GET /api/meta` under `skippedFiles`.

The frontend loads the country list when the page opens, so the new country appears on the next page load.

## Deployment

- **Backend**: Docker image on Azure Container Apps (`thermora-api-2026`, Belgium Central), reading the data from cloud storage set in `DataSettings__BaseUrl`. The image bundles DuckDB's `httpfs` extension so a cold start does not download it.
- **Frontend**: static build on Vercel. Root directory `frontend`; build settings come from `frontend/vercel.json`. Set `VITE_API_URL` there to point at a different backend.

## Performance

Measured on 20 December 2026 from a browser in Egypt against the Azure deployment. "Uncached" is the first request for that query; "cached" is the same request repeated. Round-trip network time from Egypt to Belgium is about 100 ms, so cached answers are essentially instant on the server.

| Request | Uncached | Cached |
|---|---|---|
| `GET /api/countries` (37 countries) | 0.13 s | |
| `GET /api/meta` | 0.20 s | |
| `GET /api/countries/{id}/summary` | 0.2 to 3.0 s | 0.1 s |
| `GET /api/summary` (all countries) | 2.1 s | 0.1 s |
| `GET /api/cells` for one country | 0.3 s | 0.1 s |
| `GET /api/cells` for all countries (3000 cells, 477 KB) | 3.2 s | 0.6 s |
| `GET /api/progress` for a country | 0.2 to 3.1 s | 0.1 s |
| `GET /api/progress` for a place (150 km radius) | 21 s | 0.1 s |
| `GET /api/daily` for a country | 0.3 s | 0.2 s |
| `GET /api/daily` for a place | 2.1 s | 0.1 s |
| `GET /api/day` | 0.15 s | 0.1 s |

Loading a year that nobody has requested yet (all-country cells, the global summary and 37 country summaries in parallel, as the app does) took 16 s in total with every request succeeding. The server runs two queries at a time and queues the rest. Requesting that year again is immediate.

## Known limitations

- The project covers 37 countries, not the whole world. Places outside them have no data.
- Only 8 of the 37 countries have the human-score and trend analyses (Angola, China, Egypt, Greece, Oman, United Kingdom, United States, Yemen). For the other 29 the app shows fire counts and the MODIS/VIIRS comparison, and "no score" where a human score would be.
- The score range shown for an area is the average of per-fire intervals, not a formal interval for the area's average.
- A place search that nobody has made before can take around 20 seconds.
- JSON responses are not compressed; the all-country cell grid is about 0.5 MB.

## Credits

Fire detections: NASA FIRMS (MODIS and VIIRS active fire products). Earth textures: NASA Blue Marble and Black Marble via the `three-globe` examples. Country outlines: Natural Earth.

Team Zorgons: frontend, backend, data engineering and data science. The frontend was built with AI assistance (Claude), directed and reviewed by the team.
