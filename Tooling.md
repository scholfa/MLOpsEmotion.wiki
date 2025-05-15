The **MLOpsEmotion** project uses various tools and technologies to streamline development and deployment. Below is a summary:

## 1. Machine Learning Framework
- **Transformers**: Pre-trained models for audio classification (e.g., Hugging Face).
- **PyTorch**: Inference and retraining of the models.

## 2. Data Management
- **DVC + Git**: Tracks data and model versions.
- **Google Drive**: Large file storage.

## 3. Feature Extraction and Preprocessing
- **SoundFile**: Audio file handling and feature extraction.
- **Librosa**: Feature extraction from audio.
- **Numpy**: Preprocessing the data (e.g. Normalization).

## 4. MLOps Tools
- **Prefect**: Orchestrates the DVC pipeline.
- **MLflow**: Tracks experiments and model performance.

## 5. Deployment
- **FastAPI**: Serves the emotion recognition model as an API.
- **Streamlit**: Provides a user-friendly interface for uploading audio files.
- **Docker/Podman**: Containerizes the application for consistent deployment.

## 6. Automation
- **Makefile**: Automates tasks like building containers, running pipelines, and cleaning up resources.

## 7. Testing and Logging
- **Custom Scripts**: Scripts generate logs and metrics.
- **Logging**: Outputs are stored in `data/metadata` for debugging and monitoring.

## 8. Documentation
- **Wiki**: Repository wiki for documentation.