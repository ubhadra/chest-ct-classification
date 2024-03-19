# Chest-Disease-Classification-from-Chest-CT-Scan-Image

## Workflows
1. Update config.yaml
2. Update params.yaml
3. Update the entity
4. Update the configuration manager in src config
5. Update the components
6. Update the pipeline
7. Update the main.py
8. Update the dvc.yaml


## New Mlflow Dagshub Connection URI
MLFLOW_TRACKING_URI=https://dagshub.com/<DAGSHUB_USER>/Chest-Disease-Classification-from-Chest-CT-Scan-Image.mlflow \
MLFLOW_TRACKING_USERNAME=<DAGSHUB_USERNAME> \
MLFLOW_TRACKING_PASSWORD=<DAGSHUB_TOKEN> \
python script.py


# New Run from Bash Terminal
export MLFLOW_TRACKING_URI=https://dagshub.com/<DAGSHUB_USER>/Chest-Disease-Classification-from-Chest-CT-Scan-Image.mlflow
export MLFLOW_TRACKING_USERNAME=<DAGSHUB_USERNAME>
export MLFLOW_TRACKING_PASSWORD=<DAGSHUB_TOKEN>



## Old Mlflow Dagshub Connection URI
MLFLOW_TRACKING_URI=https://dagshub.com/<DAGSHUB_USER>/MLflow_Demo.mlflow \
MLFLOW_TRACKING_USERNAME=<DAGSHUB_USERNAME> \
MLFLOW_TRACKING_PASSWORD=<DAGSHUB_TOKEN> \
python script.py

# Old Run from Bash Terminal
export MLFLOW_TRACKING_URI=https://dagshub.com/<DAGSHUB_USER>/MLflow_Demo.mlflow
export MLFLOW_TRACKING_USERNAME=<DAGSHUB_USERNAME>
export MLFLOW_TRACKING_PASSWORD=<DAGSHUB_TOKEN>
