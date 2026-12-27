<img src=".github/cover.svg" alt="Finding topics in 500 news stories, 100 from each of five Dhaka Tribune sections" width="100%">

# Finding topics in 500 news stories

An R project that collects articles from the Dhaka Tribune, cleans the text and uses latent Dirichlet allocation (LDA) to find the themes running through them.

**[Read the report](Data-Science%20Course%20Project/ids_final_project_group_03.pdf)**

## The pipeline

```mermaid
flowchart LR
    A[Scrape<br>RSelenium and rvest] --> B[Clean<br>textclean and textstem]
    B --> C[Count words<br>tm]
    C --> D[Model 10 topics<br>topicmodels]
```

1. **Scrape.** 100 articles from each of five sections: sports, politics, entertainment, foreign affairs and elections.
2. **Clean.** Expand contractions, strip punctuation, drop stop words and numbers, and reduce words to their base form.
3. **Model.** Fit LDA with ten topics and read off the most likely words in each.

## Some of the topics it found

| Topic | Leading words | Our reading |
| --- | --- | --- |
| 2 | film, director, story | Entertainment |
| 3 | league, champion, season | Sport |
| 4 | election, commission, reform | Elections |
| 7 | india, pakistan, cricket | International cricket |

Topic 4 is the most focused. Topics 1 and 10 mix several themes.

## Files

Everything is in [`Data-Science Course Project`](Data-Science%20Course%20Project).

| File | What it is |
| --- | --- |
| `ids_final_text_processing_project_group_03.R` | Scraping and cleaning |
| `ids_final_topic_modeling_project_group_03.R` | Topic model |
| `ids_final_project_group_03_news_raw 2.csv` | 500 articles as collected |
| `ids_final_project_group_03_news_clean 2.csv` | The same articles after cleaning |

## Run it

The cleaned data is included, so you can go straight to the model.

```r
install.packages(c("dplyr", "tm", "topicmodels", "tidytext", "ggplot2", "reshape2", "knitr", "tidyr"))
```

Change the path in `read.csv()` to your copy of the cleaned file, then run the topic modeling script.

## Team

Md. Ashfaq Bin Hoque, Md. Deniad Alam, Maruf Billah Siddiki and Al Fahim. Made for Introduction to Data Science at AIUB, spring 2024-25, taught by Dr. Abdus Salam.

The articles belong to the Dhaka Tribune and are here for coursework only.
