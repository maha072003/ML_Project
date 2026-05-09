pip install -r requirements.txt

streamlit run main.py
# Health Insurance Premium Prediction

A Machine Learning web application built using Streamlit to predict health insurance premium costs based on user health and lifestyle details.

## Features
- Predicts insurance premium amount
- Interactive Streamlit web interface
- User-friendly input forms
- Machine Learning prediction model
- Real-time prediction results

---

## Technologies Used
- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Joblib

---

## Project Structure

```bash
ML_Project/
│
├── artifacts/
│   ├── model_rest.joblib
│   ├── model_young.joblib
│   ├── scaler_rest.joblib
│   └── scaler_young.joblib
│
├── main.py
├── prediction_helper.py
├── requirements.txt
└── README.md
