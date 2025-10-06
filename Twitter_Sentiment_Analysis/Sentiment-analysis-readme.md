# **Tweet Sentiment Analysis**

This project performs sentiment analysis on tweets to classify them as Positive, Negative, or Neutral. The workflow includes data exploration, text preprocessing, TF-IDF vectorization, SVM model training, evaluation, and visualization.

## **📊 Dataset**

* Dataset contains 13,870 tweets extracted using the Twitter API

* Columns used: `Sentiment` (Positive, Negative, Neutral), `Text` (Tweet content)

* Tweets may contain noise such as special characters and stopwords

## **🧰 Tech Stack**

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, NLTK

## **🧠 Model Used**

* Support Vector Machine (SVM) Classifier

Preprocessing includes removing special characters, stopwords, and lemmatization. TF-IDF Vectorizer is used to transform tweet text into numerical features before training the SVM model.

## **🚀 How to Run**

1. Install dependencies: `pip install -r requirements.txt`

2. Open `tweet_sentiment_analysis.ipynb` in Jupyter Notebook and run all cells to see analysis, visualizations, and model performance.

## **📌 Highlights**

* End-to-end text preprocessing and feature extraction

* Countplot and pie chart visualization of sentiment distribution

* SVM model training and evaluation

* Confusion matrix and classification report for performance insights

