---
layout: home
title: AWS re:Invent Blog & Learnings
---

This page summarises some of my experiences and learnings at AWS re:Invent 2026. Throughout the week, I saw some very interesting talks and chatted with a wide range of different people — I thought I would try in this page to summarise what I think are some of the main insights and learnings we can take home as researchers, engineers and/or leaders. I have also added detailed summaries of all the talks I went to for anyone looking for more detail on these.

**In a hurry?** If you just want the learnings from the conference rather than the full write-up, skip straight to the [Learnings](#learnings) section.

**Page Contents:** [Introduction (What is re:Invent?)](#what-is-aws-reinvent) · [Conference Themes](#conference-themes) · [Learnings](#learnings) · [Talks Index](#talks-index)

<a id="what-is-aws-reinvent"></a>
## Introduction *(What is re:Invent?)*

re:Invent is AWS's annual conference (Nov 30th - Dec 4th), with roughly 60,000 people descending on Vegas for ~2,000 talks across five days. Historically it skewed towards core cloud infrastructure and engineering, but has grown significantly in size, and is now a showcase for Amazon's latest announcements and services, with generative AI, agents and managed AI services obviously a big focus over recent years.

<figure class="home-logo-pair">
  <img src="images/image1.jpeg" alt="AWS logo">
  <img src="images/image2.jpeg" alt="AWS re:Invent 2026">
</figure>

Attendees appeared to be a mixture of software engineers, ML/AI engineers and business leaders of AI or engineering-focused teams. There were a small number of fellow data scientists and academic researchers, however the focus is definitely more engineers. It’s also worth noting there were attendees from a wide range of industries (public sector, finance, healthcare, startups and large consumer brands) and from a variety of regions (lots from the US, as expected, but also large numbers of people from India, Japan, the UK, other European countries and the Americas).

In general re:Invent was a lot of fun, and has been a great opportunity to interact with people and absorb knowledge across vastly different industries, along with understanding the sentiment of others in the field and what AI companies and researchers are focusing on in 2026/27.



## Conference Themes

The big theme of the conference was obviously agentic AI and coding. In fact I’d be surprised if any of the talks *didn’t* mention this, at least in passing. I did a very quick bit of NLP analysis of historical talks to see how different keywords and topics compared to previous years — I won’t share all plots and analysis I explored, but have pasted 3 simple plots which capture some of the main themes. In summary it seems AWS is currently less focused on getting people *to* the cloud (since attendees are now hopefully already bought in and transitioned), and is more focused on convincing customers to actually start utilising these tools and services in anger.

<figure class="word-trend-grid">
  <img src="images/words/agents.png" alt="Frequency of the word 'agents' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/agentcore.png" alt="Frequency of the word 'agentcore' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/cloud.png" alt="Frequency of the word 'cloud' in AWS re:Invent abstracts, 2024-2026">
  <figcaption>Usage of the words "agents", "agentcore" and "cloud" within AWS re:Invent abstracts over 2024-2026 (earlier years abstracts not available). Agent-related terms rise sharply while mentions of the cloud fall, which I would propose captures the shift in focus from infrastructure and getting customers to the cloud and towards utilising these agentic and AI-based services.</figcaption>
</figure>

The talks I chose to attend were naturally biased towards my interests as a data scientist / researcher, but I also made sure I attended talks to get an understanding of how teams are utilising agentic coding methods and how businesses have adapted to this way of working.

In this section, I have broken down the talks I attended into a few main categories:
- Agents & Agentic Engineering
- Bespoke AI for Customer Problems (i.e. data science and research)
- Quantum Computing
- High-Performance Computing (HPC) and Cloud Services

The learnings from these talks specifically, are shown in the [Learnings](#learnings) section.

### Agents & Agentic Engineering

I made an effort to try and capture the sentiment of the industry around agentic coding along with any learnings from teams who had been through this process. This first talk I went to on this topic ([How AI agents are changing the way engineering teams work](agentic-coding.md)) was great — it involved an open discussion and Q&A between two experienced engineering leaders. There was a lot of interesting pragmatic discussion here about how they have moved classical software engineering teams towards agentic coding, and how they had to change their team shape and build up common sets of tools. I enjoyed this talk, since speakers were very pragmatic, less hype-driven, and clearly had experience of real project teams working in complex customer environments.

I also attended a second talk ([Mastering agentic development: skills, custom agents, and steering](mastering-agentic-development.md)) around this topic, which turned out to be more of an *AWS Kiro Crew* demonstration, although they noted that learnings should apply to other agentic frameworks. This talk was much more pushing people to adopt software-factory-style practices, where agents are not just completing tickets, but also reviewing PRs, deciding what features need to be implemented, and planning out sprints (effectively automating the whole process). There were some good learnings from this, however I’m not sure this is a great fit for our industry.

I spoke to a large number of other people around the conference (we had to queue up for 1h for all talks so there was plenty of time to chat), where I saw a wide spectrum of adoption, with some companies having fully embraced agentic coding, and some still at the beginning of this process (normally in more closely regulated industries).

### Bespoke AI for Customer Problems 

I naturally was very interested in talks where customers had applied novel or bespoke elements of AI, statistics, maths and ML to solve complex real-world problems. This sits probably slightly outside of re:Invent’s focus as a mostly engineering-focused event, but there were a few very interesting talks in this area, many from internal AWS researchers collaborating with academic researchers and industries.

Mastercard presented a very interesting summary ([Mastercard: Training a large transaction model on billions of transactions](large-transaction-model.md)) of how they had built a bespoke foundational model to understand account transactions and learn abstract representations of payments (e.g. coffee shop purchase, gym payment, airline ticket…) which could be used downstream for predicting fraudulent transactions, account categories, and understanding activity of individuals (e.g. is this person likely going on holiday, based on their transactions?). A good demonstration of where “foundational” models can add value and help centralise industry models.

There was also a talk from Diligent Robotics who build [“Moxi”](https://www.diligentrobots.com/moxi) — an autonomous robot which can open doors and deliver hospital equipment and supplies throughout the hospital. They described a 10-week research project building ["world models"](world-models-robots.md) (models that learn how a scene or system evolves over time, letting a robot predict what happens next and plan accordingly), talking through their modelling steps, optimisation, troubleshooting and lessons learned. This talk, along with the Mastercard presentation were great examples of how a pragmatic scientific approach to data science and modelling helps build models which add value in production (and don’t just sit on the shelf).

AWS presented a couple more research-focused talks from their internal researchers. For example, a discussion of how they have applied preference modelling to their large language model (LLM) output ([Modeling Human Preference: Pairwise Battles to Agentic Systems](human-preference.md)). They learn a small set of interpretable "traits" from hundreds of thousands of pairwise comparisons to explain *why* one response is preferred over another (e.g. “this response uses simpler language”, “this response is more factual”), then reuse these as rewards, judges and leaderboard dimensions. I can see uses for this, however it leans heavily on LLM judgement and I had some concerns about how robust the output would be. I also went to a different talk around how they have used "neurosymbolic AI” as part of AWS green light ([How neurosymbolic AI formalizes natural language into verifiable logic](neurosymbolic-ai.md)). They combine LLMs, which turn natural-language policies into logic, with symbolic solvers that check and enforce that logic, and use this to vet agent actions. This was interesting, however I think there are still some potential concerns (again relying on LLM judgment to form the policy) and would think of AWS green light as something to catch *most instances* of agents misbehaving, but not a foolproof solution.

### Quantum Computing

Another theme I saw across a few talks was quantum computing. This was definitely a small minority of all talks (perhaps ~10 out of 2000), however feels like it will become an increasingly important topic over the next 5 years. I went to two talks on this topic which were from the same research team. The first ([Quantum Error Correction - Progress, Hardware, and What's Next](quantum-error-correction.md)) drew a parallel between classical and quantum computing, outlining classic error correction (e.g. how do we understand if bits have been flipped within computers or communications?), and how we can apply related (slightly more complex) methods to the quantum world to correct for errors in quantum computers, which are a big blocker at the moment.

The second talk ([Building better quantum computers with digital twins](quantum-digital-twins.md)) covered some of the same topics, but then went on to explain how building "digital twins” of these computers and applying Monte Carlo sampling to compress the huge state space can help us understand the distribution of errors and help train decoders on synthetic data. Another good demonstration of how researchers are slowly working through some of the software and mathematical bottlenecks (alongside the people who are solving the hardware challenges).

Quantum secure encryption was another relevant topic (although I wasn’t able to go to any talks on this), where the concern is that encrypted data recorded today could be decrypted once large-scale quantum computers arrive. Many companies predict so-called "Q-day” (the point where a quantum computer can break widely used encryption such as RSA-2048) will occur in roughly the next 5-10 years ([Forrester](https://www.forrester.com/blogs/practical-quantum-computing-by-2030-is-likely-and-so-is-q-day/); [Global Risk Institute](https://globalriskinstitute.org/mp-files/pdf-quantum-threat-timeline-report-2025.pdf/)), so we clearly need to start thinking about real-world impact and uses of quantum computers before they start becoming viable for solving real problems.


### HPC and Cloud Services

I went to a talk on [In-Country HPC: How TGS processes seismic data on AWS Brazil](seismic-data-brazil.md), where they discussed processing huge seismic datasets (100TB to 1PB per survey, and ~8PB from Brazil alone) on AWS. They talked through migrating their GPU-heavy pipeline, the pain of moving petabytes of data, re-architecting around S3 and buying capacity in blocks, and finished with an open discussion with the audience. This was a great example of transitioning real complex scientific workflows into the cloud, and how profiling and optimising the CPU/GPU balance can produce significant value.

There were also a number of keynotes. Much of this was marketing, but AWS did announce a few new services, notably a new open-weight foundational model, [Amazon Ergo](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), which *they claim* has performance similar to state-of-the-art (SOTA) open-source Chinese models, along with some other services:
- **AWS Greenlight** (preview): automated reasoning that turns plain-language rules into deterministic checks on agent actions, enforced outside the agent.
- **AWS Context** (GA): a shared "context graph" of business terms, data and rules that agents can query.
- **AWS IAM for Agents** (preview): per-agent identities and permissions.
- **Amazon CloudWatch Omni**: monitoring across agent traces, tool calls and token usage, including on-premises and other clouds.
- **Amazon Bedrock Gateway** (preview): spend limits per user, group or role, with smart routing to the most suitable model.



<a id="learnings"></a>
## Learnings

These are my suggested learnings, based on the talks I attended, and the conversations I had throughout the week. I’m sure other attendees might have other useful learnings.

<p class="learnings-nav"><strong>Jump to:</strong> <a href="#for-data-scientists-and-ml-engineers">Data scientists and ML engineers</a> · <a href="#for-engineering-and-engineering-strategy">Engineering and engineering strategy</a> · <a href="#future-outlook">Future outlook</a></p>

<div class="learnings" markdown="1">

### For data scientists and ML engineers
As a data scientist and researcher, there are a few things I would propose we should learn from the talks I saw, some of which I will certainly be seeing how I can adopt in future projects.
- **Good quality scientific exploration produces the most useful outputs**: We saw across many talks some great examples of how a good quality scientific methodology produces quality output. By this, I mean things such as:
  - **Start simple**: build understanding before jumping in to maximum complexity.
  - **Explore thoughtfully and scientifically**: build understanding and trust for each part of the solution.
  - **Evaluate methods properly**: consider the real use-cases, rather than picking some off-the-shelf metrics and optimising.

  I believe these are the kind of things which differentiate useful data science output from poorly-performing proofs of concept (PoCs) which sit on the shelf and fail to be ever brought into production ([Mastercard](large-transaction-model.md), [Diligent Robotics](world-models-robots.md)).
- **A small amount of profiling can save a lot of time**: A small amount of time spent optimising engineering elements (e.g. analysing GPU usage, latency, memory) for large training runs or pipelines can save time in the long run (e.g. faster training, easier scaling, smaller compute costs), although I do note that this should be balanced with making sure we are still spending most of the time thinking about solving the *real problem* (not pure engineering and architecture; see [seismic](seismic-data-brazil.md) and [robotics](world-models-robots.md)).
- **Agents for data science and ML**: We *should* be utilising AI and Agent tools for projects to improve our efficiency and deliver more customer value, however we need to be careful about making sure the human is still in the loop and we do not end up producing worse output as a result (see below).

<a id="for-engineering-and-engineering-strategy"></a>
### For engineering and engineering strategy *(i.e. agentic coding strategy)*

The speakers I most engaged with and respected presented a pragmatic view, understanding that in many real-world industries, we have to deal with complex requirements, present, explain and discuss complex elements of the codebase with customers, and take into account domain knowledge not easy to access by an agent.

This points towards an agentic workflow where agents are writing the code and perhaps even performing some reviews, however a human is still there to provide customer understanding, build deep knowledge of the inner workings of the project, question assumptions, and present back to customers. I think a few learnings which were also supported by many speakers include:
- **Roll out slowly with champions**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings with those throughout the company and in other teams ([agentic coding](agentic-coding.md)).
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best ([agentic coding](agentic-coding.md), [Kiro](mastering-agentic-development.md)).
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g. what context do we need to provide to the agents? What skills and tools do the agents need to have access to in order to perform their task? How do we ensure this fits into our teams' ways of working ([agentic coding](agentic-coding.md), [Kiro](mastering-agentic-development.md))?
- **Build shared standards and a central capabilities repo; avoid fragmentation**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful. (Model Context Protocol (MCP), skills marketplace; see [Kiro](mastering-agentic-development.md) and [agentic coding](agentic-coding.md)).
- **Tests are more important than ever**: We should be thinking carefully about what tests or evaluations (evals) we require and should be deeply involved in this process. This is a great way of building confidence that code is working as expected ([agentic coding](agentic-coding.md)).
- **Retain codebase knowledge, even though agents write the code**: A quote that was discussed (which I fully agreed with) was — “If you were woken up in the middle of the night by the CEO and asked ‘How does this component work?’ you should be able to answer.” ([agentic coding](agentic-coding.md)).

I think AWS engineers perhaps sometimes misunderstand some elements of engineering in industry (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no sensitive use-cases). Since consulting as part of the engineering role will become increasingly important, we need to make sure we are striking the balance between gaining efficiency and improvements in code quality, while retaining knowledge and ensuring we are not outputting "slop”. (Cynically, I would also say AWS have a slightly vested interest in everyone using complex multi-agent software factories, as this is a great way for customers to spin up costs and ensure customers lose track of spend!)

<a id="future-outlook"></a>
### Future Outlook & Strategy

I could think of a couple of other things worth bringing out:
- **Start post-quantum cryptography migration now**: Because attackers can record encrypted traffic now and decrypt it once capable hardware exists, organisations holding sensitive data should migrate to post-quantum cryptography now. If we assume viable quantum computers are arriving in around 5 years, we should also start thinking about how this might affect elements of our industry in other ways too ([quantum](quantum-error-correction.md), [digital twins](quantum-digital-twins.md)).
- **Physical AI and world models**: These will likely become very important within the next decade. In fact whilst visiting San Francisco and Las Vegas I took multiple self-driving car journeys (Waymo), which I presume apply many related methods. These were extremely impressive (minus a couple of slightly dodgy decisions) and we will clearly see these kinds of models move from PoC to real-world use very soon. Can we think of any areas where physical AI and world models might be useful in our industry ([robotics](world-models-robots.md))?



## Talks Index

This is not an exhaustive list of all the talks (there were also keynotes and other discussions), but I have included summaries of the ones I found most interesting and where there are potential learnings.

| Day | Talk | Theme | Why it matters |
|---|---|---|---|
| 1 | [Modeling Human Preference: Pairwise Battles to Agentic Systems](human-preference.md) | Bespoke AI / Research | Turns pairwise preferences into interpretable traits for evaluation and rewards. |
| 1 | [Mastercard: Training a large transaction model on billions of transactions](large-transaction-model.md) | Bespoke AI / Research | Shows foundation models replacing thousands of bespoke models on specialised data. |
| 1 | [In-Country HPC: How TGS processes seismic data on AWS Brazil](seismic-data-brazil.md) | Cloud / HPC | Cost, data locality and CPU/GPU balancing when moving HPC to the cloud. |
| 2 | [How AI agents are changing the way engineering teams work](agentic-coding.md) | Agents & Agentic Engineering | Pragmatic playbook for enterprise-wide agent adoption with humans accountable. |
| 3 | [Quantum Error Correction - Progress, Hardware, and What's Next](quantum-error-correction.md) | Quantum Computing | Where QEC is, the milestones, and the physical-qubit overhead involved. |
| 3 | [World models for indoor robots: what breaks and why](world-models-robots.md) | Bespoke AI / Research | A template for rigorous, evaluation-first applied ML. |
| 4 | [Mastering agentic development: skills, custom agents, and steering](mastering-agentic-development.md) | Agents & Agentic Engineering | Skills, custom agents and the "outer loop" software factory. |
| 4 | [Building better quantum computers with digital twins](quantum-digital-twins.md) | Quantum Computing | Monte Carlo simulation makes hardware-scale quantum modelling tractable. |
| 5 | [How neurosymbolic AI formalizes natural language into verifiable logic](neurosymbolic-ai.md) | Bespoke AI / Research | LLMs plus symbolic solvers to vet agent behaviour with verifiable logic. |
