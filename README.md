Research Paper Topic Classification

Project Overview

With the explosion of online scientific articles, finding relevant research has become challenging. This project builds a multi-label classifier that predicts the topics of research papers based on their titles and abstracts.
A research paper can belong to one or more topics:

1. Computer Science
2. Physics
3. Mathematics
4. Statistics
5. Quantitative Biology
6. Quantitative Finance


Approach:

1. Data Preprocessing

        - Removed punctuation, numbers, and extra spaces
        - Converted text to lowercase
        - Combined TITLE and ABSTRACT into a single text field

2. Text Vectorization

        - Used CountVectorizer (Bag-of-Words + bigrams)
        - Applied TF-IDF transformation to emphasize important words

3. Model Training

        - Used LinearSVC wrapped in MultiOutputClassifier for multi-label classification
        - Trained on TF-IDF vectors and the corresponding labels

4. Evaluation & Prediction

        - Evaluated using classification report (precision, recall, F1-score)
        - Generated predictions for the test set


Technologies Used

    Python
    Pandas, NumPy
    Scikit-learn (CountVectorizer, TfidfTransformer, LinearSVC, MultiOutputClassifier)
    NLTK (text preprocessing, stopwords)


Outcome

    Predicts the subject topics for research papers
    Can handle multiple topics per paper
    Ready for submission to competitions like Kaggle


License

This project is open-source and available under the MIT License.
