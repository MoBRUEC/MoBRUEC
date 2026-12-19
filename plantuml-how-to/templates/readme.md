---
permalink: /plantuml-how-to/templates/
title: "PlantUML ArchiMate Templates: Five Views"
description: "Five ArchiMate views in PlantUML, the question each one answers, and two modelling mistakes Archi rejects. Full templates are in my book on LeanPub."
---

# PlantUML ArchiMate templates: five views, five questions

<a id="template-1-application-landscape"></a>This is an application landscape for a bakery chain that has just bought a delivery start-up. It has one grouping per company, because after an acquisition the steering committee asks "who owns this?" first.

![ArchiMate application landscape of Brezn & Bytes and KurierKatze, with services between the applications and their users](/assets/diagrams-that-dont-lie/application-landscape.png)

It is the first of five templates in my book [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie):

| Template | Question it answers | Reader |
|---|---|---|
| Application landscape | Which applications do we run, who uses them, where does an order go? | CTO, steering committee |
| <a id="template-2-technology-layer"></a>Technology layer | What runs where, and how is it connected? | Operations, security, audit |
| <a id="template-3-business-view"></a>Business view | Who does what, in which order, for which capability? | Business managers |
| <a id="template-4-migration-view-current--target"></a>Migration view | What changes, in which order, and what does each step deliver? | Steering committee |
| <a id="template-5-system-architecture-diagram"></a>One component, top to bottom | How does this service connect the business process to the machine it runs on? | New developers, auditors |

---

## If you copied the earlier templates from this page

Two relationships in them render in PlantUML and are refused by Archi, which checks every relationship against the ArchiMate specification:

- **Application component to node.** The old migration and system views assigned components directly to a server or cluster. Use the artifact in between: the container image realizes the component, and the node is assigned to the image.
- **Capability to process.** The old business view aggregated processes under a capability. In ArchiMate the process realizes the capability.

The five templates in the book were loaded into Archi 5.6 as well as rendered in PlantUML. Each comes with its full source, the rendered view and notes on adapting it to your own landscape. [Get them on LeanPub](https://leanpub.com/diagrams-that-dont-lie).

---

**Related:** [Your first ArchiMate diagram](../) · [Troubleshooting](../troubleshooting/) · [Architecture as Code](../../archimate/)
