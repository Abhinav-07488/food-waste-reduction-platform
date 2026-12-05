# Food Waste Reduction Platform

A Flask application for predicting food surplus, recording donations, tracking donation status, and matching donations with NGOs by location.

## Live demo

<https://food-waste-reduction-platform-fdxc.onrender.com>

The free Render service may sleep after inactivity, so the first request can take about 50 seconds to respond.

## Run locally

```bash
python -m venv .venv
```

Activate the virtual environment, then install the dependencies and start the app:

```bash
pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000>.

## Deploy on Render

1. In Render, select **New + > Blueprint**.
2. Connect the `food-waste-reduction-platform` GitHub repository.
3. Render reads `render.yaml` and creates the web service. After deployment, use the public URL shown on the service page.

The app uses SQLite. The included local database is excluded from Git, so a deployment creates a fresh database. SQLite data on a free hosting instance may be lost when that instance is replaced or restarted; use persistent storage or a managed database if donation records must be retained.
