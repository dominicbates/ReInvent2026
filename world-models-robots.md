---
layout: page
title: "World models for indoor robots: what breaks and why"
---

## Intro

This was a talk by Andrea Thomas (Diligent Robotics) with AWS collaborators about building a trajectory-conditioned lidar world model for a hospital robot fleet. It covers the project setup, the key modelling decisions (starting with lidar, borrowing DeepMind's Genie recipe and fixing the data pipeline), and why validation loss and rotation were misleading. A summary of the main elements and learnings is presented below.

## Talk Summary

### Context

Diligent Robotics builds Moxi, a mobile manipulation robot that does point-to-point deliveries across hospitals to free up clinicians (nurses walk 4-6 miles a shift and spend ~70% of their time on non-patient care). Behaviours that work in the lab and in simulation break in real hospitals because of unforeseen variation, such as blocked buttons or badge scans instead of button presses. The approach is to learn from fleet data (~100k trajectories a month) by training a world model and deploying it back onto the robots.

### Project setup

AWS offered to train a world model in a 10-week collaboration. The model had 40M parameters and used ~20k H100 hours. A world model is really two models (a tokeniser and a dynamics model), and there is no single evaluation number, so debugging costs GPU hours. The key questions up front were whether the data exists and what the latency budget is. They experimented in the cloud but designed for the edge, since production has to run there. The final model came in well within the latency budget.

### Key modelling decisions

- **Start with one modality (lidar).** They wanted every sensor, but 10 weeks forced them to pick a fight they could win. Camera needs heavy preprocessing, whereas lidar only needs synced frames. Geometry matters most, lidar acts like a simulator (video is a renderer), and it runs at a higher frequency. Language and path planning were left for later.
- **Borrow a recipe rather than invent one.** They used DeepMind's Genie, which fits well because lidar is easy to bring into image shape and the design extends to more modalities. They swapped the video tokeniser for a lidar tokeniser and predicted 16 frames (~4s) at a time, giving the model time to decide its next action. They also made the model much smaller than Genie's 24 layers.
- **Fix the data pipeline.** GPUs sat idle ~91% of the time because the CPU was busy opening and decompressing files, and epochs took 58 minutes. Interleaved instead of random sampling cut this to 7 minutes at ~92% GPU utilisation.
- **Correct for imbalanced motion.** Robots are only moving ~21% of the time, and 61% of the data had little rotation, so the model learned to stay stationary. Resampling to upweight rotations above 90° addressed this.
- **Don't trust validation loss.** Picking checkpoints by validation loss selected a worse model, so they judged models on visualised predictions instead. Splitting by hospital also meant the test set covered unseen sites.
- **Give the model a map.** Turning was the main failure. Adding a static map (the "atlas") stored in memory, where every tile is available to attention, let the model know which part of the map it is looking at.

<figure class="talk-image">
  <img loading="lazy" src="images/world-models-robots/image1.jpg" alt="The team's key learnings from the project">
  <figcaption>The team's key learnings from the project.</figcaption>
</figure>

## Suggested Learnings (Dom)

- **Apply good data science practice consistently.** The talk is a good example of fundamentals that are often skipped (and which I would always advocate for): evaluation designed around real-world use (splitting by hospital rather than randomly, judging models on visualised predictions rather than loss alone), a deliberately simple starting point to build understanding (lidar only), pragmatic debugging, and architecture and training changes driven by analysis of failures. We should follow the same steps in our own projects.
- **Profile before scaling up training.** For large GPU training projects, we should do efficiency checks before committing to a full run (e.g. is the GPU well utilised? Is it waiting on the CPU or data loading? Are there memory read bottlenecks?). Here, GPUs were idle ~91% of the time due to file loading, and fixing sampling cut epochs from 58 to 7 minutes. The [seismic data talk](seismic-data-brazil.md) made a similar point. A standard check procedure in our own projects is probably a good idea.

---

[Back to the homepage](index.md)
