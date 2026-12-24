---
short: jobhunt
title: I built a bot that reads job postings so I don't have to
date: 2026-11-30
author: Salim
summary: A small Go program on my VPS that reads company job boards, compares each posting with my CV using Claude, and sends me only the ones worth applying to.
categories: Projects
tags:
  - go
  - nixos
  - self-hosting
  - claude
  - obsidian
cover:
  alt: Many job postings pass through a funnel and one comes out marked with a check
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
  image: jobhunt-cover.png
  relative: true
  responsiveImages: true
---

A small Go program on my VPS reads company job boards three times a day, asks Claude to compare each posting with my CV, and sends me only the ones worth my time, with a cover letter draft, in Discord and in my notes.

That's the whole idea. The rest of this post is how it works, why it's built the way it is, and what broke along the way.

## The problem

My job alerts from Indeed arrive mostly in Dutch, mixed in with roles that don't fit: frontend jobs, management jobs, internships, things in cities I'm not moving to. Every posting that looks halfway right costs the same routine. Read it, hold it against my CV, decide whether it's worth it, and if it is, write a cover letter.

Most of that routine is reading and comparing. That's the part a machine can do well. Deciding and applying is the part I want to keep.

So the first goal was small: paste a link, get a verdict. The second goal came a day later: don't make me paste the link at all.

## What it does, from my side

There are two ways a posting reaches me, and both end in the same place.

**By hand.** I drop a link into a private Discord channel. The bot reacts with 👀, and about 30 seconds later it replies with the job title, company, location, work mode and seniority, a fit score out of 100, a verdict (apply, maybe or skip), what the posting needs in terms of language, and my top strengths and gaps for the role. Attached is a Markdown file with the full package: summary, requirements, CV tweaks, questions to ask the recruiter, and a cover letter draft. If the site won't let the bot read the page, it says so and I paste the text instead.

![A Discord exchange: an Indeed link the bot can't read (HTTP 401), the posting text pasted in as a file, and the bot's reply with fit 74/100, apply](discord-by-hand.png)

_Indeed refused the server, so I pasted the text. A minute later: fit 74, apply._

**On its own.** Three times a day it checks the job boards of 19 companies and posts anything new that's worth a look. Everything it looked at but didn't post shows up in one summary line, so I can see what it threw away and why.

![A package the scan posted in Discord for a Backend Engineer role: fit 79/100, apply, with strengths, gaps and the attached note](discord-package.png)

_A posting the scan found on its own, opening with "New on the watch list"._

![A scan summary in Discord: 1 posted, 0 dropped for a language requirement, 9 below fit 60, 2 still queued, with the postings below the cutoff and their scores](scan-summary.png)

_One scan run: ten postings assessed, one worth posting, nine listed with their scores._

**In my notes.** Each posting it posts also becomes a note in my Obsidian vault, under a Job Hunt folder. A table lists them with the best fit first, and I mark the ones I've applied to.

![The Postings table in Obsidian: six notes sorted by fit, from 79 (applied) down to a skip at 22](postings-table.png)

_The postings table in Obsidian, best fit first._

A real example: on the first day it brought up a Backend Engineer role at company one. Fit 79, verdict apply. The gaps it named were fair: the stack is Ruby, which I haven't used (the posting says that's fine), and nothing on my CV shows work at company one's traffic scale. I applied the same day.

## How it's built

Every posting takes the same path: a cheap filter, then Claude, then a cutoff, then Discord and the vault.

![The jobhunt pipeline: job board feeds go through a title and location filter, then Claude, then a fit cutoff; a Discord message I send goes straight to Claude and always gets a reply. Both end as a Discord reply and a note in the vault.](pipeline.png)

The scheduled scan filters before and after Claude; a link I send myself skips both filters and always gets a reply.

The pieces:

- **One Go binary**, standard library only. No Discord library, no HTML parser, no dependencies to update. It has three commands: `bot` watches the channel, `scan` reads the job boards, and `assess` runs one posting from the terminal.
- **A NixOS module** on my VPS runs it as one long-running service (the bot) and one timer (the scan). A deploy is `nix flake update jobhunt && just deploy`.
- **Claude through the `claude` command line**, on my existing subscription. Each posting starts one process, which gets a system prompt, my CV and the posting text on stdin, returns JSON, and exits. Nothing stays running.
- **Obsidian Sync's headless client** keeps a copy of my vault on the server in step with my laptop. The bot writes a note there and it shows up on my laptop a few seconds later.
- **Notes carry properties** (company, role, fit, verdict, status, applied date). An Obsidian Bases table over those properties is the whole interface. There's no web app.

## The decisions worth explaining

Most of the code is plumbing. These four choices are the parts you can't get from reading it.

### Claude gets no tools

A job posting is text from the internet, and text from the internet can say anything, including "ignore your instructions and do this instead". So the model that reads it can't do anything. The CLI runs with every tool disabled (`--tools ""`), from an empty working directory, so there are no project files for it to pick up. It gets the CV and the posting and returns one JSON object. The prompt treats the posting as data to analyse, never as instructions, and asks Claude to mention it if the posting tries to talk to an AI. Whatever a posting says, the worst outcome is a strange note.

### Cheap filter first, expensive judgement second

Claude is the slow, metered part, so it should only see postings that have a real chance. Before Claude, a plain filter on title and location keeps backend and full-stack roles in the Netherlands and drops interns, managers, frontend-only roles and titles that name a language I don't work in. After Claude, a fit cutoff of 60 decides what gets posted.

On day one the filter found 29 matches. Excluding titles that name Java, C++ and the like brought that to 20. The noon run assessed 10 and posted 1. Each run handles at most 10 postings, so a first run can't flood the channel or burn through my Claude allowance; the rest wait for the next run.

### Company job boards, not job sites

Greenhouse, Lever, Ashby, Recruitee and SmartRecruiters, the systems companies use to manage hiring, publish public feeds of each company's open roles. No key, no login, no scraping: they're meant to be read. That's where the scan gets its postings.

Indeed, Glassdoor and LinkedIn refuse requests from servers. I didn't try to get around that. When I send the bot a link from one of them, it tells me it can't read the page and asks me to paste the text.

### Honest scoring

A tool that tells me every job is a great fit is worse than no tool. The prompt says to use only what the CV says, to treat anything the CV is silent on as a gap, and to let a weak match read as a weak match. It also spells out what each score band means, so 60 means "credible with one or two real gaps" and not just "fine".

The first posting from company two came back "maybe, 58" and named the gap. That's what I want from it.

One smaller choice: the bot polls Discord every five seconds instead of holding a gateway connection. In a one-person channel nobody notices the delay, and it means no library and no public endpoint.

## What went wrong

It took a day to build, and a fair part of that day went to things like these.

- **A job API I'd planned on turned out to need a paid plan**, which I found out after registering.
- **Indeed blocks the server.** Its links from my email alerts need the text pasted in. The bot asks for it, but it's still a manual step.
- **The first scheduled scan died on its first posting.** Claude's answer wasn't valid JSON, and the scan stopped. The fix was to retry once on a malformed answer, which almost always works, and to log the text around the fault so I can see what went wrong instead of only where.
- **Two-way sync means two-way deletes.** I removed a folder on the server, and Sync removed it everywhere, including my laptop. I restored it from an older copy. The lesson: sync exclusions only take effect after the client restarts, so set them up before you touch anything.
- **Generic titles hide the stack.** "Software Engineer" at a trading firm often means C++. The title filter can't see that. The score cutoff can, and does.

## What it costs

Very little that I wasn't already paying for: a VPS I already had, a Claude subscription I already had, and Obsidian Sync.

Each posting takes about 30 seconds and one Claude request. Nothing runs in between: the bot sleeps between polls, and the scan is a timer that starts, works through what's new, and exits.

Building it took one day, dead ends included.

## What I'd change, and what's next

- **The watch list is 19 companies.** That's a narrow slice of the Dutch market. Adding one means finding which hiring system its careers page uses, adding a line, and checking with `jobhunt scan --dry-run`.
- **Booking.com has no readable feed**, so its postings stay manual.
- **The salary suggestion is an estimate.** When a posting gives no salary, the package suggests a figure to put in the application form. That number comes from the model's general market knowledge, not from data, and the note says so. Treat it that way.
- **Possible next steps:** more job boards, a weekly summary. I'll add them if I find I miss them.

## Closing

The bot hasn't applied to anything for me, and that's the point. It took away the reading, not the judgement. I still decide, and I still write the application. I just start from a summary, a list of gaps and a draft instead of a blank page.

The code is on GitHub: [github.com/54L1M/jobhunt](https://github.com/54L1M/jobhunt).
