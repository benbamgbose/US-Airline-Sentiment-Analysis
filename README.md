## Project 3: Natural Language Processing (NLP) - US Airline Sentiment

### Objective
The goal of this project was to build and evaluate a model that can perform sentiment analysis on real-world text data. Using a Kaggle dataset of US airline tweets, the model is trained to classify each tweet's sentiment as **positive**, **negative**, or **neutral**.

### Project Summary
* **Dataset:** Twitter US Airline Sentiment (Kaggle)
* **Techniques:** Natural Language Processing (NLP), Text Preprocessing (Regex, Stopword Removal), TF-IDF Vectorization
* **Models:**
    * **Baseline:** Multinomial Naive Bayes (Accuracy: 74.08%)
    * **Final:** Logistic Regression (Accuracy: 80.12%)
* **Key Result:** The Logistic Regression model significantly outperformed the baseline, achieving 80.12% accuracy and proving much more effective at handling the imbalanced classes.

---

### Project Workflow

1.  **Data Cleaning:** The raw text data was heavily "noisy." I performed essential preprocessing by removing all @mentions, URLs, hashtags, punctuation, and common "stop words" (like 'the', 'a', 'is') to isolate the words that carry sentiment.
2.  **Feature Engineering:** The cleaned text was converted into a numerical format using **TF-IDF (Term Frequency-Inverse Document Frequency)**. This technique scores words based on their importance to a specific tweet relative to the entire collection of tweets.
3.  **Modeling & Evaluation:**
    * A **Multinomial Naive Bayes** model was trained as a baseline. It achieved 74% accuracy but the classification report revealed it performed poorly on the "positive" and "neutral" classes. It was heavily biased toward the "negative" majority class.
    * A **Logistic Regression** model was then trained on the same data. This model performed significantly better, achieving **80.12% accuracy** and showing a much-improved F1-score for all three classes.

### Key Takeaway
This project was a complete introduction to handling unstructured text data. The main challenge was dealing with the imbalanced dataset, which was successfully managed by selecting the more robust Logistic Regression model over the biased Naive Bayes baseline.
