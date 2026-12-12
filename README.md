# Insurance Premium Prediction API

A machine-learning-powered REST API that predicts an insurance premium
category from user information. Built with **Python, FastAPI, Pydantic,
Pandas, and Scikit-learn**, this project exposes a trained
classification model through validated HTTP endpoints.

The API accepts demographic, lifestyle, income, city, and occupation
details, derives additional features such as BMI, age group, lifestyle
risk, and city tier, and returns the predicted category with confidence
and class probabilities.

> **Note:** This application predicts an insurance premium *category*
> (classification), not an exact premium amount in currency.

## Features

-   **REST API with FastAPI:** Exposes prediction, health-check, and
    home endpoints.
-   **Input validation:** Uses Pydantic to validate incoming fields and
    enforce constraints.
-   **Automatic feature engineering:** Derives BMI, age group, lifestyle
    risk, and city tier from the submitted information.
-   **City-tier mapping:** Maps a user's city to Tier 1, Tier 2, or Tier
    3 using configured city lists.
-   **ML model inference:** Loads a serialized Scikit-learn-compatible
    model and predicts the premium category.
-   **Confidence score:** Returns the highest predicted class
    probability.
-   **Class probabilities:** Returns probabilities for all classes
    exposed by the trained model.
-   **Health endpoint:** Reports API status, model version, and whether
    the model loaded.
-   **Docker support:** Includes a Dockerfile to build and run the API
    in a container.
-   **Interactive API documentation:** FastAPI provides Swagger UI and
    ReDoc.

## Tech Stack

  Technology      Purpose
  --------------- -----------------------------------------
  Python 3.11     Application runtime (Docker base image)
  FastAPI         REST API framework
  Pydantic        Request validation and computed fields
  Scikit-learn    Machine learning model inference
  Pandas          Creating the model input DataFrame
  NumPy / SciPy   Scientific Python dependencies
  Uvicorn         ASGI server
  Docker          Containerization

## How It Works

``` mermaid
flowchart TD
    A([Client sends user details]) --> B[FastAPI POST /predict]
    B --> C[Pydantic validates request]
    C --> D[Derive BMI, age group, lifestyle risk and city tier]
    D --> E[Build model input features]
    E --> F[Load trained model and run inference]
    F --> G[Predict premium category]
    F --> H[Calculate class probabilities]
    G --> I[Build prediction response]
    H --> I
    I --> J([Return JSON response])
```

### Feature Engineering

The API accepts the following user details:

-   Age
-   Weight
-   Height
-   Annual income in LPA
-   Smoker status
-   City
-   Occupation

It then derives additional model features:

  -----------------------------------------------------------------------
  Derived feature                     Logic in the current code
  ----------------------------------- -----------------------------------
  BMI                                 `weight / (height ** 2)`

  Age group                           `young`, `adult`, `middle_aged`, or
                                      `senior`

  Lifestyle risk                      `high`, `medium`, or `low`, based
                                      on smoking status and BMI

  City tier                           `1`, `2`, or `3`, based on
                                      configured city lists
  -----------------------------------------------------------------------

The accepted occupation values are `retired`, `freelancer`, `student`,
`government_job`, `business_owner`, `unemployed`, and `private_job`.

## API Endpoints

  -----------------------------------------------------------------------
  Method                  Endpoint                Description
  ----------------------- ----------------------- -----------------------
  `GET`                   `/`                     Returns the API welcome
                                                  message

  `GET`                   `/health`               Returns service status,
                                                  model version, and
                                                  model-loaded status

  `POST`                  `/predict`              Validates user details
                                                  and predicts an
                                                  insurance premium
                                                  category
  -----------------------------------------------------------------------

### 1. Home

``` http
GET /
```

Example response:

``` json
{
  "message": "Insurance Premium Prediction API"
}
```

### 2. Health Check

``` http
GET /health
```

Example response:

``` json
{
  "status": "OK",
  "version": "1.0.0",
  "model_loaded": true
}
```

### 3. Predict Insurance Premium Category

``` http
POST /predict
Content-Type: application/json
```

Example request:

``` json
{
  "age": 30,
  "weight": 70,
  "height": 1.75,
  "income_lpa": 12.5,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "private_job"
}
```

This is an illustrative request; the model output depends on the trained
model artifact and input values.

Example response shape (class labels and probabilities depend on the
trained model):

``` json
{
  "response": {
    "predicted_category": "Medium",
    "confidence": 0.8432,
    "class_probabilities": {
      "Low": 0.01,
      "Medium": 0.8432,
      "High": 0.1468
    }
  }
}
```

The current endpoint wraps the prediction object inside the `response`
key.

## Getting Started

### Prerequisites

-   Python 3.11 recommended (the Dockerfile uses `python:3.11-slim`).
-   pip.
-   The trained model artifact expected at `model/model.pkl`.

### 1. Clone the repository

``` bash
git clone https://github.com/Pankhurigupta07/insurance-premium-prediction-fastapi.git
cd insurance-premium-prediction-fastapi
```

### 2. Create a virtual environment

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Start the API

``` bash
uvicorn app:app --reload
```

The API will be available at:

-   Base URL: `http://127.0.0.1:8000`
-   Swagger UI: `http://127.0.0.1:8000/docs`
-   ReDoc: `http://127.0.0.1:8000/redoc`
-   Health check: `http://127.0.0.1:8000/health`

## Run with Docker

Build the image from the repository root:

``` bash
docker build -t insurance-premium-api .
```

Run the container:

``` bash
docker run -p 8000:8000 insurance-premium-api
```

Then open `http://localhost:8000/docs`.

The Dockerfile starts Uvicorn on `0.0.0.0:8000`.

## Example cURL Request

``` bash
curl -X POST "http://127.0.0.1:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "age": 30,
    "weight": 70,
    "height": 1.75,
    "income_lpa": 12.5,
    "smoker": false,
    "city": "Mumbai",
    "occupation": "private_job"
  }'
```

## Project Structure

``` text
insurance-premium-prediction-fastapi/
│
├── app.py
│   └── FastAPI application and API endpoints
│
├── config/
│   └── city_tier.py
│       └── Tier 1 and Tier 2 city definitions
│
├── model/
│   ├── predict.py
│   │   └── Loads the serialized model and performs prediction
│   └── model.pkl
│       └── Trained model artifact required at runtime
│
├── schema/
│   ├── user_input.py
│   │   └── Pydantic request schema and computed features
│   └── prediction_response.py
│       └── Prediction response schema
│
├── requirements.txt
├── Dockerfile
└── .gitignore
```

## Model Inference Details

The inference module:

1.  Loads the serialized model from `model/model.pkl`.
2.  Converts the engineered input features into a Pandas DataFrame.
3.  Calls `model.predict()` to obtain the predicted category.
4.  Calls `model.predict_proba()` to obtain class probabilities.
5.  Returns the predicted category, maximum probability as confidence,
    and a mapping of class labels to probabilities.

The model version currently exposed by the health endpoint is `1.0.0`.

## Input Validation

The Pydantic request schema enforces constraints including:

-   Age must be greater than 0 and less than 120.
-   Weight and income must be positive.
-   Height must be positive and less than 2.5 metres.
-   Smoker must be a Boolean.
-   Occupation must match one of the supported values.
-   City input is stripped of surrounding whitespace and title-cased
    before city-tier mapping.

Invalid request data is rejected by FastAPI/Pydantic validation.

## Current Scope and Considerations

-   The API returns a predicted category and probability scores; it does
    not calculate or guarantee an actual insurer quote.
-   Predictions depend on the trained model artifact and the feature
    definitions used during training.
-   The model file must be present at `model/model.pkl` and must be
    compatible with the Python and library versions in the environment.
-   The serialized model is loaded using Python `pickle`. Only load
    trusted model files; untrusted pickle files can execute arbitrary
    code.
-   The API currently returns a generic HTTP 500 response if prediction
    execution raises an exception. Production deployments should use
    structured error responses and logging.
-   The repository includes a Dockerfile and pinned package versions in
    `requirements.txt`; verify the model artifact is included and
    available in the Docker build context before building.

## Possible Future Enhancements

-   Add automated tests for input validation, feature engineering, and
    prediction endpoints.
-   Add structured exception handling and application logging.
-   Add model metadata, training-data documentation, and evaluation
    metrics.
-   Add model artifact versioning and reproducible training
    instructions.
-   Add request examples and response schemas for all endpoints.
-   Add CI checks and a deployment guide.
-   Add monitoring for latency, prediction distribution, and model
    drift.

## Author

**Pankhuri Gupta**

-   GitHub: [@Pankhurigupta07](https://github.com/Pankhurigupta07)
-   Repository:
    [insurance-premium-prediction-fastapi](https://github.com/Pankhurigupta07/insurance-premium-prediction-fastapi)

------------------------------------------------------------------------

If you find this project useful, consider giving the repository a ⭐.
