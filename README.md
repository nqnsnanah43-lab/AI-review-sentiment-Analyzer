# AI Review Sentiment Analyzer

A classroom NLP project for classifying movie/customer reviews as **Positive**, **Negative**, or **Neutral**.

## Project status

This ZIP contains the starter project structure and a basic Streamlit interface.
It does **not** contain a trained sentiment model. The model must be trained
using the specified Kaggle dataset in Google Colab and exported as
`models/sentiment_model.json` before predictions can work.

## Project structure

```text
AI_Review_Sentiment_Analyzer/
├── models/
│   └── README.txt
├── backend/
│   ├── __init__.py
│   └── predictor.py
├── frontend/
│   └── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Dataset

Use the exact dataset specified for this project:
https://www.kaggle.com/datasets/sudarsan27/sentimental-analysis-movie-review

Inspect the downloaded file before assuming its column names or contents.

## Setup on Windows

Open Command Prompt in this project folder and run:

```cmd
py -m venv venv
venv\Scripts\activate.bat
py -m pip install -r requirements.txt
```

## Run the starter interface

```cmd
streamlit run frontend/app.py
```

The interface currently displays a setup notice. Complete model training
and JSON export in Google Colab before implementing prediction.

## Development workflow

1. Download and inspect the specified Kaggle dataset in Google Colab.
2. Clean and preprocess the data.
3. Create rating-derived sentiment labels after checking the rating distribution.
4. Train and evaluate TF-IDF + Logistic Regression in Colab.
5. Export all inference parameters to `sentiment_model.json`.
6. Place that file in `models/`.
7. Complete the backend predictor and connect the Streamlit interface.
8. Test the application and then publish it with Git.

## Important

Do not upload API keys, passwords, private data, or virtual-environment folders
to GitHub. Do not treat this starter ZIP as a trained model.
