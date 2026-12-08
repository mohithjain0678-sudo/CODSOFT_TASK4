# CODSOFT_TASK4
# Spam SMS Detection

Machine learning model that classifies SMS messages as spam or legitimate.
Built as Task 4 of the CodSoft Machine Learning internship.

## Dataset
SMS Spam Collection (Kaggle): 5,169 messages after removing duplicates, 4,516 legitimate and 653 spam.

## Approach
1. Cleaned the data and removed duplicates
2. Converted text to numbers with TF-IDF (unigrams and bigrams, 10,000 features)
3. Split 80/20 with stratification
4. Trained and compared three classifiers

## Results

| Model | Accuracy |
|---|---|
| Naive Bayes | 98.36% |
| Logistic Regression | 97.78% |
| Linear SVM | 97.87% |

Best model: Naive Bayes. For the spam class, precision is 0.97 and recall is 0.89.

## Run it
1. Open the notebook in Colab
2. Upload spam.csv
3. Run all cells and type a message when prompted

## Tech
Python, pandas, scikit-learn, matplotlib
