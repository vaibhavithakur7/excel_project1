# The Mood of Social Media: Sentiment Analysis in Excel

## Overview

This project analyses 732 social media posts from Instagram, Twitter and Facebook across 33 countries, dated May 2010 to October 2023. It looks at who is posting, where, when and how they feel.

**[View the dashboard (PDF)](sentiment%20analysis%20dashboard.pdf)**

## Objectives

1. Measure the split between Positive, Neutral and Negative posts.
2. Compare sentiment across countries.
3. Find the most used platform.
4. Find the busiest hour of the day.

## Dataset

| Column | Description |
|---|---|
| ID | Post identifier |
| Text | Content of the post |
| Sentiment | Original emotion label |
| Category | Positive, Neutral or Negative |
| Timestamp | Date and time of the post |
| User | Account name |
| Platform | Instagram, Twitter or Facebook |
| Hashtags | Hashtags used |
| Retweets | Number of retweets |
| Likes | Number of likes |
| Country | Country of the post |

## Process

1. **Cleaning:** removed extra spaces and non-printing characters using `TRIM` and `CLEAN`.
2. **Categorisation:** mapped emotion labels to categories with `INDEX` and `MATCH`. Labels not in the mapping count as Neutral.
3. **Summaries:** counted posts by country, platform and hour using `COUNTIF` and `COUNTIFS`.
4. **Visualisation:** built charts and a one-page dashboard.

## Key findings

### Overall sentiment

| Category | Posts | Share |
|---|---|---|
| Positive | 352 | 48% |
| Neutral | 216 | 30% |
| Negative | 164 | 22% |

### Top 5 countries

| Country | Positive | Neutral | Negative |
|---|---|---|---|
| USA | 105 | 45 | 38 |
| UK | 70 | 41 | 32 |
| Canada | 67 | 36 | 32 |
| Australia | 23 | 36 | 16 |
| India | 29 | 19 | 22 |

Australia is the only one of these five where Neutral posts outnumber Positive ones.

### Platforms

Instagram has the most posts (258), followed by Twitter (243) and Facebook (231). The gap between them is small.

### Timing

The busiest hour is 14:00 (94 posts), followed by 19:00 (75) and 16:00 (69).

## Suggestions

- Test brand posts around 14:00 and in the evening, then compare engagement.
- Keep a presence on all three platforms, since post volumes are similar.
- Review Negative posts by country to understand recurring complaints or concerns.

## Limitations

- Post volume shows when and where people post, not how well a post will perform.
- Several countries have very few posts, so their results are not reliable.
- Unmapped emotion labels are treated as Neutral, which may affect the Neutral share.

## Files

| File | Description |
|---|---|
| `Vaibhavi_Sentiment_Creative.xlsx` | Data, formulas, charts and dashboard |
| `sentiment analysis dashboard.pdf` | One-page dashboard |
| `Vaibhavi_Sentiment_Dataset.csv` | Cleaned dataset |

## How to use

Download the Excel file and open it in Microsoft Excel. The dashboard is the first tab. The CSV can be viewed directly on GitHub.

## Tools

Microsoft Excel

## Author

**Vaibhavi Thakur**
