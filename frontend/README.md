# Python CQI Dashboard

API-backed prototype for the final project visualization layer.

Build the local serving database from EMR CSV outputs:

```bash
python3 scripts/load_serving_db.py
```

Install and run the API:

```bash
python3 -m pip install -r api/requirements.txt
python3 -m uvicorn api.main:app --reload --port 8001
```

In another terminal, run the frontend from the project root:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000/frontend/
```

The dashboard fetches JSON from:

```text
GET http://localhost:8001/metadata
GET http://localhost:8001/trend
GET http://localhost:8001/rdd-results
GET /batch-status
```

The static EMR figure gallery still reads PNG files from `outputs_from_emr/`.
