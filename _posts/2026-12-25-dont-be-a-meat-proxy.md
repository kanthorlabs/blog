---
title: Don't be a meat-proxy and bottleneck of your team
date: 2026-12-25 10:00:00 +0700
categories: [Techtalk]
tags: [ai, agents, planning]
---

**TL;DR:** Managing agents is managing a team, and the two oldest traps of a manager came with the job. I became a **meat-proxy**: I only carried messages between agents and typed `approve`. I became the **bottleneck** too: my agents can do more work than I can prepare for them. To get out, I need two things: a reliable way to execute my plan, and a way to produce much more plan. For the second one I must think like a staff engineer. I make the one-way decisions (hard to change), the agents make the two-way decisions (easy to change), and I plan with plain Epic, Story and Task, where a command verifies the work.

> **Disclaimer:** An AI coding agent wrote this post from my notes, and took the examples from the three KanthorD repositories and from my own session files. The ideas and the opinions are mine, the sentences are not.
{: .prompt-warning }

## The old problems of managing a team

A few months ago I wrote that [everybody will become an Engineering Manager soon](/posts/everybody-will-become-an-em-soon/). If that's true, then the problems of managing agents aren't new. They're the problems of managing a team of people, and we have been facing them for decades. Two of them are famous:

- **The meat-proxy.** The manager only forwards. Alice writes something, the manager carries it to Bob, Bob answers, and the manager carries it back. A human who works as a network cable.
- **The bottleneck.** The team can do more than the manager can prepare, so the team waits.

I fell into both of them, in the same project :D

The project is KanthorD, my side project. It's a tool: I write a coding task, and KanthorD runs an AI agent on it in a reliable way, so that I don't have to watch. I've built it three times with coding agents, and every example in this post comes from one of those builds:

| Build | When | How I planned it |
| --- | --- | --- |
| v1 | August to 2 December | Design first: 49 pages, about 20,000 lines |
| v2 | 7 to 22 December | About 10,000 lines of plans, decided one numbered ruling at a time |
| v3 | Since 23 December | Epic, Story, Task |

## The meat-proxy

In v2, several agents worked at the same time, each one in its own session. Here are three of my own messages to them:

> We got reviews and fixes, can merge now

> Watch for pr#263, another session is doing review and is going to push their reviews and fixes soon.

> Give me the prompt to plan on other session

One agent reviews, another agent fixes, and I run between them with the news. I sent the first line four times in two days, word for word. There's no thinking of mine in those lines. You know that manager who only forwards Slack messages all day, huh? That was me.

The other half of the meat-proxy is one word. From 8 to 22 December, my whole message to an agent was `approve` 138 times. On 16 December alone, 26 times.

That day has a story. It was a Wednesday, 9 PM. An agent walked me through a plan, one decision at a time, and I answered `approve`, `approve`, `approve`: three decisions in 15 minutes. Two of those three decisions assumed a "plain" worker: a second, simpler worker that we would build only to compare it with the real one. Then I stopped for the night.

Before 4 AM the next morning, I came back with a fresh brain and typed one question:

> why don we need agent plain?

The typo is mine. The agent answered that we do not need it, and dropped the plain worker from the plan. Its own note about that exchange says: "The recommendation changed with no new fact." The agent already had every fact in the files it had read. I only had to ask one question, and at 9 PM I didn't.

That's me when I'm burnt out: **I say yes to everything.** I tell the agents to discuss with each other and go on, and I verify nothing. A careful review costs energy. I call that energy my `brain credits`, and when they run out, I stop reviewing and just sign.

## The bottleneck

Now the second trap. A subscription gives my agents a quota of work for each week. I watch the week end with about 90% of that quota unused, because I can't produce enough work for them. The agents aren't the slow part, I am.

I even wrote my own limit into the working rules of v2, on day one. A stream there is one agent that works on one piece:

> At most two agent streams run at the same time.

Two! Not because the agents can't run more. Because I couldn't feed and follow more. I removed that line on 22 December, but removing a line didn't make me faster.

And it's not like I did nothing. Two days ago, in [I am the bottleneck of my own agents](/posts/i-am-the-bottleneck/), I measured my own sessions: I made about 46 decisions a day, and the agents brought most of them to me. Busy all day, and the queue was still in front of my desk.

## The staff engineer POV

People joke about the "10x engineer", the one who delivers ten times more than the others. It's a joke, but I'm seriously thinking about how to become that joke :D And to get there, I must change my point of view: from an engineer to a staff engineer.

The book *The Staff Engineer's Path* by Tanya Reilly taught me that I need to scale my impact. The best way is to control the big picture, with enough detail only in the important areas.

So let's count my attention as a quota too. It's an ultra expensive one, and I can't buy more of it. I must spend it on the super important things, not on which UUID version we use.

And you can guess what I did in v2 :D On day one, I typed the rule myself: every id must be a ULID, which is one format for an ID. The same day I even defended it: "The ulid id is my choice". Two and a half weeks later, the documents of v3 say UUIDv7, another format, which Node makes without a library. The change cost nothing, because nothing was released yet. And in 2023 I wrote [a whole post](/posts/the-id-chosen/) to choose KSUID, a third format.

The ID format is important in some cases, but we can easily change it. I shouldn't have paid my ultra expensive quota for it.

## One-way and two-way decisions

Here is the lesson I learned:

- **I make the one-way decisions.** They are hard to change later.
- **The agents make the two-way decisions.** They are easy, or medium, to change later.

To be honest, v2 had this rule from day one, and I drowned anyway. The rule is the easy part. The super interesting part is the question behind it: what area is one-way?

My answer: **it's the area you look at when you review a pull request (PR).** Now my years as a senior engineer help me a lot, because I already know where to look:

- **A change of a schema** is one-way. Data will live in that shape.
- **A new API, or the reuse of an existing one,** is one-way. Somebody will depend on it.
- **The default value of a boolean** is two-way. I scroll past it.

In v3, that list became rules for the agents:

> A **one-way** decision is costly to undo: a contract, a stored format, a dependency, a security boundary, deleting data, a recurring cost.

> Before you propose a new mechanism, search the documents and the code for one that already covers it, and extend that one.

Every report and every PR of an agent also has the same three parts: `Conclusion`, `One-way decisions` and `Details`. I read the first two. The two-way decisions wait in the details, and I open them only when I want to.

So why did I drown in v2? Because I decided things long before anything used them, and an early decision that other parts build on is one-way. I counted it in the bottleneck post. 104 decisions added something new, such as a field, a command or an error code, and 103 of them were about something that nothing used yet :D v3 has a rule against that: "Build only what the current epic needs."

The agents will be wrong on some two-way decisions. I'm fine with that, because each one is cheap to undo.

## The traditional way just works

Back to the two things I need:

1. **A reliable way to execute my plan.** That is KanthorD itself.
2. **A framework to produce a much bigger volume of plan.** I learned this one while I built the first one.

For the framework, I tried many ways. v1 had design pages and a queue of open items. v2 had numbered rulings, and I asked the agent to walk me through them "one by one". The bottleneck post planned v3 with new words of my own: a "layer" for each part of the system, and "pieces" of work inside a layer. Today I renamed the layers to epics, because that's what they are.

So I'm back at the traditional way, the Epic, Story and Task of every team board, and it just works. The names are old, and the new part is where my decisions sit: **at the Epic and the Story**, and nowhere below.

| Level | What it is | Example from v3 | Who decides |
| --- | --- | --- | --- |
| Epic | One part of the system with one goal | "A program refuses a bad change, so no reader has to find it." | Me: the outcome |
| Story | One piece of work that an agent finishes in one go | `kanthord-command`: the `kanthord` command runs | Me: the one-way decisions. The agent: the rest |
| Task | One behavior with one command that checks it | "`--version` prints the version" | A program: pass or fail |

A Story is planned until "nothing one-way is left for the agent". Then it is cut into Tasks. This is the example in the v3 documents, a Story that adds a password reset, with its two Tasks:

| Task | What must be true | The command that proves it |
| --- | --- | --- |
| `fresh-link` | A fresh link changes the password. | `node --test e2e/reset-fresh.test.ts` |
| `used-link` | A used link is refused with 410. | `node --test e2e/reset-used.test.ts` |

KanthorD runs each command before the agent starts and after it finishes. The command must fail before and pass after, because "a command that passes before the work proves nothing about it".

So I control two things: **what the outcome is, and how a program verifies it.** I don't need to read the code to know that a Task is done.

## What I still review

v3 starts with one principle:

> KanthorD does everything deterministic. The model does only what is probabilistic. A deterministic check decides whether the model's output is accepted.

I don't review the deterministic part, because a command already says true or false. What I still review is the probabilistic part, aka the reasoning of the agent. There's no plainly true or false there. They're trade-off decisions.

The plain worker was a trade-off: build it and get one more number to compare, or skip it and save the work. No test can decide that. It belongs on my desk, and it's exactly what I signed without reading at 9 PM.

The checks have a limit too, and the v3 documents admit it. When an agent writes a test file with no test inside, the test command still passes: "Only a person who reads the tests can see that." So a person still has to read, just much less than before.

## What I take away

- **Don't carry messages.** When my message only moves text from one agent to another, I add nothing.
- **`approve` is not a review.** When the `brain credits` are gone, stop. One fresh question in the morning beats three approvals at night.
- **Spend your attention like the most expensive quota.** Goals, one-way decisions and trade-offs. Not the ID format.
- **One-way is where your eyes go in a PR review.** Your seniority already knows the list.
- **Decide at the Epic and the Story, and give every Task a command.**

One warning before you copy me: at the time of writing, v3 is two days old. It has nine epics with their goals, and no Story has run through the new plan yet. So this is my direction, not my result.

Managing agents is still managing a team: same traps, different team, and the same old way out.
