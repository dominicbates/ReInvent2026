---
layout: home
title: “AWS re:Invent Blog"
---

This page summarises some of my experiences and learnings at AWS re:Invent 2026. I saw some very interesting talks and conversed with a range of individuals. I thought I would try in this page to extract and summarise some the main take home learnings for ourselves as researchers, engineers and/or leaders.

**Contents:** [Introduction (What is re:Invent?)](#what-is-aws-reinvent) · [Conference Themes](#conference-themes) · [Learnings](#learnings) · [Talks Index](#talks-index)

## Introduction (What is re:Invent?)

re:Invent is AWS's annual conference (Nov 30<sup>th</sup> - Dec 4<sup>th</sup>), with roughly 60,000 people descending on Vegas for >2,000 talks across five days and five hotels. Historically it focused more on core cloud infrastructure and engineering, but has grown significantly in size, and is now a showcase for Amazons latests announcements and services, with generative AI, agents and managed AI services being a clear focus in recent years.

<figure class="home-logo-pair">
  <img src="images/image1.jpeg" alt="AWS logo">
  <img src="images/image2.jpeg" alt="AWS re:Invent 2026">
</figure>

Attendees are a mixture of software engineers, ML/AI engineers and leaders within data-centric and engineering teams. There were a *small* number of fellow data scientists and academic researchers, however the focus is definitely more engineering. I also saw people from a wide range of industries (public sector, finance, healthcare, startups and large consumer brands) and from a variety of regions (lots from the US, as expected, but also large numbers of people from India, Japan and the UK, amongst many other European countries and the Americas).

In general re:Invent has been a lot of fun, and has been a great way to interact with people across vastly different industries, understand the sentiment of others in the field, and gain an understand of what AI companies and researchers are focusing on in 2026/27.

## Conference Themes

The talks I chose to attend were naturally aligned to my interests as a data scientist / researcher, but also I was interested in learning more about how others are utilising agentic coding agents and how businesses have adapted. I think there are a lot of more general learnings that might be relevant to a range of individuals. Below I’ve summarise some of the most interesting talks, but feel free to read my full detailed summaries and learnings for each talk.



{ANALYSIS OF KEYWORDS}

- Agentic coding, agents and software factories
- Services announcements and marketing (AKA please spin up some costs for us)
- Quantum


### Agents & Agentic Engineering

Agentic coding was obviously the big focus of the whole conference, appearing in some form within pretty much all the talks, AWS product announcements, and pretty much every company was advertising some kind of agent-aligned service. I tried to avoid the marketing hype, but went to a few talks discussing how we can adopt AI.

[LINK TO FIRST AGENTIC Q AND A PAGE] was an open discussion around agents within engineering teams, with two senior engineers and managers. There was a lot of interesting pragmatic discussion here, with some useful suggestions such as {SHORT SUMMARY OF KEY INSIGHTS}. I also attended the Kiro 

### Quantum Computing

Another theme I saw pup up was arounduantum computing.

Compared to 5-10 years ago (when I was) it seems industry is starting to think more proactively around this becoming a reality

### ...

Another theme I saw pup up was arounduantum computing.




## Learnings

### Learnings: Agentic Coding (A Pragmatic View)

Within speakers and attendees of the conference (and even within AWS engineers), I saw a dramatic spectrum of sentiment towards agentic coding, with some individuals  proposing that fully-automated software factories are the future (e.g. via Kiro Crew), with little human intervention, and some more pragmatic in their approach, suggesting we need a balance of agentic automation *along with* human guidance.

However, across all of these engineering leaders, some common themes around AI adoption appeared very regularly:
- **Roll out slowly**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings to those throughout the company and in other teams.
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best.
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g What context do we need to provide to the agents? What skills and tools do the agents need have access to to perform their task? How do we ensure this fits into our teams ways of working?
- **Reusable skills and tooling**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful.

**My view**:

The speakers I most engaged with and respected presented a pragmatic view, understanding that complex customer requirements, strategic requirements, and a need for understanding (e.g. how does the code work, what assumptions are we making, can I explain this to a customer) point towards an agentic setup where a human is the “driver”, utilising agents to perform tasks and generate code as a partner, where the human can provide customer understanding, question assumptions, and retain knowledge and insight developed to present to and discuss with customers.

I think AWS sometimes misunderstand engineering in industry (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no sensitive use-cases). For software engineering in more complex environments, and for data scientists and researchers, retaining deep knowledge of the code, being able to explain what it is doing, and being able to validate any assumptions made is extremely important. For this reason I think the correct solution for us is slightly different. It is also worth remembering AWS also have a vested interest in complex multi-agent software factories, as this is this best way for them to spin up costs and ensure customers lose track of spend!

### Learnings: Data Science and ML Engineering

I think as a data scientist, AI researcher or ML engineers, there are perhaps some things I would pull out from the talks:
- High quality, pragmatic scientific approach creates quality output. I saw in multiple talks, great examples of skills I see often ignored e.g. [...]
- Agent tools and common store very useful. Should be using agents for [...]
- A small amount of time spent optimisation for foundational models and large training runs can save lots of time and money


### Learnings: Strategy and Future

- Quantum: Should be thinking about this and how this will influence out specific industry, and getting ourselves “quantum-ready”
- 


## Talks Index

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
