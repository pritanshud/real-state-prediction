# Bangalore Home Price Prediction

Small web app + model to estimate Bangalore home prices using a trained ML model.

## What this project contains

- Server (Flask)
  - [server/server.py](server/server.py) — Flask app exposing API endpoints: [`get_location_names`](server/server.py) and [`predict_home_price`](server/server.py).
  - [server/util.py](server/util.py) — helper functions used by the server: [`load_saved_artifacts`](server/util.py), [`get_location_names`](server/util.py), [`get_estimated_price`](server/util.py), and [`get_data_columns`](server/util.py).
  - [server/artifacts/columns.json](server/artifacts/columns.json) — saved feature/column names (used to build the input vector).
  - server expects a trained model file at: [server/artifacts/bangalore_home_prices_model.pickle](server/artifacts/bangalore_home_prices_model.pickle) (place the pickle here; the training notebook below shows how to create it).

- Client (static)
  - [client/app.html](client/app.html) — front-end UI for entering sqft / BHK / bath / location.
  - [client/app.js](client/app.js) — client logic: [`onPageLoad`](client/app.js) (loads locations), [`onClickedEstimatePrice`](client/app.js) (calls prediction), plus helpers [`getBathValue`](client/app.js) and [`getBHKValue`](client/app.js).
  - [client/app.css](client/app.css) — styling for the UI.

- Model / Training
  - [model/Real State Price Prediction Model.ipynb](model/Real State Price Prediction Model.ipynb) — Jupyter notebook used to explore, train and export the model and columns. It contains code to export `columns.json` and the pickle model (see notebook cells near the end).

## What it does

- The Flask server loads saved artifacts (columns + trained model) and exposes:
  - GET /get_location_names -> returns the list of locations loaded from [`server/artifacts/columns.json`](server/artifacts/columns.json)
  - POST /predict_home_price -> accepts form data (`total_sqft`, `bhk`, `bath`, `location`) and returns `estimated_price` computed by [`get_estimated_price`](server/util.py)

- The client UI calls these endpoints to show location options and display estimated price to the user.

## Requirements

- Python 3.8+ (the notebook was executed with Python 3.12 in the training environment)
- Node / browser only for opening the static client (no build required)
- Python packages:
  - flask
  - numpy
  - pandas
  - scikit-learn
  - (optionally) jupyter / notebook for re-running training
- Client uses jQuery (included via CDN in [client/app.html](client/app.html)).

Example install:
```sh
pip install flask numpy pandas scikit-learn
```

## Prepare artifacts

1. If you already have the trained model and columns:
   - Place the trained model pickle at: `server/artifacts/bangalore_home_prices_model.pickle`
   - Ensure `server/artifacts/columns.json` is present (it already exists in the repo).

2. If you need to re-train/export:
   - Open the notebook [model/Real State Price Prediction Model.ipynb](model/Real State Price Prediction Model.ipynb), re-run preprocessing & training cells and export:
     - a pickle named `bangalore_home_prices_model.pickle` into `server/artifacts/`
     - a `columns.json` (with lower-cased column names) into `server/artifacts/`
   - The notebook contains commented sample code to save the pickle and columns near the end.

## Run the server

1. Create and activate a venv (recommended):
```sh
python -m venv venv
source venv/bin/activate  # macOS / Linux
venv\Scripts\activate     # Windows
pip install -r requirements.txt  # if you add one; otherwise install packages manually
```

2. Start the Flask server:
```sh
python server/server.py
```
The server calls [`load_saved_artifacts`](server/util.py) on startup and will print errors if artifacts are missing.

Default host: http://127.0.0.1:5000

## Use the client

- Open [client/app.html](client/app.html) in a browser (the page uses JS to call the local Flask server).
- On load, client calls [`onPageLoad`](client/app.js) to populate the location dropdown from `/get_location_names`.
- Enter values and click the "Estimate Price" button which triggers [`onClickedEstimatePrice`](client/app.js) and displays the returned `estimated_price`.

## API (for testing)

- Get locations:
```sh
curl http://127.0.0.1:5000/get_location_names
```

- Predict price (form POST):
```sh
curl -X POST http://127.0.0.1:5000/predict_home_price \
  -d "total_sqft=1000" -d "bhk=2" -d "bath=2" -d "location=1st Block Jayanagar"
```

## Notes / Troubleshooting

- If you see errors about missing columns or model, confirm:
  - [`server/artifacts/columns.json`](server/artifacts/columns.json) exists and contains `"data_columns"`.
  - [`server/artifacts/bangalore_home_prices_model.pickle`](server/artifacts/bangalore_home_prices_model.pickle) exists and is a compatible sklearn model.
- The server code sets `Access-Control-Allow-Origin: *` for responses; cross-origin calls from local files should work.
- The notebook prints a sklearn warning when feature names mismatch — ensure the columns order in `columns.json` matches the order expected when creating the input vector in [`get_estimated_price`](server/util.py).

## Useful files / symbols (quick links)

- Server code: [server/server.py](server/server.py) (endpoints: [`get_location_names`](server/server.py), [`predict_home_price`](server/server.py))
- Utilities: [server/util.py](server/util.py) (functions: [`load_saved_artifacts`](server/util.py), [`get_location_names`](server/util.py), [`get_estimated_price`](server/util.py), [`get_data_columns`](server/util.py))
- Artifacts: [server/artifacts/columns.json](server/artifacts/columns.json) and expected [server/artifacts/bangalore_home_prices_model.pickle](server/artifacts/bangalore_home_prices_model.pickle)
- Client: [client/app.html](client/app.html), [client/app.js](client/app.js) (functions: [`onPageLoad`](client/app.js), [`onClickedEstimatePrice`](client/app.js), [`getBathValue`](client/app.js), [`getBHKValue`](client/app.js)), [client/app.css](client/app.css)
- Training notebook: [model/Real State Price Prediction Model.ipynb](model/Real State Price Prediction Model.ipynb)

---
Minimal, self-contained local demo: ensure model + columns exist under `server/artifacts/`, run `python server/server.py`, open `client/app.html` in a browser and use the UI to estimate prices.

# App Page

![Landing Page](./assets/Screenshot%202025-11-29%20at%202.11.28 PM.png)