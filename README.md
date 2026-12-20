# Drug-Review Assistant

A natural language processing project developed as part of **HPE DSI 313: Natural Language Processing** coursework.

This project explores how word embeddings and machine learning can be used to search patient drug reviews by meaning and analyze their sentiment. The final part brings these techniques together in a simple drug-review assistant.

## Project Overview

The project uses patient reviews to explore four areas of NLP and machine learning.

### 1. Training Word Embeddings with GloVe

- Built a GloVe model using word co-occurrence information from the drug reviews.
- Implemented the GloVe weighting function and training loss.
- Compared the learned word relationships with pre-trained GloVe embeddings.

### 2. Keyword Search and Semantic Search

- Implemented TF-IDF-based keyword search.
- Used pre-trained GloVe embeddings to represent reviews as numerical vectors.
- Compared the two approaches to explore how they retrieve relevant reviews for a search query.

### 3. Sentiment Classification with LSTM

- Built a sentiment classification model using GloVe embeddings and an LSTM network.
- Examined training and validation loss and accuracy.
- Experimented with dropout and compared the resulting model performance.
- Compared the LSTM results with a Logistic Regression baseline.

### 4. Drug-Review Assistant

- Combined embedding-based review retrieval with sentiment classification.
- Retrieved patient reviews related to a user's question.
- Displayed relevant information, including drug names, medical conditions, ratings, and review excerpts.
- Included sentiment predictions for retrieved reviews.
- Reported how many of the retrieved patients gave their drug a rating of 7 or higher.

The assistant uses embedding-based search and a Logistic Regression sentiment classifier.

## Selected Results

Some results from the experiments:

| Experiment | Result |
|---|---:|
| Custom GloVe training loss after 20 epochs | 0.0126 |
| GloVe + LSTM validation accuracy | 75.2% |
| GloVe + LSTM with 0.3 dropout validation accuracy | 71.9% |
| Logistic Regression test accuracy | 70.9% |
| Always-positive test baseline accuracy | 64.7% |

The dropout experiment did not improve validation accuracy in this run. Comparing these results helped illustrate how different model choices can affect performance.

## Technologies and Libraries

- Python
- Google Colab
- PyTorch
- Gensim
- GloVe word embeddings
- Scikit-learn
- Pandas and NumPy
- Matplotlib

## Running the Notebook

The project was developed in Google Colab.

1. Open the notebook in Google Colab.
2. Download the following two datasets from the data folder of this repository:
   - `drugLibTrain_raw.tsv`
   - `drugLibTest_raw.tsv`
3. Run the setup and dataset-loading cell.
4. When prompted, upload the training dataset, followed by the test dataset.
5. Continue running the notebook cells in order.

The datasets are not included in this repository. The notebook requests them during execution if they are not already available.

The first run also downloads the pre-trained GloVe embeddings through Gensim, so an internet connection is required.

## Repository Contents

- `notebooks/Main_drug_review_assistant.ipynb` – Main notebook containing the implementation, experiments, results, and written reflections.
- `AI_Usage_Log.pdf` – Documentation of AI assistance used during the assignment.

## Limitations

This project is an educational prototype based on historical patient reviews. Its search results and sentiment predictions should not be interpreted as medical advice or used to make treatment decisions.

The results depend on the available review data, embedding coverage, and model configuration. The assistant retrieves and analyzes existing reviews and there are slight mismatches in sentiment analysis which could be refined further with better input and training in the future.

## Academic Context

Developed as part of **HPE DSI 313: Natural Language Processing**, Main Assignment 1: *Build a Drug-Review Assistant with Embeddings*.

AI assistance was used during development and documented in the accompanying AI-use log, but AI was used as a tool while incorporating the idea that conceptual understanding of concepts have no alternatives and this assignment is no exception to it.
