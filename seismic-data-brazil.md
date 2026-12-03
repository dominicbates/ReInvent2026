---
layout: page
title: "In-Country HPC: How TGS processes seismic data on AWS Brazil"
---

## Intro

This was a talk from TGS about processing large seismic datasets on AWS in Brazil. It explains the scale of seismic imaging, why TGS migrated its GPU-heavy workflow to the cloud, how it handled petabyte-scale data movement and erratic capacity needs, and the performance lessons from moving to newer GPUs. A summary of the main elements and learnings is presented below.

## Talk Summary

### Use case and migration

TGS processes seismic data, which works like an ultrasound for the earth: sound waves from survey ships reflect back from up to ~20km below the ocean floor and become 3D images that interpreters use to decide where to drill. A single survey generates 100TB to 1PB of raw data, and TGS holds ~8PB from Brazil alone, so processing needs huge GPU and CPU capacity. Building on-prem would have taken ~20 months to first image versus days on AWS. Because moving petabytes is the main bottleneck, TGS migrated the later pipeline stages (the "tail") first and kept dependent steps in the same region to avoid constantly shipping data across regions. A 100Gbps link connects Houston to AWS, and cross-region transfer charges were a painful lesson. Moving from Lustre to S3 also meant rethinking workflows, since S3 objects can't be edited in place.

<figure class="talk-image">
  <img loading="lazy" src="images/seismic-data-brazil/image1.jpg" alt="Example of raw and processed seismic data">
  <figcaption>Example of what raw and processed seismic data looks like.</figcaption>
</figure>

### Capacity and cost

The workload is highly erratic: geophysicists test on small samples, optimise, then launch full jobs, so demand swings from zero to hundreds of GPUs ("more mountain than river"). On-demand is too expensive, long-term reservations are hard to justify, and spot alone isn't reliable. TGS forecasts a few months ahead and buys EC2 Capacity Blocks per project, avoiding multi-year commitments. They also jumped straight from on-prem V100s to H200 (P5e) instead of stepping through A100s, since algorithms don't upgrade easily across chip generations.

### Key insights

Newer GPUs shift bottlenecks: on H200s the GPU finished instantly and sat idle waiting for CPU-side data preparation. The fix was decoupling CPU and GPU work, running CPU instances (on spot), GPU instances and S3 in parallel, and releasing GPUs when idle so they can be shared across jobs, improving GPU efficiency by at least 10%. The main takeaway: you can't simply lift and shift to the cloud without costs ballooning. Per the abstract, running in Brazil also gives TGS tax benefits under the ReData regime and a reusable in-country architecture for data residency needs.

## Suggested Learnings (Dom)

- **Optimise before lift-and-shift.** Moving to the cloud without re-architecting can work, but the cost balloons. Data locality, cross-region transfer charges and instance choice all need deliberate design.
- **Profile the CPU/GPU balance as hardware changes.** On H200s the GPU idled waiting for CPU-side data preparation. Decoupling CPU and GPU work raised GPU efficiency by at least 10%.
- **Plan capacity around erratic demand.** Forecast a few months ahead and buy EC2 Capacity Blocks per project instead of relying on expensive on-demand, long-term reservations or spot alone.

---

[Back to the homepage](index.md)
