# Sentiment Analysis of Product Reviews

A machine learning system that classifies product review text as **Positive** or **Negative** using four NLP classifiers and a majority-vote ensemble, deployed as a Flask REST API and integrated into a live React web application.

---

## Dataset

- **Format:** fastText-formatted product review data (`test.ft.txt`) with `__label__1` (Negative) and `__label__2` (Positive)
- **Target:** Binary sentiment (`1` → `Negative`, `2` → `Positive`)
- **Split:** 80/20 stratified train/validation split (`random_state=42`)
- **Note:** `test.ft.txt` is **not included** in this directory. Place it in this directory before running `train_and_save.py`.

---

## Preprocessing & Feature Engineering

Applied identically during training (`train_and_save.py`) and at inference time (`app.py`):

1. **Text cleaning (`clean_text`)**:
   - Lowercases text
   - Strips URLs (`http\S+`) and HTML tags (`<[^>]+>`)
   - Removes non-alphanumeric characters except apostrophes (`[^a-z0-9\s']`)
   - Collapses extra whitespace
2. **TF-IDF vectorization** (`vectorizer.pkl`):
   - `TfidfVectorizer(ngram_range=(1, 2), min_df=2, max_df=0.95, stop_words='english')`
3. **Lexical features** (combined with TF-IDF via `scipy.sparse.hstack`):
   - `char_count` — length of cleaned text
   - `word_count` — number of words
   - `avg_word_length` — `char_count / (word_count + 1)`
   - `exclamation_count` — count of `!`
   - `question_count` — count of `?`

---

## Models

| Model | Algorithm | Key Hyperparameters | Saved As |
|---|---|---|---|
| Logistic Regression | `sklearn.linear_model.LogisticRegression` | `max_iter=1000` | `model_lr.pkl` |
| SVM | `sklearn.svm.LinearSVC` | `max_iter=2000` | `model_svm.pkl` |
| Naive Bayes | `sklearn.naive_bayes.MultinomialNB` | defaults | `model_nb.pkl` |
| Ridge Classifier | `sklearn.linear_model.RidgeClassifier` | defaults | `model_ridge.pkl` |

The `.pkl` models and `vectorizer.pkl` are loaded into memory at Flask server startup for fast inference without retraining on each request.

---

## Inference & Majority Vote

1. User submits a product review (`text`, minimum 3 characters) via the web form
2. Input is cleaned and transformed into combined TF-IDF + lexical features
3. All four models predict independently (`Positive` or `Negative`)
4. **Majority vote**: `Positive` if positive votes ≥ negative votes, otherwise `Negative`
5. **Confidence**: percentage of models agreeing with the majority prediction (`(votes / 4) * 100`)

---

## API Endpoints

**Base URL:** `http://localhost:5002` (or deployed **PythonAnywhere** URL via `PRODUCT_REVIEW_FLASK_URL`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/sentiment/predict` | Predict review sentiment across all 4 models |
| `GET` | `/sentiment/health` | Health check |

### Example Request

```json
POST /sentiment/predict
{
  "text": "Great build quality and fast shipping!"
}
```

### Example Response

```json
{
  "success": true,
  "text": "Great build quality and fast shipping!",
  "predictions": {
    "logistic_regression": "Positive",
    "svm": "Positive",
    "naive_bayes": "Positive",
    "ridge": "Positive"
  },
  "majority": "Positive",
  "confidence": 100.0,
  "timing": {
    "preprocessing_ms": 1.24,
    "model_ms": {
      "logistic_regression": 0.31,
      "svm": 0.22,
      "naive_bayes": 0.19,
      "ridge": 0.21
    },
    "total_ms": 2.35
  }
}
```

---

## Web Interface & PythonAnywhere Integration

This service is connected to a **React frontend** (`/techspace/Sentiment-Analysis-of-Product-Reviews`) via an **Express.js proxy server** (`server/routes/productReview.js`), which forwards requests to `PRODUCT_REVIEW_FLASK_URL` (defaulting to `http://localhost:5002` locally).

In production, this Flask app is hosted on **PythonAnywhere** using a Python `3.12.7` virtual environment and WSGI (`from app import app as application`).

---

## Files in This Repository

```text
ml-service-ProductReview/
|
|-- train_and_save.py   <- Training and evaluation script for all 4 classifiers
|-- app.py              <- Flask REST API server
|-- requirements.txt    <- Python dependencies
|-- .python-version     <- Python version pin (3.12.7)
|-- README.md           <- This file
|-- vectorizer.pkl      <- Fitted TfidfVectorizer
|-- model_lr.pkl        <- Logistic Regression model
|-- model_svm.pkl       <- LinearSVC (SVM) model
|-- model_nb.pkl        <- Multinomial Naive Bayes model
|-- model_ridge.pkl     <- Ridge Classifier model
```

---

## Local Setup

```bash
# 1. Enter this directory
cd ml-service-ProductReview

# 2. Install dependencies
pip install -r requirements.txt

# 3. Place test.ft.txt in this directory and train/export models
python train_and_save.py

# 4. Start the Flask API server
python app.py
# Runs on http://localhost:5002
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| ML | scikit-learn 1.7.1, SciPy 1.14.1 |
| Data processing | pandas 2.2.3, NumPy 2.2.6 |
| API | Flask 3.0.0, flask-cors 4.0.0 |
| Production server | gunicorn 23.0.0 (hosted on PythonAnywhere) |
| Frontend | React |
| Proxy | Express.js |
