# Chest CT Scan Classification: MLOps Pipeline with DVC, MLflow and Docker

A binary image classifier for chest CT scans (adenocarcinoma vs normal), built on transfer learning from VGG16. The focus is the **MLOps around the model**: a modular stage-based pipeline, DVC for reproducibility, MLflow (via DagsHub) for experiment tracking, a Flask app for training and prediction, and Docker/Jenkins for deployment.

Built as a learning project for end-to-end deep-learning MLOps.

---

## Pipeline

Four stages, each a separate component, orchestrated by `main.py` and `dvc.yaml`:

| Stage | Component | What it does |
|---|---|---|
| 1. Data ingestion | `components/data_ingestion.py` | Downloads and unzips the CT-scan dataset |
| 2. Prepare base model | `components/prepare_base_model.py` | Loads VGG16 (ImageNet weights, no top) and adds a classification head |
| 3. Model training | `components/model_trainer.py` | Trains with optional augmentation, using settings from `params.yaml` |
| 4. Model evaluation | `components/model_evaluation.py` | Scores the model, writes `scores.json` and logs metrics and the model to MLflow |

Configuration is split into `config/config.yaml` (paths and URLs), `params.yaml` (hyperparameters) and typed config entities, following a config-manager pattern.

## App

`app.py` (Flask):
- `GET /`: upload page
- `GET|POST /train`: re-runs the training pipeline
- `POST /predict`: classifies an uploaded CT image

## Run it

```bash
pip install -r requirements.txt

dvc repro                # run all pipeline stages
python app.py            # start the web app
```

For MLflow tracking on DagsHub, set these in your environment (never commit real values):

```bash
export MLFLOW_TRACKING_URI=<your DagsHub MLflow URI>
export MLFLOW_TRACKING_USERNAME=<DAGSHUB_USERNAME>
export MLFLOW_TRACKING_PASSWORD=<DAGSHUB_TOKEN>
```

## Deployment

- `Dockerfile` / `docker-compose.yml`: containerised app
- `.jenkins/Jenkinsfile`: CI/CD pipeline that builds the image, pushes it to Amazon ECR and deploys it. Credentials come from the Jenkins credential store.

## Results

`params.yaml` is set to **2 epochs** to keep the pipeline quick to run end to end, which gives about 57% test accuracy (`scores.json`). The point of the project is the pipeline, not a tuned model. More epochs, fine-tuning the upper VGG16 blocks and class weighting are the obvious next steps.

## Tech

Python · TensorFlow/Keras (VGG16) · DVC · MLflow · DagsHub · Flask · Docker · Jenkins · AWS ECR

> Model weights, MLflow run artefacts and the dataset archive aren't stored in this repo; the pipeline downloads or rebuilds them.
