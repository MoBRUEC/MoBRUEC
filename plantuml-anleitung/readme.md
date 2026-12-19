---
title: "PlantUML mit ArchiMate: Erstes Diagramm"
description: "Ein erstes ArchiMate-Diagramm mit PlantUML in elf Zeilen: installieren, rendern, Beziehungen richtig lesen. Mehr dazu in meinem Buch auf LeanPub."
permalink: /plantuml-anleitung/
lang: de
alternates:
  - lang: en
    href: https://mohammed-brueckner.com/plantuml-how-to/
  - lang: de
    href: https://mohammed-brueckner.com/plantuml-anleitung/
  - lang: x-default
    href: https://mohammed-brueckner.com/plantuml-how-to/
---

# PlantUML mit ArchiMate: das erste Diagramm

<a id="ein-erstes-archimate-beispiel"></a>Die ArchiMate-Bibliothek steckt bereits im PlantUML-Jar. Diese elf Zeilen ergeben ein vollständiges Diagramm:

```plantuml
@startuml bestellung
!include <archimate/Archimate>
title Brezn & Bytes: wer nimmt die Bestellung an?

Business_Actor(customer, "Kunde")
Application_Component(shopWeb, "Shop Web")
Application_Component(orderService, "Order Service")

Rel_Serving(shopWeb, customer, "bestellt online")
Rel_Flow(shopWeb, orderService, "neue Bestellung")
@enduml
```

<a id="installation-und-schnellstart"></a><a id="export-und-qualität"></a>Sie brauchen dafür Java, Graphviz und das Jar von [plantuml.com/download](https://plantuml.com/download). Gerendert wird so:

```bash
java -jar plantuml.jar -tsvg bestellung.puml
```

SVG bleibt in Präsentationen scharf und wird nicht abgeschnitten. PNG endet bei 4096 Pixeln pro Seite, ohne Warnung.

---

<a id="die-häufigsten-fehler"></a>

## Drei Fehler, die PlantUML nicht meldet

- **Serving verkehrt herum.** Der Pfeil zeigt vom Anbieter zum Nutzer. `Rel_Serving(shopWeb, customer)` heißt: Shop Web bedient den Kunden.
- **`linetype ortho` ohne Graphviz.** PlantUML ignoriert die Zeile und zeichnet Kurven.
- **`$ARCH_SPECIAL_SHAPES` nach dem Include.** So stand es früher auch auf dieser Seite. Die Einstellung wirkt nur, wenn sie vor `!include` steht.

---

<a id="warum-diagramme-als-code"></a><a id="vorlagen-und-vertiefung"></a>

## Das Buch dazu

In [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) übernimmt eine Münchner Bäckereikette einen Fahrradkurier und muss klären, was ihr jetzt eigentlich gehört. Das Buch zeigt an diesem Fall unter anderem fünf ArchiMate-Vorlagen und eine Container-Sicht, die direkt aus der Compose-Datei entsteht.

Es ist auf Englisch geschrieben, umfasst 133 Seiten und erscheint als PDF [auf LeanPub](https://leanpub.com/diagrams-that-dont-lie). Teil I steht vollständig in der [kostenlosen Leseprobe](https://leanpub.com/diagrams-that-dont-lie/sample.pdf).

---

**Kurz beantwortet (englisch):** [Vorlagen](../plantuml-how-to/templates/) · [Fehlersuche](../plantuml-how-to/troubleshooting/) · [linetype ortho](../plantuml-how-to/skinparam/) · [C4](../plantuml-how-to/c4-diagrams/) · [PlantUML oder Mermaid](../plantuml-how-to/plantuml-vs-mermaid/) · [jArchi](../jArchi-Build/)
