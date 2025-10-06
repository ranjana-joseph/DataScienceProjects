# **Emotion Detection**

This project performs emotion detection from text using sentiment analysis techniques. The goal is to classify text into different emotions such as happiness, sadness, love, fear, and more. The workflow includes data exploration, preprocessing, text vectorization, model building, evaluation, and visualization.

## **📊 Dataset**

* Two columns: `Text` and `Emotion`

* Emotions column contains categories like happiness, sadness, love, fear, etc.

* Dataset contains text samples labeled with corresponding emotions

## **🧰 Tech Stack**

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, NLTK

## **🧠 Model Used**

## Random Forest Classifier 

Label encoding is used for emotions, text preprocessing includes lemmatization,  lowercasing, stopword removal, and special character removal. Text is converted to vector representation before model training.

## **🚀 How to Run**

1. Install dependencies: `pip install -r requirements.txt`

2. Open `emotion_detection.ipynb` in Jupyter Notebook and run all cells to see analysis, visualizations, and model performance.

## **📌 Highlights**

* End-to-end text preprocessing and feature engineering

* Countplot of emotion distribution

* Random Forest model training and evaluation

* Confusion matrix and classification report for performance insights

