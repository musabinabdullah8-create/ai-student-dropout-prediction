# 🎓 AI Model to Predict Student Dropout Risk

An AI-powered student dropout prediction system built using **Python, Random Forest, Scikit-learn, SHAP, LIME, and Streamlit**. The application predicts whether a student is likely to **Graduate, Drop Out, or Remain Enrolled** by analyzing academic, demographic, financial, and socioeconomic data through an interactive web dashboard.

---

## 📌 Overview

Student dropout is a major challenge for educational institutions, affecting student success and institutional performance. This project develops an intelligent early warning system that predicts student dropout risk using Machine Learning and provides explainable predictions through an interactive Streamlit dashboard.

The system combines data preprocessing, machine learning, explainable AI (SHAP & LIME), and visualization to help academic staff identify at-risk students and make informed decisions. :contentReference[oaicite:1]{index=1}

---

## 🎯 Objectives

- Predict student dropout risk using Machine Learning.
- Build an interactive Streamlit dashboard for academic staff.
- Provide real-time predictions with confidence scores.
- Explain model decisions using SHAP and LIME.
- Support proactive student intervention through data-driven insights. :contentReference[oaicite:2]{index=2}

---

## 🚀 Features

- Interactive Streamlit dashboard
- Student dropout prediction
- Data visualization and exploration
- Feature importance analysis
- SHAP explainability
- LIME explainability
- Confidence probability for predictions
- Random Forest classification model
- Interactive charts and graphs
- Easy-to-use prediction interface

---

## 🛠 Technologies Used

### Programming Language
- Python 3.8+

### Machine Learning
- Scikit-learn
- Random Forest Classifier

### Explainable AI
- SHAP
- LIME

### Data Processing
- Pandas
- NumPy

### Visualization
- Matplotlib
- Plotly

### Web Framework
- Streamlit

---

## 📊 Dataset

The project uses the **Higher Education Predictors of Student Retention** dataset containing:

- 4,424 student records
- 36 input features
- Three prediction classes:
  - Graduate
  - Dropout
  - Enrolled

The dataset includes:

- Academic performance
- Demographic information
- Financial information
- Institutional information
- Economic indicators

The dataset required preprocessing including label encoding, feature preparation, and train-test splitting before model training. :contentReference[oaicite:3]{index=3}

---

## 📂 Project Structure

```
student-dropout-risk-prediction-dashboard/
│
├── main.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── StudentDropoutPrediction-main/
│
├── dataset/
│   └── Student_Dropout_Prediction_Dataset.csv
│
├── screenshots/
│
├── report/
│   └── AI_Model_to_Predict_Student_Dropout_Risk.pdf
│
├── presentation/
│   └── AI_Project_Presentation.pptx
│
├── poster/
│   └── AI_Project_Poster.pdf
│
└── models/
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/musabinabdullah8/student-dropout-risk-prediction-dashboard.git
```

Move into the project directory

```bash
cd student-dropout-risk-prediction-dashboard
```

Create a virtual environment

```bash
python -m venv .venv
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

### Option 1

Activate the virtual environment

```powershell
.venv\Scripts\activate
```

Run the application

```powershell
streamlit run main.py
```

---

### Option 2

```powershell
& .venv\Scripts\Activate.ps1 && streamlit run main.py
```

---

### Option 3

Run directly without activating the virtual environment

```powershell
python -m streamlit run main.py
```

---

The application will automatically open at:

```
http://localhost:8501
```

Or access the deployed application online:

**🌐 Live Demo**

https://ai-student-dropout-prediction-6gmixqpavemjysr5nhb8tq.streamlit.app/

---

## 🔄 Machine Learning Workflow

1. Load student dataset
2. Data preprocessing
3. Feature engineering
4. Train-test split
5. Random Forest model training
6. Model evaluation
7. SHAP & LIME explainability
8. Streamlit dashboard deployment
9. Real-time student prediction

---

## 📈 Model Performance

The Random Forest classifier achieved:

- Overall Accuracy: **82.5%**
- Precision
- Recall
- F1-Score
- Confusion Matrix Evaluation

The dashboard also provides feature importance analysis and explainable predictions using SHAP and LIME. :contentReference[oaicite:4]{index=4}

---

## 📸 Dashboard Features

The application includes:

- Student data exploration
- Interactive visualizations
- Real-time prediction
- Confidence probability
- SHAP explanations
- LIME explanations
- Feature importance analysis

---

## 💡 Future Improvements

- Implement XGBoost and LightGBM models
- Docker containerization
- Cloud deployment
- Integration with Student Information Systems (SIS)
- Automated alert generation
- Natural Language Processing (NLP) integration
- Advanced analytics dashboard :contentReference[oaicite:5]{index=5}

---

## 🎓 Academic Information

**Course:** Artificial Intelligence (CS344)

**Semester:** Fall 2025

**Institution:** Air University, Multan Campus

---

## 👨‍💻 Authors

- **Musa Bin Abdullah**
- Muhammad Danial
- Muhammad Musa
- Abdullah Altaf

**Instructor:** Madam Atika :contentReference[oaicite:6]{index=6}

---

## 📞 Contact

**Musa Bin Abdullah**

Bachelor of Science in Computer Science

Air University, Multan Campus

LinkedIn:
https://www.linkedin.com/in/musa-bin-abdullah-9277ab2b5

GitHub:
https://github.com/musabinabdullah8

---

## 📄 License

This project is developed for educational purposes.

MIT License.
