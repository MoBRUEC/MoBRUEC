---
title: "PlantUML C4 Diagrams: Two Rules to Know"
description: "C4 diagrams with PlantUML: the bundled library, which level answers which question, and two mistakes that render without a warning."
permalink: /plantuml-how-to/c4-diagrams/
---

# C4 diagrams with PlantUML

<a id="setup-the-c4-plantuml-library"></a>The C4 library is bundled with PlantUML. One include per file is enough, because the container library loads the context level with it:

```plantuml
!include <C4/C4_Container>
```

<a id="c4-vs-archimate-pick-by-audience"></a><a id="level-1-system-context-diagram"></a><a id="level-2-container-diagram"></a><a id="level-3-component-diagram"></a>A **context** view shows the system as one box with its users and neighbours, which suits a board. A **container** view shows what runs and how the parts talk, which is what an engineer needs during an outage. I draw the component level only when a container is too big to read in one sitting. For "which business capability does this support?", C4 has no answer and you need [ArchiMate](../).

---

<a id="layout-and-styling-notes"></a><a id="common-traps"></a>

## Two mistakes you will not be warned about

**Short direction suffixes.** `Rel_R` works in C4-PlantUML. Copy the habit into an ArchiMate file and `Rel_Flow_R` stops with a syntax error. The long form, `Rel_Right` and `Rel_Flow_Right`, works in both.

**Levels that disagree.** A system in the context view has to come back under the same name as a boundary in the container view. Nothing checks this for you, and the two drift when nobody owns the list of names.

---

## Let the Compose file draw it

In my LeanPub book [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) nobody types the container view. A 125-line Python script reads `docker-compose.yml`, writes the C4 file, and fails the pull request when the committed view no longer matches. Part IV prints the script and the GitHub Actions workflow in full. It also puts a cache on trial that passed every check and should still have been rejected.

---

**Related:** [PlantUML vs. Mermaid](../plantuml-vs-mermaid/) · [Templates](../templates/) · [c4model.com](https://c4model.com/), Simon Brown's reference
