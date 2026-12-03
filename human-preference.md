---
layout: page
title: "Modeling Human Preference: Pairwise Battles to Agentic Systems"
---

## Intro

This was a talk given by AWS researchers about how we can model human preference in LLMs. It examines why preference is about more than factual correctness, how traits can be learned from hundreds of thousands of pairwise comparisons, and how those traits can be reused for evaluation, rewards and leaderboards. A summary of the main elements and learnings is presented below.

## Talk Summary

### Why preference modelling

Preference over LLM output isn't about factual correctness; it's about what humans actually prefer, which varies with expertise, culture and expectations. Conventional preference learning models the probability a user prefers response A over B, and is used in post-training, model evaluation and leaderboards. The limitation is that it tells you what is preferred but not why. As frontier models improve, the differences between responses become more subtle, so telling them apart gets harder. Criteria-based scoring (rather than binary) is one option, but criteria are usually extracted by a judge, so it's unclear which ones matter most, and they don't generalise well across tasks. "Be helpful" is too generic to be useful, so the goal is policy-level rubrics (traits) that are specific enough to be meaningful across tasks.

<figure class="talk-image">
  <img loading="lazy" src="images/human-preference/image1.jpg" alt="Example of multiple correct responses">
  <figcaption>Example of multiple “correct” responses.</figcaption>
</figure>

### Learning traits

Given hundreds of thousands of preferences, an LLM is used to generate criteria explaining why one response was chosen over another. These are embedded and clustered, and each cluster is rewritten as a merged criterion, repeating hierarchically until nothing more can be merged. The top k traits are then selected by maximising expected information gain, so 100k preferences are distilled into a small set of traits that explain them. This yields a preference vector showing which traits a model is optimising for. The traits can also be used as rewards or judges in RL, for evaluations, or as dimensions on a leaderboard. Traits aren't a one-time exercise but a measurement instrument, so they need auditing (e.g. checks for inconsistency).

<figure class="talk-image">
  <img loading="lazy" src="images/human-preference/image2.jpg" alt="Trait extraction pipeline">
  <figcaption>Trait extraction pipeline.</figcaption>
</figure>

### My take

As I understand it, the method has LLMs pull out low-level trait ideas from example preferences, then merges them hierarchically using embeddings and further LLM passes, filtering out duplicates and anything that isn't a genuine trait. The resulting traits are then treated as objective explanations for why people prefer one response over another. I have a few reservations. First, the whole pipeline rests on an LLM's judgement about which traits exist. Second, it assumes traits mean the same thing to everyone, when "well structured" to one person could easily be "poorly structured" to another. Third, it effectively optimises for the average person. I'd argue the better approach is to model people and traits jointly, since individuals weight different aspects differently, and a single model could capture both at once.

## Suggested Learnings (Dom)

- **Model users and traits jointly.** The trait extraction pipeline is a useful way to turn pairwise preference data into interpretable dimensions, but it models preference at the population level. An interesting avenue would be modelling users and traits jointly (perhaps in a shared latent space), to better reflect real usage, capture different kinds of people's preferences, and give a more actionable output for analysis and optimisation.
- **Add Bayesian uncertainty handling.** Bayesian methods could add value when the number of ratings or scores is very low, or when comparing different versions or kinds of models, by factoring in uncertainty properly.

---

[Back to the homepage](index.md)
