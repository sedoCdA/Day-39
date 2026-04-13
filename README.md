# Week 07 - Wednesday - NLP Patterns and Aspect-Based Sentiment Analysis

---

## Overview

This assignment focuses on handling **real-world challenges in Indian e-commerce reviews** and building understanding of **aspect-level sentiment analysis**.

We design a pipeline to handle complex linguistic patterns and compare review-level vs aspect-level sentiment classification.

---

## Q1: Handling Hard NLP Patterns

We build a preprocessing and feature engineering pipeline for 5 challenging patterns.

---

### 1. Negation

**Example:**
"not bad at all"

**Approach:**

* Detect negation words such as "not", "never"
* Modify nearby words (for example: "not bad" treated as positive)

**Baseline Failure:**

* Traditional models detect "bad" and classify as negative

---

### 2. Sarcasm

**Example:**
"Wow great! Broke on day 1"

**Approach:**

* Detect contradiction between positive and negative signals
* Combine keyword and rule-based logic

**Baseline Failure:**

* Model focuses on "great" and predicts positive sentiment

---

### 3. Code-Mixing

**Example:**
"Product bahut accha hai lekin delivery late thi"

**Approach:**

* Map Hindi phrases to English equivalents
* Alternatively use multilingual embeddings

**Baseline Failure:**

* Model ignores Hindi words and misses meaning

---

### 4. Implicit Sentiment

**Example:**
"Returned it within 2 hours"

**Approach:**

* Use action-based keywords like "returned", "refund"
* Map actions to sentiment

**Baseline Failure:**

* No explicit sentiment words, so prediction becomes neutral

---

### 5. Comparative Statements

**Example:**
"Way better than my previous Samsung"

**Approach:**

* Detect comparative words such as "better", "worse"
* Infer relative sentiment

**Baseline Failure:**

* Model fails to capture comparison and gives weak predictions

---

## Q2: Aspect-Based Sentiment Analysis

---

### (a) Why Aspect-Level is Harder

* Review-level assigns one label per review
* Aspect-level requires:

  * Extracting aspects
  * Assigning sentiment to each aspect
* A single review may contain both positive and negative sentiments

---

### (b) Improving Performance from 71 percent to 80 percent+

* Use transformer-based models such as BERT
* Apply dependency parsing for aspect extraction
* Use domain-specific vocabularies
* Perform data augmentation
* Use multi-task learning for joint prediction

---

### (c) Aspect-Sentiment Extraction

**Sentence:**
"Amazing camera quality but the battery is atrocious and customer support was unhelpful."

**Extracted Results:**

* camera has positive sentiment
* battery has negative sentiment
* customer support has negative sentiment

**Conclusion:**
A single review can express multiple sentiments simultaneously.

---

## How to Run

1. Install dependencies:

   ```
   pip install pandas scikit-learn gensim sentence-transformers
   ```

2. Open the notebook:

   ```
   jupyter notebook
   ```

3. Run all cells to:

   * preprocess data
   * apply NLP pipeline
   * compute aspect-level outputs

---

## Key Learnings

* Real-world NLP requires handling complex language patterns
* Rule-based and embedding-based approaches can be combined
* Aspect-level sentiment provides more detailed product insights than review-level classification

---
