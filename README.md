# DataForge — Data Science Simulation Lab

A responsive, browser-based interactive learning platform for data science tools and techniques.

**Live demo:** https://tayyaba-mscs26016.github.io/dataforge-simulation-lab/

## Included modules
1. Dataset Studio — upload a CSV, load sample data, inspect a preview and dataset profile.
2. Data Cleaning Studio — detect missing values and duplicates; apply duplicate removal, mean/mode imputation and row removal.
3. EDA Explorer — descriptive statistics, categorical frequencies and numeric histograms.
4. Feature Engineering Lab — Min-Max scaling, Z-score standardization and log1p transformation; encoding concepts.
5. ML Playground — configure a classification/regression/clustering workflow and simulate train/test splitting.
6. Model Evaluation Lab — calculate accuracy, precision, recall and F1 from confusion matrix counts.
7. SQL Sandbox — practice a safe subset of SELECT, COUNT, WHERE, ORDER BY and LIMIT.
8. Workflow Builder — track progress through a typical data science project lifecycle.

## Setup / Run
No install needed.

1. Download or clone this repository (`Code → Download ZIP`, then extract).
2. Open `index.html` in Chrome, Edge or Firefox (double-click it).
3. Click "Load sample dataset" or upload your own CSV.
4. Explore the labs from the left navigation.

Optional: serve the folder locally with `python -m http.server 8080` and open http://localhost:8080.

No Python backend, API key, external library or internet connection is required.

## Technologies
HTML5, CSS3 and vanilla JavaScript (single file). CSV processing and simulations run in the browser.

## Important limitations
- This is an educational simulation platform, not a full Python/R environment.
- ML Playground explains and simulates the workflow and split counts; it does not train a real ML estimator.
- SQL Sandbox supports a small safe subset of SELECT queries only.
- CSV parser is intentionally lightweight and is best suited to simple comma-separated files without quoted commas or embedded newlines.
- Data remains in the current browser page session and is not uploaded to a server.
