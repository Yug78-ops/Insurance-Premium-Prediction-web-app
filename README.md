# 🏥 Insurance Premium Prediction System

An end-to-end Machine Learning project that predicts insurance premium costs based on user inputs using a trained ML model, served through a FastAPI backend and integrated with a Streamlit frontend.

This project demonstrates practical implementation of:
- Machine Learning model development
- API development using FastAPI
- Data validation using Pydantic
- Frontend integration using Streamlit
- Backend-frontend communication
- Production-style ML application architecture

---

# 🚀 Project Overview

The goal of this project is to predict insurance premiums based on customer-related features such as age, BMI, smoking status, region, number of children, and other insurance-related attributes.

The workflow includes:
1. User enters data through Streamlit UI
2. Frontend sends request to FastAPI endpoint
3. FastAPI validates incoming data using Pydantic
4. Validated data is passed to trained ML model
5. Model returns predicted insurance premium
6. Prediction is displayed on frontend

---

# 🧠 Tech Stack

## Machine Learning
- Python
- Scikit-learn
- Pandas
- NumPy

## Backend
- FastAPI
- Pydantic
- Uvicorn

## Frontend
- Streamlit

## MLOps / Deployment Oriented Concepts
- REST API architecture
- Input schema validation
- Model serialization
- Backend-frontend separation
- Production-ready project structure

---

# 📂 Project Structure

```bash
insurance-premium-prediction/
│──requirements.txt
├── app.py               # FASTAPI backend
├── frontend.py          # Streamlit frontend
├── insurance_toy_dataset.csv # Dataset for model training
├── main.py                     # mypractice(not required)
├── patients.json               # mypractice(not required)
├── requirements.txt            #requirements.txt
├── README.md              
└── setup.py
```

---

# ⚙️ Features

✅ Insurance premium prediction using ML model  
✅ FastAPI REST endpoint (`/predict`)  
✅ Pydantic input validation  
✅ Streamlit interactive UI  
✅ Clean modular project structure  
✅ Real-time prediction response  
✅ Backend and frontend integration  
✅ Production-oriented architecture

---

# 🔄 API Workflow

```text
Streamlit Frontend
        ↓
FastAPI Endpoint (/predict)
        ↓
Pydantic Validation
        ↓
ML Prediction Pipeline
        ↓
Prediction Response
        ↓
Frontend Display
```

---

# 📌 Input Validation with Pydantic

The API validates incoming user data before it reaches the ML model.

Example validations include:
- Correct data types
- Required fields
- Numeric constraints
- Structured request schema

This helps improve:
- Reliability
- Data consistency
- API robustness
- Production readiness

---

# 🤖 Machine Learning Pipeline

The ML pipeline includes:
- Data preprocessing
- Feature engineering
- Model training
- Model evaluation
- Model serialization
- Prediction pipeline

Possible algorithms used:
- Linear Regression
- Random Forest Regressor
- XGBoost
- Gradient Boosting

---

# 🌐 FastAPI Endpoint

## Prediction Endpoint

```python
POST /predict
```

### Sample Request

```json
{
  "age": 25,
  "bmi": 27.5,
  "children": 2,
  "smoker": "no",
  "region": "southeast"
}
```

### Sample Response

```json
{
  "predicted_insurance_premium": 15432.78
}
```

---

# 🖥️ Streamlit Frontend

The Streamlit frontend provides:
- User-friendly form inputs
- Real-time prediction requests
- Dynamic result display
- Interactive UI experience

---

# ▶️ Running the Project Locally

## 1. Clone Repository

```bash
git clone https://github.com/your-username/insurance-premium-prediction.git
cd insurance-premium-prediction
```

## 2. Create Virtual Environment

```bash
python -m venv venv
```

## 3. Activate Virtual Environment

### Windows
```bash
venv\Scripts\activate
```

### Linux / Mac
```bash
source venv/bin/activate
```

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🚀 Run FastAPI Backend

```bash
uvicorn main:app --reload
```

FastAPI server runs on:
```bash
http://127.0.0.1:8000
```

Swagger API Docs:
```bash
http://127.0.0.1:8000/docs
```

---

# 🎨 Run Streamlit Frontend

```bash
streamlit run frontend.py
```

---

# 📊 Future Improvements

- Docker containerization
- CI/CD pipeline integration
- Cloud deployment (AWS/GCP/Azure)
- MLflow experiment tracking
- Model monitoring
- Automated retraining pipeline
- Kubernetes deployment
- Authentication & security
- Feature store integration

---

# 🎯 Why This Project Matters for MLOps

This project reflects important MLOps engineering practices:

- Building ML systems beyond notebooks
- Exposing models through APIs
- Input validation and reliability
- Modular project architecture
- Scalable backend design
- Frontend-backend integration
- Production-style workflow

This project helped me understand how machine learning systems are deployed and consumed in real-world applications.

---

# 📸 Screenshots

Add screenshots here:
- Streamlit UI
- Swagger Docs
- Prediction Output
- Project Architecture

---

# 👨‍💻 Author

## Yug Adhikari

AI & Computing Student | Aspiring ML Engineer / MLOps Engineer

Interests:
- Machine Learning
- MLOps
- Backend Engineering
- AI Systems
- Data Science

---

# ⭐ If You Like This Project

Give this repository a star and feel free to connect or contribute.