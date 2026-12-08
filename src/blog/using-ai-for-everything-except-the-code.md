---
title: "Outside Your Wheelhouse"
description: "Using agents for all those other jobs."
date: 2026-12-08
category: AI agents
---

Writing an app is the fun part. Then there’s everything else: a website, a privacy policy, release notes, App Store screenshots, documentation, and some marketing so people can find out the app exists. None of it is code, and most developers would rather not do any of it.

We’re no different. We’d built websites before, but they were very simple, and we were never confident about what we’d done. Today we have a website we’re proud of. When a family member started a new business, we offered to help set up hers without a second thought. A year ago, we wouldn’t have.

What changed was an AI coding agent. It turns out it’s just as useful for the jobs around the code as for the code itself. Here’s what we’ve used it for, and what it got wrong along the way.

## The website

We asked for five different designs – something we’d never have put the time into doing myself. Each mockup shared exactly the same content, with only the stylesheet changed: they had different colours, styles, layouts and so on. We could tweak them (or even throw them all away and ask for a new set to pick from), and eventually picked our favourite. The agent offered the options; choosing between them was still our job.

The site it helped us build is exactly the way we wanted it: fast, lightweight, static pages, almost no JavaScript, and no cookies. Every page we check scores 100 in all four of Lighthouse’s categories, and every push runs the build and those checks before it deploys, so a failure stops it going live. It even talks to other AI agents, through an `llms.txt` file and an MCP server.

None of that needed us to become web developers. It needed us to know what we wanted, and to check what came back.

## The legal bits

<aside aria-label="Have it checked">

**Have it checked**

An agent can make a privacy policy accurate. It can’t make it legally sound. Have someone qualified review anything legal before you publish it.

</aside>

Every app and every website needs a privacy policy, but who wants to write one? And who wants to review it, especially every so often, to see if it’s still accurate?

We drafted a policy that said one of our apps keeps your location on the device, because we don’t collect it, use it or sell it to trackers. But it actually does send the location somewhere: it sends it to Apple’s WeatherKit for forecasts. The draft sounded right, and it was wrong.

So now we write privacy policies from the code. The agent reads the permissions the app asks for, its privacy manifest, its list of packages, and every web address in the source. That’s what actually leaves the device, and the policy says exactly that.

Then there’s a scheduled audit each week. It flagged that one of our apps promised its data “never leaves your phone”, which had been correct until we added syncing through iCloud. So we fixed the privacy wording to say exactly what stays and what doesn’t.

## The past, the present, and the future

Every project of ours has a **journal** (the past), a **status page** (the present), and a **plan** (the future), kept up to date by the agent as we work, and checked by us. Once a week, unattended, another agent compares the docs with the code and leaves any changes as patches for us to review. (We wrote more about this in [Your Mileage May Vary](/blog/how-we-set-up-our-ai-agents/), and about the knowledge base behind it in [How Many Times Have I Got to Tell You?](/blog/give-your-ai-agents-a-shared-knowledge-base/))

So, each project has complete documentation – not just documented *code*: the project itself is fully documented. That’s a triple benefit: it helps you (especially future you), your agents, and anyone new to the project.

## What changed?

How often do you make a list of what has changed (or what you’ve been working on)? It could be for daily standups, weekly or monthly reports, release notes, or whatever.

We gave our agents a list of prefixes (`feat:`, `fix:`, `docs:` and so on) and a format to follow for git commits. That was a small change with a handy payoff. Now the messages are consistent across every repo, and because they’re consistent, a script turns them into a complete, up-to-date changelog for each project. We never write one by hand.

## The marketing

This is the furthest outside our wheelhouse, and where the agent has done the most.

It built the pipeline that makes our App Store screenshots: it runs each app in a special screenshot mode, captures every screen on every device, in light and dark, and draws the headlines in. It also does the tedious work of collecting and uploading all the things the App Store requires.[^1]

It made our Keynote template, and the decks for our talks. It even made our Apple Wallet business cards.

It also helped us learn the subject. We had it research the marketers we admire and write up their principles as notes that apply to our own apps: about 70 so far. It uses that information to check our own marketing and make suggestions for how to improve it.

It drafts our app descriptions and checks an app’s facts from our own data.

Even with the facts right, the words aren’t always right. The drafts definitely help – it’s the difference between staring at a blank page and starting with a template – but human editing will always be an improvement.

And yes, this post was drafted by an agent, and then edited by us.

## Things it got wrong

Proofreading our whole website found some errors, which we wrote about in [Dipping Your Toe In](/blog/a-low-risk-way-to-start-using-ai-on-your-code/).

## What it costs

<aside aria-label="If you’re a team">

**If you’re a team**

We’re one developer, so every job here was ours. A team has specialists. The gain there isn’t replacing your designer or your lawyer; it’s giving everyone a decent first draft, and taking the chores off the specialists. Make sure someone still owns the brand’s voice and the legal review.

</aside>

The subscription is the same one we use for code. The real costs are elsewhere.

- **A checker who knows the facts.** An agent writing outside your expertise is also writing outside your ability to spot its errors, so check the facts, not the prose.
- **Taste.** It will give you five designs, or a page of headlines. Choosing still takes judgement, and some of its drafts you’ll throw away.
- **Time.** Less than doing it yourself, but not none. Reading a privacy policy carefully takes as long as it takes.

## What’s next?

There are a whole lot of non-coding tasks that go into running an app business. Weekly, monthly and quarterly reports, BAS submissions, the end of the financial year, requesting a loan or providing documentation to a bank… the list is endless.

Many of these are now things agents can do, and do well.

Pick one job you’ve been putting off because it isn’t code. Ask an agent for a first draft, give it the facts it needs, and check every claim before anything goes out.

If you’d like a second opinion on where agents could help your business, [book a free AI Opportunity Audit](/consulting/). It’s 15 minutes, with no obligation and no jargon.

You don’t have to become a web designer, a lawyer or a marketer. **Let the agent do the first draft of the jobs outside your wheelhouse, and keep the checking for yourself.**

*This post was drafted with Claude Code, from our own notes and a fact sheet, and then edited by us. Our stories use Claude Code because it’s what we actually use; the advice should apply to any coding agent.*

[^1]: We use Rudrank Riyam’s [`asc` command-line tool](https://github.com/rorkai/App-Store-Connect-CLI), which comes with skills that teach agents how to use it.
