---
title: "Language in crime reporting"
slug: language-in-crime-reporting
subtitle: "An exploratory text analysis of Times of India crime reports from Uttar Pradesh in 2019."
category: research
meta: "Digital humanities | Leiden University | 2023"
caption: "Digital humanities | 2023"
summary: "For a research report in a Digital Humanities course at Leiden University, I investigated the language used by Times of India news reporting on crime in Uttar Pradesh in 2019, using a keyword search, sentiment analysis and emotion recognition."
role: "I wrote this course report and carried out its text analysis."
collaborators: []
tools: "Word-frequency analysis, keyword search, pre-trained sentiment and emotion models"
images:
  - /images/language-in-crime-reporting/language-in-crime-reporting-top-terms-1200.webp
  - /images/language-in-crime-reporting/language-in-crime-reporting-keyword-search-1200.webp
  - /images/language-in-crime-reporting/language-in-crime-reporting-sentiment-1200.webp
  - /images/language-in-crime-reporting/language-in-crime-reporting-emotion-1200.webp
image_alt:
  - "Bar chart showing the frequency of the most common words in the text, with police and said as the two highest terms."
  - "Bar chart showing keyword counts for shame, defiance, honour, allege, alleged, claim, confess and complained."
  - "Pie chart showing about three quarters negative sentiment, about a quarter neutral sentiment and no positive sentiment."
  - "Pie chart showing fear as the largest emotion, followed by sadness, disgust, anger, anticipation and negligible joy."
links: []
publish: true
---

## Background and question

News reports help people understand events, and their language can also shape how victims, perpetrators and incidents are understood. Existing research on Indian media has focused on how specific crimes against women were reported, such as the 2012 Delhi gang rape case (Kaur, 2013; Nagar, 2016; Bhandari, 2021), and this study instead looked at a year of crime reporting from one state, asking which words, sentiment and emotions are used in it.

## The process

### Preparing the text

The articles came from an existing public dataset of Times of India crime news from Uttar Pradesh in 2019, created for a project at IIT Kanpur, which organised the articles under search words such as "Murder", "Kidnapping" and "Crime against women" and annotated them manually with the reasons for the crimes. I cleaned the data by removing stop words and converting the text to lowercase to keep it consistent for the analysis.

To visualise the most prevalent words in the text, I generated a word cloud along with a plot of the words and their frequency counts.

<figure class="inline-figure is-wide">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-top-terms-1200.webp" alt="Bar chart showing the frequency of the most common words in the text, with police and said as the two highest terms." width="1200" height="518" loading="lazy" />
  <figcaption>Frequency of the most common terms in the text</figcaption>
</figure>

### Searching for language patterns

A keyword search then showed the frequency of terms identified in the literature review, and the text was run through pre-trained models for sentiment analysis, which categorises it as negative, neutral or positive, and for emotion recognition, which identifies the most prevalent emotions in the language.

## Findings

The text contained 75,828 words, with police appearing 1,617 times, said 1,574, accused 550, year 487 and girl 470. The keyword search counted alleged 131 times, shame 54, complained 14, honour 11, claim 8, confess 1, and defiance and allege not at all.

<figure class="inline-figure is-wide">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-keyword-search-1200.webp" alt="Bar chart showing keyword counts for shame, defiance, honour, allege, alleged, claim, confess and complained." width="1200" height="945" loading="lazy" />
  <figcaption>Counts for terms drawn from the literature</figcaption>
</figure>

Sentiment analysis indicated a majority of negative sentiment and a small proportion of neutral language, with no instance of positive sentiment, and emotion recognition showed fear, sadness and disgust as the most frequent emotions in the news articles.

<figure class="inline-figure is-small">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-sentiment-1200.webp" alt="Pie chart showing about three quarters negative sentiment, about a quarter neutral sentiment and no positive sentiment." width="1119" height="1200" loading="lazy" />
  <figcaption>Sentiment categories assigned to the text</figcaption>
</figure>

<figure class="inline-figure is-small">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-emotion-1200.webp" alt="Pie chart showing fear as the largest emotion, followed by sadness, disgust, anger, anticipation and negligible joy." width="1200" height="675" loading="lazy" />
  <figcaption>Emotion categories assigned to the text</figcaption>
</figure>

## Limitations and next steps

A limitation of this study was the reliance on an English language news source, as well as the focus on only one newspaper for one year and one state. Further investigation of the dataset can help analyse the context of terms such as "alleged" and "accused", as well as the representation of fear, and comparing local Indian newspapers from different regions can help identify the link between crime statistics and the language used in news reports.
