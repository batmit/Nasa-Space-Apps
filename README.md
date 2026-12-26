# AgroBit | Agricultural planning powered by NASA data

**Full stack project developed for the NASA Space Apps Challenge.** AgroBit helps people explore planting conditions using NASA climate data, Brazilian agricultural zoning, and technical references. It turns several external data sources into a guided web experience with traceable results and explicit uncertainty.

## NASA Space Apps Challenge

[NASA Space Apps Challenge](https://www.spaceappschallenge.org/about/) is NASA's annual, two day global hackathon. Participants use free and open data from NASA and its space agency partners to address challenges on Earth and in space. AgroBit was developed for this challenge, applying NASA POWER data to an agricultural planning problem. This repository is a participant project; the hackathon affiliation does not imply NASA endorsement.

## Skills demonstrated

| Skill | Evidence in this project |
| --- | --- |
| Full stack development | Python/FastAPI API serves a three step HTML, CSS, and vanilla JavaScript interface from the same origin. |
| API and data integration | Clients connect NASA POWER, Embrapa Agritec/ZARC and RespondeAgro, Nominatim, and IBGE. |
| Data processing | Daily climate series are validated, cleaned, checked for coverage and units, then summarized into monthly and annual indicators. NASA responses are cached with query metadata. |
| Backend design | Pydantic request/response models, dependency injection, separate integration and service layers, and documented REST endpoints. |
| UX and mapping | Location search, GPS, coordinate entry, interactive map selection, guided inputs, result presentation, and JSON export. |
| Responsible AI integration | Optional Gemini guidance uses a structured evidence context; the application keeps source results available if AI is unavailable. |
| Quality and delivery | Backend tests with pytest, frontend unit tests with Node.js, browser tests with Playwright, GitHub Actions CI, and Vercel configuration. |

## Problem and approach

Planning a crop rotation requires climate, soil, irrigation, land use history, and planting windows. AgroBit brings those inputs together: a user selects a location and crop, enters field conditions, and receives climate indicators, zoning windows, management guidance, sources, and items that still require expert review.

The API identifies the municipality, summarizes NASA POWER history, checks Embrapa's Agricultural Climate Risk Zoning (ZARC), and retrieves Embrapa references. Missing data and unavailable integrations appear as warnings or pending checks instead of being presented as confirmed recommendations.

## What the application does

1. Locates an area through search, GPS, coordinates, or map selection.
2. Collects crop, soil, pH, irrigation, land use history, goals, and constraints.
3. Offers municipality specific ZARC crop options when Agritec is configured.
4. Shows climate indicators, ZARC windows, management guidance, references, and pending checks.
5. Exports the result as JSON.

With an API key, Gemini can summarize the context and suggest up to three actions tied to the collected evidence. General guidance remains available without it. The form also has a **sensor demonstration mode** with hypothetical data; it does not connect to hardware.

## Technology and data sources

| Area | Technologies and services |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic |
| Frontend | HTML, CSS, JavaScript, Tailwind CSS, Leaflet, Lucide |
| Climate data | NASA POWER |
| Zoning and references | Embrapa Agritec/ZARC and RespondeAgro |
| Location and maps | Nominatim/OpenStreetMap, IBGE, Esri satellite layer |
| Optional AI | Google Gen AI SDK (Gemini) |
| Testing and deployment | pytest, Node.js, Playwright, GitHub Actions, Vercel |

## Run locally

Requires Python 3.12. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn src.backend.main:app --reload
```

In PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1`. Open the app at **http://127.0.0.1:8000/** and interactive API documentation at **http://127.0.0.1:8000/docs**. FastAPI serves the frontend. External styles, map libraries, fonts, and tiles require an internet connection.

### Optional configuration

Set these variables in the server environment. The project does not load `.env` automatically.

| Variable | Purpose |
| --- | --- |
| `EMBRAPA_ACCESS_TOKEN` | Enables Agritec crop catalog and ZARC windows. |
| `EMBRAPA_RESPONDEAGRO_TOKEN` | RespondeAgro token; falls back to the Agritec token. |
| `GEMINI_API_KEY` | Enables AI guidance. |
| `GEMINI_MODEL` | Overrides the default Gemini model. |
| `NOMINATIM_USER_AGENT` | Identifies the app in location requests. |
| `NOMINATIM_BASE_URL` | Overrides the default Nominatim endpoint. |

NASA POWER requires no token. Without Embrapa access, climate data and general guidance can still appear, with unverified ZARC windows and references identified. Restart the server after changing variables.

## API

The API uses `/api/v1` and shares an origin with the frontend. Full request and response schemas are available at `/docs`.

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health check. |
| `GET` | `/localizacao/buscar` | Search for a location. |
| `GET` | `/localizacao/reversa` | Resolve coordinates to a location. |
| `POST` | `/culturas/opcoes` | List ZARC crop options. |
| `POST` | `/recomendar` | Combine climate, zoning, and guidance. |

The recommendation request includes location, crop, soil, pH, irrigation, history, goal, and constraints. If selected, it also includes the ZARC `id_cultura`. The response separates compatible planting windows from those conditional on soil classification and includes sources, warnings, and pending checks. A failed source does not erase results from other sources.

## Interpreting the result

- NASA POWER history covers the **18 complete months before the query**. The rainfall projection repeats historical monthly averages; it is not a validated weather forecast.
- ZARC windows are filtered by municipality, crop, growing method, and soil at 20% risk. A matching window does not validate every field condition or permit planting today.
- Soil texture is not automatically converted to an available water class (AD1–AD6). If that class is unknown, the window is marked conditional.
- Sensor mode uses a theoretical scenario. A displayed 50% establishment reference without an AI estimate is illustrative, not a calculated probability.
- Guidance does not replace agronomic assessment, validate a complete rotation sequence, or guarantee yield, profit, or suitability. The app does not calculate amendment or fertilizer doses.

## Project structure

```text
src/
├── backend/
│   ├── integration/   # NASA POWER, Embrapa, Gemini, location
│   ├── models/        # request and response contracts
│   ├── modules/       # HTTP routes
│   ├── services/      # climate, zoning, management, recommendation
│   └── tests/
└── frontend/
    ├── index.html     # three step interface
    ├── app.js         # navigation and form state
    ├── api.js         # backend communication
    ├── results.js     # result presentation
    └── tests/
```

## Tests

Tests use simulated data sources and do not call external APIs. From the repository root:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q

npm --prefix src/frontend ci
cd src/frontend
npx playwright install chromium
npm test
```

Browser tests use Chromium; frontend unit tests use Node.js's built in test runner. Node.js 22 or later is recommended.

## Generative AI during development

Codex was used as a development copilot for ideation, backend structure, frontend implementation, and integration work.

## References

- [NASA POWER — API de dados diários](https://power.larc.nasa.gov/docs/services/api/temporal/daily/)
- [Embrapa Agritec v2](https://www.agroapi.cnptia.embrapa.br/store/api-docs/agroapi/Agritec/v2)
- [Embrapa RespondeAgro v1](https://www.agroapi.cnptia.embrapa.br/store/api-docs/agroapi/RespondeAgro/v1)
- [IBGE — API de localidades](https://servicodados.ibge.gov.br/api/docs/localidades)
- [Nominatim — política de uso](https://operations.osmfoundation.org/policies/nominatim/)
- [OpenStreetMap — direitos autorais e atribuição](https://www.openstreetmap.org/copyright)
