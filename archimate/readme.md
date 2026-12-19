---
permalink: /archimate/
title: "Architecture as Code with ArchiMate"
description: "Why drawn architecture diagrams go stale, what keeping them as text fixes, and what it does not. A short preview of Diagrams That Don't Lie."
---

# Architecture as Code: why the diagram on the wiki is wrong

On Friday an architect finishes a view of the order platform and exports a PNG for Thursday's steering committee. On Monday a developer merges a pull request that puts a queue between two services. Two colleagues approve it and the tests pass. On Thursday the committee approves a roll-out based on a direct call that was never built.

Nobody broke a rule. The PNG sat in a slide deck that the pull request never touched.

---

<a id="the-diagram-dilemma-manual-tools-in-an-automated-world"></a><a id="plantuml-and-archimate-the-solution-hiding-in-plain-sight"></a>

## What text fixes

Keep the diagram as a PlantUML file next to the code and the queue shows up in the same pull request, as three added lines a reviewer can read. Git can merge two versions of it, and the pipeline can render it on every commit.

<a id="understanding-archimate-enterprise-architectures-standard-language"></a>For enterprise views I write those files in ArchiMate, the Open Group's modelling language. Its specification says which relationship may connect which elements, so a tool such as Archi can refuse a wrong arrow.

<a id="text-is-reviewable-evidence-is-stronger"></a>

## What it does not fix

A text file can describe a cache nobody installed as fluently as a drawing can, and a coding agent will write you one in under a minute. To catch that, you have to generate the view from the files that run the system, or ask for the line of code behind each box.

---

<a id="starting-today"></a>

## The book

The Friday diagram opens [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie), my book on architecture as code. The rest of it builds the repository in which that Thursday meeting goes differently: the pipeline checks the diagrams against the system, and coding agents work under rules that demand evidence. The [free sample](https://leanpub.com/diagrams-that-dont-lie/sample.pdf) contains all of Part I, including the pull request as a diff. [The full book is on LeanPub](https://leanpub.com/diagrams-that-dont-lie).

---

**On this site:** [Your first ArchiMate diagram](../plantuml-how-to/) · [Archify](../archify/), where an agent has to prove its boxes · [APIOps as Code](../apiops/) · [Enterprise Architecture](../enterprise-architecture/)
