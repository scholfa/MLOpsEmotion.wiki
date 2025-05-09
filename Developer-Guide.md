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
* **Linux** for the storage of the secrets (i was lazy and used a absolut path in docker-compose)
* **Podman** + **podman-compose** (or Docker + docker-compose if you change the makefile...)
* **Python 3.12** on host
* **Git**
* A Google service-account JSON at `~/.secrets/gdrive-sa.json`, provided through our Teams-Group... if you are a part of it
* A Google Drive folder ID (set in `.env`), also provided through our Teams-Group...

---
### Project-Team Setup

To skip the "First-Time Setup" of DVC, environment variables and secrets, use the files provided through `Teams` and copy them to the following locations.
![DVC and .env setup](https://github.com/scholfa/MLOpsEmotion/blob/main/doc/img/scrnsht_path_for_env_var.png)
![Secrets path](https://github.com/scholfa/MLOpsEmotion/blob/main/doc/img/scrnsht_path_for_secrets.png)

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
Nice setup guide for the dvc git initialization on [Medium from @ajithkumar](https://medium.com/@ajithkumarv/setting-up-a-workflow-with-dvc-google-drive-and-github-actions-f3775de4bf63)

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

There are more useful commands in the makefile... but these are the once I used the most.

```bash
make build    # builds app & inference images
make up       # starts all services in detached mode
make down     # stops all services
make clean    # cleanup the whole thing 
make logs     # follows all logs
make status   # shows container status
```

Once everything is up and running (check logs to see the progress) you can access the tools as shown below:

* **Streamlit UI** → [http://localhost:8501/](http://localhost:8501)
* **MLflow UI**   → [http://localhost:5000/](http://localhost:5000)
* **Prefect UI**  → [http://localhost:4200/](http://localhost:4200)
* **Inference API** → [http://localhost:8000/infer](http://localhost:8000/infer)

---

### DVC
To play a bit with DVC you can find here a little list of commands. Run them in the terminal of the App-Container. We only make local commits in the container (nothing is actually committed to our repository) Keep this in mind e.g. when you want to compare metrics, you will first have to run a few pipelines otherwise there are no local commits to compare with...

#### Fundamentals
1. **Initialize DVC**  
   ```bash
   dvc init
   ```
   Sets up DVC in your repository.

2. **Track Data**  
   ```bash
   dvc add <file_or_directory>
   ```
   Tracks files or directories with DVC.

3. **Push Data to Remote**  
   ```bash
   dvc push
   ```
   Uploads tracked data to remote storage.

4. **Pull Data from Remote**  
   ```bash
   dvc pull
   ```
   Downloads tracked data from remote storage.

5. **Reproduce Pipelines**  
   ```bash
   dvc repro
   ```
   Re-runs pipeline stages with outdated outputs.

#### Working with Metrics
1. **Define Metrics**  
   Add metrics to your dvc.yaml file:
   ```yaml
   metrics:
     - metrics.json
   ```

2. **Show Metrics**  
   Display the current metrics:
   ```bash
   dvc metrics show
   ```

3. **Compare Metrics Between Commits**  
   Compare metrics between the latest commit and the previous one:
   ```bash
   dvc metrics diff
   ```

4. **Compare Metrics Across Multiple Commits**  
   Compare metrics across a range of commits:
   ```bash
   dvc metrics diff --rev HEAD~5..HEAD
   ```

5. **Compare Experiment Metrics**  
   Compare metrics between experiments:
   ```bash
   dvc exp diff
   ```

6. **Visualize Metrics**  
   Use `dvc plots` for visualizing metrics:
   - Show plots:
     ```bash
     dvc plots show
     ```
   - Compare plots:
     ```bash
     dvc plots diff
     ```