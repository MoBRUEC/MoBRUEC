---
permalink: /plantuml-how-to/
title: "PlantUML with ArchiMate: Guide and Examples"
description: "PlantUML and ArchiMate by example: setup, an architecture diagram you can copy, all 11 relationships, and how to get a model into Archi or Sparx EA."
alternates:
  - lang: en
    href: https://mohammed-brueckner.com/plantuml-how-to/
  - lang: de
    href: https://mohammed-brueckner.com/plantuml-anleitung/
  - lang: x-default
    href: https://mohammed-brueckner.com/plantuml-how-to/
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "PlantUML with ArchiMate: guide and examples",
  "description": "PlantUML and ArchiMate by example: setup, an architecture diagram you can copy, all 11 relationships, and how to get a model into Archi or Sparx EA.",
  "url": "https://mohammed-brueckner.com/plantuml-how-to/",
  "inLanguage": "en",
  "proficiencyLevel": "Beginner",
  "dependencies": "Java runtime, PlantUML, Graphviz",
  "author": {
    "@type": "Person",
    "name": "Mohammed Brückner",
    "url": "https://mohammed-brueckner.com"
  },
  "publisher": {
    "@type": "Person",
    "name": "Mohammed Brückner",
    "url": "https://mohammed-brueckner.com"
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://mohammed-brueckner.com/plantuml-how-to/"
  },
  "about": [
    { "@type": "Thing", "name": "PlantUML" },
    { "@type": "Thing", "name": "ArchiMate" },
    { "@type": "Thing", "name": "Enterprise Architecture" },
    { "@type": "Thing", "name": "Diagrams as Code" }
  ],
  "hasPart": [
    { "@type": "WebPage", "name": "PlantUML ArchiMate Templates", "url": "https://mohammed-brueckner.com/plantuml-how-to/templates/" },
    { "@type": "WebPage", "name": "PlantUML Troubleshooting", "url": "https://mohammed-brueckner.com/plantuml-how-to/troubleshooting/" },
    { "@type": "WebPage", "name": "PlantUML vs Mermaid", "url": "https://mohammed-brueckner.com/plantuml-how-to/plantuml-vs-mermaid/" },
    { "@type": "WebPage", "name": "PlantUML C4 Diagrams", "url": "https://mohammed-brueckner.com/plantuml-how-to/c4-diagrams/" }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://mohammed-brueckner.com/" },
    { "@type": "ListItem", "position": 2, "name": "PlantUML with ArchiMate", "item": "https://mohammed-brueckner.com/plantuml-how-to/" }
  ]
}
</script>

# PlantUML with ArchiMate: guide and examples

<a id="quick-start-examples"></a><a id="simple-example"></a>The ArchiMate library ships inside the PlantUML jar. These eleven lines are a complete diagram:

```plantuml
@startuml hello-order
!include <archimate/Archimate>
title Brezn & Bytes: who takes the order

Business_Actor(customer, "Customer")
Application_Component(shopWeb, "Shop Web")
Application_Component(orderService, "Order Service")

Rel_Serving(shopWeb, customer, "order online")
Rel_Flow(shopWeb, orderService, "new order")
@enduml
```

![ArchiMate diagram: Shop Web serves the Customer and sends new orders to the Order Service](/assets/diagrams-that-dont-lie/hello-order.png)

<a id="local-setup-guide"></a><a id="usage-and-export"></a>To render it, install Java and Graphviz, download the jar from [plantuml.com/download](https://plantuml.com/download), and run:

```bash
java -jar plantuml.jar -tsvg hello-order.puml
```

In a relationship, the first argument is the source. `Rel_Serving(shopWeb, customer)` reads "Shop Web serves the customer". PlantUML draws the reverse just as happily, so read each line aloud before you commit it.

---

<a id="a-real-world-enterprise-case"></a>

## A PlantUML architecture diagram to copy

This application view of a web shop answers one question: which applications handle an order, and which of them are outside our control?

```plantuml
@startuml application-architecture
!include <archimate/Archimate>
left to right direction
!theme plain
skinparam linetype polyline
title Web shop: application architecture

Business_Actor(customer, "Customer")

Grouping(shop, "Web shop") {
  Application_Component(web, "Storefront")
  Application_Component(orders, "Order Service")
  Application_Component(stock, "Inventory Service")
  Application_DataObject(order, "Order")
}
Grouping(ext, "Outside our control") {
  Application_Component(pay, "Payment provider")
}

Rel_Serving(web, customer)
Rel_Flow(web, orders, "new order")
Rel_Access_rw(orders, order)
Rel_Serving(stock, orders, "stock level")
Rel_Serving(pay, orders, "card payment")
@enduml
```

![PlantUML application architecture diagram of a web shop with storefront, order service, inventory service and an external payment provider](/assets/diagrams-that-dont-lie/application-architecture.png)

Change the names, keep the two groupings, and label only the arrows people will ask about. For a view that runs from the business process down to the cluster, take the [system architecture template](templates/#template-5-system-architecture-diagram).

---

<a id="archimate-relationship-cheat-sheet"></a>

## ArchiMate relationships in PlantUML

| Macro | Read `Rel_X(a, b)` as |
|---|---|
| `Rel_Serving` | a serves b, from provider to consumer |
| `Rel_Assignment` | a performs or runs b |
| `Rel_Realization` | a makes b real |
| `Rel_Access` | behaviour a uses data b; add `_r`, `_w` or `_rw` |
| `Rel_Flow` | something moves from a to b |
| `Rel_Triggering` | a causes b, in time |
| `Rel_Composition` | a consists of b, and b cannot exist without it |
| `Rel_Aggregation` | a groups b, and b can exist alone |
| `Rel_Influence` | a affects b without providing it |
| `Rel_Specialization` | a is a kind of b |
| `Rel_Association` | a and b are related, details open |

PlantUML checks the spelling of these macros and draws any combination. Archi knows which ones the specification allows.

---

## The line that does nothing

Earlier versions of this guide, like most ArchiMate examples on the web, set `!global $ARCH_SPECIAL_SHAPES = %true()` after the include. PlantUML reads that flag while it loads the library, so by then it has no effect. Put it above the `!include` and services turn into pills and actors into stick figures.

I found it while rerunning everything I had written about PlantUML for my book. The long version of this guide now lives there.

---

<a id="integration-with-archi"></a><a id="from-plantuml-to-archi-model"></a><a id="what-about-sparx-enterprise-architect"></a>

## Getting PlantUML into Archi or Sparx Enterprise Architect

**Archi** needs a script, because it has no PlantUML import. Mine use the [jArchi plug-in](../jArchi-Build/), and the book prints them in full.

**Sparx Enterprise Architect** imports [XMI](https://sparxsystems.com/enterprise_architect_user_guide/17.1/model_exchange/importxmi.html), and PlantUML can write it:

```bash
java -jar plantuml.jar -xmi:star diagram.puml
```

Use `:star`: plain `-xmi` dropped the relationship from my class diagram test. An ArchiMate view comes out as UML components, without its ArchiMate types. I have no EA licence, so I have not tested the import itself. An earlier version of this page mentioned a PlantUML import built into EA; I could not find it in the Sparx documentation. For sequence and C4 diagrams there are [community scripts](https://github.com/gobravedave/Enterprise-Architect) that run inside EA.

In the other direction, export the EA model to XMI and turn its elements and connectors into PlantUML with a small script.

---

## The book: Diagrams That Don't Lie

### Is there a book on PlantUML and ArchiMate?

Yes: I wrote *Diagrams That Don't Lie*, on drawing ArchiMate views in PlantUML and checking them against the system they describe. A web search on 20 December 2026 found no other book on the two together. *Mastering ArchiMate* by Gerben Wierda covers the language itself in more depth, and the [PlantUML documentation](https://plantuml.com/archimate-diagram) lists the macros.

[![Cover of Diagrams That Don't Lie by Mohammed Brückner](/assets/diagrams-that-dont-lie/cover.jpg)](https://leanpub.com/diagrams-that-dont-lie)

[*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) is a 133-page PDF on LeanPub. A Munich bakery chain buys a bicycle delivery start-up, and its architects have to say what they now own. You follow them through:

- <a id="advanced-features"></a><a id="styling-and-customization"></a><a id="business-domain-views"></a>PlantUML from setup to styling: all 60 ArchiMate element macros, the 11 relationships with their directions, five templates, and the styling that works on ArchiMate elements
- Choosing a notation: C4, ArchiMate, sequence diagrams and Mermaid, matched to the reader who asked
- <a id="working-with-plantuml-in-2026"></a>Diagrams that follow the system: a container view generated from the Compose file, and a pipeline that fails the pull request when the two disagree
- Coding agents: seven recorded runs, including the one where the agent drew a cache nothing uses
- Archi: building jArchi from source, then moving a view from PlantUML to Archi and back with zero differences

Every listing is printed in full and was run on PlantUML 1.2026.10. [Get the book on LeanPub](https://leanpub.com/diagrams-that-dont-lie), or read the [free sample](https://leanpub.com/diagrams-that-dont-lie/sample.pdf) first: it has all of Part I, this first diagram and one of the agent runs.

---

<a id="troubleshooting"></a><a id="templates-and-further-reading"></a>

## Short answers on this site

- [Templates](templates/): a system architecture diagram to copy, and the question each of five views answers
- [Troubleshooting](troubleshooting/): four failures that PlantUML does not report clearly
- [skinparam linetype ortho](skinparam/): why the lines still curve, plus rectangle colours, dpi and font size
- [C4 diagrams](c4-diagrams/): two mistakes that render without a warning
- [PlantUML vs. Mermaid](plantuml-vs-mermaid/): three questions that settle it
- [jArchi for Archi 5.6](../jArchi-Build/): which version fits, and why people build it themselves
- [Auf Deutsch](../plantuml-anleitung/): die Kurzfassung dieser Seite

---

**About the author:** Mohammed Brückner is an enterprise architect in Munich. He also wrote [Platform Economies](https://platformeconomies.com) and runs [workshops on architecture as code](https://mohammed-brueckner.com/speaking/).
