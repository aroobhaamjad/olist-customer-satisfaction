# What Drives Customer Satisfaction in Online Shopping?

An analysis of **96,470 delivered orders** from Olist, a Brazilian online marketplace (2016–2018), looking at what makes customers leave good or bad reviews. The project combines exploratory analysis, interactive maps, hypothesis tests, a logistic regression and text analysis of Portuguese review comments.

## Questions

1. Do late deliveries significantly lower review scores?
2. Which states have the longest delivery times and highest freight costs, and does that affect satisfaction?
3. Which product categories have the most dissatisfied customers, and what do their review comments complain about?
4. Does the sentiment of the review text agree with the star rating?

## Key findings

| Finding | Result |
|---|---|
| **Lateness is the biggest driver of bad reviews** | Late orders average **2.27 stars vs 4.29** for on-time orders; **62% vs 9%** get 1–2 stars |
| **It's a cliff, not a slope** | Scores stay at 4.1–4.3 for any early delivery, then drop to 2.99 (0–5 days late) and about 1.7 (5+ days late) |
| **The broken promise matters more than the wait** | Logistic regression: being late gives **8.3× the odds** of a 1–2 star review (95% CI 7.7–8.9); each extra day of delivery adds only 4% |
| **Geography: customers judge delivery against the estimate** | Amazonas and Amapá wait 26–27 days but only 3% of orders are late, and they score 4.24, the same as São Paulo (8.3 days). The lowest-scoring states (Alagoas, Maranhão, Sergipe) have the highest late rates (15–21%) |
| **Two kinds of complaint** | The top phrase in bad reviews is *"não recebi"* ("I didn't receive"), used 1,432 times. Late orders → "not received" (54%); on-time orders → "wrong or missing item" (21%) |
| **Product category matters only a little** | Significant but weak (Cramér's V = 0.07); office furniture and audio are worst (~21% low reviews vs 12.8% overall) |
| **Text agrees with stars** | A pretrained multilingual sentiment model, reading only the text, correlates with the stars at Spearman ρ = 0.66 |

## Data

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

Nine related tables linked by order, customer, product and seller IDs:

| Table | Rows |
|---|---|
| orders | 99,441 |
| order_items | 112,650 |
| order_reviews | 99,224 |
| customers | 99,441 |
| sellers | 3,095 |
| products | 32,951 |
| order_payments | 103,886 |
| geolocation | 1,000,163 |
| product_category_name_translation | 71 |

The raw data is **not included** in this repository. It is downloaded automatically with `kagglehub` when you run the first notebook.

## Repository structure

```
├── Load_and_Preprocess_Dataset.ipynb   # 1. Download, clean and merge the tables
├── Exploratory_Data_Analysis.ipynb     # 2. Summary statistics, plots, interactive map
├── Hypothesis_Testing.ipynb            # 3. Statistical tests and logistic regression
├── Text_Analysis.ipynb                 # 4. Review-text keywords, themes and sentiment
├── figures/                            # Saved interactive charts (HTML)
├── data/processed/                     # Cleaned data (created by notebook 1, not committed)
├── requirements.txt
└── README.md
```

## How to run

1. **Install the dependencies** (Python 3.10+):
   ```bash
   pip install -r requirements.txt
   ```
   `requirements.txt` contains:
   ```
   pandas
   numpy
   pyarrow
   matplotlib
   seaborn
   plotly
   nbformat
   ipywidgets
   scipy
   statsmodels
   scikit-learn
   nltk
   transformers
   torch
   sentencepiece
   protobuf
   kagglehub
   ```

2. **Run the notebooks in order.** Notebook 1 creates `data/processed/orders_clean.parquet`, which the others read:
   1. `Load_and_Preprocess_Dataset.ipynb`
   2. `Exploratory_Data_Analysis.ipynb`
   3. `Hypothesis_Testing.ipynb`
   4. `Text_Analysis.ipynb`

   Notebooks 2–4 can run in any order once notebook 1 has run.

**Notes**
- The first run of `Text_Analysis.ipynb` downloads a ~1 GB sentiment model from Hugging Face and takes several minutes on a laptop CPU. Its results are saved to `data/processed/review_sentiment_sample.parquet`.
- Plotly charts don't render on GitHub. Open the HTML files in `figures/` in a browser to use the interactive versions.

## Methods

- **Cleaning:** tables joined to one row per order. Items were aggregated per order (count, total price, total freight). For the 547 orders (0.55%) with more than one review, the most recent was kept; using the average score instead gave identical results. Only delivered orders with a delivery date were kept.
- **Derived variables:** `delivery_days`, `days_late` (actual minus estimated delivery date) and `is_late`.
- **Hypothesis tests:** Mann-Whitney U (late vs on time), Kruskal-Wallis (delivery time across states) and chi-square tests (share of low reviews). Review scores are ordinal and skewed, so non-parametric tests were used, with effect sizes reported alongside p-values.
- **Model:** logistic regression of a 1–2 star review on lateness, delivery days, log price, freight and number of items (`statsmodels`).
- **Text analysis:** Portuguese comments were normalized (lowercase, accents and punctuation removed, stopwords removed while keeping negations like *não*). Distinctive terms were found with a smoothed log-ratio of word frequencies, complaints grouped into six keyword themes, and sentiment scored with [`cardiffnlp/twitter-xlm-roberta-base-sentiment`](https://huggingface.co/cardiffnlp/twitter-xlm-roberta-base-sentiment) on a balanced sample of 3,000 comments (600 per star level).

## Limitations

- The data is observational: results show associations, not proof of cause.
- Only 40% of orders have a written comment, and unhappy customers comment far more often, so the text over-represents complaints.
- Keyword themes are approximate (e.g. *prazo*, "deadline", also appears in "no prazo", "on time").
- The sentiment model was trained on tweets, not product reviews.
- Each order is assigned the product category of its first item.

## Use of AI tools

This project was built with an AI coding assistant (Claude). It helped plan the analysis, write pandas, SciPy, statsmodels and NLP code, explain statistical methods and debug environment problems. All AI-generated code and results were reviewed and checked, for example by verifying the review deduplication, tracing a bug caused by an overwritten variable, reading sample comments to validate the complaint themes, and correcting an AI-written figure against the computed value.

## Fun fact

The store names that appear in review comments, such as "lannister" and "baratheon", are Game of Thrones houses: Olist replaced real company names with them to anonymize the data.
