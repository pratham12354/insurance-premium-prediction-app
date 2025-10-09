
# 🧠 Insurance Premium Prediction App

The Insurance Premium Prediction App is a machine learning-powered web application designed to estimate health insurance premiums based on individual attributes. By inputting personal details such as age, gender, BMI, smoking habits, number of children, and region, users can receive an estimated insurance premium. This tool aims to assist individuals in understanding potential insurance costs and help insurance providers in assessing risk profiles.

---

## 🚀 Features

- User-Friendly Interface: A clean and intuitive web interface built with Streamlit, allowing users to easily input their details and obtain premium estimates.

- Machine Learning Model: Utilizes a trained machine learning model to predict insurance premiums based on user inputs.

- Model Deployment: The application is deployed using FastAPI for the backend and Streamlit for the frontend, ensuring a seamless user experience. 

---

## ⚙️ Technologies Used

- Backend: FastAPI
- Frontend: Streamlit
- Machine Learning: Python, scikit-learn
- Model Serialization: Pickle
- Containerization: Docker
- Web Deployment: Heroku

---

## 📁 Project Structure

`├── app.py                  # Main FastAPI app`  
`├── fastapi_ml_model.py     # ML logic (load model + predict)`  
`├── frontend.py             # Frontend / Streamlit app`  
`├── insurance.csv           # Dataset`  
`├── model.pkl               # Trained ML model`  
`├── requirements.txt        # Python dependencies`  
`├── Dockerfile              # For Docker container`  
`└── README.md               # Documentation`

## 📊 Dataset

The project utilizes the insurance.csv dataset, which includes various features such as:

- Age: The age of the individual.
- Sex: Gender of the individual.
- BMI: Body Mass Index.
- Children: Number of children/dependents covered by the insurance.
- Smoker: Whether the individual smokes (binary: yes/no).
- Region: Geographical region of the individual.
- Expenses: Medical expenses incurred by the individual.

  ## 🚀 Deployment

To run the application locally:
1. Clone the repository:  git clone https://github.com/pratham12354/insurance-premium-prediction-app.git
2. Install dependencies:  pip install -r requirements.txt
3. Run the FastAPI app: uvicorn app:app --reload
4. Run the Streamlit frontend:  streamlit run frontend.py
5. run the application using Docker: docker build -t insurance-premium-prediction-app .
docker run -p 8000:8000 insurance-premium-prediction-app









