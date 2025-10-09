# 🧠 Insurance Premium Prediction App

A simple ML web app to predict medical insurance premiums using user inputs: age, gender, BMI, children count, smoking status, and region.

---

## 🚀 Features

- REST API (FastAPI) for prediction  
- Frontend interface (Streamlit / simple UI)  
- Trained model loaded via pickle / joblib  
- Docker support  

---

## 📁 Project Structure

insurance-premium-prediction-app/

├── app.py                  # Main FastAPI app
├── fastapi_ml_model.py     # ML logic (load model + predict)
├── frontend.py             # Frontend / Streamlit app
├── insurance.csv           # Dataset
├── model.pkl               # Trained ML model
├── requirements.txt        # Python dependencies
├── Dockerfile              # For Docker container
└── README.md               # Documentation


---

## ⚙️ Setup & Run

```bash
git clone https://github.com/pratham12354/insurance-premium-prediction-app.git
cd insurance-premium-prediction-app
pip install -r requirements.txt
uvicorn app:app --reload+
To run the frontend interface:
```bash
streamlit run frontend.py


---

So yes — your **Setup & Run** section is complete and professional.  
If you want, I can show you your **entire README file (final version)** with:
- Project Overview  
- Tech Stack  
- Project Structure  
- Setup & Run  
- API Example  
- Author section  

Would you like me to combine all those and give you one ready-to-paste final README?


