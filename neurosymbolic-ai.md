---
layout: page
title: "How neurosymbolic AI formalizes natural language into verifiable logic"
---

## Intro

This talk, given by Dimitra Giannakopoulou (Senior Principal Applied Scientist, AWS), explored how neurosymbolic AI can turn ambiguous natural-language rules into formal logic that can be checked and enforced. It covered the limits of probabilistic LLM reasoning in high-stakes settings, how automated-reasoning solvers work, and how AWS combines LLMs with symbolic solvers (including in Automated Reasoning checks and AWS Greenlight) to vet and enforce policies. A summary of the main elements and learnings is presented below.

## Talk Summary

### Why natural language rules are risky for agents

The talk opened with a simple question: would you trust an AI agent to act on your behalf when the stakes are high? For tasks like replying to a boss, moving money, or booking a flight, people do not just wing it. AI agents may lack institutional knowledge and fill gaps with their best guess, which can feel "probably good enough" but is not reliable enough for critical decisions.

A legal example illustrated the point: a case came down to a single line in a policy about whether drivers were exempt from overtime. An LLM could reason step by step and reach a verdict ("drivers are exempt"), but in doing so it made a silent choice about whether distribution counted as its own activity. Because LLMs are probabilistic, asking the same question again can produce the opposite answer. LLMs are improving, but they can still hallucinate and make hidden assumptions.

### Automated reasoning and solvers

Automated reasoning is the science of precision: it provides guarantees based on mathematical proofs. It is also known as symbolic AI (for example Lean, Isabelle, TLA+, HOL4, Z3, Kani, and cvc5). To use it, both the inputs and the claim must be encoded into mathematical logic, then passed to a solver. The solver can determine whether a claim follows and explain why, based on the logic provided.

This makes the result automated and explainable, but only as good as the encoding. The person (or model) that writes the logic is making an interpretation, and an LLM may also hallucinate during explanation. The legal example hinged on a missing comma whose literal reading benefited the worker, even though that was not the intent - a reminder that formalisation needs to capture intended meaning, not just text.

A solver answers a core question: given a set of rules, can they all be true at the same time? The answer is either SAT (satisfiable) or UNSAT (unsatisfiable). Solvers can also narrow a conflict down to the important constraints that contradict each other (an "unsat core"). Automated reasoning experts already use solvers for program verification and security.

<figure class="talk-image">
  <img loading="lazy" src="images/neurosymbolic-ai/image1.jpeg" alt="Grid showing satisfiable, valid, invalid and impossible outcomes">
  <figcaption>Solver outcomes: satisfiable, valid, invalid, and impossible (contradictory) cases.</figcaption>
</figure>

For the overtime-style policy question, the solver can be asked two things: is `policy + premises + claim` satisfiable, and is `policy + premises + NOT claim` satisfiable? If both are satisfiable the situation is undefined; if neither is satisfiable there is a contradiction; if only one is satisfiable the answer is determined.

### Autoformalisation: from natural language to logic

Ideally subject-matter experts would encode policies into logic, but they usually do not write mathematical logic and there are not enough automated-reasoning experts for every policy. The goal is to empower experts to do this themselves. LLMs are good at reading natural language and producing logic, but "close" is not correct.

The approach is neurosymbolic: LLMs (neural AI) produce an encoding, and solvers (symbolic AI) analyse and check it, feeding back issues so the LLM can improve the encoding. This is similar to recent work on hard mathematical problems where AI systems produce proofs that are checked in formal systems such as Lean.

<figure class="talk-image">
  <img loading="lazy" src="images/neurosymbolic-ai/image2.jpeg" alt="Challenges in translating natural language into formal logic">
  <figcaption>Challenges when translating natural language into formal logic.</figcaption>
</figure>

Natural language makes this hard: terms are vague ("promptly"), linguistically ambiguous, full of missing assumptions (are 5 days 0.714 weeks or 5 business days?), and sometimes contain contradictions or gaps.

The talk used a simple policy example:

- Clients over 70 may hold at most 60% of their portfolio in stocks.
- Clients who sign a risk waiver may hold any amount in stocks.

To formalise this, you first define the vocabulary (age as an integer, waiver signed as a boolean, stock allocation as a real number, and whether the allocation is allowed). Then each rule is written as logic.

<div class="talk-image-pair">
  <figure class="talk-image">
    <img loading="lazy" src="images/neurosymbolic-ai/image3a.jpeg" alt="Rule 1 encoded into formal logic">
    <figcaption>Rule 1 encoded into logic: clients over 70 may hold at most 60% in stocks.</figcaption>
  </figure>
  <figure class="talk-image">
    <img loading="lazy" src="images/neurosymbolic-ai/image3b.jpeg" alt="Rule 2 encoded into formal logic">
    <figcaption>Rule 2 encoded into logic: clients who sign a risk waiver may hold any amount in stocks.</figcaption>
  </figure>
</div>

You also need constraints that are implicit in the text, such as stock allocation being between 0 and 100. Once encoded, algorithms on top of the solver can generate a symbolic decision table covering all possible cases and showing where the policy is allowed, not allowed, undefined, or contradictory. In this example, cases like "no waiver, age 70 or under" are undefined, and "waiver, over 60%" can also be undefined depending on the encoding.

<figure class="talk-image">
  <img loading="lazy" src="images/neurosymbolic-ai/image4.jpeg" alt="Regions showing allowed, not allowed, undefined and contradictory cases">
  <figcaption>Decision regions showing where the policy is allowed, not allowed, undefined, or contradictory.</figcaption>
</figure>

### Automated Reasoning checks (ARC)

Automated Reasoning checks (ARC) are designed to fact-check these details. The workflow starts with a policy in natural language, uses LLMs to autoformalise a first draft, then vets it using a combination of LLMs, humans, and automated reasoning to find contradictions and refine the policy. The output is a formal policy that more closely matches what the owner actually means.

<figure class="talk-image">
  <img loading="lazy" src="images/neurosymbolic-ai/image5.jpeg" alt="Architecture of automated reasoning checks">
  <figcaption>The Automated Reasoning checks workflow: draft, vet, refine, and enforce.</figcaption>
</figure>

The system can also generate tests, including boundary cases, and surface failing tests so the policy can be refined. Users can add test questions, ask the model to explain the logic in plain language, and fill policy gaps by adding missing rules. After vetting, the ambiguous cases can be resolved by making the intended rules explicit.

<figure class="talk-image">
  <img loading="lazy" src="images/neurosymbolic-ai/image6.jpeg" alt="Finalised logic for rules 1 and 2 after vetting and adding rules">
  <figcaption>Finalised logic for rules 1 and 2 after vetting and adding missing rules.</figcaption>
</figure>

Once the policy is vetted, it can be used to enforce agent behaviour. When an agent generates a response or proposes an action, a small formalisation step (using the same vocabulary) can check whether it complies with the policy.

### AWS Greenlight

AWS Greenlight applies this idea to agent actions. Policies may come from natural-language documents, MCP schemas, or traces. Greenlight autoformalises them into logic, builds and checks the rules automatically, and then validates tool calls. Because tool calls are already structured, they can be checked directly and either allowed or denied. When a case is undefined, the system can ask for clarification.

Once vetted, formal policies can steer agents with reference to the exact policy rule that applies. The system can also surface what it assumed and what it missed, which is important because silent assumptions are a common failure mode.

## Suggested Learnings (Dom)

- **Mathematical logic is a powerful complement to LLMs.** This aspect of the talk was very interesting, with LLMs utilising symbolic AI / logic to produce quantitative results and checks. This is especially relevant given recent work on hard mathematical problems (such as the Riemann hypothesis efforts) using formal systems like Lean.
- **AWS Greenlight is promising, but there are real gaps.** I can see how this might help reduce unwanted agent actions, but there are some issues:
  - We are assuming our policy has been correctly and fully specified after vetting, which is almost certainly not the case, especially for very complex security logic. Even in the simple example there are many unexplained aspects, e.g. what constitutes a client? If I am discussing something from a year ago, do I use my current age or my age when it happened? It feels like there will always be gaps.
  - We are relying on the LLM to correctly extract the mathematical logic at inference time.
  - There may be many cases where language or actions are ambiguous (e.g. if a policy mentions cats, and at inference time we are discussing tigers), and the mapping may not be straightforward.
  - The explanation layer can also fail: the talk noted that AI may hallucinate during explanation, but it could also make mistakes in the logic or formalisation.

---

[Back to the homepage](index.md)
