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
2. **Express → PythonAnywhere**: The Express routes (`server/routes/studentPerformance.js` and `server/routes/productReview.js`) forward requests via `axios` to the deployed PythonAnywhere URLs configured in `GRADE_PREDICT_FLASK_URL` and `PRODUCT_REVIEW_FLASK_URL` (falling back to `http://localhost:5001` and `http://localhost:5002` in local development).
3. **Flask Inference**: Each PythonAnywhere WSGI Flask app loads its pre-trained `.pkl` models once at startup, preprocesses incoming JSON payloads, runs inference, and returns predictions along with per-model timing metrics.

### 1. Student Performance Predictor (`ml-service-GradePredict/`)
- **Route**: `/techspace/StudentPerformancePredictor` → `/api/student-performance/predict`
- **Models**: **Linear Regression** (`model_lr.pkl`) and **K-Nearest Neighbors** (`model_knn.pkl`) with a pre-fitted `StandardScaler` (`scaler.pkl`).
- **Behavior**: Accepts 11 student/behavioral inputs (age, gender, course, study hours, class attendance, internet access, sleep hours, sleep quality, study method, facility rating, exam difficulty), encodes and scales them, and returns each model's predicted score (0–100), their average, a letter grade (`A`–`F`), and inference time in milliseconds.

### 2. Sentiment Analysis of Product Reviews (`ml-service-ProductReview/`)
- **Route**: `/techspace/Sentiment-Analysis-of-Product-Reviews` → `/api/product-review/predict`
- **Models**: Four classifiers — **Logistic Regression** (`model_lr.pkl`), **SVM** (`model_svm.pkl`), **Naive Bayes** (`model_nb.pkl`), and **Ridge Classifier** (`model_ridge.pkl`) — paired with a TF-IDF vectorizer (`vectorizer.pkl`).
- **Behavior**: Cleans the review text, extracts TF-IDF and lexical features (character count, word count, average word length, exclamation/question counts), runs all four models, and returns individual sentiments (`Positive`/`Negative`), a majority-vote result, a confidence percentage, and preprocessing/model timings.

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
