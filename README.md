# ❤️ Heart Stroke Prediction Using Logistic Regression

## 📌 Project Overview
Heart Stroke Prediction is a Machine Learning project that predicts the possibility of heart stroke risk based on an individual's health-related information.

This project uses the **Logistic Regression algorithm** to classify the prediction into two categories:
- No Heart Stroke Risk
- Heart Stroke Risk

A Flask web application allows users to enter their health details and view the prediction along with probability percentages.

## 🎯 Objectives
- Predict heart stroke risk using Machine Learning.
- Apply Logistic Regression for classification.
- Analyze health-related data.
- Build a web application using Flask.
- Display prediction results and probabilities.

## 📊 Dataset Information
- Dataset: Heart Disease Dataset
- Total Records: 4,238
- Total Columns: 16
- Target Column: `Heart_ stroke`

### Input Features
1. Gender
2. Age
3. Education
4. Current Smoker
5. Cigarettes Per Day
6. Blood Pressure Medication
7. Prevalent Stroke
8. Prevalent Hypertension
9. Diabetes
10. Total Cholesterol
11. Systolic Blood Pressure
12. Diastolic Blood Pressure
13. BMI
14. Heart Rate
15. Glucose

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- Logistic Regression
- Pickle
- Gunicorn

## ⚙️ Machine Learning Algorithm

**Logistic Regression**

The following steps are performed:

1. Load the dataset.
2. Handle missing values.
3. Encode categorical data.
4. Split the dataset into training and testing data.
5. Train the Logistic Regression model.
6. Evaluate model performance.
7. Save the trained model using Pickle.

### Model Evaluation
- Confusion Matrix
- Accuracy Score
- Classification Report

## 📁 Project Structure

```text
Heart-Stroke-Prediction/
│
├── app.py
├── main.py
├── Logistic_Regression_Model.pkl
├── heart_disease (1).csv
├── requirements.txt
├── Procfile
│
└── templates/
    └── index.html
```

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 3: Run the Application

```bash
python app.py
```

### Step 4: Open in Browser

```text
http://127.0.0.1:5000/
```

## 🌐 Deployment
The application can be deployed using Gunicorn on a supported hosting platform.

The Procfile contains:

```text
web: gunicorn app:app
```

## 📈 Project Output
The web application displays:
- Heart Stroke Risk Predicted
- No Heart Stroke Risk Predicted
- No-risk probability percentage
- Risk probability percentage

## 🔮 Future Enhancements
- Improve prediction performance.
- Add more Machine Learning algorithms.
- Improve the user interface.
- Deploy the application online.

## ⚠️ Disclaimer
This project is developed for educational purposes only. It is not intended to replace professional medical diagnosis or advice.

## 👩‍💻 Author
**Your Name**
