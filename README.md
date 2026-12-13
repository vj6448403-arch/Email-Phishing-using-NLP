# Email Phishing Detection using NLP

Classifies emails as phishing or safe using Natural Language Processing and machine learning, with a small Gradio demo.

## Approach

- **Data:** [Phishing Emails dataset](https://www.kaggle.com/datasets/subhajournal/phishingemails) from Kaggle, loaded with `kagglehub`
- **Preprocessing:** text cleaning and stop-word removal with NLTK
- **Features:** TF-IDF vectors
- **Models compared:** Naive Bayes, Logistic Regression, Random Forest and a neural network (scikit-learn)
- **Evaluation:** accuracy and other classification metrics
- **Demo:** interactive Gradio interface; trained model saved with `joblib`

## Notebook

[`phishing-email-detector.ipynb`](phishing-email-detector.ipynb): written to run on Google Colab.

## Tech stack

Python, Pandas, NumPy, NLTK, scikit-learn, Matplotlib, Seaborn, Gradio

## Run

1. Open the notebook in Colab or Jupyter.
2. Run the cells in order. The first cell installs all required libraries.
3. A Kaggle download happens through `kagglehub`; you may need Kaggle credentials.

## Author

[Vaishnavi Jain](https://github.com/vj6448403-arch) · [LinkedIn](https://www.linkedin.com/in/vaishnavi-jain-27264537b)
