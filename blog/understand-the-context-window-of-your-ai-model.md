---
title: Understand the context window of your AI model
excerpt: Long AI sessions quietly lose context. Three questions to ask before you blame the model.
publishedAt: 2026-07-11T22:59:23.000Z
draft: false
cover: /assets/cms/blog/understand-the-context-window-of-your-ai-model.png
coverAlt: Dashed frame around the newest lines of a long page of text
author: hari-krishna
categories:
  - tech
seo:
  title: ''
  description: ''
---

If there is one habit that makes builders more effective with AI, it is understanding the context window of the model they use.

The context window is how much the model can hold in mind at once: your instructions, the conversation so far, the files it has read and the results of its own work. When a long task fills that window, tools compact the session. Compaction keeps the session alive, but it can quietly drop things that mattered.

When that happens, the model may miss a constraint you set earlier, repeat a decision you already made, or drift away from the goal. It looks like the model got worse. Often the model is fine and the session is the problem.

## Three questions to ask first

Before you blame the model, ask:

1. How large is the context window of this model?
2. Is this still the right session for this work, or has it grown past its useful life?
3. Should this work be split across sessions, each with a clear job?

## A boring skill that pays off

Context management is not exciting. It is also one of the cheapest ways to get better results. A well-scoped session on a smaller, cheaper model often beats a sprawling session on a larger one. Keeping sessions short and focused makes cheaper models more useful.

*This post expands on a note first shared on LinkedIn by Hari Krishna Ganji.*
