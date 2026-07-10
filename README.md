# Task 20 - End-to-End Pipeline & Deployment (Pickle + Flask)

## Project Overview

This project demonstrates an end-to-end Machine Learning pipeline deployment using Flask API and serialized model.

The system trains a machine learning model, saves the complete pipeline, loads it into a Flask service, and provides live prediction through API endpoints.

## Dataset

Dataset Used:
- Breast Cancer Wisconsin Dataset

Dataset stored as:

data/breast_cancer.csv


## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Flask
- Joblib / Pickle
- Jupyter Notebook


## ML Pipeline

Steps:

1. Data Loading
2. Train/Test Split
3. Feature Scaling
4. Random Forest Model Training
5. Model Evaluation
6. Model Serialization
7. Flask Deployment


## Model Serialization

The trained ML pipeline is saved using Joblib.

Model Path:

models/model.pkl


## API Endpoints

### Health Check Endpoint

GET Request:

/health


Response:

{
 "status":"healthy",
 "model":"loaded",
 "version":"v1.0"
}


### Prediction Endpoint

POST Request:

/predict


Input Format:

{
 "features":[values]
}


Output:

{
 "prediction":0,
 "confidence":0.97
}


## Error Handling

Implemented:

- Missing input validation
- Invalid feature validation
- Exception handling
- Graceful JSON error response


## Latency Testing

Prediction latency measured and saved.

Output:

outputs/latency_report.txt


## Output Evidence

Generated files:

- model_metrics.txt
- latency_report.txt
- error_handling_test.txt
- deployment_summary.txt


## Model Version

Current Version:

v1.0


## Status

Task Completed Successfully.

End-to-End ML Pipeline Deployment Verified.