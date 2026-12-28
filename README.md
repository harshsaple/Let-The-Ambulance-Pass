# Let The Ambulance Pass

**Traffic-aware emergency routing, built in one weekend at a hackathon (November 2023).**

You type where the ambulance is and where it needs to go. The app turns both places into coordinates with Google's Geocoding API, asks the INRIX routing API for the fastest route *with live traffic taken into account*, and draws that route on a Google Map in red.

Built by a team of five: [Harsh Saple](https://harshsaple.dev), Swapnil Behere, Yugandhar Desai, Tanay Mayee and Vedant Raj Kavi.

## How it works

```
Browser (home.html + static/script.js)
  │  start + destination typed with place suggestions (Google Places text search)
  ▼
Flask app (template.py, port 4000)
  │  POST /place-names
  ├─▶ Google Geocoding API     place name → latitude, longitude   (geocoding.py)
  ├─▶ INRIX /auth/v1/appToken  get a short-lived access token      (accessToken.py)
  ├─▶ INRIX /findRoute         traffic-aware route, returns a tripId
  └─▶ INRIX /route             full route geometry for that tripId
  ▼
Browser draws the coordinates as a polyline and fits the map to it
```

| File | What it does |
|---|---|
| `template.py` | The Flask app: page, place search, and the `/place-names` endpoint that chains geocoding and INRIX routing |
| `accessToken.py` | INRIX token request, plus `find_route` and `get_route`, which return the route's coordinates |
| `geocoding.py` | Converts a place name to latitude and longitude |
| `set_api_key.py` | Small helper that stores the Google API key encrypted on disk (Fernet) |
| `templates/home.html`, `static/` | The single-page UI and map drawing |

**My part:** set up the repository and built the INRIX step that turns a route into the list of coordinates the map draws (`get_route` in `accessToken.py`, tried out in `call_api.py`).

## Run it locally

You need a Google Maps Platform key (Geocoding, Places and Maps JavaScript APIs enabled) and an INRIX developer app ID and hash token.

```sh
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt python-google-places cryptography
python set_api_key.py        # stores your Google key, encrypted, in encrypted_api_key.bin
python template.py           # http://localhost:4000
```

Put your INRIX app ID and hash token in `accessToken.py`, and your Maps JavaScript key in `templates/home.html`.

## What we wanted to build next

The hackathon version finds and shows the fastest route. The bigger idea was to also clear the road ahead, which we did not get to:

- **Talk to traffic signals** on the route so they turn green as the ambulance approaches.
- **Warn nearby drivers** with a notification and suggest a different route so they stay out of the way.
- **Learn from history:** use past emergency trips and traffic data to prefer routes that are reliably fast, not just fast right now.
- **Adapt to the incident type**, for example routing differently for a medical call than for a road accident.

## Stack

Python, Flask, JavaScript, Google Maps JavaScript API, Google Geocoding and Places APIs, INRIX Routing API.

---

More about me and my work: **[harshsaple.dev](https://harshsaple.dev)**
