---
layout: post
title: "Superhuman Engineers"
date: 2026-12-02 11:00:00+0800
description: "and software engineering research"
categories: musing essay
giscus_comments: true
related_posts: true
---

One way of thinking about LLM agents is that they are superhuman engineers. This essay argues why it is meaningful to understand agents as superhuman engineers (in contrast to superhuman scientists or designers), then describes what implications this has for ongoing software engineering research.

## The Case for Understanding LLM Agents as Superhuman Engineers

First, what do I mean by a "superhuman engineer" here? To first define _engineering_, I refer to taking some well-defined problem and using tools to answer the problem. A key characteristic here is that in most engineering problems, whether the solution solves the problem is well-defined in an objective way that can often be checked without human involvement. For example, if your television won't turn on, and you hire an electrical engineer to solve your problem, whether the engineer fixed the television so that you can turn it on is something that can be objectively measured.

This stands in contrast to some other possible roles in society. For example, when I think of a _scientist_[^1], the scientist's job is to come up with elegant ideas that can explain the world around us. The difference with engineers is that whether an idea is "elegant" is not necessarily objective, and is partially socially constructed as well. Similarly, when I think of a _designer_, the job is to effectively convey a message to an audience through some medium; whether the design is effective or not is difficult to determine without actually asking the target audience.

Now, the "superhuman" part means that LLM agents are better at engineering than any human alive (and for domains that they currently are not at that level, they soon will be). To restate our definition, this means that LLM agents are better at achieving well-defined tasks than humans are. This is perhaps most evident in software development, where coding agents are rapidly changing how people write code. The frequent use of agents as personal assistants is also an example of 'engineering' under our definition, although not traditionally thought of that way: the user asks the agent to do something, the agent finds a way to achieve it.

Even as LLM agents make increasingly rapid contributions to fields such as mathematics or biology, their contributions are best understood as fantastic engineering feats, rather than scientific feats. Consider the claimed proofs of the [Riemann Hypothesis](https://alpo.ge/remark.pdf) or [Navier-Stokes existence and smoothness](https://openai.com/index/navier-stokes-solution/). A superhuman _scientist/mathematician_ might have distilled the key idea(s) that allows a proof of the Riemann hypothesis. Instead, in the Riemann Hypothesis case, we are given 17 tar files containing proof code, which is a characteristic of an engineering-like approach: the solution works, what more do you need. Similarly, recent applications of LLM agents in [neurotoxins](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design) has LLMs engaged in finding binders to particular toxins, a well-defined task.

## Footnotes

[^1]: I had in mind the natural sciences here, but potentially other disciplines can work too.