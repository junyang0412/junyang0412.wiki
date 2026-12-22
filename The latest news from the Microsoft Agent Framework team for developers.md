<!-- source: Clippings/The latest news from the Microsoft Agent Framework team for developers.md -->

← [[Home]] · [[分类 · Clippings]]

---

---
title: "The latest news from the Microsoft Agent Framework team for developers"
source: "https://devblogs.microsoft.com/agent-framework/"
author:
published:
created: 2026-07-13
description: "The latest news from the Microsoft Agent Framework team for developers"
tags:
  - "clippings"
---
## Microsoft Agent Framework

## Latest posts

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/07/03-scaling-its-capabilities.svg)

### Agent Harness: Scaling the claw or harness capabilities

Wes Steyn

Part 3 of Build your own claw and harness with Microsoft Agent Framework. In Part 2 our personal finance assistant learned to work with your data safely: it reads your portfolio, asks before it trades, and remembers what matters across sessions. It's useful - but everything it knows is baked into one prompt, it does its work one step at a time, and it can't reach past the file-access tools to actually reorganize anything. This part makes the claw more capable along four axes: As before, we only supply what makes our agent ours; the harness provides the machinery. Let's take them in turn...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/06/maf-orchestrations-one-dot-oh.webp)

Jul 8, 2026

0

0

### Agent Framework’s Orchestration Patterns Reach 1.0

Evan Mattson

Python's package is now 1.0.0. That puts Microsoft Agent Framework's orchestration layer at 1.0 across Python and.NET. Sequential, concurrent, group chat, handoff, and magentic orchestration are now stable in both SDKs. You can pick the coordination pattern that fits your problem instead of choosing around SDK maturity. Magentic is the best example of why that matters. It is the least hand-wired pattern: you give it a goal, a manager, and a set of specialists, then the manager decides how the team should work. At the workflow layer, Agent Framework lets you build the graph yourself. Executors do the wo...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/07/skills-release-final.webp)

Jul 7, 2026

0

0

### Agent Skills for.NET Is Now Released

Sergey Menshykh

You can now give your.NET agents reusable packages of domain expertise - instructions, reference documents, and scripts they load only when a task needs them - through a stable, production-ready API. Agent Skills for.NET in Microsoft Agent Framework has moved out of experimental preview - the attribute is removed and the API is stable. Teams can build skills, ship them independently, and combine them in any agent, with the governance controls enterprises need before putting agents into production. If you've been following our earlier posts on file-based skills and authoring modes with script execution, ever...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/06/02-working-with-your-data-safely.webp)

Jun 29, 2026

3

2

### Agent Harness: Working with your data, safely

Wes Steyn

Part 2 of Build your own claw and agent harness with Microsoft Agent Framework. In Part 1 we stood up a harness and gave our personal finance assistant its first abilities: a custom tool, web search, and planning. It can talk about the markets - but it can't yet touch your data, and nothing stops it from taking a sensitive action on a whim. This part fixes both, using three abilities that are all included in the harness: As before, we only supply what makes our agent ours; the harness provides the machinery. Let's take the three in turn. Give it your data: file access Our assistant should...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/06/01-meet-your-claw.webp)

Jun 22, 2026

0

3

### Meet your agent harness and claw

Wes Steyn

Part 1 of Build your own claw and agent harness with Microsoft Agent Framework. In the overview we said a "claw" is really just an agent harness: a loop around a model, wired up with tools, planning, memory, and more. In this first post we stand up that loop and give our personal finance assistant its first three abilities: plan. The remarkable part: we get almost all of this for free. Agent Framework's harness bundles function invocation, history persistence, planning, and web search into a single call. We only supply what makes our agent ours - its instructions and its custom tool. Let...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/06/00-build-your-own-claw-overview.webp)

Jun 22, 2026

0

1

### Build your own claw and agent harness with Microsoft Agent Framework

Wes Steyn

What does it take to build your own "claw" - a capable, CLI-style agent that can plan, use tools, remember things, and safely act on your behalf? Coding agents and assistants like these can feel like magic, but underneath they are an agent harness: a loop around a language model wired up with tools, planning, memory, approvals, and observability. In this series we build one from scratch using Microsoft Agent Framework and its batteries-included harness, demonstrating both.NET and Python, side by side. The series Everything is grounded in runnable samples that live in the repository, so you can follow alon...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/05/Azure-AI-Foundry-Agent-Framework-Color.webp)

Jun 9, 2026

0

0

### ICYMI: Inside the Microsoft Agent Framework: How we designed a layered SDK

Shawn Henry

In case you missed it, the Command Line blog was launched last week and has a great article (by yours truly) about our SDK design philosophy with Microsoft Agent Framework. Check it out: Inside the Microsoft Agent Framework: How we designed a layered SDK Developers are moving quickly from simple chat-based AI experiences to applications that can reason, use tools, coordinate across systems, and complete multi-step and long-running tasks. The first wave of AI apps proved that large language models could understand intent and generate content through patterns like completions, retrieval-augmented g...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/05/Azure-AI-Foundry-Agent-Framework-Color.webp)

Jun 3, 2026

0

0

### Microsoft Agent Framework at BUILD 2026: Agent Harness, Hosted Agents, CodeAct, and more

Shawn Henry

Microsoft Agent Framework at BUILD 2026: Agent Harness, Hosted Agents, CodeAct, and more BUILD 2026 is underway, and the Microsoft Agent Framework team have a round-up of exciting announcements! Microsoft Agent Framework (MAF) is our open-source SDK and runtime for building AI agents and multi-agent workflows, with the same concepts and APIs across.NET and Python. It gives you a clean programming model - chat clients, tools, MCP integrations, context providers, middleware, and multi-step workflows - so you can focus on agent logic instead of plumbing. MAF reached 1.0 GA on April 2, 2026, bringing the conver...

![](https://devblogs.microsoft.com/agent-framework/wp-content/uploads/sites/78/2026/05/Screenshot-2026-05-30-222939.webp)

May 31, 2026

0

0

### Microsoft Agent Framework at BUILD 2026

Shawn Henry

BUILD 2026 begins on Tuesday, June 2, and there will be tons of exciting announcements from the Microsoft Agent Framework team, Microsoft Foundry, and all things Microsoft AI. If you're traveling to San Francisco for BUILD, be sure to stop by the Microsoft Foundry booths to chat with folks from the Agent Framework team - there'll be stickers! If you can't make it to SF, you can still register online and check out the great sessions: Register for Microsoft Build Looking for sessions with Microsoft Agent Framework to watch online? Start with these breakout sessions. Times are shown in Pacific time; ch...