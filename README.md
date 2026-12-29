<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="vehicle_price_prediction — Project Banner" />
</p>

# Vehicle Price Prediction (Random Forest)

## Detailed Summary

Flask web app (`app.py`, `main.py`) serving a trained **Random Forest regression model** (`random_forest_regression_model.pkl`) built on `car data.csv` inside `Untitled.ipynb`, deployed via `Procfile.txt`.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  CSV["car data.csv"] --> NB["Training Notebook (Untitled.ipynb)"]
  NB --> PKL["random_forest_regression_model.pkl"]
  USER["User Vehicle Specs Form"] --> FLASK["Flask App (app.py)"]
  PKL --> FLASK
  FLASK --> OUT["Predicted Resale Price"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Train Random Forest model on car data.csv in Untitled.ipynb"] --> B["2. Serialize model to random_forest_regression_model.pkl"]
  B --> C["3. User submits vehicle features in Flask form"]
  C --> D["4. Flask runs prediction & displays estimated price"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Web Server** | Python, Flask 1.1.2, Jinja2 |
| **ML / Data** | scikit-learn, NumPy, joblib, Jupyter Notebook |
| **Model Artifact** | `random_forest_regression_model.pkl` + `car data.csv` |

## Getting Started

```bash
pip install -r requirements.txt
python app.py
```
