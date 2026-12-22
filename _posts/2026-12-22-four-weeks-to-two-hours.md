---
layout: note
title: Four weeks to two hours
summary: Building an LLM agent for data mapping, and what evaluating it every week taught me.
---

At Moody’s Analytics, 14 banking products share one data dictionary. Whenever a team brought in new data, someone had to map each attribute to that dictionary by hand. Mapping 200 attributes took four weeks, and the work held up everything that depended on it.

## A narrow problem worth automating

Mapping is a matching task. You read what an attribute means, compare it with a long list of definitions and pick the closest one. That made it a good fit for a language model, so I secured funding for an agent to do it.

## Building it small

I built the agent with one software engineer. It uses a GPT model connected to the dictionary’s GitHub repository through an MCP server built on FastAPI and MongoDB, so it works from the current definitions. It also condenses long attribute descriptions before matching them, which speeds up the mapping. We piloted it within six months and released it in November 2025.

Mapping 200 attributes used to take four weeks. Now it takes two hours or less.

## Measuring it every week

The agent’s suggestions are still reviewed in our weekly governance meetings, and those reviews are also how I evaluate it. Accuracy sits at about 85%. When I traced the errors, most came down to how much context the user had given it. A short, vague description gets a vague match.

That changed how I think about improving it. The biggest gains were not going to come from a better model alone, but from helping users give the agent what it needs.

## When the model changes underneath you

Then the GPT model it was built on was scheduled for retirement, and there were no resources to maintain the original build. Rather than let it lapse, I rebuilt it in my own time as a Claude skill, so people can use it inside a tool they already have open. It is now in pilot, and the rebuild is also my chance to tackle the context problem directly.

## What I would tell someone starting out

- **Measure from the start.** Regular reviews of real outputs told me more than any demo.
- **Look at the inputs.** Most of our errors came from what users gave the agent, not from the model.
- **Plan for the model to change.** The one you build on may not be there in a year.
