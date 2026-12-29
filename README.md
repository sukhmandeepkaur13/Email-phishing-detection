# Email Phishing Detection System

A machine learning project that classifies email text as **phishing** or **legitimate**, with a Gradio web interface.

![Dashboard screenshot](detectiondashboard.png)

## Files

| File | Purpose |
|---|---|
| `Emaildetect.ipynb` | Data cleaning, visualisation, model training and saving |
| `Einterfacedetect.ipynb` | Gradio interface that loads the saved models |
| `fraud_detection.csv` | Dataset (10,000 rows, 6 columns) |

## Dataset

Columns: `text`, `level` (0 = legitimate, 1 = phishing), `severity`, `confidence`, `record_id`, `phishing_type`.

## Method

1. Clean the data (remove missing values).
2. Explore the data with charts and an NLP preprocessing demonstration.
3. Convert the raw email text to TF-IDF features.
4. Split the data 80/20 and train five models.
5. Save the models with `joblib` and use them in the interface.

## Results

| Model | Accuracy |
|---|---|
| SVM (LinearSVC) | 90.4% |
| Logistic Regression | 90.2% |
| Naive Bayes | 90.2% |
| KNN | 89.5% |
| Random Forest | about 89% |

## Features of the interface

- Prediction from all five models with a majority-vote result
- Confidence comparison chart
- Risk meter and severity level
- Rule-based phishing type and suspicious keyword highlighting

## How to run

Install the libraries:

```bash
pip install pandas numpy matplotlib seaborn wordcloud networkx nltk scikit-learn joblib gradio
```

1. Keep all three files in the same folder.
2. Run `Emaildetect.ipynb`. It creates a `phishing/` folder with the saved models.
3. Run `Einterfacedetect.ipynb` and open the link that Gradio shows.

On Google Colab, both notebooks must be able to access the same `phishing/` folder (for example, through Google Drive, updating the paths to match).

This is an academic project. It works best on full email-style text and may wrongly flag short, informal messages as phishing.
