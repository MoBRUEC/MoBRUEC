---
permalink: /enterprise-architecture/ai-agents-togaf/
title: "AI Agents in TOGAF: Governed Integration"
description: "Integrate AI agents into enterprise architecture with TOGAF: two-lens risk classification, EU AI Act and GDPR by design, six patterns, a decision tree, and ADM embedding."
lang: en
image: /enterprise-architecture/ai-agents-togaf/00-framework-overview.jpg
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Integrating AI Agents into Enterprise Architecture: A Governed Path Through TOGAF",
  "description": "Integrate AI agents into enterprise architecture with TOGAF: two-lens risk classification, EU AI Act and GDPR by design, six patterns, a decision tree, and ADM embedding.",
  "url": "https://mohammed-brueckner.com/enterprise-architecture/ai-agents-togaf/",
  "image": "https://mohammed-brueckner.com/enterprise-architecture/ai-agents-togaf/00-framework-overview.jpg",
  "inLanguage": "en",
  "proficiencyLevel": "Intermediate",
  "datePublished": "2026-11-28",
  "dateModified": "2026-12-26",
  "author": { "@id": "https://mohammed-brueckner.com/#person" },
  "isPartOf": { "@id": "https://mohammed-brueckner.com/enterprise-architecture/#page" },
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://mohammed-brueckner.com/enterprise-architecture/ai-agents-togaf/" },
  "about": [
    { "@type": "Thing", "name": "AI Agents" },
    { "@type": "Thing", "name": "TOGAF" },
    { "@type": "Thing", "name": "Enterprise Architecture Management" },
    { "@type": "Thing", "name": "EU AI Act" },
    { "@type": "Thing", "name": "AI Governance" }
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
    { "@type": "ListItem", "position": 3, "name": "AI Agents in TOGAF", "item": "https://mohammed-brueckner.com/enterprise-architecture/ai-agents-togaf/" }
  ]
}
</script>

# Integrating AI Agents into Enterprise Architecture: A Governed Path Through TOGAF

AI agents change processes, applications, data flows and accountability at the same time, which makes them an **enterprise architecture problem** whether or not anyone invites the architects. This guide walks through the framework I built for that problem, one animated diagram per step: classify the agent, design compliance in, map the impact, pick a pattern through a governance-first decision tree, embed it all in the TOGAF ADM, and give every agent an owner.

The market-level version of this argument, how platforms and agents compress the middle ground, is in my book [Platform Economies](https://platformeconomies.com).

---

## The framework at a glance

<figure markdown="0">
<video src="00-framework-overview.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="00-framework-overview.jpg" aria-label="A ring of nine steps around Enterprise Architecture and EAM: Classify, Comply, Map impact, Patterns, Decide, Embed, Enable, Validate, Evolve."></video>
<figcaption markdown="0"><em>Nine steps around the EA core. Each one is a section below.</em></figcaption>
</figure>

Nine steps, in order: **classify** with two lenses, **comply** with the EU AI Act and GDPR, **map impact** across the four TOGAF domains, choose from **six patterns**, **decide** with a governance-first tree, **embed** in the ADM phases, **enable** the organization with registry, RACI and skills, **validate** with practitioners, and **evolve** by extending TOGAF rather than reinventing it.

None of the nine is exotic on its own. The value is in the order. Governance comes before pattern selection, and pattern selection comes before anyone writes a prompt.

---

## Why agents belong in the architecture

<figure markdown="0">
<video src="01-integrated-architecture.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="01-integrated-architecture.jpg" aria-label="Baseline of ERP, CRM and data platform moving through a transition of chatbot PoC and agent prototype to a target state with an LLM pilot, under Describe, Steer, Govern, Plan transitions."></video>
<figcaption markdown="0"><em>Baseline, transition, target state. The usual EAM loop, now with agents in it.</em></figcaption>
</figure>

Three conditions hold at the same time:

- **AI drives process and application change.** The chatbot proof of concept and the agent prototype are already in your transition architecture, whether they appear on a diagram or not.
- **Traditional EA frameworks offer little guidance for AI agents.** TOGAF tells you how to manage change. It does not tell you what an autonomous component that calls APIs on its own does to your risk model.
- **Autonomous agents act on their own**, which is why they need explicit governance.

The sandbox on the side feels safe. It is where shadow IT goes to grow up unsupervised.

---

## Step 1: Classify with two independent lenses

<figure markdown="0">
<video src="02-two-lens-classification.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="02-two-lens-classification.jpg" aria-label="A grid with the architectural lens (reactive, deliberative, hybrid, cross-system) against the cognitive-behavioral lens (reactive to self-learning). Agent A sits bottom left with light controls; Agent B sits top right with heavy oversight, integration depth and control mechanisms."></video>
<figcaption markdown="0"><em>Agent A and Agent B land in opposite corners, and get very different control profiles.</em></figcaption>
</figure>

"Agent" covers everything from a rule-following ticket router to a self-learning system that coordinates other systems. Treating them the same wastes governance on the first and starves the second.

I classify every agent with **two lenses that move independently**:

- **The architectural lens:** how far the agent reaches. Reactive, deliberative, hybrid, or **cross-system**.
- **The cognitive-behavioral lens:** how much the agent decides for itself, on an autonomy ladder from reactive to **self-learning**.

The position on the grid sets the **required controls**: human oversight, integration depth, and control mechanisms. A reactive, single-system agent gets a light touch. A self-learning, cross-system agent gets the full set. Proportionate governance keeps the heavy controls credible.

---

## Step 2: Design compliance in, not on

<figure markdown="0">
<video src="03-regulatory-compliance.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="03-regulatory-compliance.jpg" aria-label="The EU AI Act risk pyramid (unacceptable, high, limited, minimal), a GDPR checklist for agents handling personal data, an automated event log for a high-risk system, and the deploying organization staying accountable for a third-party model."></video>
<figcaption markdown="0"><em>EU AI Act risk tiers, GDPR basics, and the log that proves the agent escalated.</em></figcaption>
</figure>

Two regulations shape the design for agents operating in Europe:

- **The EU AI Act** sorts AI systems into risk tiers. Unacceptable is prohibited. **High risk** brings duties such as automatic event logging and log retention. Limited risk brings transparency duties. Minimal risk brings no specific duties.
- **GDPR** applies whenever an agent touches personal data: a clear legal basis, data minimization, defined retention periods, and working data subject rights.

The architectural consequence is the part that usually gets missed. **Logging is an architecture requirement, not a feature request.** If the event log for a claims-triage agent cannot show that it escalated to a human, you cannot prove it did.

And buying the model does not buy you out of accountability. A **third-party provider supplies the model; the deploying organization stays accountable** for how its agents operate. Your vendor contract will not attend the audit.

This is architectural guidance, not legal advice. Classify concrete systems with your legal and compliance teams. For tracing a requirement like this from business objective to operating evidence, see [TOGAF, COBIT, ITIL 4, and NIST CSF 2.0](../togaf-cobit-itil-nist/).

---

## Step 3: Map the impact across all four TOGAF domains

<figure markdown="0">
<video src="04-four-togaf-domains.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="04-four-togaf-domains.jpg" aria-label="Four TOGAF domains with required changes. Business: goal alignment, process redesign, measurable ROI. Data: lineage, quality controls, unstructured data. Application: integration layer, API decoupling, core logic intact. Technology: scalable infrastructure, drift monitoring, runtime safety. Each row ends in a legacy blocker."></video>
<figcaption markdown="0"><em>Every domain changes. Every domain hits legacy.</em></figcaption>
</figure>

An agent is never "just an application change". Each TOGAF domain has to adapt before agents fit in:

| Domain | What has to change |
|---|---|
| **Business** | Goal alignment, process redesign, measurable ROI |
| **Data** | Data lineage, quality controls, access to unstructured data |
| **Application** | An integration layer, API decoupling, core logic left intact |
| **Technology** | Scalable infrastructure, drift monitoring, runtime safety |

Rigid legacy systems are the main obstacle in all four domains. In the application row, the goal is to keep core logic intact and put agents behind a decoupled integration layer. Agents that reach directly into the core turn every model update into a regression test of your ERP.

---

## Step 4: Know the six patterns

<figure markdown="0">
<video src="05-integration-patterns.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="05-integration-patterns.jpg" aria-label="Six integration patterns: single agent, sequential, parallel, hierarchical supervisor with workers, peer-to-peer, and human-in-the-loop with an approval gate."></video>
<figcaption markdown="0"><em>Six blueprints. Most real systems need only the first two or three.</em></figcaption>
</figure>

| Pattern | Use it when |
|---|---|
| **Single agent** | The task is well bounded, single-domain, with clear inputs and outputs |
| **Sequential** | The process is linear and deterministic, with standardized hand-offs |
| **Parallel** | Independent sub-tasks can run concurrently and be synthesized |
| **Hierarchical** | A supervisor has to decompose goals and delegate to specialist workers |
| **Peer-to-peer** | Agents need decentralized, direct communication with each other |
| **Human-in-the-loop** | A mandatory approval gate is required for high-stakes decisions |

Human-in-the-loop is listed as a pattern, but treat it as an **overlay**. It can sit on top of any of the other five. Which brings us to the decision tree.

---

## Step 5: Governance first, pattern second

<figure markdown="0">
<video src="06-decision-tree.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="06-decision-tree.jpg" aria-label="Decision tree: a new agent use case passes a risk-classification gate and an owner check (no owner means pilot only, no production), then a chain of questions selects single agent, sequential, parallel, hierarchical supervisor or peer-to-peer. High risk adds a human-in-the-loop overlay."></video>
<figcaption markdown="0"><em>Two runs through the tree: limited risk without an owner stops at pilot; high risk with an owner gets a pattern plus a HITL overlay.</em></figcaption>
</figure>

The tree has two gates before any pattern question:

1. **Risk classification.** Every new use case gets a risk tier first, from steps 1 and 2.
2. **Accountable owner.** Is an owner registered in the RACI? If not: **pilot only, no production.** No exceptions for enthusiasm.

Only then come the pattern questions, simplest first:

- a single, well-bounded task: **single agent**
- linear, deterministic hand-offs: **sequential**
- independent sub-tasks: **parallel**
- central goal decomposition: **hierarchical supervisor**
- anything else: **peer-to-peer**

Finally: **high risk adds a human-in-the-loop overlay**, whatever pattern was chosen. The order matters: teams that start with "we want a multi-agent system" tend to arrive at a multi-agent system. Teams that start with risk and ownership tend to arrive at something they can run.

---

## Step 6: Embed it in the TOGAF ADM

<figure markdown="0">
<video src="07-togaf-adm-embedding.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="07-togaf-adm-embedding.jpg" aria-label="The TOGAF ADM cycle with Preliminary, A, B, C, D, G and H highlighted and E and F unchanged around Requirements Management. Embedded, not bolted on: policies from day one, risk and owners at design, logs and drift in operation."></video>
<figcaption markdown="0"><em>Seven phases get AI-specific additions. E and F stay standard ADM.</em></figcaption>
</figure>

None of this needs a parallel process. The mechanisms plug into the ADM you already run:

- **Policies from day one**, in the Preliminary phase and Architecture Vision (A): principles, risk appetite, the classification scheme.
- **Risk and owners at design**, in Business, Data/Application and Technology Architecture (B to D): the two-lens classification, compliance requirements, the pattern decision.
- **Logs and drift in operation**, in Implementation Governance (G) and Architecture Change Management (H): event logging, drift monitoring, re-classification when an agent changes.

Opportunities and Solutions (E) and Migration Planning (F) need no AI-specific additions; standard ADM covers them. Leaving them alone keeps the framework light enough to adopt.

---

## Step 7: No agent without an owner

<figure markdown="0">
<video src="08-organizational-enablement.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="08-organizational-enablement.jpg" aria-label="Agent lifecycle from develop to deploy, operate and decommission. An agent registry lists each agent with business owner, RACI, risk tier and stage, with zero unmonitored agents. Below: business ownership, continuous training, multidisciplinary teams."></video>
<figcaption markdown="0"><em>The registry is the control. The zero is the KPI.</em></figcaption>
</figure>

Organizational enablement comes down to three instruments:

- **An agent registry.** Every agent, its business owner, its RACI, its risk tier and its lifecycle stage, from develop through deploy and operate to **decommission**. The number that matters is **zero unmonitored agents**.
- **Business ownership.** An accountable business owner for every deployed agent. Not the vendor, not IT, not "the AI team".
- **Skills and teams.** Continuous training builds literacy and reduces anxiety, which drives adoption. Multidisciplinary teams make better risk and architecture decisions than any single function.

For how to model the owner, the role and the software separately, see [Modeling AI Agents in ArchiMate 4](../archimate-ai-agents/). An assignment in a diagram is not accountability. The registry entry is where accountability gets a name.

---

## Step 8: What practitioners told me

<figure markdown="0">
<video src="09-empirical-validation.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="09-empirical-validation.jpg" aria-label="Findings from expert interviews with experienced enterprise architects: structure confirmed, strongest praise for separating regulatory compliance from technical architecture, complexity concerns, and a speed mismatch between AI development and EA cycles. Feedback turns into streamlined tools and tailored adoption paths."></video>
<figcaption markdown="0"><em>Two gears, one friction point.</em></figcaption>
</figure>

The experienced enterprise architects I interviewed found the full framework difficult to use in day-to-day operations, and pointed out that AI development moves faster than traditional EA cycles. I changed the design in response: **streamlined tools** and **tailored adoption paths**, so a team can start with less.

They also accepted the overall structure as relevant to their work, and singled out one choice as the most useful: separating regulatory compliance from technical architecture.

---

## Step 9: Extend TOGAF, don't reinvent it

<figure markdown="0">
<video src="10-evolutionary-integration.mp4" autoplay muted loop playsinline preload="metadata" width="720" height="720" style="width:100%;max-width:720px;height:auto;border-radius:6px" poster="10-evolutionary-integration.jpg" aria-label="A standalone AI framework is crossed out as fragmentation. Instead a staircase grows on proven EA methods and TOGAF: pilot, single agent, workflows, multi-agent, with modular entry points (risk check, agent registry, pattern catalog) and continuous updates."></video>
<figcaption markdown="0"><em>Pilot, single agent, workflows, multi-agent. On top of TOGAF, not beside it.</em></figcaption>
</figure>

A **standalone AI framework** is tempting, and it produces fragmentation: a second governance stack, a second repository, a second set of people who do not talk to the first. Build on **proven EA methods and TOGAF** instead. That keeps existing governance and protects legacy IT investments.

Grow maturity step by step:

1. **Pilot:** learn safely.
2. **Single agent:** bounded tasks.
3. **Workflows:** sequential and parallel.
4. **Multi-agent:** supervisor and peer-to-peer.

Smaller or less mature organizations do not have to adopt all of it. The **modular entry points** are a risk check, an agent registry, and a pattern catalog. Start with any one, and plan for **continuous updates**, because agents and regulation both keep changing.

> 💡 Look at the patterns again. Peer-to-peer agents negotiating with each other, supervisors routing work to whoever does it best, a registry deciding who may participate: together they form a small market with rules, which is the subject of my book [Platform Economies](https://platformeconomies.com). When platforms compress the distance between a request and its fulfilment, the value shifts to whoever sets and enforces the rules of participation. Inside the enterprise, that is the architecture function, if it shows up. The book is about what happens when it does not.

---

## The checklist

Before an agent goes to production, ask:

- [ ] Has it been placed on both lenses, architectural and cognitive-behavioral?
- [ ] Is its EU AI Act risk tier recorded, and are the GDPR basics covered if it touches personal data?
- [ ] Can the event log prove the agent escalated when it was supposed to?
- [ ] Is the impact on all four TOGAF domains understood, including the legacy blocker?
- [ ] Was the pattern chosen after the governance gates, not before?
- [ ] Does high risk come with a human-in-the-loop overlay?
- [ ] Is there a named business owner in the registry?
- [ ] Is drift monitored, and does the agent have a decommissioning path?

If you are still deciding whether the agent deserves investment at all, run [The Threshold Test](https://mohammed-brueckner.com/threshold-test/) first.

---

## Related guides

- [Enterprise Architecture](..): the connected EA guides
- [Modeling AI Agents in ArchiMate 4](../archimate-ai-agents/): roles and accountability in the model
- [TOGAF, COBIT, ITIL 4, and NIST CSF 2.0](../togaf-cobit-itil-nist/): tracing objectives to operating evidence
- [Archify](https://mohammed-brueckner.com/archify/): architecture diagrams that link back to repository evidence
- [From Discovery to Deployment with AI](https://mohammed-brueckner.com/how-to-ai/): the adoption work around the model

## The books behind the steps

<figure markdown="0" style="margin:1.5em 0;">
<img src="/assets/ai-adoption/legacy-enterprises-ai-butler-wide-v2.webp" width="1200" height="630" loading="lazy" alt="A caveman in furs sits on a rock at the mouth of a cave while a butler in tails pours him red wine. A badge beside the caveman reads Legacy Enterprises; beside the butler stand the names OpenAI, Anthropic, Kimi, DeepSeek and Google AI." style="display:block;width:100%;max-width:100%;height:auto;border-radius:6px;">
<figcaption><em>The adoption side of this framework is on a separate page: <a href="https://mohammed-brueckner.com/how-to-ai/">From Discovery to Deployment with AI</a>.</em></figcaption>
</figure>

- **Classify, comply and decide (steps 1 to 5):** [IT's not magic, it's architecture](https://www.amazon.com/dp/B0CVZ1BWPN) covers architecture principles and patterns, and what an architect contributes to such a decision.
- **Map and model the impact:** [Diagrams That Don't Lie](https://leanpub.com/diagrams-that-dont-lie) keeps the views in the repository and models an AI agent together with the person who answers for it.
- **Operate it, logs and drift included (step 6):** [MLOps with Databricks on Azure](https://www.amazon.com/dp/B0FTSY78DR) has the environments, registry and monitoring. [From CSV to Data Product with Databricks](https://leanpub.com/from-csv-to-data-product-with-databricks) comes before that, if the data still needs an owner.
- **Enable the organization (step 7):** [Change Starts and Ends with People](https://leanpub.com/change-starts-and-ends-with-people) brings the decision-rights ledger and the stakeholder map. [The Office Adventure](https://www.amazon.com/dp/B0DS5YT1KX) is the version with dice.
- **Learn to direct an agent:** [Building Indie Games with AI Agents](https://leanpub.com/building-indie-games-with-ai-agents) is the low-risk place to start.
- **Decide whether you want to be in this market:** [Platform Economies](https://platformeconomies.com).

**About the author:** Mohammed Brückner is an enterprise architect and author in Munich, working on IT strategy, enterprise architecture, and enterprise AI. For workshops on agents and enterprise architecture, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).
