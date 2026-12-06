# Run the starter application

1. Install Python 3.10 or newer.
2. Open a terminal in this folder.
3. Create a virtual environment: `python -m venv .venv`
4. Activate it, then run: `pip install -r requirements.txt`
5. Place a compatible, trained Scikit-learn classifier at `rainfall_model.joblib` (or set `MODEL_PATH`).
6. Run: `python app.py`
7. Open `http://127.0.0.1:5000`

The model must be trained using the feature order: temperature, humidity, pressure, wind_speed.
Do not invent model accuracy or use this prototype as an official forecast. The app returns HTTP 503 until a trained model file is supplied.
