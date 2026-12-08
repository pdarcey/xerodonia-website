---
title: "Dipping Your Toe In"
description: "Four low-risk first jobs for an AI agent."
date: 2026-12-01
category: AI agents
---

The first thing we ever asked an AI agent to do was explain a function. Not a tricky one, either. It was a function we knew perfectly well, because we’d written it.

That was the point. If it got the explanation wrong, we’d know straight away. It didn’t. So we asked it to write the comments for that function, and that went remarkably well too.

That’s our advice for starting out: **give the agent a job where you already know the answer, and where nothing changes unless you say so.** You find out what it’s good at, and nothing is at risk while you do.

Here are four jobs like that.

## 1. Explain, then comment, code you know

Pick a small file you wrote yourself. Ask the agent what it does. Then ask it to add comments.

One of the main complaints about commenting code is that comments frequently drift out of sync with the code during refactoring, becoming **worse than no comments** because they actively mislead developers debugging or modifying the system.

But AI agents are based on Large Language Models (LLMs) and they will happily, and quickly, and repeatedly, go through your codebase and make sure all your code is commented and the comments are up-to-date.

So you can set up a weekly job that goes through your codebase and checks for outdated comments. Run it in the small hours of Sunday morning while you’re asleep, and have it leave patches for you to review when you start your week. Nothing changes until you’ve read them.

One caveat: **An agent can tell you what code does. Only you, or your history, know why.** When it writes a “why”, check it.

## 2. Ask it to describe your codebase

Ask the agent to explain your project to a newcomer: the big picture, then a map of where everything lives.

Each of our projects keeps one of these in its journal, written by an agent and checked by us. Our in-house issue tracker, **Clarity**’s, says,

> “It’s a project management app *for* Mac developers, *by* a Mac developer. You drag a repo folder onto it (an Xcode app, a Swift package, a website: anything that’s a git repository), and it works out what kind of project it is, finds its icon and README, and reads its commits, tags and test results into a timeline. From there you track issues on a list or a Kanban board, attach files, and log activity. And because half the work now happens with an AI agent at the keyboard, the same database is there from the command line (`clarity`) and as an MCP server (`clarity serve`).”

Then does an architecture deep dive. It’s the fastest way back into a codebase we haven’t touched for months.

It costs nothing to try, and it tells you quickly whether the agent has understood your code. If its description is wrong, you’ve learnt something about the agent. If it’s right but surprising, you may have learnt something about your code.

## 3. Have it proofread your website

Your website is text, it’s public, and nobody enjoys proofreading it. That makes it a good first job.

We did ours last week: every page, all the app descriptions and every blog post, about 25,000 words. The quick, mechanical checks (spelling, doubled words) found nothing. Reading it properly found two grammar errors, about ten small inconsistencies, and a few sentences that didn’t say what we meant.

The most useful finding wasn’t a typo, though. It was a handful of sentences that overstated things we couldn’t substantiate. A proofread can catch those, but only if the agent knows the facts. Ours did, because our own notes say so. Give it yours.

Claims go stale more often than typos appear. Our site once said “Everything stays on your device” about an app, after its data had started syncing through iCloud. **Any sentence with “everything”, “never” or “always” in it needs checking every time something ships.**

## 4. Let it audit, read-only

Ask an agent to look for problems, and to report them without fixing anything.

We run a read-only security audit over our projects every Sunday morning, unattended, along with a check that our docs still match the code. The agents file what they find as issues in our tracker and leave any proposed changes as patches for us to review.

You may have seen on the news how AIs are “hacking into” all sorts of places. **You can have your own AI find your own vulnerabilities before someone else’s does.**

Start with one project and one audit, and see whether you’re as safe as you think you are.

## What it costs

<aside aria-label="If you’re a team">

**If you’re a team**

We’re one developer. A team has a step we didn’t: deciding what code may go to an AI company, and who pays for it. Settle that first. Then pick one person and one of these jobs, and have them share what came back, good and bad.

</aside>

Not much, but not nothing.

- **Money:** a basic plan is about AUD$28 a month. That’s what we pay, for heavy use, and it’s plenty for an experiment.
- **Time:** you have to check what comes back. Learning to direct an agent and check its work is a real skill, and it takes a while to build.
- **Your code leaves the building.** Whatever the agent reads goes to the AI company’s servers. If it isn’t your code, check your employer’s policy before you start.

One more thing that’s worth saying out loud: **the more experienced you are, the better your results.** An agent’s answer is only as useful as your ability to tell whether it’s right. That’s why jobs where you already know the answer are the place to start.

## What’s next?

Pick a file you know well, and ask an agent to explain it. If the explanation is right, ask it to comment the file, and check every line it adds.

When you’re ready for more, [Scars, and How to Avoid Them](/blog/small-changes-that-make-ai-agents-better/) has eight habits we learnt the hard way, and [Outside Your Wheelhouse](/blog/using-ai-for-everything-except-the-code/) has the jobs beyond the code. If you’d like a second opinion on where agents could help your business, [book a free AI Opportunity Audit](/consulting/). It’s 15 minutes, with no obligation and no jargon.

You don’t learn to swim by diving into the deep end. **Start where you can touch the bottom: jobs where you know the answer, and nothing changes until you say so.**

*This post was drafted with Claude Code, from our own notes and a fact sheet, and then edited by us. Our stories use Claude Code because it’s what we actually use; the advice should apply to any coding agent.*
