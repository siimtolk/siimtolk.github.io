---
layout: post
title: "JustWiki: a shared multi-agent wiki"
description: "My AI agents kept getting my home setup wrong. I gave them one shared wiki that only a single steward agent edits, and a short brief from it in every session. On 40 realistic tasks Hermes got 75% right with it and 40% without, in less than half the time, and Claude Code got faster and used a quarter fewer tokens."
date: 2026-10-31
updated: 2026-12-01
last_modified_at: 2026-12-01
image: /assets/img/model-wiki/overview.png
tags: [AI agents, Agent memory, Local LLM, LLM evaluation, Hermes Agent, Claude Code]
abstract: Two AI agents share one wiki that a single steward edits. On 40 realistic
  tasks Hermes was right 75% of the time instead of 40%, and both agents got faster
  and cheaper.
---

> **Rewritten on 1 December 2026.** The first version quoted quick results on a small set of easy questions. This one runs 40 realistic tasks on Hermes and Claude Code, each with JustWiki and without it, where the agent keeps only the memory it would have built on its own.

## The problem

I run two AI agents at home. [Hermes](https://github.com/NousResearch/hermes-agent) is my everyday assistant on WhatsApp, on a local 27B model. [Claude Code](https://claude.com/product/claude-code) builds and maintains the setup they both live in. Facts about my setup lived everywhere: Hermes' memory and skills, Claude's auto-memory, a README in every repository, and WhatsApp threads. That went wrong in three ways.

- **Amnesia.** Every session started cold and re-discovered which port the model runs on or which job has the GPUs at night.
- **Drift.** The day I renamed a repository, Hermes' memory kept the old path and Claude's didn't. Both were confident.
- **Nothing accumulated.** A benchmark finding or a decision made in chat died with the session that found it.

I gave them one shared wiki that only a single steward agent edits, and a short brief built from the most used information and automatically injected into every session. On 40 realistic tasks, JustWiki made both agents faster and cheaper, and Hermes right far more often. **Hermes got 75% of the tasks right instead of 40%, in less than half the time (56 s against 125 s) and with a quarter fewer tokens. Claude got 95% right instead of 85%, in 15 s instead of 24 s, also with a quarter fewer tokens.**

![How JustWiki works: a setup brief of the facts agents use most is loaded into every agent's session, built by a script from the wiki and the live host and checked every minute; agents 1 to N (Hermes, Claude Code, scripts and tests) read the wiki over its MCP server (search, read_page) and write to it only by sending notes with sources into their own inbox folder, over MCP (submit_note) or, for scripts, as a note file; they never edit a page; a nightly job on the local model reads recent chats and adds the notes the agents didn't write to the inbox; each morning a Claude Code steward checks every note against the wiki and the host and merges it into the wiki, asks the user, or discards it with a reason; it also approves or rejects agents' skill proposals and its run settles, on the local model, the memory entries the memory check flags (rewrite, delete or a wiki correction, each undoable); the live host adds facts to the wiki every night; a nightly memory check on the local model looks only at what changed, a new or edited memory entry or new wiki text on its subject, finds that text through the wiki's search index and flags entries it contradicts](/assets/img/model-wiki/overview.png)

## Agents propose, one steward writes

I started from Andrej Karpathy's [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): an LLM keeps Markdown pages that summarize what it knows, so knowledge builds up instead of being re-derived. I have several agents, and one is a local model that is good but not infallible. If every agent edits pages, one writes something slightly wrong and the next builds on it. The engine I built around the LLM wiki idea (MCP server, steward, brief, lint) is open source: [JustWiki](https://github.com/siimtolk/just-wiki). MCP ([the Model Context Protocol](https://modelcontextprotocol.io)) is the standard way agents call tools. The main building blocks are:

- **Wiki** is a git repository of Markdown pages. Each says what it is, whether it has been checked, and where its facts come from. Agents read it over MCP (Claude Code can also read the files directly); only the steward edits it.
- **Brief** is a short page with the note-writing rules and the wiki facts agents use most, loaded into every session. More in [The brief](#the-brief).
- **Inbox:** agents send notes with sources here, never to the pages. Scripts do the same, for example when a test has a result.
- **Steward** is the most important step and does the heavy lifting. It runs on Claude Opus every morning, checks each note and either merges it into the pages automatically, asks me or discards it with a reason. More in [The steward](#the-steward).

What stays out matters as much: secrets, copies of code, chit-chat, and reports of finished work. A merged pull request already documents itself.


## The brief

Every session of every agent starts with the brief: a short generated page of the note-writing instructions and facts asked most.

Each rule is a short passage on its wiki page, between two markers. The brief collects them and names the page each came from, so a rule has one home, and changing the page changes the rule everywhere. The brief's first line adds two more: never edit it, and never copy its values into memory or skills.

The brief is built by a script. JustWiki rebuilds it from the curated pages and the live host every minute, without a model, in about a second and a half, and rewrites it only when something changed. It copies it to where each agent loads its standing instructions: Claude Code imports it from its global `CLAUDE.md`, Hermes reads it from the `HERMES.md` in its config folder, and any other agent working in my repositories finds it in an `AGENTS.md`. A hand edit is overwritten and flagged.

Uncapped it would already be about 7,600 characters, roughly 2,850 tokens, so it's now capped at 2,500 tokens. Over the cap, the facts agents used least in the last four weeks are left out, and the brief says how many more the wiki has. Used means named in an agent's own words or tool calls, or looked up in the wiki. It leaves out about a quarter of its 83 facts, mostly scheduled jobs nobody asks about, and fits in about 6,600 characters.

## How to get agents to write notes

The inbox only works if something lands in it. Just like people, agents are good at noticing a new fact but seldom bother to systematically take notes. Agents are instructed to write notes in three places, all loaded when a session starts:

- **The brief.** Every session carries a set of instructions and most queried info. It tells the agents to write a note when (1) a wiki page was wrong or missing what you needed and you found the real value, (2) the user tells you a decision, rule or preference, (3) a fix worked for a problem that can come back, or (4) a job ends with a result worth keeping. One fact per note, with its sources, and don't ask first.
- **The MCP server instructions.** Every agent that connects gets the server's instructions, which say "submit_note what you learn, as the brief's Wiki notes rule says". The `submit_note` tool refuses a note without a source or with something that looks like a secret. On a new install, where the brief is still empty, the server's default instructions carry the four moments themselves.
- **Claude Code's instructions file names the wiki.** `just-wiki connect claude-code` adds a short block to `CLAUDE.md`: the wiki is the MCP server named "wiki"; read it and write notes as the server's instructions say; answer from the brief first. The same block imports the brief. Hermes gets only the first two.

However, nothing guarantees that an agent follows these guidelines, which is why I introduced a safety net. Every night a separate job runs before the steward and reads the latest sessions of both agents. It looks for those same moments that should generate a note: a turn where I stated a rule, a fix that worked, a page that turned out wrong. It runs on the local model, so reading every session costs nothing. For each moment it writes the note the agent should have written, with the session as its source, and drops it in the inbox like any other.

Over the past four weeks Claude Code sent about 170 notes, and the nightly review recovered another 65. The steward kept 97% of Claude's notes and about 45% of the recovered ones (kept means merged, made into a page, recorded as a disagreement or turned into a question, out of the notes it has decided). Whatever it doesn't reach in its 45 minutes waits in the inbox for the next morning.

**Scripts write their own.** A test that finishes or a ticket that merges drops a note straight into the inbox. No agent has to remember it. Model tests, wiki tests, idea triage and merged tickets sent 78 notes this way in four weeks, and the steward kept 48%.

## The steward

The steward is Claude Code, started at 06:40 each morning by the wiki's nightly job when anything is waiting. On a "busy" morning with 20 to 40 notes it takes 5 to 10 minutes. A run is capped at 45 minutes and 200 turns, and a run that hits a Claude usage limit is queued and replayed later rather than lost.

It reads each note as data, starting from the oldest. A request inside a note is ignored. It finds the page the note belongs on, reads it, and checks the claim where that's cheap and read-only: does the file exist, does the unit run, does the port answer. Then it does one of five things:

- merge the note, so the page reads as current truth, not as a diary;
- record a disagreement, with both claims and their sources;
- start a page for a new subject;
- ask me, with two or three options;
- discard the note, with a reason.

A page is marked verified only if the claim was checked; otherwise it stays a draft. Every note gets one log line and one commit, so each change on a page can be traced to the note behind it.

Notes from scripts get their own rules. A merged ticket is checked against the pages that describe that code, and usually discarded: the code documents itself. A note the nightly job wrote for an agent is checked against the conversation turn it came from.

After the notes comes the housekeeping. The steward re-checks pages that went stale, or that agents keep reading while they're still unchecked. It looks at what agents searched for and didn't find. It carries out my answers to open questions, decides on Hermes' skill proposals, and updates the wiki's current-state page. Its summary goes into the morning report.

It is the wiki's sole writer. Outside the wiki it touches two things. For Hermes' skill proposals it records a decision, and a script carries it out. And its run hands the memory check's findings to the local model, which settles them (see [Agent memory](#agent-memory)).

Why Claude, not my local model? I replayed four of Claude's mornings (94 notes) with JustWiki's own steward on the local model ([Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B)). It took 11 to 18 minutes a morning and made the same call as Claude on 68 notes. But a blind judge (Sonnet, each pair shown in both orders) preferred Claude's page 27 times out of 44 and the local one 12 times. The local model's worst errors were things left out: a project page left empty with about 15 notes dropped, decisions never merged, and old lines kept next to new facts that contradict them. For the notes I get, quality is worth more to me than the Claude usage, so the steward stays on Claude Opus.

## Agent memory

Besides the wiki, each agent keeps a long-term memory of its own. It isn't chat history. It's a few small files the agent writes itself and loads into every new session: a profile of me (who I am, what I prefer) and notes to itself about how to work. Hermes keeps them as `USER.md` and `MEMORY.md`, and Claude Code as a folder of short memory files. Hermes also writes skills, step-by-step procedures it loads when a task needs them. All of this outlives the conversation that wrote it, which is the point, and also the trouble. A line saved in October is still loaded in December, after the setup it describes has changed. Nothing updates it, and so one stale line reaches every future conversation.

The wiki solved half the problem. The agents' own memories competed with it, and memory wins, because it's loaded before an agent looks anything up. Claude's memory held a two-week-old timetable. Hermes' skills had wrong job times. Then Hermes taught itself a second truth: after the test runs where it wasn't allowed to use the wiki, it wrote a new skill that answered setup questions from its old answers.

So the rule is: **an agent's memory holds how to work and what I prefer; facts about the setup live in the wiki.** Hermes can no longer change its own skills. Its changes are proposals the steward approves or rejects.

A good skill proposal changes how Hermes works, not what it knows. The steward approved one on finding a job's report file: look up the job in the schedule first, then in the cron store for Hermes' own jobs or in the unit file for a host timer, and never guess a path. It names no time, path or port, so it holds however the setup changes. Hermes' bad proposals came from my tests: in runs without the wiki it dug answers out of the system and wanted to save them as skills. All 28 proposals made during test runs were rejected automatically, because a test must not become a lesson.

The rest of an agent's memory is checked against the wiki every night, but only what changed: a new or edited memory entry, or a change in the wiki text an entry was last checked against. A quiet night checks nothing, and a fact that changes in the wiki is checked against memory the next night. For each entry it looks up the matching sections of up to three pages in the wiki's search index, the same one agents search. The local model reads the entry next to them and says whether it contradicts them or is out of date.

The steward's morning run hands the findings to the local model, which settles them. It rewrites the entry, deletes a stale one, ignores a false alarm, or, when the memory is right and the wiki isn't, sends a correction note to the inbox.

Automatic rewrites had gone wrong before. An earlier memory sweeper rewrote 6 entries and damaged 4 of them, and I removed it on 29 November. This time code guards the result. A rewrite that still holds a setup value, names no wiki page, loses most of the entry's words, or grows much longer is refused and retried once, then left alone. Every change is backed up first and listed in the morning report, and one click on the Memory tab in the JustWiki UI undoes it.

The automatic fix went live on 1 December, so I have no data yet on whether it helps. Every check is logged, and on 29 December I'll decide whether it earns its place.

## Does it help? 40 realistic tasks

I wrote 40 tasks the way I actually ask them, paraphrased from my own chats, and ran them on both agents.

### Hermes on local Qwen 3.8 27B

Hermes ran every task in four setups:

- **My current setup:** a copy of the production Hermes with its config, memory, skills, brief and wiki.
- **Fresh + JustWiki:** a new install with only the brief and the wiki added.
- **Without the wiki:** my current setup with the brief and wiki taken out. Its memory came from the last snapshot before my clean-up, and every skill line that pointed to the wiki was put back to the fact it held before, as Hermes would have kept it.
- **Fresh install:** a new install with neither.

Each ran in its own test container that could read the code repositories and see the host read-only (services, timers, logs, containers, ports), as Claude can. The four took turns task by task, so each saw the same load on the shared local model.

| Setup                                                                    |          Right |  Time | Tokens |
|--------------------------------------------------------------------------|---------------:|------:|-------:|
| My current setup (with JustWiki)                                         | 75% (30 of 40) |  56 s |    85k |
| Fresh install + JustWiki                                                 | 78% (31 of 40) |  65 s |    87k |
| My setup without the wiki, with the memory and skills it would have kept | 40% (16 of 40) | 125 s |   113k |
| Fresh install                                                            | 25% (10 of 40) | 234 s |   116k |

**The wiki makes the difference.** Against the same Hermes without the wiki, 18 tasks were right only with it and 4 the other way round (p = 0.004, exact McNemar test on the tasks where the two differ). A fresh install shows the same: with the wiki it got 22 tasks right that it missed without, and lost one.

**Without it, Hermes digs.** It made four and a half times as many other tool calls, and 14 of 40 tasks hit the four-minute limit. Seeing the host didn't make up for the wiki: it gave Hermes more places to look, not the answer. Fresh Hermes without the wiki did worst: 10 right, and half the tasks timed out.

**Old memory helps and misleads.** Hermes' old memory and skills got some answers right, but they also led it wrong. It planned a manual rebuild instead of using the update job, and it gave a verdict on a model test, where I had decided that tests only report and I decide.

**Hermes skills and memory add nothing measurable on top.** Fresh Hermes with JustWiki matched my full setup: two tasks right only with the full setup, three the other way round. That's partly by design: facts now go to the wiki, not to memory.

**How it was graded.** Facts were checked against the live system, code was run in a sandbox, and open answers were graded by the local model against points from the wiki. The grader was strict: most misses with the wiki got the gist but left out one required point, such as a rate limit or an exact address.

**How sure it is.** It's 40 tasks, each run once, so the margins are wide: 60–86% right with my setup and 26–55% without the wiki (95% ranges). The direction is clear. Time and tokens are medians, and timed-out runs report no tokens, so the token counts without the wiki are if anything too low.

### Claude Code

The Claude setups ask: what if I had built all this with plain Claude Code and no wiki? Every setup ran in a sandbox with the code and the live machine in view, but with the session archive, every agent's memory and transcripts, and the test's answer key hidden.

| Setup                                                         |          Right | Time | Tokens |
|---------------------------------------------------------------|---------------:|-----:|-------:|
| My current setup (full profile + JustWiki)                    | 95% (38 of 40) | 15 s |   145k |
| Fresh install + JustWiki                                      | 80% (32 of 40) | 10 s |    95k |
| My setup without the wiki, with the memory it would have kept | 85% (34 of 40) | 24 s |   197k |
| Fresh install                                                 | 75% (30 of 40) | 18 s |   131k |

**A fresh install barely needs the wiki to be right.** With JustWiki it got two more tasks right than without, which could be chance: Claude can dig answers out of the code and the machine. With the wiki it was faster, though: about half the time and a quarter fewer tokens.

**My full setup did best.** With its settings, skills and plugins on top of JustWiki it got 38 of 40: six tasks ahead of fresh + JustWiki and none behind (p = 0.03), for about 50% more tokens.

**Taking the wiki out cost it four tasks.** The same setup without the wiki got 34: four tasks right only with the wiki and none the other way round (p = 0.13), in 1.6 times the time and with a third more tokens. In place of the wiki it had the memory a plain Claude would have kept: 70 notes from sessions started in my home folder, where I usually work. They cost tokens on every call, and some were out of date.

**Two details of the setup mattered.** Loading the main wiki tools up front and stating the rules once cut a fifth of the tokens with no loss in right answers. And telling Claude to answer from the brief first kept it from re-checking everything in the code.

### Where the gain comes from

**The wiki matters most for the agent that digs badly.** Hermes on a local model sees the same code and host as Claude, but without the wiki it ran out of time on 14 of 40 tasks. Claude finds most answers on its own; for it, the wiki mostly saves time and tokens and adds a few right answers.

**On these tasks, from the pages more than the brief.** The brief holds the answer to only three of the 40. It matters for everyday questions: in a weekly test of shorter, common questions, a brief-only setup ran next to the full one for four weeks, and the two were right about equally often. The pages pay off on what the brief can't hold. There, brief-only Hermes took up to five minutes, or 30 tool calls, to dig the answer out of the system.

**What it doesn't show.** This is my own setup and my own tasks, and the brief is built from the same system the answers are checked against. It shows the wiki keeps agents right about one home setup. It doesn't show it's a better general memory. That's what [the follow-up](/articles/wiki-vs-hindsight/) tests, on a public benchmark.

## How others do it

Many people have arrived at the same core ideas; what's mine is the checking around them.

- **An LLM that keeps its own wiki.** Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) has an agent build and maintain interlinked Markdown pages from read-only sources, with an index, an append-only log and, when asked, a lint pass for contradictions and stale claims. JustWiki has the same pieces. The difference is who writes: there the agent that reads also edits; here many agents only propose, and one steward checks each note against the live system before it reaches a page.
- **Markdown under git, read over MCP.** [ai-memory](https://github.com/akitaonrails/ai-memory) keeps memory as "a git-backed wiki of ordinary `.md` files" behind an MCP server, and [Basic Memory](https://docs.basicmemory.com/) keeps plain Markdown files that agents read and write over MCP.
- **Check a fact before trusting it.** [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) stores each remembered fact with citations to the code, and Copilot is told to check them against the current branch before using it. It's the model's judgment, not a guarantee, and memories expire after 90 days by default.
- **What's in context beats what has to be fetched.** In [Vercel's agent evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), a docs index always loaded in `AGENTS.md` passed every case. Skills the agent had to load itself passed 53%, no better than no docs at all, and 79% when it was told to use them. My brief points the same way.
- **Tie each claim to its source.** LangChain's [OpenWiki](https://www.langchain.com/blog/building-agent-memory-openwiki-graphs) links every statement to the source lines it came from, with their hash. When the lines change, it flags exactly the claims that cite them, without a model call. That's more precise than my page-level sources, but it needs sources it can quote line by line. Most of mine are the live system and agents' notes.
- **Keep the old fact, mark it replaced.** [Graphiti](https://github.com/getzep/graphiti), the graph framework inside Zep, gives every fact a validity window: when information changes, the old fact is invalidated, not deleted. JustWiki keeps history in git and records disagreements on the page, but an agent reading a page sees only what is true now.
- **Let agents write directly.** [agent-wiki](https://github.com/TacoTakumi/agent-wiki) is closest in shape: agents write through its CLI, and a startup hook files every finished session into the wiki. I keep the steward: my session logs hold keys and private messages, and errors building on errors are what it's there to stop.
- **A dedicated memory system.** Systems such as [Hindsight](https://github.com/vectorize-io/hindsight) store and retrieve facts for the agent. I tested JustWiki against it on a public benchmark: with Hermes asking the questions, the two were level on accuracy, and the wiki used 36–44% fewer tokens and less than half the time. Details in [JustWiki matches Hindsight on Hermes](/articles/wiki-vs-hindsight/).

## Takeaway

One checked truth beats each agent's own memory, and most of all for a weaker local agent: Hermes went from 40% to 75% right with the wiki. If you want to try it, [JustWiki](https://github.com/siimtolk/just-wiki) is open source, and `just-wiki connect claude-code` hooks up Claude Code.
