# NLP Engineering - Twitter Sentiment Analysis Preprocessing

Module 1 - Lesson 1 - Lab 1: Preprocessing tweets for sentiment analysis using NLTK.

## Overview

This project demonstrates how to preprocess Twitter data for sentiment analysis using the Natural Language Toolkit (NLTK). The preprocessing pipeline prepares raw tweet text for machine learning models by cleaning and normalizing the data.

## Project Structure

```
7/
├── main.py                              # Entry point
├── utils.py                             # Tweet preprocessing utilities
├── M1_L1_lecture_nb_01_preprocessing.ipynb  # Jupyter notebook lab
├── pyproject.toml                       # Project dependencies
└── README.md                            # This file
```

## Features

The preprocessing pipeline (`utils.py`) includes:

- **`process_tweet(tweet)`** - Cleans and tokenizes a single tweet:
  - Removes stock tickers ($GE), retweet markers (RT), hyperlinks, and hashtags
  - Tokenizes using TweetTokenizer (lowercases, strips handles)
  - Removes English stop words and punctuation
  - Applies Porter stemming

- **`build_freqs(tweets, ys)`** - Builds word frequency dictionary:
  - Maps (word, sentiment) pairs to their occurrence counts
  - Used for building sentiment analysis models

## Installation

This project uses `uv` for dependency management:

```bash
uv sync
```

### Dependencies

- Python >= 3.11.14
- NLTK >= 3.9.4
- Matplotlib >= 3.10.8
- ipykernel >= 7.2.0

## Usage

### Run the Jupyter Notebook

```bash
jupyter notebook M1_L1_lecture_nb_01_preprocessing.ipynb
```

### Use the Preprocessing Functions

```python
from utils import process_tweet, build_freqs

# Preprocess a single tweet
tweet = "Hello world! #example https://example.com"
tokens = process_tweet(tweet)
print(tokens)  # ['hello', 'world', 'exampl']

# Build frequency dictionary from labeled tweets
freqs = build_freqs(tweets_list, sentiment_labels)
```

### Run the Main Script

```bash
python main.py
```

## Dataset

The lab uses the NLTK Twitter samples dataset:
- 5,000 positive tweets
- 5,000 negative tweets
- Balanced dataset for sentiment analysis baseline models

Download required NLTK data:

```python
import nltk
nltk.download('twitter_samples')
nltk.download('stopwords')
```

## Preprocessing Steps

1. **Remove noise**: Stock tickers, retweets, hyperlinks, hashtag symbols
2. **Tokenize**: Split into words, lowercase, strip user handles
3. **Clean**: Remove stop words and punctuation (keeping emoticons)
4. **Stem**: Reduce words to their root form using Porter algorithm

## License

Educational lab material for NLP Engineering course.
