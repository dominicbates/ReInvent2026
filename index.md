---
layout: home
title: "re:Invent Blog"
---

This blog summarises some of my experiences and learnings at AWS re:Invent 2026.  I have I have written up summaries of each talk, along with some pictures and tried to extract key learnings from each one. I.e. what can we take from this as data scientists / ML engineers or AI strategists?

## 1. What is AWS re:Invent?

AWS re:Invent is Amazon's annual conference, with 60,000 people descending on Vegas for more than 2,000 talks across five days and five venues. Historically it focused on core cloud infrastructure (compute, storage, databases and networking), but has grown significantly in size recently, and has become a showcase for Amazons latests announcements, with generative AI, agents and managed AI services being a clear focus in recent years.

<figure class="home-logo">
  <img src="images/image1.jpeg" alt="AWS logo">
</figure>

Attendees are a mixture of software engineers, ML/AI engineers and leaders and managers of data-centric and engineering teams. There are a *small* number of fellow data scientists and academic researchers, however the focus is definitely more engineering. I met people from a wide range of industries (public sector, finance, healthcare, startups and large consumer brands) and from a wide Lots of people are from the US, as expected, but there are also large number of people from India, Japan and the UK (amongst many other European countries and the Americas).

In general it has been a great way to meet other people across vastly different industries, understand the sentiment of others in the field, and gain an understand of what AI companies and researchers are focusing on in 2026/27.

## 2. Key themes

{ANALYSIS OF KEYWORDS}

- Agentic coding, agents and software factories
- Services announcements and marketing (AKA please spin up some costs for us)
- Quantum

## 3. Talks

## 4. Learnings for Us

### 4.1 Agentic Coding (A Pragmatic View)

Within speakers and attendees of the conference (and even within AWS engineers), I saw a dramatic spectrum of sentiment towards agentic coding, with some individuals  proposing that fully-automated software factories are the future (e.g. via Kiro Crew), with little human intervention, and some more pragmatic in their approach, suggesting we need a balance of agentic automation *along with* human guidance.

However, across all of these engineering leaders, some common themes around AI adoption appeared very regularly:
- **Roll out slowly**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings to those throughout the company and in other teams.
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best.
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g What context do we need to provide to the agents? What skills and tools do the agents need have access to to perform their task? How do we ensure this fits into our teams ways of working?
- **Reusable skills and agents**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful.

My view:

The speakers I most engaged with and respected presented a pragmatic view, understanding that complex customer requirements, strategic requirements, and a need for understanding (e.g. how does the code work, what assumptions are we making, can I explain this to a customer) point towards an agentic setup where a human is the “driver”, utilising agents to perform tasks and generate code as a partner, where the human can provide customer understanding, question assumptions, and retain knowledge and insight developed to present to and discuss with customers.

I think the AWS misunderstand some of industry coding (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no unwritten down industry/domain knowledge). For software engineering within more complex environments, and for data scientists and researchers, retaining deep knowledge of the code, being able to explain what it is doing, and being able to validate any assumptions made against domain understanding is extremely important. For this reason I think the correct solution is quite different, and, at least for the moment, should require. AWS also have a vested interest in complex multi-agent software factories, as this is this best way to spin up costs and ensure customers lose track of spend, so worth taking this into account.

## 4.2 Data Science and ML Engineering Learnings

I think as a data scientist, AI researcher or ML engineers, there are perhaps some things I would pull out from the talks:
- High quality, pragmatic scientific approach creates quality output. I saw in multiple talks, great examples of skills I see often ignored e.g. [...]
- Agent tools and common store very useful. Should be using agents for [...]
- A small amount of time spent optimisation for foundational models and large training runs can save lots of time and money


### 4.3 Strategy and Future

- Quantum: Should be thinking about this and how this will influence out specific industry, and getting ourselves “quantum-ready”
- 


## 5. All Talks

This is not an exhaustive list of all the talks (there were also keynotes and other discussions), but I have included summaries of the ones I found most interesting and where there are potential learnings.

### Day 1

- [Modeling Human Preference: Pairwise Battles to Agentic Systems](human-preference.md)
- [Mastercard: Training a large transaction model on billions of transactions](large-transaction-model.md)
- [In-Country HPC: How TGS processes seismic data on AWS Brazil](seismic-data-brazil.md)

### Day 2

- [How AI agents are changing the way engineering teams work](agentic-coding.md)

### Day 3

- [Quantum Error Correction - Progress, Hardware, and What's Next](quantum-error-correction.md)
- [World models for indoor robots: what breaks and why](world-models-robots.md)

### Day 4

### Day 5
