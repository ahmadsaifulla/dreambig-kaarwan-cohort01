# DreamBig Kaarwan — AI Engineering Cohort 01

Welcome to my core portfolio repository for the DreamBig Kaarwan AI Engineering Bootcamp. This repository tracks my weekly assignments, engineered models, and exploratory data science tasks.

---

## 📂 Repository Structure
* `week-1/`
  * `week1_how_machines_think.ipynb` — The complete interactive notebook containing model testing, visualizations, and a trained Decision Tree Classifier.
  * `README.md` — Weekly assignment summary and documentation (this file).

---

## 🚀 Week 1 Assignments Overview

### Task 1 — Explore Hugging Face (Reasoning Models)
I deployed `openbmb/MiniCPM5-1B`, a lightweight 1-Billion parameter reasoning model, directly inside a Kaggle server environment using the Hugging Face Transformers pipeline. I calibrated the execution boundaries by increasing `max_new_tokens` to 300 to observe its native chain-of-thought logging mechanism.

* **Key Finding:** Even at an ultra-small 1B parameter scale, the model successfully formatted explicit `<think>` tokens to map out its logic gates before providing final answers.
* **The Hallucination Trap:** In Prompt 4 (*"What is the capital of Pakistan?"*), the model's internal reasoning block confidently asserted: *"I should also mention that it's the country's largest city..."* This highlighted a major demographic hallucination—while Islamabad is the capital, Karachi is vastly larger. This proved that reasoning paths can sound highly convincing while outputting factual inaccuracies.

---

### Task 2 — Work with a Real Dataset (Predictive ML)
For the custom dataset challenge, I analyzed the **Software Engineering Interview Questions Dataset** to build an automated predictive difficulty engine.

* **Feature Engineering:** Since raw text cannot be read directly by classic machine learning algorithms, I engineered a new feature called `Question_Length` (character count) and encoded the technical categories into numerical matrices.
* **Model Trained:** A **Decision Tree Classifier** (`max_depth=4`) tasked with predicting question difficulty (`Easy`, `Medium`, `Hard`) based on topic category and text length.
* **Performance:** Achieved a **60.0% baseline validation accuracy**.
* **Core Insight:** The model demonstrated a clear structural pattern in technical recruiting: higher difficulty tiers (such as System Design or Cloud Architecture) heavily correlate with significantly longer, constraint-heavy textual descriptions compared to syntax-based coding checks.

---

### Task 3 — Break Something (Adversarial NLP Testing)
I subjected a default DistilBERT sentiment analysis pipeline to extreme edge cases to map out its contextual processing limitations.

| Input Test | Expected Sentiment | Model Prediction | Status |
| :--- | :---: | :---: | :---: |
| *"Oh fantastic, another massive bug in my code..."* | **Negative** (Sarcasm) | **NEGATIVE (89.3%)** | **Passed** (Caught weights like *bug/deadline*) |
| *"The tumor growth was incredibly successful..."* | **Negative** (Medical Crisis) | **POSITIVE (100.0%)** | ❌ **Failed** (Total Context Blindness) |
| *"The UI design is beautiful but backend is bakwas..."* | **Negative** (Roman Urdu) | **NEGATIVE (97.0%)** | **Passed** (Caught syntax structural turn) |

* **Why it Failed on Medical Context:** The model completely lacks biological awareness or semantic empathy. It isolated strongly weighted positive modifiers like *"incredibly successful"* and *"multiplied perfectly"*, completely missing the fact that a multiplying tumor signifies a critical medical failure.

---

## 🛠️ Tech Stack Used This Week
* **Languages:** Python
* **Frameworks/Libraries:** Hugging Face Transformers, Scikit-Learn, Pandas, NumPy, Matplotlib
* **Environments:** Kaggle Cloud Compute, VS Code, Git CLI

---
*Maintained by Ahmad SaifUllah — Learning and building in public.*
