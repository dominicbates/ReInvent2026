---
layout: page
title: "Mastercard: Training a large transaction model on billions of transactions"
---

## Intro

This was a talk from Mastercard about its Large Transaction Model (LTM) programme. It explains why Mastercard moved from thousands of bespoke models to a family of transformer-based foundation models trained on billions of transactions, and covers the sequential and real-time architectures, the results, and the infrastructure needed to run them on AWS. A summary of the main elements and learnings is presented below.

## Talk Summary

### Motivation and architecture

Mastercard processes ~175B transactions a year across 210+ countries, and its data science success had created a scaling problem: thousands of bespoke models (fraud, authorisation, reconciliation, customer behaviour), each with its own feature engineering, retraining burden and governance overhead, often solving near-identical problems.

The answer is "build once, apply broadly": a family of Large Transaction Models (LTMs), transformer-based foundation models pre-trained with self-supervised learning (so no labels needed) on billions of transactions, with downstream pipelines built on top via APIs or embeddings.

Standard LLM methods don't transfer directly, since fields like merchant have hundreds of millions of values and a unique token per merchant would blow up the embedding size. Instead they use a hierarchical tokeniser that turns each transaction's fields into a locally unique token stream, and better tokenisation means a smaller model can train on more data and perform better.

<figure class="talk-image">
  <img loading="lazy" src="images/large-transaction-model/image1.jpg" alt="A card's transactions tell a story">
  <figcaption>A card's transactions tell a story.</figcaption>
</figure>

### Two model types

The sequential LTM is an encoder trained on a card's whole transaction history, so attention can link events like a January flight, a July coffee and a resort fee into a long-term behavioural picture.

Tokens form a 2D grid (n_fields × n_transactions), with masked-field modelling applied randomly across all fields (no field weighting), so it learns the semantics of transactions (e.g. "dining" or "weekday vs weekend") and produces embeddings at card, merchant and category level that can be clustered or fed downstream.

<figure class="talk-image">
  <img loading="lazy" src="images/large-transaction-model/image2.jpg" alt="The masking process for training the model">
  <figcaption>The masking process for training the model.</figcaption>
</figure>

<figure class="talk-image">
  <img loading="lazy" src="images/large-transaction-model/image3.jpg" alt="Embeddings improve through training and similar merchants cluster together">
  <figcaption>Embeddings improve through training, and similar merchants cluster together.</figcaption>
</figure>

The real-time LTM is a separate model built for tens-of-milliseconds latency and very high throughput: it tokenises 53 fields, applies attention across fields with a CLS token to produce a 128-dimensional output, and after pre-training drops the masking heads and keeps just the encoder.

Since replaying full history isn't feasible in real time, it takes the current transaction plus a compact "momentum"-style state with exponential decay (my understanding: a decayed latent or velocity-style summary of recent activity, not the raw history).

### Results, infrastructure and takeaways

Against XGBoost baselines (still to be proven in market), the sequential model found ~30% more hidden SMEs on consumer cards, improved merchant churn prediction by 7pp and spend forecasting by 16pp. The real-time model improved fraud detection, catching more high-value fraud, with the strongest gains on US corporate cards.

On AWS, three compute patterns demand elastic capacity: bursty large-batch pre-training, spiky experimentation and evaluation, and steadier inference.

<figure class="talk-image">
  <img loading="lazy" src="images/large-transaction-model/image4.jpg" alt="Demand is very unpredictable for training large models">
  <figcaption>Demand is very unpredictable for training large models.</figcaption>
</figure>

<figure class="talk-image">
  <img loading="lazy" src="images/large-transaction-model/image5.jpg" alt="AWS architecture">
  <figcaption>AWS architecture.</figcaption>
</figure>

Key learnings were that learned embeddings beat hand-built features, that decoder models predicting individual transactions are harder and need different approaches from the sequential ones, and that the benefits are faster time to market, less duplicated effort, easier governance and better performance.

For other tabular problems, the transferable ideas are field-level tokenisation with hierarchical handling of high-cardinality fields, field-level masked pre-training, and a decayed state for real-time use.

## Suggested Learnings (Dom)

- **Foundation models for specialised data.** Are there applications for this kind of foundational model on our own specific or niche data, such as audio, images, networking or AI detection? There may be opportunities here.
- **Learn from productionised MLOps.** Mastercard's highly productionised pipeline for ingesting new models, fine-tuning, feature stores and data preprocessing is a useful reference, and could benefit us or our customers.

---

[Back to the homepage](index.md)
