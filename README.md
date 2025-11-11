# question-checker
kaggle dataset used https://www.kaggle.com/competitions/quora-question-pairs/data?select=train.csv.zip
Detects if two questions are semantically similar (duplicates)

 Uses fuzzy string features for text similarity

 Employs a regression-based model (e.g., Logistic Regression or XGBoost Regressor)

 Includes advanced NLP preprocessing:

Lowercasing, removing punctuation and stopwords

Lemmatization and stemming

Collecting similar words using Word2Vec / spaCy / gensim

Handling alphabet patterns and typo correction

 Visualizes model performance using accuracy, precision, recall, and ROC curve

  Libraries Used

pandas – Data handling

numpy – Numerical operations

sklearn – Machine Learning models and metrics

fuzzywuzzy – Fuzzy text similarity

nltk / spacy – Text preprocessing

 Results

Accuracy: ~83–88% (depending on features and model)

ROC-AUC: ~0.86

Insight: Combining fuzzy and semantic features improves model performance significantly.

gensim – Word embeddings
