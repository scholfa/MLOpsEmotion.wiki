This project uses **Docker Compose** to create a fully reproducible and portable development environment. It consists of three main services:

```mermaid
graph TD
    subgraph docker-compose
        A[app container - Streamlit + DVC + Prefect Client]
        B[mlflow container - MLflow Server]
        C[prefect container - Prefect Server & UI]
    end

    A --> D[Mounted Code Volume - .:/app]
    A --> E[Mounted Service Account Key - /app/secret/gdrive-key.json]
    A --> F[.env Variables - GDRIVE_FOLDER_ID]

    A -->|Triggers via Python| B
    A -->|Runs & Registers Flows| C
```

### `app` (primary development container)
Built from `Dockerfile`
- Contains:
  - Python 3.12
  - Streamlit (web UI)
  - DVC (data versioning)
  - Prefect (orchestration)
  - MLflow (client for logging)
- Mounts:
  - Your project source code into `/app`
  - A GDrive service account key to authenticate DVC
- Automatically configures DVC with GDrive on container start
- Runs Prefect flow and optionally the Streamlit UI

### `mlflow` (metrics logging)

- Uses the official MLflow Docker image
- Exposes MLflow Tracking UI at [http://localhost:5000/](http://localhost:5000)
- Receives metrics and artifacts logged by the `app` container

### `prefect` (workflow orchestration server)

- Runs the Prefect 2.x server and UI
- Available at [http://localhost:4200/](http://localhost:4200)
- Enables workflow tracking and scheduling

### Secure Credential Handling
- Google Drive is used as a DVC remote
- A service account JSON key is stored securely on the host machine and **mounted at runtime** into the container (`/app/secret/gdrive-key.json`)
- The GDrive folder ID is supplied via `.env`, enabling dynamic configuration

### Benefits
- Reproducible dev environment (Python, libraries, paths)
- Cloud-agnostic and deployable to Azure, GCP, or local
- No manual setup steps — just launch and code
- DVC and Prefect auto-configured on container spin-up
- Safe handling of credentials via mounted secrets