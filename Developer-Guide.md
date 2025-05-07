This guide walks you through setting up, developing, debugging, and extending the **MLOpsEmotion** project.

---

### Introduction
Users upload or record audio via a Streamlit UI, which triggers a DVC + Prefect workflow that:

1. Versions raw data
2. Preprocesses audio & extracts metadata
3. Runs inference (via a HuggingFace model in a separate container)
4. Evaluates results in MLflow
5. Pushes artifacts to a DVC remote (Google Drive)
6. Optionally “mock” retrains and re-registers the model

#### Key components

* **Streamlit** UI
* **DVC** for data/versioning
* **Prefect 3** (Orion) for orchestration & workers
* **MLflow 2** for metrics/model tracking
* **Two-container architecture**:

  * **app** (UI, DVC, Prefect server & worker, MLflow)
  * **inference** (PyTorch + FastAPI / Uvicorn)

---

### Prerequisites

* **Podman** + **podman-compose** (or Docker + docker-compose)
* **Python 3.12** on host
* **Git**, **DVC 3.x**, **Prefect 3.x CLI**, **MLflow 2.x CLI**
* A Google service-account JSON at `~/.secrets/gdrive-sa.json`
* A Google Drive folder ID (set in `.env`)

---

### First-Time Setup

```bash
# 1. Clone & enter
git clone https://github.com/scholfa/MLOpsEmotion.git
cd MLOpsEmotion

# 2. Configure .env
cp .env.example .env
# Edit .env → set:
#   GDRIVE_FOLDER_ID, MODEL_PATH,
#   PREFECT_API_URL

# 3. Configure DVC remote once
dvc remote add -d mygdrive gdrive://$GDRIVE_FOLDER_ID
dvc remote modify mygdrive gdrive_use_service_account true
dvc remote modify mygdrive \
  gdrive_service_account_json_file_path ~/.secrets/gdrive-sa.json
dvc remote modify mygdrive \
  gdrive_service_account_user_email your-service-account@…iam.gserviceaccount.com
```
Nice setup guide for the dvc git initialization on [Medium](https://medium.com/@ajithkumarv/setting-up-a-workflow-with-dvc-google-drive-and-github-actions-f3775de4bf63)

---

### Folder Structure

```
MLOpsEmotion/
├── app/                        
│   └── streamlit_app.py       # Streamlit UI
├── scripts/                   
│   ├── preprocess.py         
│   ├── metadata.py           
│   ├── inference.py          
│   ├── inference_api.py      # FastAPI endpoint
│   ├── evaluate_model.py     
│   ├── mock_train.py         
│   └── configure_dvc_gdrive.sh
├── flows/                     
│   └── dvc_pipeline.py       # Prefect flow
├── Dockerfile                 # app image
├── Dockerfile.inference       # inference image
├── docker-compose.yml         
├── docker-compose.override.yml
├── requirements-app.txt       
├── requirements-inference.txt 
├── dvc.yaml                   
├── prefect.yaml               
├── .env.example               
├── .gitignore                 
└── Makefile                   
```

---

### Build & Run (Containers)

```bash
make build    # builds app & inference images
make up       # starts all services in detached mode
make logs     # follows all logs
make status   # shows container status
```

* **Streamlit UI** → [http://localhost:8501/](http://localhost:8501)
* **MLflow UI**   → [http://localhost:5000/](http://localhost:5000)
* **Prefect UI**  → [http://localhost:4200/](http://localhost:4200)
* **Inference API** → [http://localhost:8000/infer](http://localhost:8000/infer)

---

### Development Workflows

#### Local “Bare-Metal” Python Dev

1. **Virtualenv & install**

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements-app.txt
   ```
2. **Run services** in separate terminals:

   * **Streamlit**:

     ```bash
     streamlit run app/streamlit_app.py
     ```
   * **MLflow**:

     ```bash
     mlflow ui --port 5000
     ```
   * **Prefect**:

     ```bash
     prefect server start --host 0.0.0.0 --port 4200
     prefect worker start --work-queue default-pool
     ```
   * **Inference API**:

     ```bash
     pip install -r requirements-inference.txt
     uvicorn scripts.inference_api:app --reload --host 0.0.0.0 --port 8000 --app-dir .
     ```
3. **Trigger pipeline**:

   ```bash
   python flows/dvc_pipeline.py
   ```

#### Container-based Dev with Bind-Mounts

Create `docker-compose.override.yml`:

```yaml
version: "3.9"
services:
  app:
    volumes:
      - ./:/app:cached
  inference:
    working_dir: /app
    volumes:
      - ./:/app:cached
    command:
      - uvicorn
      - scripts.inference_api:app
      - --reload
      - --host
      - "0.0.0.0"
      - --port
      - "8000"
      - --app-dir
      - /app
```

```bash
podman-compose \
  -f docker-compose.yml \
  -f docker-compose.override.yml \
  up
```

#### VS Code Dev Container (with SSH Forwarding)

**`.devcontainer/devcontainer.json`:**

```jsonc
{
  "name": "MLOpsEmotion Dev",
  "dockerComposeFile": [
    "../docker-compose.yml",
    "../docker-compose.override.yml"
  ],
  "service": "app",
  "workspaceFolder": "/app",
  "forwardPorts": [8501,5000,4200,8000],
  "mounts": [
    "source=${env:HOME}/.ssh,target=/home/vscode/.ssh,type=bind,ro",
    "source=${env:SSH_AUTH_SOCK},target=/ssh-agent,type=bind"
  ],
  "remoteEnv": {
    "SSH_AUTH_SOCK": "/ssh-agent"
  },
  "customizations": {
    "vscode": {
      "extensions": ["ms-python.python"]
    }
  },
  "postCreateCommand": "pip install -r requirements-app.txt"
}
```

---

### Workflow & Triggering

1. **Upload** `.wav` in UI → `data/raw/`
2. **Run Pipeline** → Prefect worker performs DVC stages, optional mock train, `dvc push`
3. **Artifacts** in volume & GDrive; MLflow shows metrics; Streamlit displays timeline

---

### Manual DVC Commands

```bash
make preprocess    # python scripts/preprocess.py
make metadata      # python scripts/metadata.py
make inference     # python scripts/inference.py
make evaluate      # python scripts/evaluate_model.py
make dvc-repro     # dvc repro
make dvc-push      # dvc push
```

---

### Makefile

```makefile
COMPOSE      := podman-compose
PROJECT_NAME := mlopsemotion

.PHONY: all build build-app build-inference up down logs status \
        preprocess metadata inference evaluate dvc-repro dvc-push \
        pipeline run-pipeline clean

all: build up

build-app:
	$(COMPOSE) build app

build-inference:
	$(COMPOSE) build inference

build: build-app build-inference

up:
	$(COMPOSE) up -d

down:
	$(COMPOSE) down

logs:
	$(COMPOSE) logs -f

status:
	$(COMPOSE) ps

preprocess:
	python scripts/preprocess.py

metadata:
	python scripts/metadata.py

inference:
	python scripts/inference.py

evaluate:
	python scripts/evaluate_model.py

dvc-repro:
	dvc repro

dvc-push:
	dvc push

run-pipeline:
	python flows/dvc_pipeline.py

pipeline: build up run-pipeline

clean: down
	podman image rm mlopsemotion-app mlopsemotion-inference || true
	podman volume rm ${PROJECT_NAME}_app-data || true
```

---

### Health-Checks & Ordering

To ensure **inference** is ready before **app**:

```yaml
# in docker-compose.yml
services:
  inference:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 5s; timeout: 2s; retries: 5

  app:
    depends_on:
      inference:
        condition: service_healthy
```

Your **entrypoint.sh** already polls MLflow & Prefect before starting Streamlit.

---