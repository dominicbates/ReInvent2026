---
layout: home
title: AWS re:Invent Blog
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

<!-- TODO: Keep this section observational only. Move any recommendations or "my view" into "What This Means For Us". -->

Out of interest, before attending the conference, I thought it would be interesting to see what topics were most in 2026, and which topics have been increasing in importance. To do this I scraped all 2k talk abstracts for the past 3 years (data from 2023 and before data is sadly deleted from the internet), and analysed the frequency of a number of words. I also explored some topic modelling and other things, but won’t bore you with that here, and just show some of the trends which I definitely also felt in the conference.



<figure class="word-trend-grid">
  <img src="images/words/agents.png" alt="Frequency of the word 'agents' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/agentcore.png" alt="Frequency of the word 'agentcore' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/cloud.png" alt="Frequency of the word 'cloud' in AWS re:Invent abstracts, 2024-2026">
  <figcaption>Usage of the words "agents", "agentcore" and "cloud" within AWS re:Invent abstracts 2024-2026. Agent-related terms rise sharply while mentions of the cloud fall, reflecting the shift in focus from infrastructure towards agents.</figcaption>
</figure>

The talks I chose to attend were naturally biased towards my interests as a data scientist / researcher, but also around how teams are utilising agentic coding methods and how businesses have adapted. Hopefully many of these learnings will have relevance to a range of individuals (not just people in my role).



- Agentic coding, agents and software factories
- Services announcements and marketing (AKA please spin up some costs for us)
- Quantum


### Agents & Agentic Engineering

Agentic coding was obviously the big focus of the whole conference, appearing in some form within pretty much all the talks, AWS product announcements, and pretty much every company was advertising some kind of agent-aligned service. I tried to avoid the marketing hype, but went to a few talks discussing how we can adopt AI.

[LINK TO FIRST AGENTIC Q AND A PAGE] was an open discussion around agents within engineering teams, with two senior engineers and managers. There was a lot of interesting pragmatic discussion here, with some useful suggestions such as {SHORT SUMMARY OF KEY INSIGHTS}. I also attended the Kiro 

Within speakers and attendees of the conference (and even within AWS engineers), I saw a dramatic spectrum of sentiment towards agentic coding, with some individuals  proposing that fully-automated software factories are the future (e.g. via Kiro Crew), with little human intervention, and some more pragmatic in their approach, suggesting we need a balance of agentic automation *along with* human guidance.

<!-- TODO: Add links/summaries for the agentic talks (agentic-coding.md, mastering-agentic-development.md) and any other notable agent announcements. -->

### Quantum Computing

Another theme I saw pup up was arounduantum computing.

Compared to 5-10 years ago (when I was) it seems industry is starting to think more proactively around this becoming a reality

### ...

<!-- TODO: Add the remaining themes here (e.g. data/ML engineering, cost/cloud), then remove this placeholder. -->

Another theme I saw pup up was arounduantum computing.




## What This Means For Us

<!-- TODO: Summarise the role-specific takeaways below, and avoid repeating the observations already made in Conference Themes. -->

### For Individuals (Engineers, Data Scientists and Researchers)

<!-- TODO: Add a couple of concrete personal actions, e.g. using agents as a reviewer/partner, keeping a personal skills repo, and validating agent output. -->

**My view**:

The speakers I most engaged with and respected presented a pragmatic view, understanding that complex customer requirements, strategic requirements, and a need for understanding (e.g. how does the code work, what assumptions are we making, can I explain this to a customer) point towards an agentic setup where a human is the “driver”, utilising agents to perform tasks and generate code as a partner, where the human can provide customer understanding, question assumptions, and retain knowledge and insight developed to present to and discuss with customers.

#### Data Science and ML Engineering

I think as a data scientist, AI researcher or ML engineers, there are perhaps some things I would pull out from the talks:
- High quality, pragmatic scientific approach creates quality output. I saw in multiple talks, great examples of skills I see often ignored e.g. [...]
- Agent tools and common store very useful. Should be using agents for [...]
- A small amount of time spent optimisation for foundational models and large training runs can save lots of time and money


### For Teams and Engineering Leads

<!-- TODO: Add team-level guidance such as pilot selection, success metrics, review/guardrails, and how to share what works. -->

However, across all of these engineering leaders, some common themes around AI adoption appeared very regularly:
- **Roll out slowly**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings to those throughout the company and in other teams.
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best.
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g What context do we need to provide to the agents? What skills and tools do the agents need have access to to perform their task? How do we ensure this fits into our teams ways of working?
- **Reusable skills and tooling**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful.


### For Strategy and Leadership

<!-- TODO: Add company-level decisions: build vs buy, cost controls, where human-in-the-loop is mandatory, and quantum readiness. -->

I think AWS sometimes misunderstand engineering in industry (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no sensitive use-cases). For software engineering in more complex environments, and for data scientists and researchers, retaining deep knowledge of the code, being able to explain what it is doing, and being able to validate any assumptions made is extremely important. For this reason I think the correct solution for us is slightly different. It is also worth remembering AWS also have a vested interest in complex multi-agent software factories, as this is this best way for them to spin up costs and ensure customers lose track of spend!

- Quantum: Should be thinking about this and how this will influence out specific industry, and getting ourselves “quantum-ready”
- 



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
