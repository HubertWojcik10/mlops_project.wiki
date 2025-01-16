## How to run the API locally?
- `pip install fastapi uvicorn`
- from the root folder, run `uvicorn src.mlops_project.api:app --reload`
- for a better UI experience, navigate to _http://localhost:8000/docs_

## API Endpoints 
The API currently contains 3 endpoints - sample data, sample prediction, sample prediction from file (image).
Prerequisites: 
- a trained model accessible locally (make sure to align the path)

1. Sample Data:
- every time the endpoint is called, it outputs a sample image. Useful for EDA. Note: the bigger the size you select, the bigger the image will be, but the resolution might be bad.
2. Sample Prediction:
- browse around predictions by inserting test sample_ids (think of them as image indices). Useful to check the exact predictions of a model.
3. Sample from File:
- insert your images (you can use the sample data endpoint) and find out the model outputs!

![Screenshot 2025-01-16 at 15 37 22](https://github.com/user-attachments/assets/6465eeef-d195-42bd-838c-047bc406b005)
