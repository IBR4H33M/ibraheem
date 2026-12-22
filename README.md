# Ibraheem's Space (`ibraheemibnanwar.me`)

A full-stack personal portfolio and interactive web platform built with the **MERN** stack (MongoDB, Express.js, React, Node.js) and two standalone **Python Flask** machine learning microservices.

The frontend and Express backend are configured for deployment on **Vercel** (`vercel.json`), while the two Python ML services are designed to be hosted separately on **PythonAnywhere**.

---

## Core Features

- **Home & Flowchart Navigation (`/`)**: Interactive landing page featuring a custom flowchart-style navigation layout (`FlowchartNav`).
- **About Me (`/about`)**: Personal bio, profile photo, interests, and social links managed dynamically via `/api/profile`.
- **TechSpace (`/techspace`, `/techspace/:slug`)**: Showcases technical projects, skills/tools (`ToolsSelector`), and interactive live ML demos.
- **Gaming (`/gaming`)**: Displays recently played games, a high-resolution game captures gallery, and a public **Game Recommendation** submission form.
- **Fandom / Entertainment (`/fandom`)**: Curates Top 10 Movies and Top 10 TV Series rankings alongside public **Movie** and **TV Series Recommendation** forms.
- **Contact (`/contact`)**: Social profile links, configurable contact settings, and a direct contact message form stored in MongoDB.
- **Admin Dashboard (`/admin`)**: JWT-protected admin interface (`adminAuth` middleware) for managing profile info, projects, tools, movies, TV series, recent games, game captures, contact settings/messages, and reviewing visitor recommendations.
- **Dynamic SEO & Sitemap**: Route-aware `<title>`, meta descriptions, canonical URLs, and a dynamically generated `/sitemap.xml` endpoint (`server/routes/sitemap.js`).

---

## Third-Party APIs & Services

| Service / API | Purpose | Where Used |
| :--- | :--- | :--- |
| **TMDB API (v3)** | Searches movies and TV series (`search/movie`, `search/tv`) and fetches production company/network details and poster images (`image.tmdb.org/t/p/w185`). Powers both admin curation and visitor recommendations. | `server/routes/movies.js`, `server/routes/tvSeries.js` |
| **IGDB API (v4) + Twitch OAuth2** | Authenticates via Twitch `client_credentials` OAuth2 (`id.twitch.tv/oauth2/token`) with in-memory token caching, then queries `api.igdb.com/v4/games` for game titles, release years, platforms, and `t_cover_big` cover art. | `server/routes/games.js` |
| **Cloudinary** | Handles image uploads, resizing/cropping transformations, and cloud asset deletion via `multer` and `multer-storage-cloudinary` for profiles, projects, tools, movies, TV series, and game captures. | `server/routes/profile.js`, `projects.js`, `tools.js`, `movies.js`, `tvSeries.js`, `gameCaptures.js` |
| **MongoDB (Mongoose)** | Stores site content, projects, tools, rankings, game captures, visitor recommendations, contact messages, and profile data. | `server/index.js`, `server/models/*` |

---

## Machine Learning Projects & PythonAnywhere Integration

### How It Works with PythonAnywhere

Because Vercel serverless functions focus on the Node.js/React stack and Python ML libraries (`scikit-learn`, `pandas`, `numpy`, `scipy`) exceed typical serverless bundle constraints, the two ML projects are separated into independent **Flask** microservices (`ml-service-GradePredict` and `ml-service-ProductReview`) and hosted on **PythonAnywhere**.

1. **Frontend → Express Proxy**: The React pages send prediction and health-check requests to the Express backend (`/api/student-performance/*` and `/api/product-review/*`).
2. **Express → PythonAnywhere**: The Express routes (`server/routes/studentPerformance.js` and `server/routes/productReview.js`) forward requests via `axios` (with a `120s` timeout for predictions and `5s` for health checks) to the deployed PythonAnywhere URLs configured in `GRADE_PREDICT_FLASK_URL` and `PRODUCT_REVIEW_FLASK_URL` (falling back to `http://localhost:5001` and `http://localhost:5002` in local development).
3. **PythonAnywhere WSGI Hosting**: Each service exposes a `Flask` `app` instance with `CORS(app)` enabled so PythonAnywhere's WSGI configuration can import it directly (e.g., `from app import app as application`) inside a Python `3.12.7` virtualenv built from `requirements.txt`. Pre-trained `.pkl` artifacts are loaded once at worker startup, so incoming JSON requests are preprocessed and scored with low latency.

### 1. Student Performance Predictor (`ml-service-GradePredict/`)
- **Route**: `/techspace/StudentPerformancePredictor` → `/api/student-performance/predict` (health check: `GET /api/student-performance/health` → `GET /health`)
- **Runtime & Stack**: Python `3.12.7` (`.python-version`), `flask==3.0.0`, `flask-cors==4.0.0`, `scikit-learn==1.7.1`, `pandas==2.2.3`, `numpy==2.2.6`, `gunicorn==23.0.0` (`requirements.txt`).
- **Dataset & Training**: Trained on `Exam_Score_Prediction.csv` (20,000 student records, 80/20 train-test split).
  - `train_and_save.py` (active production pipeline): Drops `student_id`, label-encodes `gender`, `internet_access`, `sleep_quality`, `facility_rating`, and `exam_difficulty`, one-hot encodes `course` and `study_method`, scales features with `StandardScaler`, trains **Linear Regression** and **K-Nearest Neighbors** (`n_neighbors=5`), and exports `model_lr.pkl`, `model_knn.pkl`, `scaler.pkl`, and `model_columns.pkl`.
  - `train_regression.py` (experimental pipeline): Uses a `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`) to evaluate KNN (`n_neighbors=7`), Linear Regression, and Random Forest (`n_estimators=250`).
- **Inference (`app.py`)**:
  - `POST /predict`: Validates all 11 required fields (`age`, `gender`, `course`, `study_hours`, `class_attendance`, `internet_access`, `sleep_hours`, `sleep_quality`, `study_method`, `facility_rating`, `exam_difficulty`), aligns columns to `model_columns.pkl`, scales with `scaler.pkl`, and clamps both model outputs to `[0.0, 100.0]`.
  - Returns `linear_regression`, `knn`, and their `average`, a letter grade (`A` ≥ 85, `B` ≥ 70, `C` ≥ 55, `D` ≥ 40, `E` ≥ 25, `F` < 25), and per-model timing (`knn_ms`, `linear_ms`, `total_ms`).
  - `GET /health`: Returns `{"status": "healthy", "models": "loaded"}`.
- **PythonAnywhere Deployment Steps**:
  1. Upload `ml-service-GradePredict/` (including `app.py`, `requirements.txt`, and the four `.pkl` files) to PythonAnywhere.
  2. Create a Python `3.12.7` virtual environment and run `pip install -r requirements.txt`.
  3. Point the PythonAnywhere **WSGI configuration file** to `ml-service-GradePredict` and import `from app import app as application`.
  4. Set `GRADE_PREDICT_FLASK_URL` in the Vercel/Express environment variables to the PythonAnywhere web app URL (e.g. `https://<username>.pythonanywhere.com`).

### 2. Sentiment Analysis of Product Reviews (`ml-service-ProductReview/`)
- **Route**: `/techspace/Sentiment-Analysis-of-Product-Reviews` → `/api/product-review/predict` (health check: `GET /api/product-review/health` → `GET /sentiment/health`)
- **Runtime & Stack**: Python `3.12.7` (`.python-version`), `flask==3.0.0`, `flask-cors==4.0.0`, `scikit-learn==1.7.1`, `pandas==2.2.3`, `numpy==2.2.6`, `scipy==1.14.1`, `gunicorn==23.0.0` (`requirements.txt`).
- **Dataset & Training (`train_and_save.py`)**: Trained on fastText-formatted product review data (`test.ft.txt`, `__label__1` Negative / `__label__2` Positive) using a stratified 80/20 split (`random_state=42`).
  - Cleans text (lowercase, strips URLs/HTML tags and punctuation except apostrophes), extracts TF-IDF n-grams (`ngram_range=(1, 2)`, `min_df=2`, `max_df=0.95`, `stop_words='english'`) combined via `scipy.sparse.hstack` with 5 lexical features (`char_count`, `word_count`, `avg_word_length`, `exclamation_count`, `question_count`).
  - Trains **Logistic Regression** (`max_iter=1000`), **SVM (`LinearSVC`)** (`max_iter=2000`), **Multinomial Naive Bayes**, and **Ridge Classifier**, and exports `vectorizer.pkl`, `model_lr.pkl`, `model_svm.pkl`, `model_nb.pkl`, and `model_ridge.pkl`.
- **Inference (`app.py`)**:
  - `POST /sentiment/predict`: Validates non-empty `text` (min length `3`), runs TF-IDF + lexical preprocessing, predicts with all four models, computes the majority-vote sentiment (`Positive`/`Negative`) and confidence percentage, and returns `predictions`, `majority`, `confidence`, and `timing` (`preprocessing_ms`, per-model `model_ms`, `total_ms`).
  - `GET /sentiment/health`: Returns `{"status": "healthy", "service": "sentiment"}`.
- **PythonAnywhere Deployment Steps**:
  1. Upload `ml-service-ProductReview/` (including `app.py`, `requirements.txt`, `vectorizer.pkl`, and the four `model_*.pkl` files) to PythonAnywhere.
  2. Create a Python `3.12.7` virtual environment and run `pip install -r requirements.txt`.
  3. Point the PythonAnywhere **WSGI configuration file** to `ml-service-ProductReview` and import `from app import app as application`.
  4. Set `PRODUCT_REVIEW_FLASK_URL` in the Vercel/Express environment variables to the PythonAnywhere web app URL (e.g. `https://<username>.pythonanywhere.com`).

---

## Project Structure

```text
├── client/                     # React 18 frontend (CRA, React Router, Framer Motion)
├── server/                     # Express.js REST API, Mongoose models, and API proxies
├── ml-service-GradePredict/    # Flask ML service for Student Performance Prediction
├── ml-service-ProductReview/   # Flask ML service for Product Review Sentiment Analysis
├── package.json                # Root scripts (server, client, flask services, dev)
└── vercel.json                 # Vercel build and routing configuration
```

---

## Environment Variables

Configure the following variables in `.env` (for the Express server) and in your Vercel project settings:

- `PORT` — Express server port (default `5000`)
- `MONGODB_URI` — MongoDB connection string
- `JWT_SECRET` — Secret key for admin JWT authentication
- `ADMIN_EMAIL` / `ADMIN_PASSWORD_HASH` — Admin login credentials
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — Cloudinary media storage
- `TMDB_BEARER_TOKEN` — TMDB v3 API Read Access Token
- `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET` — Twitch Developer credentials for IGDB v4
- `GRADE_PREDICT_FLASK_URL` — PythonAnywhere (or local) URL for the GradePredict Flask service
- `PRODUCT_REVIEW_FLASK_URL` — PythonAnywhere (or local) URL for the ProductReview Flask service

---

## Local Development

Install dependencies for both the root server and React client:

```bash
npm run install-all
```

Run all four services concurrently (Express server, React client, GradePredict Flask app on `:5001`, and ProductReview Flask app on `:5002`):

```bash
npm run dev
```
