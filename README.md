# 📰 Fake News Detection

A Machine Learning web application that detects whether a news article is **Real** or **Fake** based on its textual content. The project uses Natural Language Processing (NLP) techniques and a trained machine learning model to classify news articles with high accuracy. The application is deployed using Streamlit for an interactive user experience.

## 📌 Project Overview

Fake news has become a significant challenge in the digital era, making it difficult for users to distinguish between authentic and misleading information. This project leverages Natural Language Processing (NLP) and Machine Learning to automatically classify news articles as **Real** or **Fake** based on their content.

The application allows users to paste a news article into a text box and instantly receive a prediction.

---

## ✨ Features

- Detects Fake and Real news articles
- Text preprocessing using NLP techniques
- TF-IDF Vectorization
- Machine Learning classification model
- Fast and accurate predictions
- Interactive Streamlit web interface
- Easy-to-use user interface
- Model serialization using Joblib

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Joblib
- Streamlit

---

## 📂 Project Structure

```
Fake-News-Detection/
│
├── app.py                  # Streamlit application
├── app.ipynb               # Jupyter Notebook
├── fake_news_model.pkl     # Trained ML model
├── tfidf_vectorizer.pkl    # Saved TF-IDF Vectorizer
├── Fake.csv                # Fake news dataset
├── True.csv                # Real news dataset
├── requirements.txt        # Project dependencies
├── README.md
└── assets/
```

---

## ⚙️ Machine Learning Workflow

1. Load the datasets
2. Merge fake and real news datasets
3. Clean and preprocess text
4. Remove punctuation and stop words
5. Convert text into numerical features using TF-IDF Vectorization
6. Split data into training and testing sets
7. Train the Machine Learning model
8. Evaluate model performance
9. Save the trained model and vectorizer
10. Deploy using Streamlit

---

## 🧹 Text Preprocessing

The preprocessing pipeline includes:

- Convert text to lowercase
- Remove punctuation
- Remove special characters
- Remove numbers
- Tokenization
- Remove stop words
- TF-IDF Vectorization

---

## 📊 Model Evaluation

The model is evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Fake-News-Detection.git
```

Navigate to the project folder

```bash
cd Fake-News-Detection
```

Create a virtual environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

### Train the Model

Open and run

```
app.ipynb
```

This generates:

- fake_news_model.pkl
- tfidf_vectorizer.pkl

---

### Run the Streamlit App

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 💻 Usage

1. Launch the Streamlit application.
2. Paste a news article into the text input area.
3. Click the **Predict** button.
4. The application will classify the news as:

- ✅ Real News
- ❌ Fake News

---

## 📷 Application Preview

### Home Page

- Clean and responsive Streamlit interface
- Text input area for news articles
- Prediction button
- Instant classification results

---

## 📦 Requirements

Example dependencies:

```
streamlit
pandas
numpy
scikit-learn
nltk
joblib
```

Install them using:

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

- Deep Learning (LSTM/BERT)
- Explainable AI (LIME/SHAP)
- Confidence score for predictions
- Support for multilingual news
- News URL verification
- API deployment using FastAPI
- Docker containerization
- Cloud deployment on AWS/Azure/GCP

---

## 📈 Applications

- News verification
- Social media monitoring
- Journalism support
- Educational purposes
- Research projects
- Media fact-checking

---



If you found this project useful, consider giving it a ⭐ on GitHub.
