# readme

read me
Titie: Effectiveness and Strategies of Social Prescribing in Korea Using Machine Learning Topic Modeling

📘 Overview

This repository contains the Python source code, datasets, and documentation used in the study titled:
“Effectiveness and Strategies of Social Prescribing in Korea Using a Machine Learning Topic Modeling.”
This research integrates scoping review methodology with machine learning–based topic modeling to identify the key themes, strategies, and effectiveness factors of social prescribing in South Korea.

🧠 Research Background

Social prescribing in Korea is an emerging field, initiated through pilot projects since 2020.
Given the limited body of literature, this study systematically collected and analyzed academic and policy-based evidence to map research trends and thematic structures using AI-based text mining.

🧩 Methodology Summary

The study follows the five-stage framework proposed by Arksey and O’Malley (2005) for scoping reviews:

Identification of the research question

Identification of relevant studies

Study selection

Data extraction

Collating, summarizing, and disseminating results

The text data extracted from selected papers were analyzed using three machine learning models:

Latent Dirichlet Allocation (LDA)

Non-negative Matrix Factorization (NMF)

BERTopic

⚙️ Environment Setup

Python Version: 3.11.11
IDE: Visual Studio Code / Anaconda

Required Libraries

Install the following dependencies before running the code:
pip install pandas numpy matplotlib nltk gensim pyLDAvis scikit-learn bertopic umap-learn matplotlib seaborn


🧾 Data Preprocessing

All text data were preprocessed using the following steps:

Tokenization

Lowercasing

Stop-word removal (extended stop word list included)

Lemmatization

TF-IDF vectorization

Preprocessing scripts are provided in:
/preprocessing/text_cleaning.py
/preprocessing/stopwords_custom.txt

🔍 Topic Modeling

The main analysis was conducted using:
LDA (Gensim)
NMF (Scikit-learn)
BERTopic (Hugging Face transformer-based embeddings)
Model evaluation metrics:
Coherence Score
Log Perplexity
Topic Diversity
Topic Size Balance
Computation Time

🧮 Statistical Analysis

To complement the machine learning results, quantitative analyses such as frequency mapping and correlation analysis (mean correlation = 0.635 across P–A–C–H dimensions: Place, Accessibility, Connection, Identity) were performed using SPSS and Python.

💬 Contact

For questions or collaborations:
lhc0104@yonsei.ac.kr
Yonsei University, Department of AI Health Information Management
