# 📊 Amazon Reviews Sentiment Analysis

A comparative analysis of sentiment analysis techniques on Amazon product reviews, implementing both rule-based and deep learning approaches.


## 🎯 Project Overview

This project analyzes Amazon product review sentiments using two distinct NLP methods:
1. **VADER (Valence Aware Dictionary and sEntiment Reasoner)** - A rule-based, lexicon approach
2. **RoBERTa (Robustly Optimized BERT Pretraining Approach)** - A transformer-based deep learning model

The goal is to compare how traditional NLP techniques stack up against modern transformer models for sentiment analysis tasks.

## 📁 Dataset

- **Source**: Amazon product reviews
- **Samples**: 568,454 reviews (analyzed 500 for demonstration)
- **Features**: 
  - Review Text
  - Star Rating (1-5)
  - Helpfulness scores
  - User metadata

## 🛠️ Technologies Used

- **Python 3.9+**
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **NLP Libraries**: NLTK (VADER), Hugging Face Transformers
- **Deep Learning**: PyTorch
- **Notebook**: Jupyter

## 📊 Analysis Steps

1. **Data Exploration**: Understanding review distribution and patterns
2. **VADER Implementation**: Rule-based sentiment scoring
3. **RoBERTa Model**: Transformer-based sentiment classification
4. **Comparative Analysis**: Side-by-side model evaluation
5. **Results Visualization**: Insights and findings presentation

## 🔍 Key Findings

- **VADER**: Excellent for social media/text with slang, fast execution
- **RoBERTa**: Superior accuracy for complex sentences and nuanced sentiments
- **Agreement**: Both models generally align with star ratings but handle edge cases differently
- **Context**: Transformer models better understand negation and sarcasm

## 📈 Results Visualization

Comparative performance across different star ratings:

