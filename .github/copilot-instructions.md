# Copilot Agent Instructions for Mergington High School Activities API

This guide provides essential knowledge for AI coding agents working in this repository. Follow these conventions and workflows to be immediately productive.

## Project Overview
- **Type:** FastAPI web application for managing extracurricular activities at Mergington High School.
- **Major Components:**
  - `src/app.py`: Main FastAPI backend, exposes API endpoints and serves static files.
  - `src/static/`: Frontend assets (HTML, JS, CSS) for user interaction.
- **Data Model:**
  - Activities are stored in-memory as a Python dict keyed by activity name. Each activity tracks description, schedule, max participants, and a list of signed-up student emails.
  - No persistent storage; all data resets on server restart.

## Developer Workflows
- **Install dependencies:**
  - `pip install -r requirements.txt`
- **Run the server:**
  - `python src/app.py` (default port: 8000)
  - Access API docs at [http://localhost:8000/docs](http://localhost:8000/docs)
- **Frontend:**
  - Served from `/static/index.html` via FastAPI static mount.
  - JS (`app.js`) interacts with backend via `/activities` and `/activities/{activity_name}/signup` endpoints.

## API Patterns
- **Endpoints:**
  - `GET /activities`: Returns all activities and participant info.
  - `POST /activities/{activity_name}/signup?email=...`: Adds a student to an activity.
- **Error Handling:**
  - Uses FastAPI's `HTTPException` for 404 (activity not found).
- **Identifiers:**
  - Activities: identified by name (string).
  - Students: identified by email (string).

## Project-Specific Conventions
- **No authentication or authorization.**
- **No database or file storage.**
- **Frontend and backend are tightly coupled via static file serving and REST API.**
- **All business logic is in `src/app.py`.**
- **Frontend expects API responses in JSON format.**

## Integration Points
- **External dependencies:**
  - `fastapi`, `uvicorn` (see `requirements.txt`).
- **Static files:**
  - Served from `/static` route; update `src/static/index.html`, `app.js`, and `styles.css` for UI changes.

## Example: Adding a New Activity
- Update the `activities` dict in `src/app.py` with a new entry.
- No migrations or schema changes required.

## Key Files
- `src/app.py`: Backend logic and API routes.
- `src/static/index.html`: Main UI.
- `src/static/app.js`: Frontend logic for API interaction.
- `requirements.txt`: Python dependencies.

---

**For questions or unclear conventions, check `src/README.md` and `README.md` for additional context.**
