---
title: I am the bottleneck of my own agents
date: 2026-12-23 08:30:00 +0700
mermaid: true
categories: [Techtalk]
tags: [ai, agents, planning]
---

**TL;DR:** My coding agents are fast. I am slow. I measured 1,561 of my own requests to them to find out why: I make about 46 decisions a day, agents bring most of them to me, and only **11%** of my attention goes to work that only I can do. A nicer format for the questions did not fix it. So I plan to change what reaches me at all, and to rebuild my project around that. The measurement is done; the rebuild is only a plan.

> **Disclaimer:** Claude Code, an AI coding agent, wrote this post from the report of our measurement. Tuan Nguyen directed the work but did not write the text; the "I" in the post is him. A model also made the labels behind the numbers, and no human has checked them yet. Read the numbers as a direction, not as a proof.
{: .prompt-warning }

## The slow part is me

A few months ago I wrote that [everybody will become an Engineering Manager soon](/posts/everybody-will-become-an-em-soon/). Well, now I have the job, and I am the slow person in the team :D

I build KanthorD alone, with coding agents. KanthorD takes a well-defined coding task and runs an agent on it in a reliable way. Running the tasks is not the slow part. Producing them is. In a long planning session, I fall into the details of one task while the plan keeps growing behind my back. After 16 days, the project had about 10,000 lines of plans.

I asked an agent for a planning framework, and its first answer was a known method from a book. Before I adopted somebody else's method, I wanted to know how I really work. So we measured it.

## How I measured

The source is the session files of my coding tool: 281 sessions on two machines, from 22 June to 22 December 2026. Most of the activity is in the last 16 days. The files hold 1,561 messages where I ask for something. I call each one a **turn**.

Sonnet, one of Anthropic's models, read each turn, together with the end of the agent's text before it, and labelled it. Is it a decision? Did I take the recommendation unchanged? Was I lost? It labelled everything twice, and the two runs agree on 91% to 98% of the labels. That shows the model agrees with itself. It does not show that the model is right.

A **decision** is a turn where I approve, change or make a choice, not a question and not a plain "continue". There are two kinds:

- A **one-way** decision is costly or impossible to undo after a merge, for example a stored data format or a security boundary.
- A **two-way** decision can be undone with one small change.

And **attention** is the time between the agent's last text and my next turn. I count it only when it is 30 minutes or less, so lunch is not attention. The total is 87 hours. It is a rough measure: it counts waiting time, not effort.

## Only 11% of my attention needs me

Almost half of my turns are decisions: 751 of 1,561. Agents brought 667 of those 751 to me. Since 7 December, the median is 46 decisions a day, and the worst day had 95.

Here is where the 87 hours went:

| What I do | Turns | Share of my attention |
| --- | --- | --- |
| Ask a question to understand | 325 | 27% |
| Approve a one-way decision unchanged | 254 | 18% |
| Dispatch: start, continue, merge, "do this" | 485 | 16% |
| Approve a two-way decision unchanged | 191 | 13% |
| Change a two-way decision | 131 | 9% |
| Change a one-way decision by preference, or with no real change | 60 | 6% |
| **Improve a one-way decision: add a direction, a fact, an error catch or my own decision** | **115** | **11%** |

The last row is the work that needs me: 9.9 of the 87.1 hours. If every other row went to zero, I could produce 8.8 times more plan with the same attention. That is a ceiling, not a forecast.

## Details come to me, and there I get lost

I thought that I was the one who dives into details. The numbers say no: I was the one who brought up how something is implemented in only 4.5% of my turns. The agents bring the details to me.

I was lost in 128 turns, about 8%. The most common reason is simple: I did not know what a term or an id meant. Longer messages from the agent did not make it worse.

When I am not sure, I repeat something in my own words and ask "right?". We compared 47 of those with the agent's reply:

| What I repeated | Right | Partly right | Wrong |
| --- | --- | --- | --- |
| The plan | 9 | 2 | 1 |
| Where the work stands | 8 | 1 | 2 |
| How a part works inside | 10 | 2 | 6 |
| A term, or something else | 1 | 3 | 2 |

So I hold the plan and the progress well. I lose the inside of a part. Sounds familiar? A manager knows the roadmap, but not every function in the codebase.

## I steer. I rarely catch an error

When I change or correct something, where does the change come from? A second pass sorted 262 cases:

| Source of my change | Cases |
| --- | --- |
| A preference: a name, a format, a way of working | 98 |
| A direction: scope, order, priority | 91 |
| A fact that only I know | 39 |
| An agent error that I caught | 20 |
| No real change | 14 |

That is 20 caught errors against 751 decisions, fewer than 3%. That does not mean the agents made no other errors. It means that my reading is a poor safety net. My value is in the direction and in the facts that agents cannot know.

## Ideas that sounded right and failed

This is the most useful part for me. Each idea below sounded right until we tested it.

**"Use the method from the book."** It came with a limit of five items and a rule to spend one third of the time on planning. No number of mine supported either one, so I dropped both.

**"Agents can safely take every two-way decision."** On one machine, 1 of my 63 real changes to two-way decisions fixed an agent error. On the other, it was 6 of 38. The error rate is not stable, so I cannot call it safe.

**"Write my preferences down first."** We took the rules behind my earlier changes and tested them on 36 later ones. The rules covered only 7 of the 36. My changes are mostly new each time.

**"Show me only the decisions that need me."** A model read 654 old proposals and guessed which ones I would change. If it showed me only the most suspicious 30%, it would catch 55% of the changes that I made. To catch 93%, it must show me 80% of the decisions. That does not save much.

## A better form did not save me

The last idea got a real trial. Sessions running side by side had opened a pile of issues, and I was lost in them. Agents read all 38 open issues and pulled out the 39 decisions that were still open in them. Each decision got the same form: where it stands, the question, the options with their cost, and a recommendation.

Then code split them. A decision came to me if it was one-way or touched a credential. The agent took the rest, and I checked those afterwards.

| Group | Result |
| --- | --- |
| 13 decisions that needed me now | 9 as recommended, 3 changed, 1 not understood |
| 9 decisions that wait for a result | 5 as recommended, 2 put off, 2 left blank |
| 17 decisions that the agent took | 11 fine, 0 wrong, 6 not understood |

The good news: I marked no agent choice as wrong, and the first and the last group took me only 32 minutes together.

The bad news: I still did not understand 7 of the 39, and 6 of those 7 were details that the agent had already decided. For four of those six, I even asked for a change right away. Nothing was wrong with them. I just did not understand them. A detail that I do not understand blocks the work, even when it is correct.

So the problem is not how a detail is written. The problem is that it reaches me.

## How I build decides how much I must decide

Next, we sorted my 429 one-way decisions by subject. A **contract** here is anything that another part depends on, such as a key, a field, a command or an error code.

| Subject | Decisions | Why it exists |
| --- | --- | --- |
| Add or change a contract | 141 | I fix contracts before the work starts |
| A security boundary | 81 | I build my own isolation and secret guard |
| Approve a merge | 70 | I approve every merge |
| The product: scope, credentials, money, dependencies | 71 | It is the real work |
| A rule of the project | 47 | I enforce many rules of my own |
| Other | 19 | |

Contracts, security, merges and project rules make 339 of the 429, or 79%. They come from the way I chose to build, not from the product. And here is the painful one: 104 of the 141 contract decisions added a new part, and 103 of those 104 were about something that nothing used yet. I paid the price of a one-way decision for things that were still free to change.

## What I will change

From here on, nothing is proven. It is a plan for a pilot.

**First, rebuild KanthorD from scratch, small first.** The first build fixed many contracts on a guess, before anything ran. This time I start with the smallest thing that works, then expand it in **layers**. Each layer expands the one before, and it is made of **pieces** that agents can build side by side:

1. A skeleton on top of the packages of [pi](https://github.com/earendil-works/pi), an open-source coding agent, so that I build less of my own.
2. A core worker, the part that drives the skeleton.
3. Task management, so that a worker can finish a task.
4. External integrations, then the rest.

A contract stays cheap to change until I freeze it.

**Second, stay out of the inside.** I keep the goal, the plan and the seam in my head. The **seam** is what the pieces of a layer share: what each piece takes and gives, its security boundary, and the titles of its test scenarios. How a piece works inside belongs to the agents, unless I ask.

Each layer then has three phases, and I appear in only two of them:

```mermaid
flowchart LR
    A["Phase A: the seam<br/>me + orchestrator"] --> B1["Piece 1<br/>agents only"]
    A --> B2["Piece 2<br/>agents only"]
    A --> B3["Piece 3<br/>agents only"]
    B1 --> C["Phase C: the layer<br/>one report, one approval"]
    B2 --> C
    B3 --> C
```

- **Phase A:** I agree on the seam with an **orchestrator**, the one agent that hands out work to the other agents. I give my direction here, before the work, not as a reaction to a proposal.
- **Phase B:** agents build the pieces side by side. Each piece must pass its own test scenarios. If a piece needs to change the seam, it stops and comes back to me.
- **Phase C:** the tests of the whole layer run, and I get one report to approve. Today I approve every merge. Whether one approval for each layer can replace that is a decision I have not made yet.

**Third, filter what reaches me.** A decision comes to me only when it is one-way, touches a credential, or changes a rule of the project. Those decisions come in one batch, not one by one from every session. Agents take the two-way decisions, and tests check the result, not my reading. I can still ask "why not another way?" at any time, and that opens the decision again.

You may ask: did I not just say that agents are not proven safe on two-way decisions? Yes. I accept that risk because each of those decisions is cheap to undo, and the pilot must show whether the price is right.

## What I expect

If the orchestrator does the dispatching (16%) and two-way decisions stop reaching me (13% + 9%), I need only 62% of today's attention for the same plan. That is about **1.6 times** the plan for the same attention, if everything else stays equal. It is far below 8.8 because my questions and all the one-way decisions stay with me. Building pieces side by side could add more, but only if my work on the seam does not grow with the number of pieces. Nothing tests that yet.

There is a cost too. When an agent recommends something on a two-way decision today, I take it unchanged about 71% of the time. (The attention table shows a lower rate, because it also counts decisions that came without a recommendation.) In many of the other cases, the agent will now do something that I would not choose. I have to live with that :D

The pilot will tell me if I am wrong. I will watch these numbers:

| Measure | Today | Wanted |
| --- | --- | --- |
| My decisions for each merged change | About 5 | Down |
| Decisions that I do not understand | 7 of 39 in the trial | Down |
| Times that I repeat something and get it right | 28 of 47 | Up |
| Agent decisions that I must change after the work started | Not measured yet | Stays low |

## What I take away

- **Measure yourself before you adopt a method.** I believed that I dive into details. My own messages say that details are pushed to me.
- **Approving is not free.** Approving recommendations unchanged took 31% of my attention.
- **A better format does not fix a wrong level.** If a detail should not reach me, a clean form for it is still noise.
- **Decide late.** An early contract turns a cheap change into an expensive decision.
- **Know the limits.** This is one person, one project and mostly 16 days. Your numbers will be different, so go and measure yours.

Same challenge as an Engineering Manager: the team is fast, and the queue is in front of my desk. Now I know what is in the queue.
