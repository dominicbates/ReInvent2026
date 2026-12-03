---
layout: page
title: "How AI agents are changing the way engineering teams work"
---

## Intro

This was a Q&A session between Darko at AWS and Angie Jones, VP of the Agentic AI Foundation and formerly VP of Agentic Engineering at Block. It covers how to drive enterprise-wide agent adoption, how the engineering role is changing, and the practical systems, standards and safeguards needed to get reliable results from agents. A summary of the main elements and learnings is presented below.

<figure class="talk-image">
  <img loading="lazy" src="images/agentic-coding/image1.jpg" alt="The session was an informal Q&amp;A and discussion">
  <figcaption>The session was an informal Q&amp;A and discussion.</figcaption>
</figure>

## Talk Summary

### How did you first experience this shift towards agents?

Angie was working in AI before ChatGPT and led the team at Block that built goose, one of the first open-source AI agents. Her aha moment came when she realised agents could work outside the IDE. With CLI-based agents, you can delegate tasks rather than just tab-complete code, so she began looking at how the engineering organisation could hand work to agents. Darko agreed that the biggest change was giving agents access to tools.

### What does it take to get a whole organisation on board?

This was a mindset shift and a major change-management effort, with plenty of resistance and a belief that it was all hype. Angie used the 1-9-90 rule (1% builders, 9% tinkerers, 90% consumers) and focused on the 1%, rather than trying to convince all 3,500 engineers. She gathered a diverse group of champions from front end, back end, hardware and beyond. One of them embedded an agent into a sprint and finished every ticket early, and stories like that made people curious in a way hype never could. Darko added that champions need to be people with influence who can show real value, not just use the tools.

### How do you get past the hype and the "magic box" idea?

Angie's advice is that you don't need to be hyped, and scepticism is fine. Go in practically, learn what agents can and can't do, and build a system around them, such as skills and an `AGENTS.md` file in the repo, so results are consistent. Darko noted that early failures often come from using agents without knowing how, and that the black-box nature makes the resistance stronger than in past tooling shifts.

### How does the developer role change?

Both agreed that writing code is only part of engineering, alongside understanding the stack, customers, scaling and operations. Engineers move up a level to building agentic systems, where the challenge is getting reliable output from a non-deterministic component. Darko stressed that engineers are decision-makers who orchestrate agents, not proxies who click "accept."

### Will expectations of junior developers change?

Angie saw many companies shutting down junior roles, but she thinks juniors may be the most AI-native people of all. Pairing them with experienced engineers lets each side learn from the other. Darko added that experienced engineers build the "software factory" around agents, with testing pipelines and guardrails so that nothing breaks, and that curiosity remains what makes an engineer.

### What challenges come with building teams that use agents?

Angie named two. The first was fragmentation: Block let everyone choose their own tools and setups, forgetting that software development is a team sport that needs shared standards, skills and MCP servers. The second was losing track of what the codebase is becoming amid so many PRs, especially in open source. Darko linked this to Mitchell Hashimoto's argument that, for sensitive or customer-facing apps, you should be able to explain how things like auth and logging work even if woken in the night. He also described Kiro's open-source project, where every PR is human-approved, supported by enough spec and design context to decide well.

### Did you solve the problem of everyone having different agents and skills?

Yes, by building on open standards. Block created an internal skills marketplace and built many of its own MCP servers. The Agentic AI Foundation now hosts critical standards such as MCP, alongside agent-to-agent protocols, so they work across different types of agents.

### What about the non-determinism of models?

Darko's golden rule is not to use AI when you don't need to. For example, use a linter rather than asking an agent to lint code. Wherever deterministic tools exist, they make systems more robust, and agents should be saved for tasks that need intelligence.

### What are your three tips?

Angie's first tip is Darko's golden rule above. Second, guide agents with skills and instructions rather than leaving everything to the model. Third, invest in evals. Simply asking a model to "write some tests" is a poor substitute, and evals safeguard non-deterministic systems.

### Should we always use the most expensive model?

No. Angie says to pick the model best suited to the job and to think about cost at scale, asking whether a smaller one would do. Darko recommended small decision models, which are fast, cheap to run and useful for prompt routing or application decisions. Angie suggested running evals to compare them against an LLM for your specific case.

### What mistakes do people make with agentic engineering?

Angie's biggest concern is over-reliance on agents, such as companies assuming they can lay off a large share of their engineers, when strong engineers are needed more than ever. Darko added that chasing every trend, including Ralph loops, software factories and tokenmaxing, is a fool's errand. It's better to focus on what works and gives customers the best experience.

### What does a successful AI engineering organisation look like?

For Angie, it's one where agents handle the routine work so engineers can focus on the important, difficult problems. That needs guardrails and rich context, including a "world model" of the business, its customers and, at Block, 25,000 repos and how services connect. Speed isn't the point. The real prize is autonomy, with teams able to build features directly for customers and to listen to them closely.

## Suggested Learnings (Dom)

#### 1. Humans stay accountable and in the loop.
If woken up in the middle of the night, *you should* be able to explain how all parts of your application work (auth, logging, data handling) even if agents wrote the code. We should not become people who just hit "accept". Rather we should ensure we retain a clear view of what the codebase and product are becoming.

#### 2. Building a good, bespoke, system around the agent and a positive workflow is key
Consistent results come from a well-defined workflow, along with reusable skills, instructions (e.g. AGENTS.md in the repo), shared MCP servers and open standards. Your setup and workflow should give the agent important knowledge it needs to perform its task, *but also* make sure you are part of the decision-making process and allow you to focus on the most important elements of the process (e.g. high level planning of new features, customers, scalability, requirements etc.)

#### 3. Evals and tests are the safeguard for non-deterministic systems.
Don't just ask a model to "write some tests", as models are weak at this. Use thoughtful evals and tests to compare models, validate agent behaviour and catch problems with the codebase or test whether new features actually work. Being involved in these tests ensures you understand the code and can verify that it does what it is supposed to, even if you did not write every line.

#### Other
- A good setup gives agents a "world model" of the business: services, repos, customers and how they connect.
- The engineering role is moving up a level, not disappearing.
- The most expensive model isn't always needed. Test whether a smaller or lighter model performs well enough, especially at scale.
- Don't use AI where deterministic tools will do. Linting, formatting, validation and routing should use existing tools or small decision models, not an LLM. This is more robust, cheaper and faster.
- Start with a small group of champions, not a mandate. And others will see progress.

---

[Back to the homepage](index.md)
