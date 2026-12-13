# MLB Team Wins Explorer

Tyler Horton — Applied Data Science Final Project

A Streamlit dashboard displaying the historical held-out predictions and evaluation results from the final Jupyter/Colab notebook. No new model training is performed.

## Data setup

Download `MLB_Final_Results.zip` from the Colab Files panel after executing the final notebook cell. Place the ZIP (without unzipping it) alongside `app.py`. Alternatively, launch the app and upload the ZIP using the sidebar. The archive contains the original notebook outputs. No example or fabricated predictions are included.

## Run locally

Open a terminal in this folder (Anaconda Prompt on Windows), then run:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

If your current environment is old, use a separate environment with Python 3.11, rather than changing the environment used to generate your original notebook results:

```bash
conda create -n mlb_app python=3.11 -y
conda activate mlb_app
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Publish (optional)

Create a public GitHub repository containing `app.py`, `requirements.txt`, `README.md`, and the original `MLB_Final_Results.zip`. Sign in at https://share.streamlit.io/ and choose Create app; choose the repository and branch, set the main file path to `app.py`, and deploy. Test the public link in a private/incognito browser. Do not upload any private information or credentials.

## Interpretation

- Team predictions: filter a historical target year and team, select a model, compare actual and predicted wins, and explore the full year's estimates.
- Model performance: compare overall metrics and season-specific errors; the selected model was chosen by validation MAE among seven-feature models.
- Statistical analysis: compare feature groups, matched-row historical experiments, and standardized Ridge coefficients.

These predictions are retrospective held-out evaluations for 2023–2025, not live forecasts or a projection for an upcoming season. The 2023–2025 results were already examined in Milestone 2. Coefficients do not establish causality.
