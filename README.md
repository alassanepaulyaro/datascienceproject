# Wine Quality Prediction - End-to-End Data Science Project

A comprehensive machine learning project for predicting wine quality using regression models. This project implements a complete ML pipeline from data ingestion to model deployment with MLflow experiment tracking and a Flask web application for predictions.

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [ML Pipeline Workflows](#ml-pipeline-workflows)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [MLflow Integration with DagsHub](#mlflow-integration-with-dagshub)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)

## Overview

This project predicts wine quality based on physicochemical properties using an ElasticNet regression model. The pipeline includes:

- **Data Ingestion**: Automated download and extraction of wine quality dataset
- **Data Validation**: Schema validation and data quality checks
- **Data Transformation**: Feature engineering and preprocessing
- **Model Training**: ElasticNet model with configurable hyperparameters
- **Model Evaluation**: MLflow-tracked metrics and model versioning
- **Deployment**: Flask web application for real-time predictions

## Project Structure

```
datascienceproject/
│
├── .github/
│   └── workflows/              # CI/CD pipeline configurations
│
├── artifacts/                  # Generated outputs (models, data, metrics)
│   ├── data_ingestion/
│   ├── data_validation/
│   ├── data_transformation/
│   ├── model_trainer/
│   └── model_evaluation/
│
├── config/
│   └── config.yaml            # Pipeline configuration
│
├── research/                  # Jupyter notebooks for experimentation
│   ├── 1_data_ingestion.ipynb
│   ├── 2_data_validation.ipynb
│   ├── 3_data_transformation.ipynb
│   ├── 4_model_trainer.ipynb
│   ├── 5_model_evaluation.ipynb
│   └── research.ipynb
│
├── src/datascience/
│   ├── components/            # Core ML components
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   ├── model_trainer.py
│   │   └── model_evaluation.py
│   │
│   ├── config/                # Configuration management
│   │   └── configuration.py
│   │
│   ├── constants/             # Project constants
│   │
│   ├── entity/                # Configuration entities
│   │   └── config_entity.py
│   │
│   ├── pipeline/              # Training and prediction pipelines
│   │   ├── data_ingestion_pipeline.py
│   │   ├── data_validation_pipeline.py
│   │   ├── data_transformation_pipeline.py
│   │   ├── model_trainer_pipeline.py
│   │   ├── model_evaluation_pipeline.py
│   │   └── prediction_pipeline.py
│   │
│   ├── utils/                 # Utility functions
│   │   └── common.py
│   │
│   └── __init__.py           # Logger setup
│
├── templates/                 # Flask HTML templates
│   ├── index.html            # Input form for predictions
│   └── result.html           # Prediction results page
│
├── app.py                     # Flask web application
├── main.py                    # Training pipeline orchestrator
├── params.yaml               # Model hyperparameters
├── schema.yaml               # Data schema definition
├── requirements.txt          # Python dependencies
├── setup.py                  # Package setup
├── template.py               # Project template generator
├── Dockerfile                # Container configuration
└── README.md                 # Project documentation
```

## ML Pipeline Workflows

The project implements a modular ML pipeline with five main stages:

### 1. Data Ingestion
- Downloads wine quality dataset from remote source
- Extracts and stores data in artifacts directory
- **Config**: `config.yaml` → `data_ingestion`

### 2. Data Validation
- Validates dataset schema against `schema.yaml`
- Checks column names and data types
- Generates validation status report
- **Config**: `config.yaml` → `data_validation`

### 3. Data Transformation
- Performs feature engineering and preprocessing
- Splits data into training and test sets
- Applies transformations for model compatibility
- **Config**: `config.yaml` → `data_transformation`

### 4. Model Training
- Trains ElasticNet regression model
- Uses hyperparameters from `params.yaml`
- Saves trained model as joblib artifact
- **Config**: `config.yaml` → `model_trainer`

### 5. Model Evaluation
- Evaluates model on test data
- Tracks metrics (RMSE, MAE, R²) using MLflow
- Logs parameters and artifacts to DagsHub
- **Config**: `config.yaml` → `model_evaluation`

## Technologies Used

### Core Technologies
- **Python 3.x**: Programming language
- **scikit-learn**: Machine learning algorithms
- **pandas**: Data manipulation
- **numpy**: Numerical computing

### ML Ops & Tracking
- **MLflow**: Experiment tracking and model registry
- **DagsHub**: Remote MLflow tracking server

### Web Framework
- **Flask**: Web application framework
- **Flask-Cors**: Cross-origin resource sharing

### Utilities
- **PyYAML**: Configuration file parsing
- **python-box**: Dict-like object access
- **joblib**: Model serialization
- **tqdm**: Progress bars
- **ensure**: Validation utilities

## Installation

### Prerequisites
- Python 3.8 or higher
- Git
- pip package manager

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd datascienceproject
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv

   # On Windows
   venv\Scripts\activate

   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install the project package**
   ```bash
   pip install -e .
   ```

## Usage

### Training the Model

Run the complete ML pipeline:

```bash
python main.py
```

This executes all five pipeline stages sequentially:
1. Data Ingestion
2. Data Validation
3. Data Transformation
4. Model Training
5. Model Evaluation

### Running the Web Application

1. **Start the Flask server**
   ```bash
   python app.py
   ```

2. **Access the application**
   - Open your browser and navigate to: `http://127.0.0.1:8080`

3. **Train the model via web interface**
   - Visit: `http://127.0.0.1:8080/train`
   - Wait for "Training Successful!" message

4. **Make predictions**
   - Return to: `http://127.0.0.1:8080`
   - Fill in the wine properties:
     - Fixed Acidity
     - Volatile Acidity
     - Citric Acid
     - Residual Sugar
     - Chlorides
     - Free Sulfur Dioxide
     - Total Sulfur Dioxide
     - Density
     - pH
     - Sulphates
     - Alcohol
   - Click "Predict" to get wine quality prediction

## MLflow Integration with DagsHub

Track experiments and models using MLflow integrated with DagsHub.

### Setup Instructions

#### Step 1: Create DagsHub Account
- Go to [https://dagshub.com](https://dagshub.com)
- Sign up or log in to your account

#### Step 2: Create New Repository
- Click "New Repository"
- Select "Connect to Git repository"
- Link your existing Git repository

#### Step 3: Get MLflow Credentials
1. Navigate to your DagsHub repository
2. Click "Remote" tab → "Experiments"
3. Copy the **MLflow tracking remote URL**
4. Click "Data" → "DVC"
5. Copy your **access token**

#### Step 4: Configure Environment Variables

Set the following environment variables:

```bash
# On Windows (PowerShell)
$env:MLFLOW_TRACKING_URI = "<your-mlflow-tracking-url>"
$env:MLFLOW_TRACKING_USERNAME = "<your-dagshub-username>"
$env:MLFLOW_TRACKING_PASSWORD = "<your-dagshub-access-token>"

# On macOS/Linux
export MLFLOW_TRACKING_URI="<your-mlflow-tracking-url>"
export MLFLOW_TRACKING_USERNAME="<your-dagshub-username>"
export MLFLOW_TRACKING_PASSWORD="<your-dagshub-access-token>"
```

#### Step 5: Run Training with Tracking

```bash
python main.py
```

All metrics, parameters, and artifacts will be logged to DagsHub.

#### Step 6: View Experiment Results

1. Go to your DagsHub repository
2. Click "Experiments" tab
3. View tracked metrics and parameters
4. Click "Go to MLflow UI" for detailed analysis:
   - Model metrics (RMSE, MAE, R²)
   - Hyperparameters (alpha, l1_ratio)
   - Model artifacts
   - Experiment comparison
   - Run history

## API Endpoints

### `GET /`
**Description**: Home page with input form for wine quality prediction

**Response**: HTML form for entering wine properties

---

### `GET /train`
**Description**: Triggers the complete ML training pipeline

**Response**:
- Success: `"Training Successful!"`
- Executes all five pipeline stages

---

### `POST /predict`
**Description**: Predicts wine quality based on input features

**Request Body** (Form Data):
```json
{
  "fixed_acidity": 7.4,
  "volatile_acidity": 0.7,
  "citric_acid": 0.0,
  "residual_sugar": 1.9,
  "chlorides": 0.076,
  "free_sulfur_dioxide": 11.0,
  "total_sulfur_dioxide": 34.0,
  "density": 0.9978,
  "pH": 3.51,
  "sulphates": 0.56,
  "alcohol": 9.4
}
```

**Response**: HTML page with predicted wine quality

## Configuration

### config.yaml
Defines paths and configurations for all pipeline stages:
- `artifacts_root`: Base directory for outputs
- `data_ingestion`: Source URL and data paths
- `data_validation`: Validation file paths
- `data_transformation`: Transformation settings
- `model_trainer`: Training data and model paths
- `model_evaluation`: Evaluation metrics paths

### params.yaml
Model hyperparameters:
```yaml
ElasticNet:
  alpha: 0.2        # Regularization strength
  l1_ratio: 0.1     # L1/L2 penalty ratio
```

### schema.yaml
Data schema definition:
- Column names and data types
- Target column specification
- Used for validation in pipeline stage 2

## Development Workflow

When adding new features or modifying the pipeline, follow this sequence:

1. **Update Configuration Files**
   - Modify `config.yaml` for new paths/settings
   - Update `schema.yaml` if data structure changes
   - Adjust `params.yaml` for hyperparameter tuning

2. **Define Configuration Entities**
   - Update `src/datascience/entity/config_entity.py`
   - Add dataclasses for new configurations

3. **Update Configuration Manager**
   - Modify `src/datascience/config/configuration.py`
   - Add methods to read new configurations

4. **Implement Components**
   - Create/update files in `src/datascience/components/`
   - Implement core logic for new features

5. **Create Pipeline**
   - Add/update pipeline in `src/datascience/pipeline/`
   - Integrate new components

6. **Update Main Orchestrator**
   - Modify `main.py` to include new pipeline stages

7. **Test in Research Notebooks**
   - Experiment in `research/` directory
   - Validate changes before production

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

