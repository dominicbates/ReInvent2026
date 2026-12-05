---
layout: home
title: AWS re:Invent Blog & Learnings
---

This page summarises some of my experiences and learnings at AWS re:Invent 2026. Throughout the week, I saw some very interesting talks and chatted with a wide range of different people — I thought I would try in this page to summarise what I think are some the main insights and learnings we can take home as researchers, engineers and/or leaders. I have also added detailed summaries of all the talks I went to for anyone looking for more detail on these.

## Key Takeaways

<!-- TODO: Add 3-5 TL;DR takeaways for a busy reader, optionally tagged by audience (individuals / teams / leadership). -->

**Page Contents:** [Key Takeaways](#key-takeaways) · [Introduction (What is re:Invent?)](#what-is-aws-reinvent) · [Conference Themes](#conference-themes) · [What This Means For Us](#what-this-means-for-us) · [Talks Index](#talks-index)

## Introduction *(What is re:Invent?)*

re:Invent is AWS's annual conference (Nov 30th - Dec 4th), with roughly 60,000 people descending on Vegas for ~2,000 talks across five days. Historically it skewed towards core cloud infrastructure and engineering, but has grown significantly in size, and is now a showcase for Amazons latests announcements and services, with generative AI, agents and managed AI services obviously a big focus over recent years.

<figure class="home-logo-pair">
  <img src="images/image1.jpeg" alt="AWS logo">
  <img src="images/image2.jpeg" alt="AWS re:Invent 2026">
</figure>

Attendees appeared to be a mixture of software engineers, ML/AI engineers and business leaders of AI or engineering-focused teams. There were a small number of fellow data scientists and academic researchers, however the focus is definitely more engineers. It’s also worth noting there were attendees from a wide range of industries (public sector, finance, healthcare, startups and large consumer brands) and from a variety of regions (lots from the US, as expected, but also large numbers of people from India, Japan, the UK, other European countries and the Americas).

In general re:Invent was a lot of fun, and has been a great opportunity to interact with people and absorb knowledge across vastly different industries, along with understanding the sentiment of others in the field and what AI companies and researchers are focusing on in 2026/27.



## Conference Themes

The big theme of the conference was obviously agentic AI and coding. In fact I’d be surprised if any of the talks *didn’t* mention this, at least in passing. Since I’m a data scientist, I did some analysis of historical talks to see how this compared to previous years — I won’t who all plots and topic modelling I explored etc., but have pasted a few plots below which capture some of the main elements here. In summary it seems AWS is less focused on getting people to the cloud (since they are hopefully already bought in), and is more focused on convincing customer to actually start utilising these tools in anger.

<!-- TODO: Keep this section observational only. Move any recommendations or "my view" into "What This Means For Us". -->


<figure class="word-trend-grid">
  <img src="images/words/agents.png" alt="Frequency of the word 'agents' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/agentcore.png" alt="Frequency of the word 'agentcore' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/cloud.png" alt="Frequency of the word 'cloud' in AWS re:Invent abstracts, 2024-2026">
  <figcaption>Usage of the words "agents", "agentcore" and "cloud" within AWS re:Invent abstracts over 2024-2026 (earlier years abstracts not evailable). Agent-related terms rise sharply while mentions of the cloud fall, which I would propose captures the shift in focus from infrastructure and getting customers to the cloud and towards utilising these agentic and AI-based services.</figcaption>
</figure>

The talks I chose to attend were naturally biased towards my interests as a data scientist / researcher, but also around how teams are utilising agentic coding methods and how businesses have adapted. Hopefully many of these learnings will have relevance to a range of individuals (not just people in my role).



- Agentic coding, agents and software factories
- Services announcements and marketing (AKA please spin up some costs for us)
- Quantum


### Agents & Agentic Engineering

One talk I accendentally went to (which I wasn’t allowed into another one) involved and open discussion and Q&A between two experiences engineering leaders.[LINK TO FIRST AGENTIC Q AND A PAGE]. There was a lot of interesting pragmatic discussion here about how they have moved classical software engineering teams towards agentic coding, 

I also attended the Kiro ...

Within speakers and attendees of the conference (and even within AWS engineers), I saw a dramatic spectrum of sentiment towards agentic coding, with some individuals  proposing that fully-automated software factories are the future (e.g. via Kiro Crew), with little human intervention, and some more pragmatic in their approach, suggesting we need a balance of agentic automation *along with* human guidance.

<!-- TODO: Add links/summaries for the agentic talks (agentic-coding.md, mastering-agentic-development.md) and any other notable agent announcements. -->


### Bespoke AI for Customer Problems 

I also naturally was very interested in talks where customers had applied novel or bespoke elements of AI, statistics, maths and ML to solve complex real-world problems and (although this sits probably slightly outside of re:Invent’s focus) I saw a few very interesting talks in this area.


[foundational transaction model] (similar to a few customer problems...)
[robot thing] (world models, which are clearly important) (demonstrated how even with a fairly short project and quality researchers you can get to a high quality working world model)
[AWS preference modellking]
[AWS greenlight]

### Quantum Computing

Another theme I saw pup up was arounduantum computing.

Compared to 5-10 years ago (when I was) it seems industry is starting to think more proactively around this becoming a reality


<!-- TODO: Add the remaining themes here (e.g. data/ML engineering, cost/cloud), then remove this placeholder. -->



## Learnings

<!-- TODO: Refine the four sections below, and avoid repeating the observations already made in Conference Themes. -->

These are my suggested learnings, based on the talks I attended, and the conversations I had throughout the week. I’m sure other attendees might have other useful learnings.

<p class="learnings-nav"><strong>Jump to:</strong> <a href="#for-data-scientists-and-ml-engineers">Data scientists and ML engineers</a> · <a href="#for-engineering-and-engineering-strategy">Engineering and engineering strategy</a> · <a href="#future-outlook">Future outlook</a> · <a href="#interesting-ideas-for-research">Interesting ideas for research</a></p>

<div class="learnings" markdown="1">

### For data scientists and ML engineers
As a data scientist and researcher, there are a few things I would propose we take forward, or make sure we spend time focusing on in future projects.
- **Good quality data science, exploration and evaluation**: We saw in multiple talks some great examples of good quality scientific methodology. For example, making sure you **start simple**, building understanding before jumping in to maximum complexity, exploring components via a **thoughtful and scientific** approach (building understanding and trust each part of the approach), **evaluating methods properly** and with careful consideration of the real use-cases (not just picking some go-to metrics and optimising). I believe this are the kind of things which differentiate useful data science output that ends up adding value in production, to poorly-performing PoCs which are difficult to fold in and end up on the shelf.
- **A small amount of profiling can save a lot of time**: A small amount of time spent optimisation (e.g. analysing GPU usage, latency, memory) for large training runs or pipelines can save time in the long run (e.g. faster training, easier scaling, smaller compute costs), although this should be balanced with making sure we are still spending most of the time thinking about solving the *real* problem (not pure engineering and architecture).
- **Agents for data science and ML**: We *should* be utilising AI and Agent tools for projects to improve out efficiency and deliver more customer value, however we need to be careful about making sure the human is still in the loop and we do not end up producing worse output as a result (see below).

### For engineering and engineering strategy *(I.e. Agentic coding strategy)*

The speakers I most engaged with and respected presented a pragmatic view, understanding that complex customer requirements, strategic requirements, and a need for understanding (e.g. how does the code work? what assumptions are we making? can I explain this to a customer?) point towards an agentic setup where a human is the “driver”, utilising agents to perform tasks and generate code as a partner, where the human can provide customer understanding, question assumptions, and retain knowledge and insight developed to present to and discuss with customers. I think a few learnings which were also supported by many speakers include:
- **Roll out slowly with champions**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings to those throughout the company and in other teams. Use a champion/pilot model (1-9-90) to drive adoption. — [agentic-coding.md](agentic-coding.md)
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best.
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g What context do we need to provide to the agents? What skills and tools do the agents need have access to to perform their task? How do we ensure this fits into our teams ways of working?
- **Build shared standards and a central capabilities repo; avoid fragmentation**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful. (MCP, skills marketplace). — [agentic-coding.md](agentic-coding.md), [mastering-agentic-development.md](mastering-agentic-development.md)
- **Agent security matters, but don’t believe all the hype**: Agent security AWS green light important etc. but don’t believe all the hype and we will have to figure this out and build up agent security practices as we go
- **Don’t over-cut engineering/junior roles**: Pairing AI-native juniors (e.g. recent graduates who have had access to these models for most of their university career or training) with experienced engineers (who *might* be less well adopted) can add value as each can learn from one other. — [agentic-coding.md](agentic-coding.md)

<!-- TODO: Add company-level decisions: build vs buy, cost controls, where human-in-the-loop is mandatory. -->

Side note: I think AWS engineers sometimes misunderstand engineering in industry (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no sensitive use-cases). For software engineering in more complex environments, and for data scientists and researchers, retaining deep knowledge of the code, being able to explain what it is doing, and being able to validate any assumptions made is extremely important. For this reason I think the correct solution for us is slightly different. It is also worth remembering AWS also have a vested interest in complex multi-agent software factories, as this is this best way for them to spin up costs and ensure customers lose track of spend!


### Future Outlook & Strategy

<!-- TODO: Pull any other “interesting but not really my job / not something I plan to do” notes out of the individual talk pages. -->

- **Start post-quantum cryptography migration now**: Because attackers can record encrypted traffic now and decrypt it once capable hardware exists, organisations holding sensitive data should migrate to post-quantum cryptography now, and start thinking about how quantum will influence our specific industry and getting ourselves “quantum-ready”. — [quantum-error-correction.md](quantum-error-correction.md), [quantum-digital-twins.md](quantum-digital-twins.md)
- **Physical AI and world models**: These will likely become very important within the next decade. In fact whilst visiting San Francisco and Las Vegas I took multiple self driving card journeys (Waymo), which apply many similar methods. These were extremely impressive (minus a couple of slightly dodgy decisions and wrong turns). But I think we will clearly see these kinds of applications move from PoC to real-world use very soon. Can we think of any areas where physical and AI and world models might be useful in out industry?
- **Track logical error rates and physical-qubit overhead, not just qubit counts**, when judging quantum roadmaps. — [quantum-error-correction.md](quantum-error-correction.md)

### Interesting ideas for research

*Interesting directions only—not recommendations for us to act on.*

<!-- TODO: Add any other ideas from the talk pages that are interesting but not things we plan to pursue. -->
- **Be sceptical of LLM-derived criteria**: model users and traits jointly, add uncertainty. — [human-preference.md](human-preference.md) and also the green light one ([neurosymbolic-ai.md](neurosymbolic-ai.md))
- **Formal verification as a complement to LLMs** — using solvers (Lean, Z3, etc.) to check LLM-generated logic, beyond just agent security. — [neurosymbolic-ai.md](neurosymbolic-ai.md)
- **Joint user and trait preference modelling** — modelling users and traits together, with Bayesian uncertainty for low-data ratings. — [human-preference.md](human-preference.md)
- **World models for fleet/robotics data** — trajectory-conditioned lidar models, Genie-style recipes, and evaluation beyond validation loss. — [world-models-robots.md](world-models-robots.md)
- **Quantum digital twins and Monte Carlo compression** — simulating hardware on HPC, plus the open question of statistical/Bayesian noise models versus black-box ML. — [quantum-digital-twins.md](quantum-digital-twins.md)
- **Hierarchical tokenisation for high-cardinality tabular data** — a transferable technique from the Mastercard LTM. — [large-transaction-model.md](large-transaction-model.md)

</div>



## Talks Index

<!-- TODO: Consider converting this into a table: Day · Talk · Theme · Why it matters · Link. -->

This is not an exhaustive list of all the talks (there were also keynotes and other discussions), but I have included summaries of the ones I found most interesting and where there are potential learnings.

#### Day 1

- [Modeling Human Preference: Pairwise Battles to Agentic Systems](human-preference.md)
- [Mastercard: Training a large transaction model on billions of transactions](large-transaction-model.md)
- [In-Country HPC: How TGS processes seismic data on AWS Brazil](seismic-data-brazil.md)

#### Day 2

- [How AI agents are changing the way engineering teams work](agentic-coding.md)

#### Day 3

- [Quantum Error Correction - Progress, Hardware, and What's Next](quantum-error-correction.md)
- [World models for indoor robots: what breaks and why](world-models-robots.md)

#### Day 4

- [Mastering agentic development: skills, custom agents, and steering](mastering-agentic-development.md)
- [Building better quantum computers with digital twins](quantum-digital-twins.md)

#### Day 5

- [How neurosymbolic AI formalizes natural language into verifiable logic](neurosymbolic-ai.md)
