---
permalink: /plantuml-how-to/skinparam/
title: "PlantUML skinparam linetype ortho Not Working"
description: "skinparam linetype ortho needs Graphviz. Without it PlantUML ignores the line and draws curves. How to check, and why polyline is often the better choice."
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "PlantUML skinparam linetype ortho: why the lines still curve",
  "description": "skinparam linetype ortho needs Graphviz. Without it PlantUML ignores the line and draws curves. How to check, and why polyline is often the better choice.",
  "url": "https://mohammed-brueckner.com/plantuml-how-to/skinparam/",
  "inLanguage": "en",
  "proficiencyLevel": "Intermediate",
  "dependencies": "PlantUML 1.2026.x, Java runtime, Graphviz (required for linetype)",
  "author": { "@id": "https://mohammed-brueckner.com/#person" },
  "isPartOf": { "@type": "WebPage", "@id": "https://mohammed-brueckner.com/plantuml-how-to/" },
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://mohammed-brueckner.com/plantuml-how-to/skinparam/" }
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://mohammed-brueckner.com/" },
    { "@type": "ListItem", "position": 2, "name": "PlantUML with ArchiMate", "item": "https://mohammed-brueckner.com/plantuml-how-to/" },
    { "@type": "ListItem", "position": 3, "name": "skinparam and layout", "item": "https://mohammed-brueckner.com/plantuml-how-to/skinparam/" }
  ]
}
</script>

# PlantUML skinparam linetype ortho: why the lines still curve

<a id="why-ortho-is-silently-ignored"></a>`skinparam linetype ortho` needs Graphviz. When Graphviz is missing, PlantUML falls back to its own layout engine, Smetana, which accepts the line, ignores it and exits with code 0. Check what you have:

```bash
dot -V
java -jar plantuml.jar -testdot
grep -rn "smetana" .
```

The last command finds diagrams that ask for Smetana themselves with `!pragma layout smetana`. If your laptop has Graphviz and your CI image does not, the same file gives you two different pictures.

<a id="which-diagram-types-linetype-actually-affects"></a>Sequence and activity diagrams never react to `linetype`, because PlantUML lays them out without Graphviz.

---

<a id="linetype-the-three-values"></a>

## Ortho or polyline?

![The same ArchiMate source rendered three times: ortho with Graphviz, ortho under Smetana, polyline with Graphviz](/assets/diagrams-that-dont-lie/linetype-three-renders.png)

This is one source file rendered three ways. With ortho and Graphviz you get right angles, but the router leaves no room for labels: two of them overlap and a third sits on a box. `skinparam linetype polyline` keeps the segments straight and the labels readable, so I use it whenever the arrows carry text.

---

<a id="the-skinparam-rectangle-block"></a><a id="dpi-scale-and-font-size"></a><a id="skinparam-is-legacy-the-style-block"></a><a id="layout-debugging-checklist"></a>

## Styling ArchiMate elements

The picture comes from [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie), my book on LeanPub about keeping architecture diagrams true. Its styling chapter tests each way of changing an ArchiMate element's colour by reading the fill out of the rendered SVG. Most of the `<style>` and `skinparam` recipes have no effect, because the library sets the colour on the element itself. The book shows the ones that work, along with the layout fixes in the order I try them.

---

**Related:** [Your first ArchiMate diagram](../) · [Troubleshooting](../troubleshooting/) · [Templates](../templates/)
