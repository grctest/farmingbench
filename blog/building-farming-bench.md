---
layout: post
title: "Building Farming Bench with SubQ Savant"
subtitle: "Hundreds of prompts, hundreds of analyses, and one very long week."
category: Build notes
date: 2026-12-12
reading_time: 6
permalink: /blog/building-farming-bench/
description: "How Farming Bench was built with SubQ Savant: hundreds of prompts for the core code and UX, hundreds of analyses, follow-up programming sessions, and thousands of changed files."
---

Farming Bench is a large system: a deterministic engine, a farm economy, a livestock and crop catalog, a tool registry, a season runner, an evidence chain and a full local dashboard. Keeping all of that in agreement is the hard part.

During the free week of [SubQ Savant](https://subq.ai), we used the model as the long-context backbone of that work.

> **The short version:** hundreds of prompts went in, hundreds of analyses came out, and the follow-up sessions changed many thousands of files. Doing the same by hand would have taken far longer than the week we had.

## The starting point: the whole system in one context

The project keeps a knowledge graph in `lat.md/`: more than sixty files describing the engine, catalog, runner, season, validity gates, dashboard and the design decisions behind them.

Savant's 4-million-token context window meant we could give it the whole graph in one working context, with no chunking and no retrieval pipeline.

That matters more than it sounds. A detail in a catalog note can contradict a rule in a validity document, and a model that only sees fragments cannot notice. A model that sees the whole graph can.

Savant is built on Subquadratic Sparse Attention, which keeps compute per token flat as context grows. We used that property the way the benchmark itself asks agents to use a horizon: keep the whole artifact in view, and make the next decision with the earlier ones still present.

## The loop

We wrote hundreds of prompts covering the core code and the UX. Each prompt asked Savant to examine one thing: a subsystem, a workflow, a failure mode, an interaction, a piece of copy, a schema, a test gap.

Running the whole set produced hundreds of analyses of the project. Those analyses were not the deliverable. They were the input to the next stage.

| Step | What happened |
| --- | --- |
| 1. Prompt | Write a prompt about a specific part of the system. |
| 2. Analyze | Run it through Savant with the full knowledge graph in context. |
| 3. Decide | Read the analysis and choose what to keep. |
| 4. Implement | Open a follow-up session for the proposed fixes and changes. |
| 5. Repeat | Re-prompt the changed system. |

Over the free week, that loop changed many thousands of files.

## What changed

Some changes were small:

- A clearer error message.
- A missing validation.
- A stale label.
- An edge case in a form.

Others were structural:

- Tighter invariants.
- Better evidence handling.
- Cleaner module boundaries.
- UX flows that explained themselves instead of hiding behind jargon.

The farm got easier to read, the benchmark got harder to fool, and the dashboard got closer to something a person would actually want to play.

## Why not just do it by hand?

Each prompt needs context. Each analysis needs to be read and turned into a change. Each change needs to be checked against the rest of the system.

Doing that by hand, one conversation at a time, is exactly the kind of sequential work a long-context model can compress. We still made the decisions. Savant did the reading, cross-referencing and drafting at a scale we could not match in the same week.

## Why this shape fits the benchmark

Farming Bench evaluates whether a model can hold a year together: plant in spring, remember it in fall, and live with the consequences in between.

Building it asked for the same skill in a different form. The work was not "write one file." It was "keep an entire system consistent while changing thousands of files inside it."

That is why Savant was the right model for this build. The long-context work was not a demo feature bolted onto a short-context workflow. It was the workflow.

## What is still open

Farming Bench is a work in progress. The engine and evidence plumbing are deep, the game mode is playable, and the public AI leaderboard is not open yet. Until the project reaches a gold state, results are likely to change.

The code is MIT licensed and available at [github.com/grctest/farmer-bench](https://github.com/grctest/farmer-bench), including the parts this loop touched.

This build was made with SubQ Savant during its free week. The farm is the argument: a long horizon is only useful if you can keep it in view.
