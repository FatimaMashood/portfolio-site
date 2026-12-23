---
title: "Language in crime reporting"
slug: language-in-crime-reporting
subtitle: "An exploratory text analysis of Times of India crime reports from Uttar Pradesh in 2019."
category: research
meta: "Digital humanities | Leiden University | 2023"
caption: "Digital humanities | 2023"
summary: "For my research report in a Digital Humanities course at Leiden University, I explored how the Times of India reported crime in Uttar Pradesh in 2019 by analysing the words, sentiment and emotions in its articles."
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

News reports help people understand events, while their language can also shape how victims, perpetrators and incidents are understood. Cultivation theory, which proposes that repeated media portrayals can influence beliefs about the world, frames the question of how crime is reported (Gerbner, 2017), and earlier studies have examined how crime reporting assigns sympathy, responsibility and doubt (Taylor, 2009).

Uttar Pradesh was the state covered by the available 2019 dataset, so this exploratory course study asked which words, sentiment and emotions characterise the crime reporting there.

## The process

### Preparing the text

Using a public Kaggle dataset containing Times of India crime news from Uttar Pradesh in 2019, the analysis began by converting the text to lowercase and removing stop words, meaning common words excluded from frequency analysis, before counting terms and preparing visual summaries. The articles had been collected under search words such as Murder, Kidnapping and Crime against women and manually annotated with reasons for the crimes, so the dataset covers crime news in general.

The frequency analysis produced a word cloud, a visual in which more frequent words appear larger, and a bar plot of the most frequent terms.

<figure class="inline-figure is-wide">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-top-terms-1200.webp" alt="Bar chart showing the frequency of the most common words in the text, with police and said as the two highest terms." width="1200" height="518" loading="lazy" />
  <figcaption>Frequency of the most common terms in the text</figcaption>
</figure>

### Searching for language patterns

Terms drawn from the literature, including shame, defiance, honour, allege and alleged, claim, confess and complained, were searched for in the text, and pre-trained models were then applied for sentiment analysis, a method for classifying language as negative, neutral or positive, and for emotion recognition, which identifies emotions represented in the text.

## Findings

The text contained 75,828 words, with police appearing 1,617 times, said 1,574, accused 550, year 487 and girl 470. The keyword search counted alleged 131 times, shame 54, complained 14, honour 11, claim 8, confess 1, and defiance and allege not at all.

<figure class="inline-figure is-wide">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-keyword-search-1200.webp" alt="Bar chart showing keyword counts for shame, defiance, honour, allege, alleged, claim, confess and complained." width="1200" height="945" loading="lazy" />
  <figcaption>Counts for terms drawn from the literature</figcaption>
</figure>

The sentiment pie chart shows about three quarters negative sentiment, about a quarter neutral sentiment and no positive category, while the emotion pie chart ranks fear first, followed by sadness, disgust and anger, with anticipation small and joy negligible. Since the models classify the language as a whole, it remains open whom or what the negative language is directed at.

<figure class="inline-figure is-small">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-sentiment-1200.webp" alt="Pie chart showing about three quarters negative sentiment, about a quarter neutral sentiment and no positive sentiment." width="1119" height="1200" loading="lazy" />
  <figcaption>Sentiment categories assigned to the text</figcaption>
</figure>

<figure class="inline-figure is-small">
  <img src="/images/language-in-crime-reporting/language-in-crime-reporting-emotion-1200.webp" alt="Pie chart showing fear as the largest emotion, followed by sadness, disgust, anger, anticipation and negligible joy." width="1200" height="675" loading="lazy" />
  <figcaption>Emotion categories assigned to the text</figcaption>
</figure>

## Limitations and next steps

The study was limited to one English-language newspaper, one year and one state, and looking at the context in which the keywords and emotions appeared was outside its scope, which matters since terms such as accused and alleged are routine in legal reporting about suspects.

Further research could then analyse the contexts in which these words appear, compare regional newspapers and connect language patterns with crime statistics.
