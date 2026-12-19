---
permalink: /enterprise-architecture/archimate-ai-agents/
title: "AI Agents in ArchiMate: Who Is Accountable?"
description: "How to show an AI agent in an ArchiMate model without implying that the software owns the outcome, and what Archi 5.6 refuses."
lang: en
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Modeling AI agents in ArchiMate without fake accountability",
  "description": "How to show an AI agent in an ArchiMate model without implying that the software owns the outcome, and what Archi 5.6 refuses.",
  "url": "https://mohammed-brueckner.com/enterprise-architecture/archimate-ai-agents/",
  "inLanguage": "en",
  "proficiencyLevel": "Intermediate",
  "datePublished": "2026-10-22",
  "dateModified": "2026-12-19",
  "author": { "@id": "https://mohammed-brueckner.com/#person" },
  "isPartOf": { "@id": "https://mohammed-brueckner.com/enterprise-architecture/#page" },
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://mohammed-brueckner.com/enterprise-architecture/archimate-ai-agents/" },
  "about": [
    { "@type": "Thing", "name": "ArchiMate 4" },
    { "@type": "Thing", "name": "AI Agents" },
    { "@type": "Thing", "name": "Enterprise Architecture" },
    { "@type": "Thing", "name": "Accountability" }
  ],
  "citation": [
    "https://publications.opengroup.org/w262",
    "https://www.opengroup.org/The-Open-Group-Announces-ArchiMate%C2%AE-4-Specification"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://mohammed-brueckner.com/" },
    { "@type": "ListItem", "position": 2, "name": "Enterprise Architecture", "item": "https://mohammed-brueckner.com/enterprise-architecture/" },
    { "@type": "ListItem", "position": 3, "name": "AI Agents in ArchiMate 4", "item": "https://mohammed-brueckner.com/enterprise-architecture/archimate-ai-agents/" }
  ]
}
</script>

# Modeling AI agents in ArchiMate without fake accountability

A box labelled "Order agent" with arrows to everything invites the question nobody in the review can answer: who is responsible when it promises a customer the wrong cake?

I keep three sentences apart:

1. **The component performs this computation.** Model it as an Application Component.
2. **The component is given this responsibility here.** Model the work as behaviour the component is assigned to.
3. **This person or organisation is accountable for the outcome.** Name an actor, and keep the decision rights in a record outside the diagram.

If the third sentence has no name in it, the model is not finished.

---

<a id="what-archimate-4-changes-for-this-work"></a><a id="tooling-and-migration-notes"></a>

## What your tool will accept

ArchiMate 4, [released by The Open Group in April 2026](https://www.opengroup.org/The-Open-Group-Announces-ArchiMate%C2%AE-4-Specification), has a generic Role that a person and a component can both fill. [The Open Group's white paper](https://publications.opengroup.org/w262) explains why. The tools I tested in December 2026 were still on the older element set: Archi 5.6 refuses to assign an application component to a business role or a business process.

What it accepts takes one more element. The component is assigned to an application process, and that process realizes the business process.

---

<a id="the-decision-table"></a><a id="a-worked-example-onboarding-with-an-exception-path"></a><a id="where-the-notation-stops"></a><a id="the-accountability-checklist"></a>

## The worked example

Part VII of [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) models an assistant that answers a bakery's phone lines before ten in the morning. It prints the view as Archi accepts it, with a human exception path, and the decision record that says what the assistant may not do. An eight-point checklist covers the review, and in the exercise you model a dispatch agent that may never cancel an order. [The book is on LeanPub](https://leanpub.com/diagrams-that-dont-lie).

---

**Related:** [AI Agents in TOGAF](../ai-agents-togaf/) · [Enterprise Architecture](../) · [Architecture as Code](../../archimate/)
