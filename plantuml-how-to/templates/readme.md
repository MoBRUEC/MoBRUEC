---
permalink: /plantuml-how-to/templates/
title: "PlantUML Architecture Templates (ArchiMate)"
description: "A PlantUML system architecture diagram to copy, in ArchiMate notation and valid in Archi, plus five views and the question each one answers."
---

# PlantUML ArchiMate templates, with a system architecture diagram

<a id="template-5-system-architecture-diagram"></a>

## System architecture diagram

One system, from the person who uses it down to the cluster it runs on:

```plantuml
@startuml system-architecture
!include <archimate/Archimate>
!theme plain
skinparam linetype polyline
title Claims portal: system architecture

Business_Role(clerk, "Claims clerk")
Business_Process(handle, "Handle claim")

Application_Service(intake, "Claim intake")
Application_Component(portal, "Claims Portal")
Application_Component(api, "Claims API")
Application_DataObject(claim, "Claim record")

Technology_Artifact(portalImage, "claims-portal image")
Technology_Artifact(apiImage, "claims-api image")
Technology_Node(cluster, "Kubernetes cluster")
Technology_SystemSoftware(db, "PostgreSQL 16")

Rel_Assignment(clerk, handle)
Rel_Serving_Up(intake, handle)
Rel_Realization_Up(portal, intake)
Rel_Flow_Right(portal, api, "claim, JSON/HTTPS")
Rel_Access_rw(api, claim)
Rel_Realization_Up(portalImage, portal)
Rel_Realization_Up(apiImage, api)
Rel_Assignment_Up(cluster, portalImage)
Rel_Assignment_Up(cluster, apiImage)
Rel_Serving_Up(db, api, "SQL")
@enduml
```

![PlantUML system architecture diagram of a claims portal, from the claims clerk through the application layer to the Kubernetes cluster](/assets/diagrams-that-dont-lie/system-architecture.png)

To adapt it, start at the top with the business process and follow one system down. Every relationship in it is allowed by the rules Archi 5.6 ships with. The `_Up` suffixes keep the business layer at the top.

---

## Five views, five questions

<a id="template-1-application-landscape"></a>This is an application landscape for a bakery chain that has just bought a delivery start-up. It has one grouping per company, because after an acquisition the steering committee asks "who owns this?" first.

![ArchiMate application landscape of Brezn & Bytes and KurierKatze, with services between the applications and their users](/assets/diagrams-that-dont-lie/application-landscape.png)

It is the first of five templates in my book [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie):

| Template | Question it answers | Reader |
|---|---|---|
| Application landscape | Which applications do we run, who uses them, where does an order go? | CTO, steering committee |
| <a id="template-2-technology-layer"></a>Technology layer | What runs where, and how is it connected? | Operations, security, audit |
| <a id="template-3-business-view"></a>Business view | Who does what, in which order, for which capability? | Business managers |
| <a id="template-4-migration-view-current--target"></a>Migration view | What changes, in which order, and what does each step deliver? | Steering committee |
| One component, top to bottom | How does this service connect the business process to the machine it runs on? | New developers, auditors |

---

## If you copied the earlier templates from this page

Two relationships in them render in PlantUML and are refused by Archi, which checks every relationship against the ArchiMate specification:

- **Application component to node.** The old migration and system views assigned components directly to a server or cluster. Use the artifact in between, as in the diagram above.
- **Capability to process.** The old business view aggregated processes under a capability. In ArchiMate the process realizes the capability.

The five templates in the book were loaded into Archi 5.6 as well as rendered in PlantUML. Each comes with its full source, the rendered view and notes on adapting it to your own landscape. [Get them on LeanPub](https://leanpub.com/diagrams-that-dont-lie).

---

**Related:** [Your first ArchiMate diagram](../) · [Troubleshooting](../troubleshooting/) · [Architecture as Code](../../archimate/)
