# 🛠 MLOpsEmotion Developer Guide

This guide explains how to set up, develop, and contribute to the MLOpsEmotion project using DVC, Streamlit, MLflow, Prefect, and Google Drive for data storage.

---

## 📁 Project Structure

```
MLOpsEmotion/
├── app/                     # Streamlit UI
├── data/
│   ├── raw/                # Uploaded audio
│   ├── processed/          # Preprocessed files
│   └── inference_output/   # Inference results
├── metadata/               # Logs (e.g. inference_log.json)
├── models/                 # Tracked models
├── scripts/                # Preprocessing, inference, evaluation scripts
├── flows/                  # Prefect orchestration
├── .devcontainer/          # Dev environment config
```

## Quick Start

### 1. Clone and Open in VS Code

```bash
git clone https://github.com/your-org/MLOpsEmotion.git
cd MLOpsEmotion
code .
```

> Make sure you have the **Dev Containers** VS Code extension installed.

### 2. Run in Dev Container

When prompted, click **“Reopen in Container”**. VS Code will:

- Build the Docker environment
- Mount your secrets (e.g. GDrive key)
- Set up DVC, Prefect, MLflow, Streamlit

### 3. Configure Google Drive Remote
1. Download the key and the folder ID from the repository secrets.
2. Store the key locally in `project-root/secrets/gdrive-sa.json`
3. Store the folder ID in `project-root/.env`
4. Mount the the `project-root` and the `secrets` in your DevContainer setup

#### Example for the devcontainer.json
```json
{
  "name": "MLOps Emotion Dev",
  "dockerComposeFile": "../docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/app",
  "forwardPorts": [8501, 5000, 4200],
  "mounts": [
    "source=${env:HOME}/.secrets/gdrive-sa.json,target=/app/secret/gdrive-key.json,type=bind",
    "type=bind,source=${env:SSH_AUTH_SOCK},target=/ssh-agent"
  ],
  "remoteEnv": {
    "SSH_AUTH_SOCK": "/ssh-agent"
  },
  "customizations": {
    "vscode": {
      "settings": {
        "terminal.integrated.defaultProfile.linux": "bash"
      },
      "extensions": [
        "ms-python.python",
        "ms-toolsai.jupyter",
        "GitHub.vscode-pull-request-github"
      ]
    }
  },
  "postCreateCommand": "chmod +x .devcontainer/configure_dvc_gdrive.sh && bash .devcontainer/configure_dvc_gdrive.sh",
  "postStartCommand": "bash"
}

```
DVC will configure the remote automatically using:
`.devcontainer/configure_dvc_gdrive.sh`

```bash
#!/bin/bash

echo "🔧 Configuring DVC GDrive remote..."

if [[ -z "$GDRIVE_FOLDER_ID" ]]; then
  echo "❌ GDRIVE_FOLDER_ID is not set!"
  exit 1
fi

if [[ ! -f "/app/secret/gdrive-sa.json" ]]; then
  echo "❌ Service account key file not found at /app/secret/gdrive-sa.json!"
  exit 1
fi

# Export credentials as env variable
export GDRIVE_CREDENTIALS_DATA="$(cat /app/secret/gdrive-sa.json)"

# Clean existing remote if needed
dvc remote remove mygdrive 2>/dev/null || true

# Add and configure the remote
dvc remote add -d mygdrive gdrive://$GDRIVE_FOLDER_ID
dvc remote modify mygdrive gdrive_use_service_account true

echo "✅ DVC remote 'mygdrive' configured."

```

### 4. Run the System

Inside the container:

```bash
# Run pipeline manually
python flows/dvc_pipeline.py

# Run UI
streamlit run app/streamlit_app.py
```

Or use the **postStartCommand** to auto-run the pipeline.

## Core Tools

- **Streamlit** for the web UI
- **DVC** for data and model versioning
- **MLflow** for metrics logging
- **Prefect** for orchestrating the pipeline
- **Docker** to containerize everything
- **GDrive** (via service account) as your DVC remote

## Best Practices

- Don’t commit `.env`, secrets, or DVC credentials
- Use `dvc push` after every data/model change
- Use `prefect` only inside the container to match the environment
- Use GitHub Actions later for automation

## 💡 Useful Commands

```bash
dvc repro               # Run pipeline
dvc push                # Push to GDrive remote
streamlit run app/streamlit_app.py
mlflow ui               # Launch tracking UI
```
