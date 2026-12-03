---
layout: page
title: "Quantum Error Correction - Progress, Hardware, and What's Next"
---

## Intro

This was a talk by applied scientists at AWS on the state of quantum error correction. It revisits classical error correction before explaining bit-flip and phase-flip errors, CSS codes and the Steane code, then compares hardware requirements with industry roadmaps and milestones. A summary of the main elements and learnings is presented below.

## Talk Summary

### Classical error correction

Early computers like ENIAC and the Bell Model V were error-prone (ENIAC's vacuum tubes failed daily) and needed manual intervention to fix mistakes. Richard Hamming, frustrated at losing weekend runs to faults when no operators were around, asked why a machine that can detect errors can't also correct them. The answer is parity checks using mod-2 arithmetic (1+1=0). A syndrome measurement runs these checks, and a non-zero syndrome signals an error and, via a lookup table, points to where it is. The Hamming code is the natural next step, using more elaborate parity checks to locate and fix a single flipped bit. Reliable error correction is what eventually enabled large-scale simulation and AI on classical machines.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-error-correction/image1.jpg" alt="Progress of error correction, classical in blue and quantum top right">
  <figcaption>Progress of error correction: classical (blue) vs quantum (top right).</figcaption>
</figure>

### Quantum error correction

Quantum adds a complication: there are two error types, bit flips and phase flips, so two sets of parity checks are needed. Hz catches bit flips and Hx catches phase flips. Codes built this way are called CSS codes, a family that includes surface codes and colour codes. The Steane code (the [[7,1]] code) is the canonical example: it reuses the classical Hamming matrix for both Hx and Hz, and decodes both syndromes with the same Hamming lookup table. Its limitation is that it can only correct a single error. More redundancy helps, but is costly: reaching a 10⁻³ physical qubit error rate requires on the order of 100 physical qubits per logical qubit.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-error-correction/image2.jpg" alt="Classical versus quantum error correction approach">
  <figcaption>Classical vs quantum error correction approach.</figcaption>
</figure>

### Outlook

Quantum hardware today sits at the high-error end of the curve, and the hope is that error rates fall as QEC matures, with two milestones marking progress: the MegaQuop (a million reliable operations) and the GigaQuop (a billion). On the industry side, QuEra announced Libra, with 256 logical (error-corrected) qubits and over 1 million logical operations, which would reach the MegaQuop milestone, and it is due on Amazon Braket in 2028. Error rate details are still to be announced, and these will be a key number to watch, along with how much physical-qubit overhead the roadmaps really require.

## Suggested Learnings (Dom)

- **Plan for quantum-secure encryption today.** There are no immediate application learnings, but quantum will become very important once qubit counts and error correction reach the scale needed for industry applications. Quantum-secure encryption is worth considering now, since future quantum computers could potentially decrypt data we are sending today.
- **Watch error rates and overhead, not just qubit counts.** The key numbers to track are logical error rates and the physical-qubit overhead required by each roadmap.

---

[Back to the homepage](index.md)
