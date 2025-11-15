README – Spam Message Classification Project
🧩 Project Overview

This project builds a Spam Detection System using Machine Learning and Natural Language Processing (NLP).
The model analyzes text messages and classifies them as:

Spam

Not Spam (Ham)

The system includes:

Data preprocessing

Feature extraction using TF-IDF

Training a Machine Learning classifier

Saving the trained model

Loading the model through a CLI tool for real-time predictions

📁 Folder Structure

Your project directory must follow this exact structure:

project_folder/
│
├── data/
│   └── mail_l7_dataset.csv
│
├── models/
│   ├── spam_classifier.pkl
│   └── tfidf_vectorizer.pkl
│
├── src/
│   └── spam-Detection.ipynb   
│
└── README.md

📦 Requirements

Install the following Python libraries:

pandas
numpy
scikit-learn
nltk
joblib


You can install all at once:

pip install pandas numpy scikit-learn nltk joblib

##  Dataset
- **Source:** UCI SMS Spam Collection Dataset  
  [🔗 Dataset Link](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)  
- **Description:** Contains labeled email messages as either *spam* or *ham*. 

data/mail_l7_dataset.csv


Your dataset must contain at least:

Column Name	Description
Category	The label (Spam/Ham)
Message	The text of the message
🔧 How the System Works
1. Data Preprocessing

Remove punctuation

Normalize text to lowercase

Remove common English stopwords

Apply tokenization

2. Feature Extraction

Messages are converted to numerical vectors using TF-IDF.

3. Model Training

A machine learning classifier (such as Logistic Regression, SVM, Naive Bayes, etc.) learns patterns to distinguish spam from non-spam.

4. Saving Model Files

After training, two files are saved:

spam_classifier.pkl

tfidf_vectorizer.pkl

These files must be stored inside the models folder.

5. CLI Prediction Tool

You can type a message in the console and receive a prediction.

▶️ How to Run the Project
1. Train the Model

Run your training code first so the .pkl files are created:

python spam_detector.py --train


or inside Jupyter Notebook run all training cells.

2. Run the CLI Tool

After training:

python spam_Detection.pynb --cli


Example:

Enter message: Congratulations! You've won a prize!
Prediction: SPAM


Type exit to close the CLI.

🧪 Model Evaluation

During training, the script will show:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

These metrics help measure how well the model detects spam.

💾 Saved Model Files

The project generates two essential files:

File	Purpose
spam_classifier.pkl	The trained ML model
tfidf_vectorizer.pkl	The text vectorizer used for predictions

