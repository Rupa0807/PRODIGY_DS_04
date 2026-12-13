# Prodigy InfoTech Task-4

Analyze and visualize sentiment patterns in social media data to understand public opinion and attitudes towards specific topics or brands.
Dataset: `twitter_training.csv` 

## Dataset & Exploratory Data Analysis
* **Shape & Structure:** 74,682 rows and 4 columns (`tweet_id`, `entity`, `sentiment`, `tweet_content`).
* **Data Quality:** 73,996 non-null `tweet_content` entries and 686 missing values (`tweet_id`, `entity`, and `sentiment` have 74,682 non-null entries).
* **Sentiment Distribution:** Four sentiment classes (`Negative`: 22,542 rows / 30.18%, `Positive`: 20,832 rows / 27.89%, `Neutral`: 18,318 rows / 24.53%, and `Irrelevant`: 12,990 rows / 17.39%).
* **Entity Coverage (`entity`):** Examines 32 entities (roughly 2,200–2,400 tweets per entity, with `TomClancysRainbowSix` and `MaddenNFL` at 2,400 tweets each) and compares sentiment proportions across entities.
* **Text & NLP Setup:** Imports `re` and `nltk` (`stopwords`) alongside `pandas`, `numpy`, `matplotlib`, and `seaborn` for text cleaning and visualization.

## Workflow & Visualization
1. **Data Loading & Inspection:** Loaded `twitter_training.csv` with custom column headers (`tweet_id`, `entity`, `sentiment`, `tweet_content`) and inspected dataset shape, data types, and missing values.
2. **Exploratory & Entity Sentiment Analysis:** Analyzed entity frequencies, overall sentiment counts, and row-normalized sentiment percentage distributions across all 32 entities.
3. **Visualization & Next Steps:** Plotted entity and sentiment distributions, and prepared text preprocessing (`re` and `nltk` stopwords) for downstream cleaning and modeling.

KEY INSIGHTS:<p></p>
1. Overall sentiment is led by `Negative` (30.18%) and `Positive` (27.89%), followed by `Neutral` (24.53%) and `Irrelevant` (17.39%), while 686 rows are missing `tweet_content` and require handling before text processing.<br>
2. Entity coverage is balanced across 32 topics/brands (around 2,200–2,400 tweets each), with sentiment proportions varying sharply by entity—such as higher negative shares for `MaddenNFL` (71.33%) and `NBA2K` (67.35%) versus higher positive shares for `AssassinsCreed` (64.61%).<br>
3. Cleaning missing text entries and applying regex and stopword filtering prepares the 74,682-row dataset for cleaner visualizations and sentiment classification.
