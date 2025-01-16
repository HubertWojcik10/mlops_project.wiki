## How to run the API locally?
- `pip install fastapi uvicorn`
- from the root folder, run `uvicorn src.mlops_project.api:app --reload`
- for a better UI experience, navigate to _http://localhost:8000/docs_

## API Endpoints 
The API currently contains 3 endpoints - sample data, sample prediction, sample prediction from file (image).
Prerequisites: 
- a trained model accessible locally (make sure to align the path)

1. Sample Data:
- every time the endpoint is called, it outputs a sample image. Useful for EDA.
2. Sample Prediction:
- browse around predictions by inserting test sample_ids (think of them as image indices). Useful to check the exact predictions of a model.
3. Sample from File:
- insert your images (you can use the sample data endpoint) and find out the model outputs!
