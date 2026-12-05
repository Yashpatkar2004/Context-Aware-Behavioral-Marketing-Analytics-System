# Context-Aware Behavioral Marketing Analytics System

**From Engagement Metrics to Behavioral Intelligence at IIT Gandhinagar**

An end-to-end behavioral marketing analytics framework and interactive decision-support web platform that reframes social media engagement from passive "vanity metrics" into multi-dimensional behavioral signals grounded in cognitive effort, emotional sentiment, and interaction context[cite: 17].

---

## 📌 Overview

Traditional marketing analytics treat all user interactions equally, masking user intent behind surface-level counts like likes and impressions[cite: 17]. Built and validated using a hybrid dataset from **Indian Institute of Technology Gandhinagar**, this system combines statistical modeling, NLP sentiment scoring, and contextual feature engineering to predict **Brand Recall** and **Purchase Intention**[cite: 17, 22].

### Core Contributions
1. **Engagement Diagnostic Hierarchy (EDH):** A four-tier taxonomy classifying engagement actions by cognitive effort and behavioral depth[cite: 17, 20].
2. **Weighted Engagement Score (WES):** A composite metric weighting active, high-intent signals over passive validation[cite: 17, 22, 25].
3. **Context-Behavior Loop:** A dynamic feedback model capturing how platform, timing, and content format moderate the path from exposure to conversion[cite: 17, 20, 21].
4. **Interactive Analytics Web Portal:** A modular dashboard, Post Analyzer, and Strategy Recommendation Engine for real-time what-if simulation[cite: 17, 29, 30].

---

## 🧠 Conceptual Framework

### Engagement Diagnostic Hierarchy (EDH)

| Depth Level | Metric | Cognitive Effort | Behavioral Interpretation |
| :--- | :--- | :--- | :--- |
| **Low** | Likes | Low | Passive validation, automatic reaction |
| **Medium** | Shares | Medium | Social endorsement and content amplification |
| **High** | Comments | High | Active cognitive processing and deliberate evaluation |
| **Very High** | Saves + Sentiment | Very High | Future-oriented intent and strong emotional commitment[cite: 20, 21, 28] |

### Composite Feature Engineering
* **Weighted Engagement Score (WES):**
  $$\text{WES} = \text{Likes} + 3 \times \text{Shares} + 4 \times \text{Comments} + 5 \times (\text{Saves} \times \text{Sentiment})$$
* **Engagement Depth Index (EDI):** Categorizes interaction intensity across low-to-very-high behavioral effort tiers[cite: 22, 25].

---

## 📊 Hybrid Dataset & Schema

The study integrates three distinct data streams collected across academic, social, and recreational ecosystems at IIT Gandhinagar:
1. **Social Media Data (~1,200 posts):** Post-level metrics from Instagram and Twitter (X)[cite: 21].
2. **Structured Survey Data (~487 respondents):** Human evaluations measuring Brand Recall (1–7), Purchase Intention (1–7), and Net Promoter Score (0–10)[cite: 21, 22].
3. **Campus Behavioral Observations:** Real-world participation data across academic events, sports matches, dining hubs, and student clubs[cite: 21, 24].

### Post-Level Data Schema

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `Post ID` | String | Unique identifier for each content unit |
| `Likes` | Integer | Total like count |
| `Comments` | Integer | Total comment count |
| `Shares` | Integer | Total shares / retweets |
| `Saves` | Integer | Total bookmarks / saves |
| `Sentiment` | Float | Aggregated comment sentiment polarity ($-1.0$ to $+1.0$) |
| `Platform` | Categorical | `Instagram` or `Twitter (X)` |
| `Content Type` | Categorical | `Push` (promotional broadcast) vs. `Pull` (value/interactive) |
| `Time Stamp` | DateTime | Time of posting (Morning, Lunch, Afternoon, Evening, Night) |
| `Recall Score` | Float | Measured Brand Recall (1–7 scale) |
| `Purchase Intention` | Float | Measured likelihood of purchase (1–7 scale)[cite: 22, 26, 35] |

---

## 📈 Modeling & Empirical Results

### Statistical & Predictive Pipeline
* **Baseline & Moderated OLS Regression:** Estimates direct and interaction effects ($Y = \beta_0 + \beta_1 E + \beta_2 M + \beta_3(E \times M) + \epsilon$) across engagement, sentiment, and platform moderators[cite: 25].
* **Multilevel Hierarchical Modeling:** Accounts for post-level variance nested within brand-level random effects ($Y_{ij} = \gamma_{00} + \gamma_{10} X_{ij} + u_j X_{ij} + \varepsilon_{ij}$)[cite: 25, 31].
* **Predictive Classification:** Logistic regression predicting high vs. low purchase intention[cite: 25].

### Key Findings
* **Active Signals Dominate:** Comments ($\beta = 0.31$) and Shares ($\beta = 0.34$) demonstrate over $3\times$ the predictive power for behavioral outcomes compared to passive Likes ($\beta = 0.09$)[cite: 25, 28].
* **WES Correlation:** WES achieves a **$0.88$ correlation** with Brand Recall[cite: 23].
* **Model Accuracy:** The context-aware WES/EDH model achieves **78% accuracy** ($0.74$ Precision, $0.76$ Recall, $0.28$ MSE), outperforming the Likes-only baseline (**65% accuracy**, $0.42$ MSE)[cite: 28, 32].
* **Platform & Strategy Dynamics:** Instagram drives higher interaction volume (mean likes: $6,214$; brand recall: $4.91$), whereas Twitter (X) yields higher sharing and purchase intention ($4.06$ vs. $3.72$). **Pull content** delivers a **$2.1\times$ conversion rate advantage** over push content[cite: 23, 29].

---

## 🏗️ System Architecture & Modules

```text
┌───────────────────┐     ┌─────────────────────────┐     ┌────────────────────────┐
│    DATA LAYER     │ ──▶ │    ANALYTICS ENGINE     │ ──▶ │     USER INTERFACE     │
│ • Social API Data │     │ • Normalization & NLP   │     │ • Comparative Dashboard│
│ • Survey Inputs   │     │ • WES & EDI Scoring     │     │ • Post Analyzer        │
│ • Campus Metrics  │     │ • OLS / Logistic Models │     │ • Strategy Recommender │
└───────────────────┘     └─────────────────────────┘     └────────────────────────┘
```

* **Dashboard Module:** Visualizes engagement decay curves (0–24h post-posting), time-of-day peaks, and platform comparisons[cite: 26, 27, 30].
* **Post Analyzer:** Accepts live engagement inputs (`Likes`, `Comments`, `Shares`, `Sentiment`) to simulate predicted Brand Recall and Purchase Intention[cite: 30].
* **Strategy Recommendation Engine:** Maps model predictions and user UX evaluations (Overall UX Score: **4.3/5**) into concrete actions (e.g., shifting messaging tone on negative sentiment or scaling distribution on high WES)[cite: 30, 31, 34].

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/context-aware-behavioral-marketing-analytics.git
cd context-aware-behavioral-marketing-analytics

# 2. Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn streamlit

# 3. Run the analytical pipeline & launch the interactive web portal
python src/feature_engineering.py
streamlit run app/dashboard.py
```

---

## 👥 Authors & Contributions

**Department of Computer Science & Engineering, Indian Institute of Technology Gandhinagar**[cite: 17]

* **Nikhil Kumar Lal** (`22110167`) — Dataset collection & integration, survey design, data preprocessing, feature engineering, and EDA[cite: 17, 34].
* **Yash Patkar** (`22110296`) — Analytical framework design, OLS & multilevel regression modeling, hypothesis testing, and composite metrics (`WES`, `EDI`)[cite: 17, 34].
* **Piyush Vishwakarma** (`22110195`) — Web-based analytics platform architecture, interactive dashboard visualization, and model deployment[cite: 17, 34].
