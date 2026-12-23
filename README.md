# Student Performance Prediction

A web app that predicts a student's grade class (A, B, C, D or F) from background, study habits and activities. It has a Flask REST API serving a scikit-learn Support Vector Machine (SVM), a static HTML/JavaScript frontend, and the Jupyter notebooks used to explore the data and compare models.

## Contents

- [Features](#features)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Input fields](#input-fields)
- [Model](#model)
- [Known limitations](#known-limitations)

## Features

- Predict the grade class of a single student through a form.
- Upload a CSV to predict a whole group.
- Export bulk results to CSV or PDF.
- Use the REST API directly, without the frontend.

## Project structure

```
student performance prediction analysis/
├── student-performance-webapp-main/        # Backend and data science
│   ├── app.py                              # Flask entry point and routes
│   ├── student_performance.py              # Input parsing and prediction logic
│   ├── requirements.txt
│   ├── model/data_model.pkl                # Model loaded by the API
│   ├── Student_test_data.csv               # Sample file for bulk prediction
│   └── Science/                            # Notebooks, datasets, experiment models
└── student-performance-webapp-Frontend/    # Static frontend
    ├── index.html                          # Home page
    ├── single.html, script.js              # Single-student form
    ├── result.html, result.js              # Single result
    ├── upload.html, Upload.js              # Bulk upload
    ├── result-bulk.html, result-bulk.js    # Bulk results and export
    ├── about.html
    └── style.css
```

## Getting started

### Prerequisites

- Python 3.10 or later (the API was checked on 3.12)
- A modern web browser
- An internet connection, as the pages load libraries from CDNs

### 1. Run the backend

```bash
cd student-performance-webapp-main
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
flask run
```

The API runs at `http://127.0.0.1:5000`, the address the frontend expects. Running `python app.py` instead uses port `3030` (or `PORT`), which the frontend will not find.

### 2. Allow the frontend to call the API

The backend does not yet send CORS headers, so the browser blocks the frontend from reading its responses. To fix this for local development:

```bash
pip install flask-cors
```

Add to `app.py`:

```python
from flask_cors import CORS

CORS(app)  # place after app = Flask(__name__)
```

Also add `flask-cors` to `requirements.txt`, then restart the server.

### 3. Run the frontend

In a second terminal:

```bash
cd student-performance-webapp-Frontend
python -m http.server 8000
```

Open `http://localhost:8000`.

## API reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/`, `/student`, `/students` | Welcome message |
| POST | `/student` | Predict one student (JSON body) |
| POST | `/students` | Predict many students (CSV upload) |

### Predict one student

```bash
curl http://127.0.0.1:5000/student \
  -H "Content-Type: application/json" \
  -d '{"Gender":0,"Ethnicity":1,"ParentalEducation":3,"StudyTimeWeekly":10.5,
       "Absences":3,"Tutoring":1,"ParentalSupport":2,"Extracurricular":1,
       "Sports":0,"Music":1,"Volunteering":0}'
```

The response echoes the input and adds the prediction:

```json
{
  "Gender": 0,
  "...": "...",
  "Predictions": 1.0,
  "PredictedGradeClass": "B"
}
```

### Predict many students

Run from the backend folder:

```bash
curl http://127.0.0.1:5000/students -F "file=@Student_test_data.csv"
```

The CSV needs all the input fields below, plus `StudentID` and `Age`. The response is a JSON array with one object per student. Errors are returned as `{"error": "..."}` with status `200`, so check the body.

## Input fields

| Field | Values |
|---|---|
| `Gender` | 0 Male, 1 Female |
| `Ethnicity` | 0 Caucasian, 1 African American, 2 Asian, 3 Other |
| `ParentalEducation` | 0 None, 1 High School, 2 Some College, 3 Bachelor's, 4 Higher |
| `StudyTimeWeekly` | Hours, 0 to 20 |
| `Absences` | 0 to 30 |
| `Tutoring` | 0 No, 1 Yes |
| `ParentalSupport` | 0 None, 1 Low, 2 Moderate, 3 High, 4 Very High |
| `Extracurricular` | 0 No, 1 Yes |
| `Sports` | 0 No, 1 Yes |
| `Music` | 0 No, 1 Yes |
| `Volunteering` | 0 No, 1 Yes |

`StudentID` and `Age` are not used for prediction. Ranges are documented but not enforced by the API.

## Model

- **Algorithm:** scikit-learn `SVC` with default settings.
- **Data:** `Science/Student_performance_data.csv`, 2,392 students. `GPA` is excluded from the inputs.
- **Accuracy:** about 73% on a stratified 25% split (`random_state=42`). Always predicting F would score about 51%.

| Grade | Precision | Recall | Students in split |
|---|---|---|---|
| A | 0.00 | 0.00 | 27 |
| B | 0.53 | 0.46 | 67 |
| C | 0.53 | 0.63 | 98 |
| D | 0.57 | 0.63 | 103 |
| F | 0.90 | 0.92 | 303 |

These figures come from re-running the saved model on that split. Its training rows are not recorded with it, so they may overlap the split and should not be treated as a clean held-out score.

The notebooks in `Science/` also compare Logistic Regression, K-Nearest Neighbours, Decision Tree, Random Forest, Gradient Boosting, AdaBoost and Gaussian Naive Bayes.

## Known limitations

- **Grade A is not identified.** The model found none of the A students in the split above, likely because they are under 5% of the data.
- **Missing input validation.** Fields are not marked as required, and values are not range-checked.
- **Frontend gaps.** `index.html` links to `input.html` and uses `individual.svg` and `bulk.svg`, none of which are included.
- **Development setup only.** API addresses are hard-coded, and `python app.py` enables Flask debug mode on all network interfaces. Do not deploy it like this.
- **Sensitive attributes.** The model uses gender and ethnicity. Its fairness has not been assessed, so it should not be used to make decisions about real students.
