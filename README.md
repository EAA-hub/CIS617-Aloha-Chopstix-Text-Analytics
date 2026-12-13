# Text Analytics for Aloha Chopstix

CIS 617 Text Analytics project by Edmund Aryee (Park University, December 2026)

In this project I analyze Google Maps reviews of Aloha Chopstix, a Chinese restaurant in Kansas City, Kansas. I want to find out what makes customers happy, what makes them leave 1-star reviews, and how the owner can keep track of these issues over time. I worked through a different text analytics method each week (Units 2 to 7). This repository has all of that work in one Colab notebook.

## Business Context

Aloha Chopstix is a family-run Chinese restaurant at 4316 Rainbow Blvd, Kansas City, KS 66103, in the Rosedale area near KU Medical Center. It offers dine-in, carryout and delivery through its own drivers, DoorDash and Uber Eats. The menu includes lunch specials, combos, fried rice, egg rolls, crab rangoon and many chicken dishes.

On Google it has 3.8 stars from 381 reviews. Some customers say they have ordered there for over 20 years, while others say they will never come back. For a small restaurant that depends on repeat and delivery customers, that gap is a real business problem. My project asks three questions:

1. What makes customers happy, and what makes them leave 1-star reviews?
2. Which dishes and services cause the problems?
3. Why did ratings drop, and how can the owner keep track of it?

## Dataset

| Item | Details |
|---|---|
| Source | Google Maps reviews of Aloha Chopstix |
| How I collected it | Apify Google Maps Reviews actor (`compass/google-maps-reviews-scraper`), newest first, English |
| Size | 200 reviews, 120 of them with text (the rest are star ratings only) |
| Time period | August 14, 2020 to October 18, 2026 |
| Main columns | star rating, review date, review text, owner reply, reviewer details |
| Rating summary | mean 4.08 stars, median 5; 18.5% are 1–2 stars, 5% are 3 stars, 76.5% are 4–5 stars |

Two things stood out early. Unhappy customers write more (1-star reviews average 51 words and 5-star reviews average 26). The owner also replied to only 4% of reviews.

Note: the 4.08 average is for my 200-review sample. The 3.8 rating is Google's overall score across all 381 reviews.

## Repository Structure

```
├── README.md
├── CIS617_Aloha_Chopstix_Units_2-7.ipynb   # all six units in one notebook
├── data/
│   ├── reviews.csv               # Unit 2: cleaned reviews from Apify
│   ├── name_entities.csv         # Unit 3: entities found by spaCy
│   ├── reviews_sentiment.csv     # Unit 4: reviews with VADER scores
│   └── summaries.csv             # Unit 6: TextRank and Pegasus summaries
├── figures/                      # charts saved from the notebook
└── presentation/
    └── Aloha_Chopstix_Project_Presentation.pptx
```

## Executive Summary of the Notebook

Each unit builds on the one before it. The table below shows what each step does, what it showed and how the business can use it.

| Unit | Method | What I did | What it showed | How the business can use it |
|---|---|---|---|---|
| 2 | Data collection and descriptive statistics | Downloaded 200 reviews with Apify, cleaned the columns, and looked at the star distribution, review length and reviews over time | Average 4.08 stars, but nearly 1 in 5 reviews is 1–2 stars. The yearly average peaked at 4.59 in 2022, then fell to 3.63 in 2023 and 3.60 in 2026 | Track stars by month so drops are noticed early |
| 3 | Named entity recognition (spaCy `en_core_web_lg`, displaCy) | Found people, places, dates, times, prices and companies, checked them by hand, removed 66 bad entities and added custom menu patterns (207 entities in the end) | Orange, General Tso's and sesame chicken show up in 1-star reviews. Reviews that mention a time average 1.8 stars, and reviews that mention a price average 2.0 | Know which dishes and service moments to fix first |
| 4 | Sentiment analysis (NLTK VADER) | Scored every review, compared the scores with the stars, and joined them with the menu items from Unit 3 | Text and stars agree 73% of the time (Spearman 0.41), but only 48% of 1–2 star reviews scored negative. A 1-star "raw chicken" review scored +0.66 | Read low-star reviews that score positive, since those are hidden complaints |
| 5 | Topic modeling (scikit-learn LDA) | Found 3 themes in all reviews, the 30% most negative and the 30% most positive, using 3 rounds of custom stop words | Customers praise value, speed and friendly staff. They complain about inconsistent food and delivery problems | Protect the strengths while fixing the weak spots |
| 6 | Text summarization (PyTextRank and `google/pegasus-xsum`) | Summarized 20 reviews (10 most negative, 10 most positive) with an extractive and an abstractive method | The negative summaries keep coming back to stale, re-fried, "all breading" chicken. Pegasus was easier to read but sometimes added facts that were not in the review | Brief the kitchen with real customer words, but check AI summaries against the review |
| 7 | Retrieval-augmented generation (all-MiniLM-L6-v2 embeddings and Qwen2.5-3B-Instruct on a T4 GPU) | Built a tool that finds the most relevant reviews and answers questions with review numbers as citations, then checked every citation | The owner can ask things like "what do customers say about the chicken?" and get answers tied to real reviews. It is not good at counting, so counts should come from pandas | Run a weekly check on any dish or service issue |

## Combining Text Analytics with Numerical Data

The most useful results came from combining text methods with numbers that are not text: star ratings, review dates and counts.

| Text method | Numbers it was combined with | What I learned | Why it helps |
|---|---|---|---|
| Review text | Review dates and yearly average stars | The numbers showed ratings dropped after 2022, and the text explained why: customers said the food "is so different" and portions got smaller | Numbers show when, text shows why |
| Named entities | Average stars per entity type and per dish | Orange chicken averages 1.0 stars and lo mein 3.0, while crab rangoon (4.5) and fried rice (4.25) stay strong | Points to specific dishes, not the whole menu |
| VADER sentiment | Star ratings (Spearman correlation, crosstab) | 15 reviews where the text and stars disagree, often polite or sarcastic complaints | The mismatches became a list of hidden complaints |
| LDA topics | Average stars per theme | The three themes average 4.18, 3.70 and 3.72 stars | Shows which themes hurt the rating the most |
| RAG answers | Plain pandas counting | RAG could not count, but counting found price mentioned in 19 of 120 reviews (5 of 29 low-star reviews) | Use AI for meaning and code for counts |

Text alone would have missed the trend over time, and stars alone would not say what went wrong. Used together, they showed that the main problem is consistent chicken quality and order handling, not the whole restaurant.

## Key Findings

1. Ratings fell after 2022. The yearly average went from 4.59 in 2022 to 3.63 in 2023 and 3.60 in 2026, and customers mention recipe changes and smaller portions.
2. Certain chicken dishes cause most of the complaints. "Chicken" appears 27 times in 29 negative reviews.
3. Wait times and prices hurt the rating. Reviews that mention a time average 1.8 stars, and reviews that mention a price average 2.0.
4. Sentiment scores alone miss complaints. About a third of 1–2 star reviews scored positive.
5. The strengths are clear: value, speed, friendly staff, crab rangoon and fried rice.

## Business Recommendations

1. Standardize chicken prep and add opening checks so chicken is fresh and not re-fried (kitchen manager, January 2027).
2. Reply to every 1–2 star review within 48 hours (owner, starting now).
3. Set up a weekly review monitoring pipeline and dashboard (owner and analyst, February 2027).

## Continuous Monitoring Plan

| Step | What happens | Tool and timing |
|---|---|---|
| Collect | Pull new Google, DoorDash and Uber Eats reviews | Scheduled Apify run every Monday |
| Store | Add them to one master table and skip duplicate review IDs | Google Drive or a SQL database |
| Analyze | Score sentiment, tag dishes and themes, update the RAG index | This notebook, weekly |
| Report | Dashboard of stars, % negative, chicken complaints and reply rate | Monthly trend charts |
| Act | Alert on low-star reviews that say raw, sick or health department | Owner replies within 48 hours |

## How to Run the Notebook

1. Open `CIS617_Aloha_Chopstix_Units_2-7.ipynb` in Google Colab.
2. Mount Google Drive when asked. The notebook saves and reads files from `/content/drive/MyDrive/CIS 617/UNIT 2/`. Change the `path` variable if your folder is different.
3. Unit 2 asks for an Apify API token in a hidden prompt (`getpass`). The token is never saved in the notebook. You can skip this step and use `data/reviews.csv` instead.
4. Run the units in order, because each unit uses the CSV saved by the one before it.
5. For Unit 7, switch the runtime to a T4 GPU (Runtime > Change runtime type). Building the RAG tool takes about 3 to 5 minutes.

Main libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `apify-client`, `spacy` (`en_core_web_lg`), `nltk` (VADER), `scikit-learn`, `pytextrank`, `transformers`, `torch` and `sentence-transformers`.

## Limitations

- The sample is small (120 reviews with text), so some dishes appear in only 2 or 3 reviews.
- VADER misreads sarcasm and polite complaints.
- Pegasus sometimes made up details (for example, places like Hong Kong and Vancouver that were not in the reviews).
- The RAG model sometimes claimed things that were not in the cited reviews, so every citation has to be checked.

## Conclusion

Every method pointed to the same fix: consistent chicken and better order handling. Aloha Chopstix still has loyal customers who love its value, speed and staff. If the owner fixes the chicken first and keeps tracking the reviews every week, the data can show whether the turnaround is working.

## References

Bird, S., Klein, E., & Loper, E. (2009). Natural language processing with Python. O'Reilly Media. https://www.nltk.org/book/

Blei, D. M., Ng, A. Y., & Jordan, M. I. (2003). Latent Dirichlet allocation. Journal of Machine Learning Research, 3, 993–1022. https://www.jmlr.org/papers/v3/blei03a.html

Honnibal, M., Montani, I., Van Landeghem, S., & Boyd, A. (2020). spaCy: Industrial-strength natural language processing in Python. https://doi.org/10.5281/zenodo.1212303

Hutto, C. J., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for sentiment analysis of social media text. Proceedings of the International AAAI Conference on Web and Social Media, 8(1), 216–225. https://doi.org/10.1609/icwsm.v8i1.14550

Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. Advances in Neural Information Processing Systems, 33, 9459–9474. https://doi.org/10.48550/arXiv.2005.11401

Mihalcea, R., & Tarau, P. (2004). TextRank: Bringing order into texts. Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing, 404–411. https://aclanthology.org/W04-3252/

Qwen Team. (2024). Qwen2.5 technical report. arXiv. https://doi.org/10.48550/arXiv.2412.15115

Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using Siamese BERT-networks. Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing, 3982–3992. https://doi.org/10.48550/arXiv.1908.10084

Zhang, J., Zhao, Y., Saleh, M., & Liu, P. J. (2020). PEGASUS: Pre-training with extracted gap-sentences for abstractive summarization. Proceedings of the 37th International Conference on Machine Learning, 11328–11339. https://doi.org/10.48550/arXiv.1912.08777
