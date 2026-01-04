# 🎵 Spotify Lyric Search
### *Identify Song Titles & Artists using NLP and Machine Learning*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-orange?logo=scikit-learn)](https://scikit-learn.org/)
[![NLP](https://img.shields.io/badge/NLP-TF--IDF-green)](#)

---

## 📌 Project Overview
Ever had a song stuck in your head but only remembered a few words? This project implements a **Song Identification System** that takes a lyric snippet as input and accurately predicts the **Song Title** and **Artist**. 

It leverages **Natural Language Processing (NLP)** and **Vector Space Modeling** to bridge the gap between human language and machine computation.



---

## 🎯 Objective
Given a short lyric snippet, the system identifies:
* **Song Name**
* **Artist Name**

---

## 🧠 The Approach
The system follows a standard NLP pipeline to ensure high accuracy in text retrieval:

1.  **Text Preprocessing:** Tokenization, stop-word removal, and normalization using `NLTK`.
2.  **Vectorization:** Converting text into numerical representations using **TF-IDF (Term Frequency-Inverse Document Frequency)**.
3.  **Similarity Search:** Utilizing **Cosine Similarity** to measure the distance between the input snippet vector and the entire dataset.
4.  **Prediction:** Ranking the results and returning the **Top-1 match**.

---

## 🛠️ Tech Stack
| Category | Tools |
| :--- | :--- |
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Data Handling** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Machine Learning** | ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) |
| **NLP** | ![NLTK](https://img.shields.io/badge/NLTK-blueviolet?style=flat-square) |

---

## 📁 Project Structure

```bash
├── data/
│   └── spotify_lyrics.csv      # Dataset: Artist, Song, Lyrics
├── notebook/
│   └── lyric_search.ipynb      # End-to-end pipeline & testing
├── src/
│   ├── preprocess.py           # Text cleaning & normalization
│   ├── vectorizer.py           # TF-IDF Vectorization logic
│   └── search.py               # Cosine similarity matching
└── README.md