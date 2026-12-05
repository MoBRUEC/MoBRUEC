---
permalink: /archimate/
title: "Architecture as Code: Why Your Diagrams Deserve Better"
description: "Architecture diagrams as code: with PlantUML and ArchiMate, a changed dependency shows up as a reviewable diff in the pull request."
---

# Architecture as Code: Why Your Diagrams Deserve Better

When a service dependency changes, I want the pull request to show the change in the diagram too. A PlantUML file gives the reviewer a text diff: the line that adds or removes the dependency sits next to the code that introduced it. Drawing tools that save binary files cannot do that.

I examine the market consequences of treating everything as code in [Platform Economies](https://platformeconomies.com); this guide stays with the architecture workflow.

## Understanding ArchiMate: Enterprise Architecture's Standard Language

ArchiMate emerged from the Open Group in 2004 as a visual modeling language specifically designed for enterprise architecture. Think of it as UML's enterprise-focused cousin, providing standardized notation for describing, analyzing, and visualizing architecture across business, application, and technology layers.

The framework offers something genuinely valuable: a common language that bridges business stakeholders and technical teams. ArchiMate defines clear semantics for concepts like business processes, application components, and technology infrastructure, along with their relationships and dependencies.

Where did this come from? Dutch research institutes and major enterprises collaborated to solve a real problem. Organizations needed consistent ways to communicate complex architectural landscapes without ambiguity. ArchiMate became that standard, gaining adoption across European government agencies and large financial institutions before spreading globally.

## The Diagram Dilemma: Manual Tools in an Automated World

Infrastructure lives in Terraform, APIs in OpenAPI specs and pipelines in declarative YAML. Architecture diagrams often still live in proprietary binary files on personal drives, updated by hand when someone remembers.

Binary diagram files fail on multiple fronts:

**Version control** - Git stores a binary diagram file, but a reviewer cannot see what changed between versions, and two branches cannot be merged.

**Automation** - The pipeline validates Terraform syntax and tests API contracts, while the architecture diagram goes unchecked and can contradict the implementation.

**Access** - Desktop tools keep the model in a format only that application can read, so team members need a licence and an installation, and remote collaboration suffers.

**Drift** - Nobody wants to open the diagram tool, find the right shape and redraw connections every time a service changes, so the diagram falls behind the implementation.

## PlantUML and ArchiMate: The Solution Hiding in Plain Sight

PlantUML supports ArchiMate notation, so the enterprise architecture can live in plain text files next to the code. A reviewer sees an architectural change in the same pull request as the implementation, and the diagram is rendered from that source rather than redrawn.

The transformation from manual diagramming to architecture as code isn't optional anymore. It's the logical extension of everything we've learned about treating infrastructure, configuration, and specifications as code.

[Find hands-on guides for getting started with ArchiMate using PlantUML](/plantuml-how-to/) — and when you are building, go straight to the [ArchiMate templates](https://mohammed-brueckner.com/plantuml-how-to/templates/) or the [troubleshooting catalog](https://mohammed-brueckner.com/plantuml-how-to/troubleshooting/). Working on APIs? See [APIOps as Code](https://mohammed-brueckner.com/apiops/).

## Text Is Reviewable; Evidence Is Stronger

A text diagram gives you a diff. It does not prove that the boxes exist. In my [Archify field test](https://mohammed-brueckner.com/archify/), an agent had to attach repository evidence to every node before rendering the diagram. The first 4,241-byte candidate passed nine validation checks, and the four failures along the way stayed in the write-up because they are more useful than a spotless demo.

Use the two approaches together: PlantUML for reviewable source, Archify when the diagram itself needs an evidence trail. The [Enterprise Architecture hub](https://mohammed-brueckner.com/enterprise-architecture/) connects those tools to governance and operations, including [how to model AI agents without inventing accountability](https://mohammed-brueckner.com/enterprise-architecture/archimate-ai-agents/).

## Starting today

Once the diagram is text, CI can render it on every commit and fail the build when the syntax breaks, a change to the architecture arrives as a pull request, and the model becomes searchable and diffable like the rest of the repository.

No licences or desktop software are needed.

The question isn't whether to make this shift. The question is why we've tolerated manual diagramming for so long when every other aspect of our technical practice has evolved.

It's time architecture documentation joined the rest of our work in the 21st century.

---

Ready to modernize your architecture workflow? [Start with practical PlantUML guides](/plantuml-how-to) that demonstrate how to create professional ArchiMate diagrams using nothing but text files and version control.
