# OIBSIP-DataAnalytics-L1-Social_Media_Sentiment_Analysis
# Social Media Sentiment Analysis Using Machine Learning

## Project Overview
This project focuses on analyzing social media text to identify people's opinions and emotions. Sentiment Analysis is a Natural Language Processing (NLP) technique used to classify text into different sentiment categories.

The project uses Twitter data to classify tweets into four categories: Positive, Negative, Neutral, and Irrelevant.

## Internship Details
- **Organization:** Oasis Infobyte
- **Internship Track:** Data Analytics
- **Level:** Level 1
- **Task:** Task 4 – Sentiment Analysis

## Dataset
- **Dataset Name:** Twitter Entity Sentiment Analysis
- **Source:** Kaggle
- **Link:** https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis

### Dataset Features
- **ID:** Unique identifier for each tweet.
- **Entity:** Brand or topic associated with the tweet.
- **Sentiment:** Sentiment category.
- **Tweet:** Original text of the tweet.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- WordCloud

## Project Workflow
1. Imported the required Python libraries.
2. Loaded the training and validation datasets.
3. Explored the dataset and checked missing values.
4. Cleaned and preprocessed tweet text.
5. Converted text into lowercase.
6. Removed URLs, special characters, and unnecessary spaces.
7. Removed stopwords using NLTK.
8. Performed sentiment distribution analysis.
9. Generated word frequency analysis and word clouds.
10. Applied TF-IDF vectorization.
11. Trained a Logistic Regression classification model.
12. Evaluated model performance using accuracy, classification report, and confusion matrix.
13. Tested the model with sample tweets.

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification. In this project, it is used to classify tweets into four sentiment categories:

- Positive
- Negative
- Neutral
- Irrelevant

## Text Vectorization

**TF-IDF (Term Frequency-Inverse Document Frequency)** was used to convert text data into numerical features so that the machine learning model could process the tweets.

## Project Files
- `Social_Media_Sentiment_Analysis.ipynb` – Complete Python notebook.
- `README.md` – Project documentation.
- `sentiment_analysis_model.pkl` – Trained machine learning model (if included).
- `tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer (if included).

## Expected Outcomes
- Classify tweets into different sentiment categories.
- Understand public opinions about brands and topics.
- Identify positive, negative, neutral, and irrelevant tweets.
- Apply NLP and machine learning techniques to real-world text data.

## Conclusion
This project demonstrates how Natural Language Processing and machine learning can be used to analyze social media sentiment. TF-IDF and Logistic Regression help transform text into meaningful features and classify tweets into sentiment categories.

---

**Developed as part of the Oasis Infobyte Data Analytics Internship.**
