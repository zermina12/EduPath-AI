# EduPath AI - Project Report

**Prepared by:** Zarmina Khalid, AI/ML Intern, Big Binary Tech

## Overview

EduPath AI is a personalized learning recommendation system built from scratch, starting with data collection and ending with a fully deployed, chat-enabled web application. A user tells the system what they want to learn, and the system recommends real courses, tools, articles, and trends, then uses an LLM to turn those recommendations into an easy-to-follow roadmap.

## 1. Data Collection

- Web scraped **Wikipedia** for technology-related articles (programming languages, cloud computing, AI, cybersecurity, databases, and more) using Wikipedia's public API.
- Used the **Hugging Face API** to gather additional data.
- Pulled datasets from **Kaggle** covering Coursera, Product Hunt, Udemy, and Stack Overflow.
- Merged all sources together in **Google Colab** into one unified dataset with a consistent structure (platform, title, text, url, tags).
- Final unified dataset: **~89,000 entries across 5 platforms**.

## 2. Model Training - TF-IDF + Cosine Similarity

- Trained a **TF-IDF (Term Frequency-Inverse Document Frequency)** model on the combined text.
- Used **cosine similarity** to match a user's query against the dataset and return the most relevant results.
- This is an **unsupervised** approach — no labeled data required, which matters since none of the scraped/collected data came with predefined categories or ratings.

### Comparative Analysis - Why TF-IDF Was Chosen Over Other Algorithms

Since the dataset has no labels (no "good" vs "bad" resource, no ratings, no categories assigned by a person), only **unsupervised** algorithms were realistically usable. Below is a comparison of the unsupervised options that could technically apply, and the reason each one was ruled out in favor of TF-IDF + cosine similarity.

- **K-Means Clustering:** Could group similar documents (e.g. all "web development" resources) into clusters. Ruled out because clustering only produces a fixed group label for each document — it cannot rank documents against a live, freeform user query like "beginner machine learning." It also requires choosing the number of clusters (k) in advance, which doesn't fit an open-ended query system.

- **Hierarchical Clustering:** Similar benefit to K-Means (groups documents by similarity without needing labels). Ruled out for the same core reason — it builds a tree of static groupings, not a query-to-document ranking, and it also scales poorly on ~89,000 documents since it needs pairwise distance computation across the whole dataset.

- **XGBoost (supervised):** Not unsupervised at all — needs labeled training data (e.g. "good recommendation" vs "bad recommendation" for each query-document pair), which simply doesn't exist for this dataset and wasn't practical to manually create at this scale.

## 3. Categorized Recommendations

Results are organized into four categories for the user:

- **Courses** — from Coursera and Udemy
- **Tools & Technologies** — from Product Hunt
- **Reference Articles** — from Wikipedia
- **Industry Trends** — from Stack Overflow

## 4. LLM Integration (Groq API)

- Categorized, real results are passed as **grounding context** into an LLM (via the Groq API), so the model never invents courses or links.
- The LLM turns actual recommended resources into a clear, jargon-free, **step-by-step learning roadmap**, with time estimates and a "Try this" resource at the end of every step.
- The same LLM integration powers a simple **chat feature** that explains technical terms in plain language when the user asks.

## 5. Deployment

- Packaged the trained TF-IDF model and Gradio application into a **Hugging Face Space**, giving a public backend URL.
- Connected that public Hugging Face Space URL to **Lovable** to build and design the user interface.
- Result: a complete, usable, public-facing web app.

## 6. Links

- **Live App:** https://ai-compass-dev.lovable.app
- **GitHub Repository:** https://github.com/zermina12/EduPath-AI

## Summary

This project reflects an end-to-end pipeline:

1. Web scraping and API-based data collection
2. Merging multi-source data into a unified dataset
3. Unsupervised model training with TF-IDF and cosine similarity
4. LLM integration for personalized and understandable output
5. Full deployment through Hugging Face and Lovable into a public-facing application
