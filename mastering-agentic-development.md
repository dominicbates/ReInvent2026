---
layout: page
title: "Mastering agentic development: skills, custom agents, and steering"
---

## Intro

This was a talk from the AWS developer agent and experience team, which sits under the Kiro family of tools. It goes beyond one-off prompts to look at shaping how agents work: reusable skills that encode a team's know-how, custom agents scoped to a specific job, and autonomy in the "outer loop" of the software lifecycle, orchestrated by a "captain" agent. There was a live demo in Kiro and Kiro Crew. A summary of the main elements and learnings is presented below.

## Talk Summary

### From inner loop to outer loop

The Kiro family covers Kiro CLI (agent development from the terminal), Kiro IDE (a VS Code-based agentic coding tool) and Kiro Crew (an agent workspace for long-running, scheduled and recurring agents that do unattended work).

The framing was the software development lifecycle: plan, design, build, test, deploy, operate. Lots of people already use AI to build and test, and some use it in design, but plan, deploy and operate remain very human-driven because those stages were designed before agents existed.

The **inner loop** is the specific agent doing the work in each execution. The **outer loop** is everything after `git push`: how agents are set up to run quality gates, security gates and other checks autonomously.

<figure class="talk-image">
  <img loading="lazy" src="images/mastering-agentic-development/image1.jpg" alt="The inner and outer agent loops and their tasks">
  <figcaption>The inner and outer agent loops and their tasks.</figcaption>
</figure>

### Team capabilities: skills, custom agents and bots

A skill is know-how for an agent, enough for it to complete "one unit of work". The question is what counts as a useful skill versus noise. With three skills, misfires are low. With forty, an autonomous agent has to decide what to use, so descriptions become extremely important: think of descriptions as indexes in a database. Clear descriptions stop skills stepping on each other and stop the agent being unsure what it needs to do. Focus on the boundaries of each skill, and audit every skill you have.

Custom agents should not be built as an "ego that can do everything". A custom agent is an agent with a persona, a defined and scoped toolset, and a well-defined unit of work to do at a specific point in time. Bots, meanwhile, are persistent, long-running, goal-oriented agents (definable in Kiro Crew): give them a goal and they start working towards it.

The outer loop needs a centralised place to organise all of this. In the demo, a capabilities repo defined the team's way of working across different phases, shared across the lifecycle and improved over time. They created an app called "bingo" (git repo, tool, Docker, etc.) alongside a capabilities repo. Once you have a loop, you can improve it over time.

<figure class="talk-image">
  <img loading="lazy" src="images/mastering-agentic-development/image2.jpg" alt="A centralised GitHub repo containing skills, tools, MCP servers and context">
  <figcaption>A centralised capabilities repo holding skills, tools, MCP servers and context.</figcaption>
</figure>

### Autonomy in the outer loop: the captain

More autonomy in the outer loop needs something to orchestrate across all the pieces: "the captain", which is itself an agent. The captain syncs, triages, reviews, assigns, escalates and records, and it can escalate to a human.

In the live demo, Kiro Crew ran on a remote EC2 dev host, 24/7, doing work while you sleep. The captain checks regularly (as often as once a minute) for work that needs doing and decides whether someone needs to be notified. On-call juniors make sure the product is working, and when the on-call engineer comes in they check that everything the captain is doing is what the team wants. It handled around 2,500 PRs.

There is one captain per dev team. A team is responsible for one or more repos and creates a capabilities repo for its workflow, with a way for issues to come in (Jira or GitHub) and access to tools like Slack. This is very classic software-engineering focused.

<figure class="talk-image">
  <img loading="lazy" src="images/mastering-agentic-development/image3.jpg" alt="The captain's tasks: sync, triage, review, assign, escalate and record">
  <figcaption>The captain's tasks: sync, triage, review, assign, escalate and record.</figcaption>
</figure>

In the demo, the implementer submitted a PR and categorised it as low risk. The captain kicked off a reviewer, using different model families for review and implementation (Claude versus OpenAI).

### Improving the loop and key takeaways

The loop can improve over time by learning from the inner loop and from retries. Their headline takeaways were that the outer loop is the key next frontier, with "software factories" arriving in 2027; to start small and simple; and to invest in team capabilities.

<figure class="talk-image">
  <img loading="lazy" src="images/mastering-agentic-development/image4.jpg" alt="The team's key takeaways">
  <figcaption>The team's key takeaways.</figcaption>
</figure>

### Q&amp;A

The team had not yet tried this on a model repo. On where the rule for the captain deciding something is "safe to implement" is defined, the answer was the capabilities repo, starting with an initial simple loop. When I asked afterwards how a data scientist should use this while retaining knowledge of what the code is doing and communicating assumptions back to customers, the suggestion was better agent descriptions and the outer loop providing enough context, plus rules that make agents push back when there is not enough information or when a complex decision is needed.

## Suggested Learnings (Dom)

- **Built for a different kind of engineering team.** This is built for massive, classic software engineering teams working on large products with very little direct customer interaction, where they just complete tickets and respond to requests without having to think about strategy, assumptions, or how to communicate with customers. As a data scientist / ML engineer, we need to understand the codebase, the decisions made and the assumptions the model may not have context of, and be able to communicate this back to the customer. This will not work. There is also likely bias in AWS wanting you to spin up costs and have agents running 24/7, so there is definitely some vested interest. A good example was when someone asked where the rule defining what the captain considers "safe" is defined, and the speaker did not seem to know the answer.

- **A narrow view of complex industries.** AWS engineers seem to struggle to understand the complexities of seeking full automation for teams and individuals undertaking research roles, working in highly regulated industries, companies with complex legacy codebases, and roles requiring communication and consulting (where the codebase is not the only deliverable, but also the understanding). In these roles we have other constraints they do not seem to understand well.

- **A central hub is the useful takeaway.** Something I can take away as a data scientist is having an organised, central hub for agents and skills. Even if this is a personal repo or a team-specific repo, this is probably a good idea and a good way to organise agents: perhaps a research and planning agent and an implementation agent, along with a hub of skills with *clear definitions*.

- **Target the inner loop.** I think we should be targeting making the "inner loop" work well, and being the "driver" and decision maker, but utilising agents to help plan, think, explain, and write specific, well-understood functions and components.

---

[Back to the homepage](index.md)
