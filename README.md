# The Mood of Social Media: Sentiment Analysis in Excel

An analysis of 732 social media posts from Instagram, Twitter and Facebook: who is posting, where, when and how they feel.

![Dashboard](dashboard.png)

## Questions answered

- How are posts split between Positive, Neutral and Negative?
- Which countries post the most, and how do they feel?
- Which platform is used the most?
- At what hour is activity highest?

## Key findings

- **48%** of posts are positive, 30% neutral and 22% negative.
- The **USA** has the most posts.
- **Instagram** leads (258 posts), followed by Twitter (243) and Facebook (231).
- Activity peaks at **14:00**.

## What was done

- Cleaned extra spaces and characters with `TRIM` and `CLEAN`.
- Grouped emotion labels into three categories with `INDEX` and `MATCH`. Labels not in the mapping count as Neutral.
- Summarised the data with `COUNTIF` and `COUNTIFS`.
- Built charts and a one-page dashboard.

## Files

| File | Description |
|---|---|
| `Vaibhavi_Sentiment_Creative.xlsx` | Data, formulas, charts and dashboard |
| `Vaibhavi_Dashboard.pdf` | One-page dashboard |
| `Vaibhavi_Sentiment_Dataset.csv` | Cleaned dataset (732 rows, 11 columns) |

## Tools

Microsoft Excel

## Author

**Vaibhavi Thakur**, BBA (Business Analytics), ITM Skills University
