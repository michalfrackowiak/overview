# Travel Companion

Travel Companion is a small full-stack web app for exploring travel destinations. It uses Google's Gemini API to suggest destinations from a location or an uploaded landmark image, and provides a weather preview for each suggestion.

## Features

- Generate five destination suggestions from a location, optionally tailored to selected preferences.
- Upload a landmark or travel image to find destinations with similar features, architecture, or atmosphere.
- View a destination's best time to visit, attractions, and estimated budget level.
- Request a weather description from the app's weather endpoint.

## How it works

The frontend is a static HTML, CSS, and JavaScript app in `frontend/`. It uses Bootstrap and Bootstrap Icons from public CDNs and sends requests to a FastAPI backend in `backend/main.py`. The backend calls the Gemini API using the `gemini-2.5-flash` model for text and image-based suggestions.

Weather is demonstration data: the backend generates randomized conditions locally, then exposes a Gemini function-calling endpoint that returns the weather data with a traveler-oriented description. It does not retrieve live weather from an external service.

## Requirements

- Python with `pip`
- A Gemini API key, set as the `GEMINI_API_KEY` environment variable
- Internet access for Gemini API calls and the frontend's Bootstrap CDN assets

## Run locally

From the repository root, create and activate a virtual environment, then install the backend dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
```

Set the API key and start the backend:

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
python backend/main.py
```

The API listens on `http://localhost:8000`. In a second terminal, serve the frontend:

```powershell
python -m http.server 5500 --directory frontend
```

Open `http://localhost:5500` in a browser. The frontend is configured to call the backend at `http://localhost:8000`.

FastAPI's interactive API documentation is available at `http://localhost:8000/docs`.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Check that the API is running. |
| `POST` | `/api/suggest-by-location` | Generate suggestions from a JSON body containing `location` and optional `preferences`. |
| `POST` | `/api/suggest-by-image` | Generate suggestions from an uploaded image (`file`) and optional comma-separated `preferences`. |
| `POST` | `/api/weather` | Return weather demonstration data and a travel-oriented description for a JSON `destination`. |

Both suggestion endpoints return a `destinations` array. The backend enables CORS for frontend requests.

## Tests

No automated test suite is included in the repository.

## Technology Stack

- **Language:** Python (backend) + vanilla JavaScript/HTML/CSS (frontend)
- **Backend:** FastAPI + Uvicorn, Google Gemini API (gemini-2.5-flash) for text and image-based destination suggestions, function-calling weather endpoint
- **Frontend:** static SPA using Bootstrap and Bootstrap Icons from CDN
- **Config:** requirements.txt in backend/, GEMINI_API_KEY environment variable
