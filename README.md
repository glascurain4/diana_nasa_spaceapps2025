# DIANA: Hunting Exoplanets with AI

A web app that classifies exoplanet candidates from NASA's Kepler and TESS catalogs with machine learning. You pick a mission dataset or type in your own observation, choose a model, and DIANA tells you whether the signal looks like a planet candidate, with a confidence score and the features that weighed most.

Built for the NASA International Space Apps Challenge 2025 (October 4–5), challenge "A World Away: Hunting for Exoplanets with AI". Space Apps runs as local events around the world, and our team won 2nd place at the Querétaro local event, hosted by the Universidad Aeronáutica en Querétaro (UNAQ).

<p align="center">
  <img src="docs/img/landing.jpg" alt="DIANA landing page" width="85%">
</p>

| Dataset selection | Dashboard |
|---|---|
| ![Choosing between the Kepler, K2 and TESS datasets](docs/img/select_dataset.jpg) | ![Dashboard with the dataset table, classifications and the light curve of a transit](docs/img/dashboard.jpg) |

## What it does

- Loads the cleaned Kepler (9,564 objects) or TESS (7,241 objects) catalogs, or a CSV you upload, into a table.
- Classifies each object as **candidate** or **non-candidate** with a LightGBM model trained for that mission.
- Analyzes a single row on click: classification, confidence, class probabilities, the top features and a short written explanation.
- Lets you add new observations by hand through a form with the 24 input features of the selected model.
- Shows summary stats for the whole dataset (how many candidates, average confidence), next to example light curve and precision-recall charts.

A short walkthrough (`/walkthrough/...`) guides first-time users through choosing a model, entering data or selecting a dataset before landing on the dashboard.

## How it works

```
React app (Vite, port 6272)  ──HTTP/JSON──>  FastAPI backend (port 8000)  ──>  LightGBM models (.pkl)
  Redux store, Recharts                        services/datasets.py              models/modelo_kepler_exoplanetas.pkl
                                               services/analisis.py              models/modelo_tess_exoplanetas.pkl
```

### Data

The datasets come from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/): the Kepler Objects of Interest table and the TESS Objects of Interest table. The raw exports are in `backend/resources/`, and the cleaned versions the app uses are in `backend/resources/clean/`. Each clean file keeps 24 numeric features plus a binary `classification` column, derived from the archive's disposition (`koi_pdisposition` for Kepler, `tfopwg_disp` for TESS).

| Dataset | Objects | Candidates | Non-candidates |
|---|---|---|---|
| Kepler | 9,564 | 4,717 | 4,847 |
| TESS | 7,241 | 5,946 | 1,295 |

### Models

One LightGBM classifier per mission, saved with joblib. Each one expects its own 24 features in a fixed order, defined in `preprocess_observation()` in `backend/services/analisis.py`. A few examples:

- Kepler: `koi_period`, `koi_depth`, `koi_prad`, `koi_score`, the false positive flags (`koi_fpflag_*`), centroid offsets (`koi_dikco_*`, `koi_dicco_*`).
- TESS: `pl_orbper`, `pl_trandep`, `pl_trandurh`, `pl_rade`, `pl_eqt`, `st_teff`, `st_rad`, `st_logg`, `st_tmag`.

Missing values are filled with 0 before prediction. Choosing the K2 dataset in the UI switches to the Kepler model.

### API

| Method | Endpoint | What it does |
|---|---|---|
| GET | `/datasets` | Metadata for the dataset cards |
| GET | `/select-dataset/{id}` | Returns a clean dataset (`kepler` or `tess`) as JSON rows |
| POST | `/analyze-dataset` | Classifies a list of observations and returns a summary and confidence stats |
| POST | `/analyze-observation` | Classifies one observation with probabilities, top features and an explanation |
| POST | `/upload-csv` | Receives a CSV (parsing happens in the frontend) |

Requests to the two analysis endpoints take a `model` field, `"kepler"` or `"tess"`.

## Running it

### Requirements

- Python 3.10 or 3.11 (the pinned NumPy and pandas versions don't support 3.12)
- Node.js 20.19 or newer (required by Vite 7)

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Run it from inside `backend/`, because the models and datasets are loaded with paths relative to that folder. Check that it's up at http://localhost:8000.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Then open http://localhost:6272. The frontend expects the API at `http://localhost:8000`.

## Limitations and future work

- **Pre-labeled datasets skip the model.** When a loaded dataset already has a `classification` column, as the clean Kepler and TESS files do, `/analyze-dataset` returns those labels instead of running the model. The model runs on uploaded CSVs without labels, on single-row analysis and on observations entered by hand.
- **Library versions.** The `.pkl` files were saved with NumPy 2.x, but `requirements.txt` pins `numpy==1.24.3`. If the models fail to load, the backend falls back to mock results, so it's worth checking the startup log. Upgrading NumPy and scikit-learn should fix it.
- **Hyperparameters are not applied.** The hyperparameter modal sends values to the API, but the pre-trained models can't change them without retraining.
- **Feature importance.** The importances come from the model, but the display names are the TESS ones for both models.
- **Example charts.** The light curve and precision-recall charts on the dashboard are drawn from example data, not from the selected object or a real evaluation.
- **K2** has a dataset card but no clean file in the backend yet.
- **Landing page content.** The team, metrics and tech sections of the landing page are placeholders from the hackathon and don't describe the real team or a measured benchmark.
- The API URL is hardcoded as `http://localhost:8000` in several components. Moving it to a Vite environment variable would make deployment easier.

## Repository structure

```
diana_nasa_spaceapps2025/
├── backend/
│   ├── main.py                  # FastAPI app and endpoints
│   ├── services/
│   │   ├── analisis.py          # model loading, preprocessing, prediction, explanations
│   │   └── datasets.py          # dataset metadata and clean dataset loading
│   ├── models/                  # trained LightGBM models (Kepler, TESS)
│   ├── resources/               # raw NASA Exoplanet Archive exports
│   │   └── clean/               # cleaned datasets used by the app
│   ├── test.py                  # quick check that a model loads
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/home/          # landing page
│   │   ├── pages/explore/       # dataset overview
│   │   ├── pages/walkthrough/   # guided flow: model, data, dataset
│   │   ├── pages/dashboard/     # main app: table, input form, results, graphs, Redux store
│   │   └── components/          # navbars and shared cards
│   ├── public/imgs/             # dataset card images and backgrounds
│   └── package.json
└── docs/img/                    # screenshots and photos for this README
```

## Team

<p align="center">
  <img src="docs/img/team.jpg" alt="The DIANA team with their awards in front of a turbofan engine at UNAQ" height="380">
  <img src="docs/img/team_hackathon.jpg" alt="The DIANA team during the hackathon at UNAQ" height="380">
</p>

- Andre Zaldivar Agle
- Charbel Chavez Zavala
- Eduardo Hernandez Alonso
- Gabriel Lascurain
- Jose Fernando Vivanco Benavides
- Maria Jose Ocharte Alvarez

Thanks to NASA and the Space Apps organizers, and to UNAQ for hosting the Querétaro event.
