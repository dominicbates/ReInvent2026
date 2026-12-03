---
layout: page
title: "Building better quantum computers with digital twins"
---

## Intro

This was a talk by Benchen Huang (Specialist Solutions Architect, Quantum, AWS) and Tong Shen (Quantum Research Scientist, Quantum Elements) about quantum processor digital twins powered by AWS HPC infrastructure. It covers why error correction matters, the challenges in building a fault-tolerant device, and how classical Monte Carlo methods make hardware-scale simulation tractable. A summary of the main elements and learnings is presented below.

## Talk Summary

### Where quantum is today

This talk shared much of its first half with the earlier quantum talk. Early computers like ENIAC were large, limited, error-prone, expensive and needed an operator on call, but classical error correction (Hamming, parity checks and repetition codes) eventually made them reliable. Quantum hardware is at a similar point: physical error rates are around 10⁻³ to 10⁻² across superconducting, trapped-ion and neutral-atom modalities, trapped-ion recently improved by an order of magnitude, and the next milestones are MegaQuop and GigaQuop. See [Quantum Error Correction](quantum-error-correction.md) for a fuller summary of the history and roadmaps.

### Current status and challenges

Quantum error correction uses data qubits to encode the quantum information and syndrome (auxiliary) qubits to monitor the surrounding qubits. In each cycle, the syndrome qubits are measured continuously; if they detect something, a syndrome fires to the nearest qubit. Collecting a batch of syndrome data and inferring which qubit went wrong is classical post-processing, or decoding, and it can easily become a very high-dimensional problem. Once the error is inferred, recovery operations are applied to the data qubits. There are three main challenges: no hardware modality has emerged as a clear winner, physical error rates remain too high to correct efficiently, and decoders assume oversimplified noise on the hardware.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-digital-twins/image1.jpg" alt="The three main challenges in building a fault-tolerant device">
  <figcaption>The three main challenges in building a fault-tolerant device.</figcaption>
</figure>

### Digital twins and Monte Carlo simulation

A digital twin is simulated quantum hardware running on classical hardware. It can faithfully simulate a device, pinpoint the dominant error sources and train the decoder on synthetic data. The obstacle is that quantum simulation scales exponentially with system size because of the Hilbert space, so approximations are needed to balance algorithm efficiency and accuracy.

Even a single qubit needs a 2×2 density matrix. Adding qubits needs exponentially more memory: 17 qubits needs 275 GB, and 49 qubits needs about 5.1 × 10³⁰ bytes. Qubits also couple to their neighbours and leak information to the environment, the biggest reason they cannot run for very long. Three qubits already produce 64 numbers to store at every timestep, some large and some small, and the larger values matter more.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-digital-twins/image2.jpg" alt="Scaling challenge: raw data volumes needed to simulate each qubit count">
  <figcaption>Raw simulation memory grows exponentially with qubit count.</figcaption>
</figure>

Their approach uses a classical Monte Carlo algorithm for data compression. They initialise a large set of samples that move according to the chip's physics, and regions that receive little attention compress well. A 25-qubit chip would need around 10¹⁵ numbers in raw form but only around 10⁶ with Monte Carlo. Multiple samples run in parallel and snapshots are stacked, with around 20 shots needed to recover good fidelity.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-digital-twins/image4.jpg" alt="The Monte Carlo sampling approach">
  <figcaption>The Monte Carlo sampling approach.</figcaption>
</figure>

The method grows mildly with qubit count rather than exponentially, which also makes larger surface-code distances practical.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-digital-twins/image3.jpg" alt="Memory requirements after scaling with the Monte Carlo method">
  <figcaption>Scaling after the Monte Carlo method is far more memory efficient.</figcaption>
</figure>

### Modelling real device noise

Real chips suffer from several kinds of noise: pulse error (amplitude error), detuning (frequency offset), readout error (reading 1 as 0), relaxation (the qubit slowly loses energy) and dephasing (noise slowly blurs its state). Quantum Elements builds faithful digital twins from QPU learning: fitting the model to experimental data to understand these error sources. Noise parameters drift over time, and a calibration cycle (around six hours to reset the device) leaves a finite window to collect training data. Once the noise parameters are learned, drift can be tracked in a feedback loop, and improving the software can improve the performance of the whole system. The aim is data that is noise- and device-agnostic, rather than data that only works for one machine at 9am. An attendee asked whether a statistical or Bayesian model that parameterises the different noise sources would be preferable to black-box ML.

### Quantum Elements demo and takeaways

Quantum Elements can be installed and run in a notebook. You build a virtual QPU, run algorithms, add more qubits and device parameters, or extract parameters from a device spec. The demo used Grover's algorithm, encoding 0 to 7 in three qubits: classical search tries half the space, then half again, and if unlucky can take five trials, whereas Grover finds it in two. Running produces a probability distribution of answers, and with noise it is not 0, 1, 0, 0 but values like 0.01 and 0.093. Enlarging the noise parameters produces noisier results, and the same approach can be used to test current and future hardware.

Their three take-home messages were that digital twins reveal the dominant errors on a chip design, that twins supply the specific data that accurate decoding needs, and that the path to fault tolerance already runs on today's HPC infrastructure.

<figure class="talk-image">
  <img loading="lazy" src="images/quantum-digital-twins/image5.jpg" alt="The team's three take-home messages">
  <figcaption>The team's three take-home messages.</figcaption>
</figure>

## Suggested Learnings (Dom)

- **Quantum is still around five years from commercial results.** Quantum is likely still around five years from commercially meaningful results by most estimates, with some companies predicting "Q-day" (breaking RSA-2048) by 2030. Research along these lines does show quickly improving error correction and physical hardware.

- **Migrate to post-quantum cryptography now.** Because attackers can record encrypted traffic now and decrypt it once capable hardware exists, organisations holding sensitive data should migrate to post-quantum cryptography now.

---

[Back to the homepage](index.md)
