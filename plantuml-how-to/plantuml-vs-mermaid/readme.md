---
permalink: /plantuml-how-to/plantuml-vs-mermaid/
title: "PlantUML vs Mermaid: Which Should You Use?"
description: "Three questions decide between PlantUML and Mermaid for architecture diagrams, plus what happened when I gave both the same C4 view."
---

# PlantUML vs. Mermaid: three questions that settle it

<a id="the-decision"></a><a id="the-short-version"></a>

1. **Does the diagram follow ArchiMate or C4?** Use PlantUML. Mermaid has no ArchiMate.
2. **Where does it live?** For a README that people edit in the browser, use Mermaid: GitHub and GitLab draw it without a build step. For an architecture repository with a pipeline, use PlantUML.
3. **How big will it get?** Ten boxes work in either, and by thirty you want the layout control PlantUML gives you.

I use both, Mermaid for READMEs and PlantUML for the architecture repository.

---

<a id="where-mermaid-genuinely-wins"></a><a id="where-plantuml-genuinely-wins"></a>

## The same C4 view in both

An earlier version of this page said Mermaid does not speak C4. It does, in a diagram type its documentation marks as experimental. For my book I translated a system context view line for line. The element and relationship lines came out identical to the PlantUML version and only the header changed.

The pictures differed. PlantUML put the view in one readable row. Mermaid drew it tall and narrow, with one arrow label running across a box, and its setting for more shapes per row did not change that render.

Both sources, the Mermaid render and a sequence diagram written in both languages are in Part III of [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie), on LeanPub. It ends with an exercise: six requests to an architecture team, and you choose the notation for each.

---

**Related:** [Your first ArchiMate diagram in PlantUML](../) · [C4 diagrams with PlantUML](../c4-diagrams/) · [Archify](../../archify/)
