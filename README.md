# Drug-Review Assistant

A drug-review analysis project developed as part of **HPE DSI 313: Natural Language Processing** coursework.

The project explores how word embeddings and machine learning can help find relevant patient reviews based on meaning rather than just matching exact words. It also includes a sentiment classification model and a simple review assistant that brings these techniques together.

## Project Overview

The notebook works with patient drug reviews and explores four main areas:

### 1. Training Word Embeddings with GloVe
- Built a GloVe model using word co-occurrence information from the drug reviews.
- Implemented the GloVe weighting function and training loss.
- Compared the learned word relationships with pre-trained GloVe embeddings.

### 2. Keyword Search and Semantic Search
- Implemented TF-IDF-based keyword search.
- Used pre-trained GloVe embeddings to represent review text as numerical vectors.
- Compared the two approaches to see how they retrieve reviews for a given query.

### 3. Sentiment Classification with LSTM
- Built a sentiment classification model using GloVe embeddings and an LSTM network.
- Examined training and validation loss and accuracy.
- Experimented with dropout to observe its effect on model performance.
- Compared the results with simpler baseline approaches.

### 4. Drug-Review Assistant
- Combined embedding-based search with sentiment classification.
- Retrieved patient reviews related to a user's question.
- Displayed information about the drugs, conditions, ratings, and matching reviews.
- Summarized how many of the retrieved patients gave their drug a rating of 7 or higher.

## Technologies and Libraries

- Python
- Google Colab
- PyTorch
- Gensim
- GloVe word embeddings
- Scikit-learn
- Pandas and NumPy
- Matplotlib

## Selected Results

A few results from the notebook:

| Experiment | Result |
|---|---:|
| Custom GloVe training loss after 20 epochs | 0.0126 |
| LSTM validation accuracy | 75.2% |
| LSTM with 0.3 dropout validation accuracy | 71.9% |
| Logistic regression test accuracy | 70.9% |
| Always-positive test baseline | 64.7% |

The dropout experiment did not improve validation accuracy in this run. This was a useful reminder that changing a model does not automatically improve its performance.

## Running the Notebook

The project was developed in Google Colab.

1. Open the notebook in Google Colab.
2. Upload the required `drugLibTrain_raw.tsv` and `drugLibTest_raw.tsv` dataset files when prompted.
3. Run the notebook cells from top to bottom.
4. Allow the required libraries and pre-trained GloVe embeddings to load.

The original dataset files are not included in this repository.

## Repository Contents

- `notebooks/HW1_drug_review_assistant.ipynb` – Main notebook containing the implementation, experiments, results, and written reflections.
- `AI_Use_Log.pdf` – Documentation of AI assistance used during the assignment.

## Limitations

This project is an educational prototype based on historical patient reviews. Search relevance and sentiment predictions are not medical recommendations and should not be used to make treatment decisions.

The results also depend on the available review data, embedding coverage, and model configuration. The assistant retrieves and analyzes existing reviews; it does not establish whether a drug is medically appropriate or effective for an individual patient.

## Academic Context

Developed as part of **HPE DSI 313: Natural Language Processing**, Homework 1: *Build a Drug-Review Assistant with Embeddings*.

AI assistance was used during development and documented in the accompanying AI-use log.
