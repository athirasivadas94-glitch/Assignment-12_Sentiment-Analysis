# Assignment-12_Sentiment-Analysis
Assignment 12_Sentiment Analysis
# Emotion Classification using Machine Learning

## 📌 Project Overview

This project focuses on developing machine learning models to classify emotions from textual data. The dataset contains text comments along with their corresponding emotion labels. Natural Language Processing (NLP) techniques are applied to preprocess the text, extract features, and train machine learning models for emotion prediction.

The project includes:

* Text preprocessing
* Feature extraction using CountVectorizer
* Training machine learning models
* Model evaluation and comparison

---

# 📂 Dataset Information

* Total Records: 5937
* Columns:

  * `Comment` → Input text
  * `Emotion` → Target emotion label

---

# 🛠️ Technologies Used

* Python
* Pandas
* NLTK
* Scikit-learn

---

# 📚 Libraries Required

```python
pandas
numpy
nltk
scikit-learn
```

Install dependencies using:

```bash
pip install pandas numpy nltk scikit-learn
```

---

# 🔹 Step 1: Loading and Preprocessing

## Preprocessing Techniques Used

The following preprocessing steps were applied:

### 1. Lowercasing

All text was converted into lowercase to maintain consistency.

Example:

* `Happy` → `happy`

### 2. Text Cleaning

Special characters, punctuation marks, and numbers were removed using regular expressions.

Example:

* `I am happy!!!` → `i am happy`

### 3. Tokenization

Sentences were split into individual words using NLTK tokenization.

Example:

* `I feel great` → `["i", "feel", "great"]`

### 4. Stopword Removal

Common English stopwords such as `is`, `the`, `am`, and `are` were removed.

Example:

* `I am very happy` → `happy`

## Impact of Preprocessing

* Removes noise from text data
* Reduces vocabulary size
* Improves feature quality
* Enhances model performance and accuracy

---

# 🔹 Step 2: Feature Extraction

## CountVectorizer

CountVectorizer was used to convert text data into numerical feature vectors.

### How CountVectorizer Works

* Creates a vocabulary of unique words
* Counts word frequency in each document
* Converts text into a numerical matrix

### Example

| Sentence    | happy | sad |
| ----------- | ----- | --- |
| happy today | 1     | 0   |
| sad today   | 0     | 1   |

## Advantages

* Simple and efficient
* Suitable for text classification
* Converts text into machine-readable format

---

# 🔹 Step 3: Model Development

The following machine learning models were trained:

## 1. Naive Bayes

Naive Bayes is a probabilistic classifier based on Bayes’ theorem.

### Advantages

* Fast training
* Works well for text classification
* Efficient for high-dimensional data

---

## 2. Support Vector Machine (SVM)

SVM is a supervised learning algorithm that finds the optimal boundary between classes.

### Advantages

* High accuracy
* Handles sparse text data effectively
* Suitable for emotion classification

---

# 🔹 Step 4: Model Evaluation

The models were evaluated using the following metrics:

## Accuracy

Measures the percentage of correctly classified samples.

## Precision

Measures how many predicted positive samples are actually correct.

## Recall

Measures how many actual positive samples are correctly identified.

## F1-Score

Harmonic mean of precision and recall.

---

# 📊 Model Comparison

| Model       | Strengths                               | Suitability                            |
| ----------- | --------------------------------------- | -------------------------------------- |
| Naive Bayes | Fast and simple                         | Good baseline model                    |
| SVM         | High accuracy and better generalization | Best suited for emotion classification |

---

# ✅ Conclusion

This project successfully implemented emotion classification using machine learning techniques. Text preprocessing and feature extraction improved the quality of data representation, while machine learning models such as Naive Bayes and SVM were used for classification.

Among the models tested, Support Vector Machine (SVM) generally achieved better performance due to its ability to handle high-dimensional text data effectively.

---

# 🚀 Future Improvements

* Use TF-IDF Vectorizer
* Apply Deep Learning models such as LSTM
* Use pre-trained word embeddings like Word2Vec or GloVe
* Perform hyperparameter tuning for better accuracy

---

# 👩‍💻 Author

Athira Sivadas
