The **MLOpsEmotion** project uses various tools and technologies to streamline development and deployment. Below is a summary:

## 1. Machine Learning Framework
- **Transformers**: Pre-trained models for audio classification (e.g., Hugging Face).

## 2. Data Management
- **DVC**: Tracks data and model versions.
- **SoundFile**: For audio file handling.
- **Librosa**: For audio additional audio handling.

## 3. MLOps Tools
- **Prefect**: Orchestrates the DVC pipeline.
- **MLflow**: Tracks experiments and model performance.

## 4. Deployment
- **FastAPI**: Serves the emotion recognition model as an API.
- **Streamlit**: Provides a user-friendly interface for uploading audio files.
- **Docker/Podman**: Containerizes the application for consistent deployment.

## 5. Automation
- **Makefile**: Automates tasks like building containers, running pipelines, and cleaning up resources.

## 6. Testing and Logging
- **Custom Scripts**: Scripts generate logs and metrics.
- **Logging**: Outputs are stored in `data/metadata` for debugging and monitoring.