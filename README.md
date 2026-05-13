# Intrusion Detection System

This repository contains a Machine Learning-based intrusion detection pipeline built as an IDS research project. The core implementation lives in the `FML Project` folder and uses a trained Random Forest model to classify network traffic as normal or attack, then stores results in a PostgreSQL database.

## Project Structure

- `FML Project/pipeline.py` - Main ETL pipeline for loading new traffic, preprocessing, predicting with the trained model, generating SHAP-based attack explanations, and inserting results into PostgreSQL.
- `FML Project/random_forest_model.pkl` - Serialized trained Random Forest classifier.
- `FML Project/scaler.pkl` - Serialized scaler object used to normalize features before prediction.
- `FML Project/preprocessing_utils.py` - Placeholder module for preprocessing helper functions.
- `FML Project/test_pipeline.py` - Placeholder module for pipeline testing.
- `FML Project/fml-project_2.ipynb` - Notebook likely containing project exploration, modeling, or reporting work.
- `FML Project/Random_forest.ipynb` - Notebook likely used for training and evaluating the Random Forest model.
- `FML Project/*.pdf` - Design documents, reports, model output graphs, and presentation materials.


## Dependencies

The pipeline requires the following Python packages:

- `pandas`
- `numpy`
- `joblib`
- `shap`
- `sqlalchemy`
- `psycopg2`
- `scikit-learn` (for model/scaler serialization compatibility)

Install dependencies with pip:

```bash
pip install pandas numpy joblib shap sqlalchemy psycopg2-binary scikit-learn
```

## Setup

1. Install PostgreSQL and create a database named `IntrusionDB`.
2. Create or verify a table named `network_traffic` with columns matching the pipeline output.
3. Place the input file `new_network_traffic.csv` in the `FML Project` folder, or update `pipeline.py` with the correct path.
4. Update the PostgreSQL connection string in `FML Project/pipeline.py` if needed:

```python
db_connection_str = 'postgresql+psycopg2://postgres:<password>@localhost:5432/IntrusionDB'
```

> Note: The example connection string in the code currently uses a hard-coded password and database name. Replace it with secure values for production.

## Running the Pipeline

From the `FML Project` folder:

```bash
python pipeline.py
```

The script will:
- load the input CSV,
- preprocess and predict each row,
- compute SHAP-based top risk features for detected attacks,
- append the results to the PostgreSQL table.

## Notes

- The repository contains training and evaluation notebooks, reports, and output graphs, but the production-ready pipeline logic is concentrated in `FML Project/pipeline.py`.
- The pipeline assumes the saved scaler and model expect the specific feature set produced by the original training process.
