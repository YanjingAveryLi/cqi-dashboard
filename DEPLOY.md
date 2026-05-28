# Deploying the CQI Dashboard

This project can be deployed as one FastAPI service. The same service serves:

- API endpoints: `/metadata`, `/trend`, `/rdd-results`, `/batch-status`
- Frontend: `/frontend/index.html`
- Static figures: `/ml_outputs`, `/dask_eda_outputs`, `/outputs_from_emr`

## Render Deployment

1. Push this project to a GitHub repository.
2. In Render, create a new **Blueprint** from the repository.
3. Render will read `render.yaml`.
4. After deploy, open the Render URL. It redirects to `/frontend/index.html`.

The frontend uses a relative API base in deployment, so the dashboard calls the same Render service for API data.

## Local Check

From the project root:

```bash
python3 -m uvicorn api.main:app --port 8001
```

Open:

```text
http://localhost:8001/
```

For the standalone static server workflow, keep using:

```bash
python3 -m http.server 8010
```

and open:

```text
http://localhost:8010/frontend/index.html?fresh=3
```
