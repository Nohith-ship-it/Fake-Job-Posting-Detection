# Fake-Job-Posting-Detection

**Project Overview**

The Fake Job Posting Detection project is a Machine Learning and Natural Language Processing (NLP) application designed to automatically identify fraudulent job advertisements. With the rapid growth of online recruitment platforms, fake job postings have become a significant issue, leading to financial fraud, identity theft, and misinformation. This project aims to build an intelligent classification system that distinguishes legitimate job postings from fraudulent ones by analyzing both textual and structured job-related information.

The system preprocesses job posting data, extracts meaningful textual features using TF-IDF, trains multiple machine learning models, compares their performance, and predicts whether a new job posting is genuine or fake.

**Features**
Data preprocessing and cleaning
Handling missing values
Text preprocessing using NLP techniques
TF-IDF feature extraction
Multiple machine learning algorithms
Model comparison and evaluation
Prediction of unseen job postings
Performance analysis using multiple evaluation metrics

**Dataset**

The project uses the Fake Job Postings Dataset, which contains information about real and fraudulent job advertisements.

**Important Features**

Job Title
Company Profile
Job Description
Requirements
Benefits
Employment Type
Required Experience
Required Education
Industry
Function
Fraudulent (Target Variable)

**Technologies Used**
Python
Pandas
NumPy
Scikit-learn
Natural Language Processing (NLP)
TF-IDF Vectorizer
Matplotlib
Seaborn
Jupyter Notebook / Google Colab

**Machine Learning Models**

The following classification algorithms are implemented and compared:

Logistic Regression
Multinomial Naive Bayes
Random Forest Classifier
Support Vector Machine (SVM)
Project Workflow
Load the dataset.
Explore the dataset using Exploratory Data Analysis (EDA).
Handle missing values and duplicate records.
Clean textual data by removing punctuation, numbers, special characters, and stop words.
Combine important text fields into a single feature.
Convert text into numerical vectors using TF-IDF.
Split the dataset into training and testing sets.
Train multiple machine learning models.
Evaluate model performance using different metrics.
Compare models and select the best-performing classifier.
Predict whether a new job posting is legitimate or fraudulent.

**Evaluation Metrics**

The models are evaluated using:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix
Classification Report

**Project Structure**

Fake_Job_Posting_Detection/
│
├── fake_job_postings.csv
├── fake_job_detection.ipynb
├── fake_job_detection.py
├── requirements.txt
├── README.md
├── saved_model.pkl          (Optional)
└── screenshots/             (Optional)

**Installation**

Clone the repository:
git clone https://github.com/yourusername/Fake_Job_Posting_Detection.git

Move to the project directory:
cd Fake_Job_Posting_Detection

Install the required libraries:
pip install -r requirements.txt

Or install manually:
pip install pandas numpy scikit-learn matplotlib seaborn nltk
Run the Project

Run the Python file:
python fake_job_detection.py

Or open the Jupyter Notebook:
jupyter notebook fake_job_detection.ipynb

**Sample Prediction**
Input

Job Title: Data Scientist
Company: ABC Technologies
Description:
Looking for a Data Scientist with experience in Python,
Machine Learning, SQL, and Deep Learning.

**Requirements:**
Bachelor's Degree
2+ Years Experience
Python
SQL

**Benefits:**
Health Insurance
Paid Leave
Remote Work

Output
**
**Prediction:**
Legitimate Job Posting
Expected Results
Automatic detection of fake job advertisements.
High classification accuracy using NLP techniques.
Comparative analysis of multiple machine learning algorithms.
A practical prediction system for classifying new job postings.

**Future Enhancements**
Deploy as a web application using Flask or Streamlit.
Use deep learning models such as LSTM or BERT.
Apply Explainable AI techniques (SHAP/LIME) for model interpretation.
Integrate with online job portals for real-time fraud detection.
Optimize performance using advanced hyperparameter tuning.

**Conclusion**

This project demonstrates how Machine Learning and Natural Language Processing can be used to identify fraudulent job postings automatically. By combining effective text preprocessing, feature extraction, and classification algorithms, the system provides an efficient solution to help job seekers and recruitment platforms detect fake job advertisements and improve trust in online hiring systems.
