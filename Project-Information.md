###  Speech Emotion Recognition with MLOps Workflow

This project is a modular MLOps pipeline for detecting emotions in speech using a pretrained Whisper model and emotion classifier. The system is built around Streamlit for user interaction, MLflow for model tracking and serving, and DVC for data versioning.

Users can upload or record speech via the web UI, which is then preprocessed and passed through an MLflow-served emotion recognition pipeline. The output is an emotion timeline, visualized interactively in Streamlit.

#### Key Features

- 🎙️ Audio Input: Upload or record speech in-browser
- 🔄 Data Versioning: Handled with DVC for raw and processed audio
- 🧠 Model Inference: Whisper based model + classifier served via MLflow
- 📊 Visualization: Emotion timeline rendered in Streamlit
- 📈 Tracking: Inference metrics and model versions logged with MLflow
- 🧪 Mock Retraining: Simulated retraining pipeline and redeployment flow

This project focuses on MLOps integration rather than training large models from scratch. It demonstrates best practices in experiment tracking, reproducibility, and maintainable deployment.

#### GUI
The user will interact with a GUI to record or upload the audio files. After processing the file in the application, the GUI will provide the possibility to play the audio file again and also provide the predicted emotion.

![Mock of the GUI](https://github.com/scholfa/MLOpsEmotion/blob/main/doc/img/mock_GUI.drawio.svg)

#### Used Tools (with Pros & Cons)

| Tool        | Purpose                              | Pros                                               | Cons                                                  |
|-------------|---------------------------------------|----------------------------------------------------|-------------------------------------------------------|
| **Streamlit** | Frontend UI & local web app            | 🔹 Fast to build <br> 🔹 Known from Labs <br> 🔹 Python-only | 🔸 Limited layout control <br> 🔸 Less flexible for production UIs |
| **Whisper based model** | Pretrained speech model             | 🔹 State-of-the-art accuracy <br> 🔹 plug & play from hugging face <br>🔹 Handles noisy inputs  | 🔸 Large model size <br> 🔸 Inference can be slow on CPU |
| **MLflow**  | Model tracking, serving & logging     | 🔹 Easy experiment logging <br> 🔹 Known from Labs <br>🔹 REST API & UI <br> 🔹 Built-in model registry | 🔸 Needs setup for production  |
| **DVC**     | Data versioning for audio/metadata     | 🔹 Git-like data tracking <br>  🔹 Known from Labs <br> 🔹 Remote storage support | 🔸 CLI-focused <br> 🔸 Requires user discipline for commits |
| **JSON** | Lightweight metadata storage       | 🔹 Simple and fast for prototyping | 🔸 Not scalable for large data volumes |


### Project structure
```mermaid
graph TD
  subgraph User_Interface[UI]
    A[User Uploads or Records Audio]
    B[Streamlit Web App]
    A --> B
  end

  subgraph Data_Handling[Data handling]
    B --> C[Preprocessing Pipeline]
    C --> D[DVC - Raw and Processed Audio]
    C --> E[Metadata Logging - JSON]
  end

  subgraph Model_Serving[Model serving]
    D --> F[MLflow-Served Emotion Recognition Pipeline - Whisper + Classifier]
    E --> F
    F --> G[Emotion Timeline Output]
  end

  subgraph Visualization 
    G --> H[Timeline Visualization in Streamlit]
  end

  subgraph Monitoring_and_Tracking[Montioring & Tracking]
    F --> I[MLflow - Log Inference Metrics]
    I --> J[MLflow - Model Evaluation]
  end

  subgraph Mock_Retraining[Retraining - Mock only]
    J --> K[Trigger - Metrics or Manual]
    K --> L[Simulate Retraining Script]
    L --> M[Register New Model in MLflow]
    M --> N[Update Production Model Tag]
    N --> F
  end

```

### Deployment strategies
This project is deployed using Azure App Service, which hosts a self-contained Streamlit app container. The app is built and deployed directly from the linked GitHub repository.

``` mermaid
graph TD
 subgraph Azure_App_Service["Azure App Service"]
        C["App Code - Streamlit + Whisper"]
        B["Streamlit App Container"]
        D["Data Directory - DVC-tracked audio + metadata"]
        E["MLflow Client - local logging"]
        F["Azure ML / AKS / Local Server"]
  end
    B --> C & D & E
    A["GitHub Repository"] --> B
    B <--> F
    C --> D & E
```

#### Components Overview
- GitHub Repository
    - Contains the full project codebase including the Streamlit app, model code, requirements, and startup script. Changes pushed here automatically trigger redeployment (if configured via Azure Deployment Center).

- Azure App Service (Streamlit Container)
    - Audio input (upload/record)
    - Emotion recognition using a pretrained Whisper model
    - Timeline visualization

- App Code
    - Implements the inference pipeline (Whisper + classifier), UI logic, and handles interactions with the data and tracking systems.

- Data Directory (DVC)
    - Stores raw and processed audio files and associated metadata. Data is versioned using DVC to ensure reproducibility.

- MLflow Client
    - Logs inference metrics and model metadata locally, simulating real-world model tracking and monitoring.

