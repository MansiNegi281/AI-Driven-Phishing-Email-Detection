# AI-Driven Phishing Email Detection Using NLP

## Overview

This project uses **Natural Language Processing (NLP)** and **Machine Learning** to classify emails as **Phishing** or **Legitimate**. Email text is preprocessed, transformed using **TF-IDF Vectorization**, and classified using multiple machine learning models. The best-performing model is deployed through a simple Streamlit web application.

---

## Features

- Email text preprocessing and cleaning
- TF-IDF feature extraction
- Multiple ML model comparison
- Neural Network implementation
- Model evaluation using Accuracy, Precision, Recall, F1-Score, and ROC-AUC
- Streamlit-based phishing email detector

---

## Models Used

- Logistic Regression
- Multinomial Naive Bayes
- Random Forest Classifier
- Artificial Neural Network (TensorFlow/Keras)

---

## Project Structure

```
AI-Driven-Phishing-Email-Detection/
│
├── AI_Phishing_Detection.ipynb
├── app.py
├── best_rf_model.pkl
├── tfidf_vectorizer.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Dataset

**Dataset:** CEAS 2008 Email Dataset

The dataset contains labeled phishing and legitimate emails used to train and evaluate the classification models.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- NLTK
- Matplotlib
- Seaborn
- Streamlit
- Joblib

---

## Installation

Clone the repository:

```bash
git clone https://github.com/MansiNegi281/AI-Driven-Phishing-Email-Detection.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## Future Improvements

- Transformer-based models (BERT/RoBERTa)
- Explainable AI (SHAP/LIME)
- Real-time email scanning
- Cloud deployment

---

## Author

**Mansi Negi**  
B.Tech CSE (AI & ML)  
Manipal University Jaipur

---

## License

This project is intended for educational and research purposes.
