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

The big theme of the conference was obviously agentic AI and coding. In fact I’d be surprised if any of the talks *didn’t* mention this, at least in passing. I did some analysis of historical talks to see how different keywords and topics compared to previous years — I won’t post all plots and analysis I explored, but have pasted a few simple plots below which capture some of the main themes. In summary it seems AWS is currently less focused on getting people *to* the cloud (since attendees are now hopefully already bought transitioned), and is more focused on convincing customer to actually start utilising these tools and services in anger.

<figure class="word-trend-grid">
  <img src="images/words/agents.png" alt="Frequency of the word 'agents' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/agentcore.png" alt="Frequency of the word 'agentcore' in AWS re:Invent abstracts, 2024-2026">
  <img src="images/words/cloud.png" alt="Frequency of the word 'cloud' in AWS re:Invent abstracts, 2024-2026">
  <figcaption>Usage of the words "agents", "agentcore" and "cloud" within AWS re:Invent abstracts over 2024-2026 (earlier years abstracts not evailable). Agent-related terms rise sharply while mentions of the cloud fall, which I would propose captures the shift in focus from infrastructure and getting customers to the cloud and towards utilising these agentic and AI-based services.</figcaption>
</figure>

The talks I chose to attend were naturally biased towards my interests as a data scientist / researcher, but I also made sure I attended talks to get an understanding of how teams are utilising agentic coding methods and how businesses have adapted to this way of working. Hopefully many of these learnings will have relevance to a range of individuals (not just data scientists).

Below, I have broken down the talks I attended into a few main categories:
- Agents & Agentic Engineering
- Bespoke AI for Customer Problems (i.e. data science and research)
- Quantum Computing

I have focused just on the talks themselves, and the learnings are presented later, in section [ADD LINK]

### Agents & Agentic Engineering

I made an effort to try and capture the sentiment of the industry around agentic coding along with any learnings from teams who had been through this process. This first talk [[ADD LINK TO DISCUSSION TALK] I went to on this topic was great — it involved an open discussion and Q&A between two experiences engineering leaders. There was a lot of interesting pragmatic discussion here about how they have moved classical software engineering teams towards agentic coding, and how they had to change their team shape and build up common sets of tools. I enjoyed this talk, since speakers were very pragmatic, less hype-driven, and clearly had experience of real project teams working in complex customer environments.

I also attended a second talk [ADD LINK] around this topic, which turned out to be more of an *AWS Kiro Crew* demonstration, although they noted that learnings should apply to other agentic frameworks. This talk was much more pushing people to adopt software-factory-style practices, where agents are not just completing tickets, but also reviewing PRs, deciding what features need to be implemented, and planning out sprints (effectively automating the whole process). There were some good learnings from this, however I’m not sure this is a great fit for our industry.

I spoke to a large number of other people around the conference (we had to queue up for 1h for all talks so there was plenty of time to chat), where I saw a wide spectrum of adoption, with some companies having fully embraced agentic coding, and some still at the beginning of this process (normally in more closely regulated industries).

### Bespoke AI for Customer Problems 

I naturally was very interested in talks where customers had applied novel or bespoke elements of AI, statistics, maths and ML to solve complex real-world problems. This sits probably slightly outside of re:Invent’s focus as a mostly engineering-focused event, but there were a few very interesting talks in this area, many from internal AWS researchers collaborating with academic researchers and industries.

Mastercard presented a very interesting summary [ADD LINK] of how they had build a bespoke foundational model to understand account transactions and learn abstract representations of payments (e.g. coffee chop purchase, gym payment, airline ticket…) which could be used downstream for predicting fraudulent transactions, accounts categories, and understanding activity of individuals (e.g. is this person likely going on holiday, based on their transactions?). A good demonstration of where “foundational” models can add value and help centralise industry models.

There was also a talk from Diligent Robotics who build (“Moxi”)[https://www.diligentrobots.com/moxi] — an autonomous robot which can open doors and deliver hospital equipment and supplies throughout the hospital. They described a 10 week research project building "word models” ([ADD SUPER SHORT DESCRIPTION OF WHAT THESE ARE]), talking through their modelling steps, optimisation, troubleshooting and lessons learned. This talk, along with the Mastercard presentation were great examples of how a pragmatic scientific approach to data science and modelling help build models which add value in production (and don’t just sit on the shelf).

AWS presented a couple of more research-focused talks from their internal researchers. For example a discussion of how they have applied preference modelling to their LLM output [INSERT SHORT SUMMARY OF THIS TALK IN MY WRITING STYLE ALSO LINK TO TALK]. I also went to a different talk around how they have used "neurosymbolic AI” as part of AWS green light [INSERT SHORT SUMMARY OF THIS TALK IN MY WRITING STYLE ALSO LINK TO TALK]. This was interesting, however I think there are still some potential concerns and would think of AWS green light as something to catch *most instances* of agents misbehaving, but not a full-proof solution.

### Quantum Computing

Another theme I saw across a few talks was quantum computing. This was definitely a small minority of all talks (perhaps ~10 out of 2000), however feels like it will become increasingly important topic over the next 5 years. I went to two talks on this topic which were from the same research team. The first [LINK TO THIS TALK] drew a parallel between classical and quantum computing, outlining classic error correction (e.g. how do we understand if bits have been flipped within computers or communications?), and how we can apply related (slightly more complex) methods to the quantum world to correct for errors in quantum computers, for which are a big blocker at the moment.

The second talk [LINK TO TALK] covered some of the same topics, but then went on to explain how building "digital twins” of these computers and applying [??? ADD COUPLE OF WORDS HERE] can help us understand the distribution of errors and help [??? ADD COUPLE OF WORDS HERE]. Another good demonstration of how researchers are slowly working through some of the software and mathematical bottlenecks (alongside the people who are solving the hardware challenges).

Quantum secure encryption was another relevant topic (although I wasn’t able to go to any talks on this), where [VERY SHORT SUMMARY OF THIS]. Many companies predict so-called "Q-day” ([VERY SHORT FEW WORLD SUMMARY OF THIS]) will occur in roughly the next 5 years [FIND A COUPLE OF SOURCE OF EVIDENCE TO LINK HERE], so we clearly need to start thinking about real-world impact and uses of quantum computers before they start becoming viable for solving real problems.


## Learnings

These are my suggested learnings, based on the talks I attended, and the conversations I had throughout the week. I’m sure other attendees might have other useful learnings.

<p class="learnings-nav"><strong>Jump to:</strong> <a href="#for-data-scientists-and-ml-engineers">Data scientists and ML engineers</a> · <a href="#for-engineering-and-engineering-strategy">Engineering and engineering strategy</a> · <a href="#future-outlook">Future outlook</a> · <a href="#interesting-ideas-for-research">Interesting ideas for research</a></p>

<div class="learnings" markdown="1">

### For data scientists and ML engineers
As a data scientist and researcher, there are a few things I would propose we should learn from the talks I saw, some of which I will certainly be seeing how I can adopt in future projects.
- **Good quality scientific exploration produces the most useful outputs**: We saw across many talks some great examples of how a good quality scientific methodology produces quality output. By this, I mean things such as: making sure you **start simple**, building understanding before jumping in to maximum complexity, exploring the solution via a **thoughtful and scientific** approach (building understanding and trust for each part of the solution), **evaluating methods properly** and with careful consideration of the real use-cases (not just picking some off-the-shelf metrics and optimising). I believe this are the kind of things which differentiate useful data science output from poorly-performing PoCs which sit on the shelf and fail to be ever brought into production.
- **A small amount of profiling can save a lot of time**: A small amount of time spent optimisation engineering elements (e.g. analysing GPU usage, latency, memory) for large training runs or pipelines can save time in the long run (e.g. faster training, easier scaling, smaller compute costs), although I do note that this should be balanced with making sure we are still spending most of the time thinking about solving the *real problem* (not pure engineering and architecture).
- **Agents for data science and ML**: We *should* be utilising AI and Agent tools for projects to improve out efficiency and deliver more customer value, however we need to be careful about making sure the human is still in the loop and we do not end up producing worse output as a result (see below).

### For engineering and engineering strategy *(I.e. Agentic coding strategy)*

The speakers I most engaged with and respected presented a pragmatic view, understanding that in many real-world industries, we have to deal with complex requirements, present, explain and discuss complex elements of the codebase with customers, and take into account domain knowledge not easy to access by an agent. This points towards an agentic workflow where agents are writing the code and perhaps even performing some reviews, however a human is still there to provide customer understanding, build deep knowledge of the inner workings of the project, question assumptions, and present back to customers. I think a few learnings which were also supported by many speakers include:
- **Roll out slowly with champions**: Start with 1 or 2 teams or individuals who can make mistakes and establish practices, demonstrate value, and share the learnings to those throughout the company and in other teams.
- **Increase automation gradually**: Do not fully automate all elements of the engineering pipeline from the beginning, but rather gradually automate elements and learn what works and what doesn’t, and what balance of automation vs human decision works best.
- **Take time establishing the framework**: The agent setup and workflow is much more important than the specific models or harness used. E.g What context do we need to provide to the agents? What skills and tools do the agents need have access to to perform their task? How do we ensure this fits into our teams ways of working?
- **Build shared standards and a central capabilities repo; avoid fragmentation**: Build centralised repos for useful skills, tools, context and workflows within teams or projects. Requirements will not be the same across all teams, however building centralised hubs for agents can be extremely useful. (MCP, skills marketplace).
- **Tests are more important than ever**: We should be thinking carefully about what tests or evals we require and should be deeply involved in this process. This is a great way of building confidence that code is working as expected.
- **Retain codebase knowledge, even though agents write the code**: A quote that was discussed (which I fully agreed with) was — “If you were woken up in the middle of the night by the CEO and asked ‘How does this component work?’ you should be able to answer.”

I think AWS engineers perhaps sometimes misunderstand some elements of engineering in industry (e.g. they typically work on brand new projects, have access to all cloud services, no legacy code, no complex policy requirements, well-understood requirements, little customer interaction, no sensitive use-cases). Since consulting as part of the engineering role will become increasingly important, we need to make sure we are striking the balance between gaining efficiency and improvements in code quality, while retaining knowledge and ensuring we are not outputting "slop”. (Cynically, I would also say AWS have a slightly vested interest in everyone using complex multi-agent software factories, as this is a great way for customers to spin up costs and ensure customers lose track of spend!)

### Future Outlook & Strategy

I could of other things I thought were worth bringing out:
- **Start post-quantum cryptography migration now**: Because attackers can record encrypted traffic now and decrypt it once capable hardware exists, organisations holding sensitive data should migrate to post-quantum cryptography now. If we assume viable quantum computers are arriving in around 5 years, we should also start thinking about how this might affect elements of our industry in other ways too.
- **Physical AI and world models**: These will likely become very important within the next decade. In fact whilst visiting San Francisco and Las Vegas I took multiple self driving car journeys (Waymo), which I presume apply many related methods. These were extremely impressive (minus a couple of slightly dodgy decisions) and we will clearly see these kinds of models move from PoC to real-world use very soon. Can we think of any areas where physical and AI and world models might be useful in out industry?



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
