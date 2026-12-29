---
title: "APIOps as Code: API Lifecycle in PlantUML"
description: "APIOps explained: the API lifecycle from CI/CD to APIOps, documented as code with PlantUML — maturity stages, pipeline diagrams, and why APIs are products, not plumbing."
permalink: /apiops/
---

# APIOps as Code: Documenting the API Lifecycle with PlantUML

CI/CD automated how we ship code. APIOps automates how we ship APIs — the design, review, publish, and deprecate cycle that most organizations still run on meetings and wiki pages. This guide covers the lifecycle, the maturity stages, and how to document all of it as code.

The APIOps cycle also drives Part Four of my book [Platform Economies](https://platformeconomies.com), where the lifecycle becomes part of the operating model.

> 📚 Diagrams on this page are PlantUML. New to it? [Your first PlantUML diagram](https://mohammed-brueckner.com/plantuml-how-to/) · [C4 diagrams with PlantUML](https://mohammed-brueckner.com/plantuml-how-to/c4-diagrams/)

---

## Table of Contents

- [From CI/CD to APIOps](#from-cicd-to-apiops)
- [The APIOps Cycle](#the-apiops-cycle)
- [Maturity Stages](#maturity-stages)
- [Documenting the Pipeline as Code](#documenting-the-pipeline-as-code)
- [The Measurement Trap](#the-measurement-trap)

---

## From CI/CD to APIOps

CI/CD answered: how do we get code from laptop to production safely? APIOps answers a harder question: how do we get an API from idea to a managed, versioned, monetizable product — repeatedly, at scale, without a committee?

The gap is real. Many organizations have pipelines for code and process theater for APIs. An API can pass review and reach the catalogue without anyone agreeing when to retire it. Put the retirement policy beside the versioned specification. Without it, the result is activity without evidence of value: teams count calls and releases while avoiding the harder question of which APIs deserve to exist.

APIOps treats the API lifecycle like a pipeline: versioned specifications, automated linting and breaking-change detection, contract tests, catalog publication, and retirement policies — all as code, all in Git, all reviewable.

## The APIOps Cycle

Six stages, one cycle — at a glance:

```mermaid
flowchart LR
    D["1. Design<br>OpenAPI spec in Git"] --> R["2. Review<br>linting, governance"]
    R --> B["3. Build &amp; Test<br>contract tests, mocks"]
    B --> P["4. Publish<br>catalog, docs, keys"]
    P --> O["5. Operate<br>monitor value, not uptime"]
    O --> E["6. Evolve / Retire<br>version, deprecate"]
    E -.->|"feedback loop"| D
```

The same cycle as PlantUML source — copy it, adapt it, put it in your repo:

```plantuml
@startuml
!theme plain
left to right direction
skinparam linetype ortho

title The APIOps Cycle

rectangle "1. Design\n(OpenAPI spec in Git)" as design #FDF6EC
rectangle "2. Review\n(linting, governance checks)" as review #FDF6EC
rectangle "3. Build & Test\n(contract tests, mocks)" as build #FDF6EC
rectangle "4. Publish\n(catalog, docs, keys)" as publish #FDF6EC
rectangle "5. Operate\n(monitor value, not just uptime)" as operate #FDF6EC
rectangle "6. Evolve / Retire\n(version, deprecate, sunset)" as evolve #FDF6EC

design -right-> review
review -right-> build
build -right-> publish
publish -right-> operate
operate -right-> evolve
evolve -up-> design : feedback loop

@enduml
```

The stage everyone skips is the feedback loop from 6 back to 1. APIs that never retire accumulate into the kind of landscape that makes migration programs necessary. Deprecation is a feature of the lifecycle, not a failure of the API.

The book splits this work into five lines and twenty-seven stages:

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="/assets/platform-economies/apiops-cycle-still.png"><img src="/assets/platform-economies/apiops-cycle.gif" alt="Animated APIOps Cycle: a signal travels round five lines, strategy, design, delivery, publish and operate. The closing panel defines maturity as balance across the five lines and their twenty-seven stages." width="540" height="675" loading="lazy" decoding="async" style="height:auto"></picture></p>

## Maturity Stages

Four stages, and most organizations sit at stage two believing they are at stage four:

1. **Ad hoc.** APIs happen inside projects. Discovery means asking around.
2. **Standardized.** Specs and a style guide exist. Compliance is manual — and therefore optional in practice.
3. **Automated.** Specs are linted in CI, breaking changes fail builds, the catalog publishes itself.
4. **Product-managed.** APIs have owners, roadmaps, and success metrics tied to business value.

What each stage looks like from the inside, how to tell where you actually are (as opposed to where the slide deck says you are), and what the jump from 3 to 4 costs — that is the measurement chapter of the book. The jump from 3 to 4 happens when the organization starts treating APIs as products with customers instead of plumbing with consumers. That is a business-model decision, which is why it is a chapter in a book about platform economics and not a chapter in a Jenkins manual.

## Documenting the Pipeline as Code

The APIOps pipeline itself deserves a diagram — this one in C4 notation, because the audience is the engineering team that builds it:

```plantuml
@startuml
!include <C4/C4_Container>
left to right direction

title APIOps Toolchain — Container View

Person(dev, "API Developer")

Container(repo, "API Spec Repository", "Git", "OpenAPI specs, lint rules, contract tests")
Container(ci, "CI Pipeline", "GitHub Actions", "Lint, breaking-change check, contract tests")
Container(catalog, "Developer Portal", "Backstage", "Catalog, docs, ownership")
Container(gateway, "API Gateway", "Kong/Azure APIM", "Keys, policies, analytics")

System_Ext(consumers, "API Consumers")

Rel(dev, repo, "Pushes spec changes")
Rel(repo, ci, "Triggers on pull request")
Rel(ci, catalog, "Publishes on merge")
Rel(ci, gateway, "Deploys config on merge")
Rel(consumers, catalog, "Discovers and subscribes")
Rel(consumers, gateway, "Calls APIs through")

@enduml
```

The two diagrams on this page live in the same repo as this article — which is the point. When the pipeline changes, the diagram changes in the same pull request. Documentation that cannot drift is the only documentation worth maintaining.

## The Measurement Trap

The maturity stages fail quietly when organizations measure the wrong things. Endpoints shipped, requests per second, developer signups — activity metrics. A program can ship forty-seven endpoints and generate less value than one that ships three.

The compression-signal questions are different: what percentage of our APIs generate measurable business value? How many of our developers would pay if we charged? What is our revenue per API call? These are harder to put on a dashboard. They are the only ones that tell you whether your API program is a platform play or a cost center with good uptime.

I treat any partner integration that takes more than 48 hours as a conversion leak:

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="/assets/platform-economies/48-hour-rule-still.png"><img src="/assets/platform-economies/48-hour-rule.gif" alt="Animated clock of the 48-hour rule: partners who integrate within 48 hours reach the end of the line, slower ones drop off it as a conversion leak." width="540" height="675" loading="lazy" decoding="async" style="height:auto"></picture></p>

For a diagnostic of your own program, the [Platform Compression Scorecard](https://mohammed-brueckner.com/scorecard/) scores five signal categories in about five minutes, and API program health shows up in at least three of them.

---

## Further Reading

- **[Platform Economies — the book](https://mohammed-brueckner.com/platform-economies/)** — Part Four covers the APIOps cycle, maturity measurement, and where agentic AI fits the pipeline
- [Enterprise Architecture](https://mohammed-brueckner.com/enterprise-architecture/) — connect API decisions to models, governance, and operating evidence
- [TOGAF, COBIT, ITIL 4, and NIST CSF 2.0](https://mohammed-brueckner.com/enterprise-architecture/togaf-cobit-itil-nist/) — a practical traceability method for decisions that cross organizational boundaries
- [PlantUML with ArchiMate](https://mohammed-brueckner.com/plantuml-how-to/) — a first diagram of the architecture around your APIs
- [PlantUML C4 Diagrams](https://mohammed-brueckner.com/plantuml-how-to/c4-diagrams/) — the notation used for the toolchain diagram
- [Internal Developer Platforms: From Tools to Products](https://mohammed-brueckner.com/developer-platforms/) — the product mindset applied to platforms
- [Architecture as Code](https://mohammed-brueckner.com/archimate/) — why all of this belongs in Git
