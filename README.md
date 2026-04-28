# Phishing Detection System (LLM + ML Hybrid Analysis)

## Overview

This project implements a phishing detection system using a hybrid approach that combines:

- Google Gemini (LLM-based reasoning)
- Traditional Machine Learning (TF-IDF + Logistic Regression)
- Sentiment Analysis (NLTK VADER)

The goal is to analyze suspicious messages (email, SMS, or URLs) and provide a structured risk assessment.

---

## How It Works

User input is processed through three independent analysis paths:

### 1. Gemini API (LLM Reasoning)
- Acts as a cybersecurity analyst
- Evaluates:
  - Sender authenticity (typosquatting, impersonation)
  - Urgency and psychological manipulation
  - Suspicious domains/links
  - Grammar/tone anomalies
  - Requested actions (credentials, downloads)

Outputs:
- verdict
- risk_score
- red_flags
- explanation
- user_advice

---

### 2. Machine Learning ModelS
- TF-IDF vectorization
- Logistic Regression classifier
- Trained on phishing dataset (Kaggle)

Outputs:
- ML verdict (PHISHING / SAFE)
- confidence score

---

### 3. Sentiment Analysis
- NLTK VADER
- Produces compound sentiment score (-1 to 1)

Purpose:
- Demonstrates that phishing can appear **positive or persuasive**
- Highlights limitations of sentiment as a standalone feature

---

### Block Diagram  

![Diagram](Hybrid_OR.png)  

---

## Key Insight

Phishing messages often use:

- urgency ("48 hours")
- authority ("Security Team")
- persuasive tone (positive sentiment)

Result:
- Sentiment ≠ reliable phishing indicator

---

## Hybrid Interpretation (Human-in-the-Loop)

This system **does NOT automatically combine results**.

Instead:
- Gemini output is displayed
- ML prediction is displayed
- Sentiment score is displayed

The user interprets results manually.

---

## Input Types Supported

1. Email text  
2. SMS / chat message  
3. URL + page snippet  

---

## Example Result  

Gemini → Phishing Attempt (high risk)
ML → PHISHING (0.8886)
Sentiment → 0.8993 (positive)  


---

## Dataset

Phishing dataset:
- Kaggle phishing email dataset (SpamAssassin-based)

Example message source:
- Cybersmart (2025), phishing training examples  
https://cybersmart.co.uk/2025/09/8-phishing-examples-for-training-your-employees/

---

## Limitations

- Gemini API may return:
  - 503 (high demand)
  - rate limits (free tier)

- ML model depends on training data quality
- Sentiment is not a reliable phishing signal

---

## Conclusion

Combining:

- LLM reasoning (black-box, contextual intelligence)
- statistical ML classification (defensible, data-driven prediction)
- auxiliary signals such as sentiment (auditable, interpretable indicators)

produces a more robust and interpretable phishing detection system.

This hybrid approach balances:
- flexibility of LLMs,
- reliability of traditional models,
- and transparency of measurable features,

resulting in a system that is both practical and analytically sound.

---

## Files

- Notebook: `Utilize_LLMs_Transformers.ipynb`
- Model: `phishing_model_lr.pkl`
- Vectorizer: `tfidf_vectorizer.pkl`
- Diagram: `Hybrid_OR.xml`
- Screenshots: `/screenshots`

---
