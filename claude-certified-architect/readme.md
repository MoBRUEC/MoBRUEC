---
permalink: /claude-certified-architect/
title: "Claude Certified Architect (CCAR-P) Exam Guide"
description: "Claude Certified Architect – Professional: 63 items, 120 minutes, 720 to pass. The seven domains, what each one actually tests, and how to prepare for CCAR-P."
---

# Claude Certified Architect – Professional: what CCAR-P actually tests

Anthropic publishes the syllabus; it does not say how the 63 items in 120 minutes read. Most stems describe a system that is already broken, or about to be, and ask which change is defensible. CCAR-P tests **architecture decisions** about Claude far more than prompt writing.

I went through the blueprint objective by objective and built a full scenario set against it. Below are the verified format, the domain weights, and the recurring decisions that the objectives imply.

> 📚 Adjacent reading on this site: [What Is a Platform Economy?](https://mohammed-brueckner.com/platform-economy/) · [From Discovery to Deployment with AI](https://mohammed-brueckner.com/how-to-ai/) · [APIOps as Code](https://mohammed-brueckner.com/apiops/)

---

## Table of Contents

- [The exam at a glance](#the-exam-at-a-glance)
- [Who it is actually for](#who-it-is-actually-for)
- [The blueprint, and what the weights tell you](#the-blueprint-and-what-the-weights-tell-you)
- [How to prepare](#how-to-prepare)
- [Ten architecture decisions to practise](#ten-architecture-decisions-to-practise)
- [The three official sample questions](#the-three-official-sample-questions)
- [Logistics: fee, retakes, validity](#logistics-fee-retakes-validity)
- [Frequently asked questions](#frequently-asked-questions)
- [Limits of any preparation guide](#limits-of-any-preparation-guide)

---

## The exam at a glance

Every figure here comes from the **Claude Certified Architect – Professional Exam Guide, version 1.0, effective July 2026**, which Anthropic distributes through its Partner Academy. Anthropic's public description of the credential is its [overview of the four role-based Claude certifications](https://claude.com/resources/articles/four-role-based-claude-certifications). Third-party summaries of this exam circulate with invented numbers; the table below uses only the guide.

| Item | Value |
|---|---|
| **Exam code** | CCAR-P |
| **Items** | 63 |
| **Time limit** | 120 minutes |
| **Item format** | Multiple-choice and multiple-response; each item states how many to select |
| **Passing score** | 720 on a scaled range of 100–1,000 |
| **Delivery** | Proctored — online or Pearson VUE test center |
| **Fee** | $175 USD |
| **Validity** | 12 months from the award date |
| **Prerequisites** | None |
| **Reporting** | Pass/fail plus scaled score, with percent-correct by domain |

**Twelve months of validity** is short for an architecture credential, and it fits the content: much of the exam covers product mechanics such as cache multipliers, context-editing behaviour, MCP transports and model tiers, which change faster than the principles behind them.

Percent-correct by domain is reported but does not decide the result; you pass on the total scaled score. So there is no per-domain minimum to defend, and no reason to over-invest in Developer Productivity at seven percent while Integration sits at nineteen.

---

## Who it is for

Anthropic's recommended experience is **three or more years in systems architecture or platform engineering**, plus **six or more months of hands-on production work** with Claude or comparable LLM systems. None of it is mandatory; the credential is awarded on exam performance alone.

The second requirement, six months *in production*, matters because many of the published objectives turn on things you only learn by operating a system: how spend behaves when a multi-step agent re-sends its accumulated tool results on every turn, what a cache prefix invalidation actually costs you, why an agent that fails silently still closes its session looking healthy.

The guide also names who it is not for: entry-level developers, casual users, and anyone whose role is prompt writing without broader system design responsibility. It is a **solution architect** exam, and many wrong options are written as plausible prompt fixes for problems a prompt cannot fix.

I wrote about that gap between principle and practice in [IT's not magic, it's architecture](https://www.amazon.com/dp/B0CVZ1BWPN): architectural judgement means knowing which constraint binds first.

---

## The blueprint, and what the weights tell you

Seven domains. The weights are the approximate proportion of scored items drawn from each.

| # | Content domain | Weight |
|---|---|---|
| 1 | Solution Design & Architecture | **17%** |
| 2 | Claude Models, Prompting & Context Engineering | **13%** |
| 3 | Integration | **19%** |
| 4 | Evaluation, Testing & Optimization | **16%** |
| 5 | Governance, Safety & Risk Management | **14%** |
| 6 | Stakeholder Communication & Lifecycle Management | **14%** |
| 7 | Developer Productivity & Operational Enablement | **7%** |

**Integration is the largest domain** at nineteen percent; prompting sits at thirteen. Do not prepare for a prompt engineering exam just because prompting is the visible skill. Domain 3 covers tool and agent configuration, authentication and authorization gaps, RAG pipeline design, retrieval strategy matched to data shape, observability at scale, and — explicitly — *evaluating connection protocols and selecting the appropriate integration mechanism (MCP, API/CLI, agent-to-agent)*.

Design and integration together make up thirty-six percent, so more than a third of the exam asks "what shape should this system be, and how does it reach the systems it needs?" That is classic enterprise architecture work with a new set of primitives. If you have designed [event-driven integration in a serverless world](https://mohammed-brueckner.com/integration/) or run an [APIOps lifecycle](https://mohammed-brueckner.com/apiops/), most of the reasoning transfers, with new vocabulary for the same trade-offs.

**Governance and stakeholder work together outrank integration.** Twenty-eight percent combined. Domain 5 names GDPR, HIPAA and FedRAMP outright. Domain 6 is discovery, communicating trade-offs, SLA expectation management, documentation and handoff. A meaningful fraction of this exam is not technical at all — it asks whether you can hold a defensible position in front of a board, a regulator, or a receiving team.

That last one surprises people, and it is the single best argument for reading the blueprint before you book. The full objective list for each domain is in Section 6 of the guide, and it is worth self-assessing against every line.

---

## How to prepare

There is no required course, and Anthropic does not guarantee any resource produces a pass. Their own recommendation is to combine hands-on work with blueprint self-assessment. Here is the sequence I would run:

```mermaid
flowchart TD
    A[Read the exam guide end to end] --> B[Self-assess against every<br/>objective in Section 6]
    B --> C{Six months of production<br/>Claude experience?}
    C -->|No| D[Build one end-to-end system:<br/>RAG + evaluation + observability]
    C -->|Yes| E[Audit your own system<br/>against the blueprint]
    D --> E
    E --> F[Drill the weak domains<br/>with scenario questions]
    F --> G{Consistently defensible<br/>on hard items?}
    G -->|No| F
    G -->|Yes| H[Book the exam]
    style A fill:#FFE66D
    style H fill:#A8E6CF
    style C fill:#FFD3B6
    style G fill:#FFD3B6
```

The most useful preparation step is **auditing a system you already run**. Take one production Claude workload and walk the blueprint against it: where authorisation comes from, what the cacheable prefix is, what happens when the third dependency degrades, who reviews the output and whether they read it. Those holes resemble the exam's scenarios.

Building the end-to-end system, if you do not have one, is the other route — and the evaluation and observability half of that build is where most people are thinnest. If your background is data and ML platforms rather than application architecture, the discipline transfers well; the [MLOps code companion](https://mohammed-brueckner.com/mlopswithdatabricks/) on this site is the practical version of that muscle, and [**Machine Learning Operations (MLOps) with Databricks on Azure End-to-End**](https://www.amazon.com/dp/B0FTSY78DR) is the long-form treatment of pipelines, reproducibility, deployment and monitoring that Domain 4 assumes you already have.

---

## Ten architecture decisions to practise

I mapped the published objectives to ten architecture decisions and built practice scenarios for each.

### 1. Least privilege, and the confused deputy

An agent accumulates tools. It starts with four and ends with twenty-three, including raw SQL access "for flexibility." It authenticates with one service account holding firm-wide read access, and the system prompt politely instructs it to only retrieve data belonging to the requesting user.

An instruction in a prompt does not restrict what the agent can do. The exam's position — and Anthropic's, per the first official sample question — is that **least privilege means removing the capability, not logging it, guarding it, or asking a better model to behave**. Logging and confirmation dialogs are detective and compensating controls. They do not reduce the privilege.

The deeper form is the **confused deputy**: a privileged intermediary acting on untrusted input. Only a deterministic layer that scopes authority per request removes it. In multi-tenant scenarios the rule follows from that: **authorisation context must be derived, not passed.** Anything the model can put in a tool argument is something an attacker can influence. The tenant boundary belongs to the authenticated session, never to the tool call.

### 2. Cache prefixes are ordered

Prompt caching is built strictly in the order **tools → system → messages**. A change at any level invalidates that level and everything after it. Volatile content must sit behind the breakpoint.

This produces one of the most reliable wrong-answer patterns on the exam: a prompt with an eleven-thousand-token stable specification whose *header* interpolates the current user's name and unit. The specification looks cacheable, but one variable field at the front breaks the prefix for everything after it.

Then the economics, which are separate from the mechanics. Cache reads are **cheaper, not free** — roughly a tenth of base input price. The one-hour TTL costs **2× base input on write** versus **1.25×** for the five-minute default, so the extended TTL only pays when reads actually amortise the more expensive write. And batch processing gives **50% off standard pricing** and stacks with caching, trading latency for cost on work nobody is waiting for.

Agent spend follows from all of this: **cost scales with tokens per session, not requests**, because a multi-step agent re-sends its accumulated tool results on every turn. When finance asks why model spend grows faster than request volume, the answer lies in the architecture rather than the bill.

Pricing that is cheap at the margin and expensive when the structure is wrong is the dynamic [Platform Economies](https://platformeconomies.com) examines at the business-model level.

### 3. Workflow or agent: usually both

A team proposes a single agentic loop that decides for itself what to fetch and when to stop. Then the scenario tells you that eighty-five percent of cases follow an entirely predictable path.

The defensible decomposition is a **prompt-chained workflow for the predictable path with deterministic validation, routing only the atypical cases into an agentic loop**. Agency is expensive and non-deterministic; you spend it where judgement is genuinely required. Anthropic's own published guidance on multi-agent systems is similarly narrow: orchestrator-worker patterns suit tasks that decompose into **independent parallel subtasks** and consume substantially more tokens. A sequential dialogue does not decompose that way, so a multi-agent design adds cost and latency without benefit.

### 4. Retrieval that survives chunking

Fixed 512-token chunks reliably produce two failure modes: clauses split mid-sentence, and retrieved passages arriving without the defined terms they reference. "Termination per Section 2.1" is useless without Section 2.1.

The published remedy is **contextual retrieval** — chunk-level context added *before* embedding — combined with **hybrid lexical and semantic search with reranking**. A bigger context window does not fix it: loading an entire 180,000-token policy manual dilutes attention, raises cost and breaks the cacheable prefix, while retrieving the relevant sections avoids all three.

### 5. Evaluation sets that show you the tail

Extraction quality is 94% F1 on a uniformly random labelled sample, while the system fails badly on a 2019 template. A sample drawn to mirror production describes the average case and hides the tail formats where systems fail. A rare template contributes a handful of cases and cannot move the headline figure however badly it performs.

Stratify and report per stratum. And when one failure mode dominates the risk — a missed obligation, a wrong clinical detail — measure **that failure mode's recall on a stratified sample**, not aggregate accuracy on the natural distribution.

The companion rule is **guardrail metrics**: a goal-metric improvement ships only when the cost and latency guardrails still hold. A breached SLA is disqualifying regardless of how large the quality gain is. Several plausible options test whether you will trade a contractual p95 for a few points of resolution rate.

### 6. Governance follows the data

A hospital group has a signed Business Associate Agreement with the model provider, TLS everywhere, and a system-prompt line instructing the model to handle data per HIPAA. It also streams every full request and response payload to a third-party observability SaaS for debugging.

Sending the payloads to your own vendor is still a disclosure: the observability provider is a business associate in its own right. It needs its own BAA, or the payloads get redacted before they leave. "We only send it for debugging" is not an exception.

The same pattern recurs across jurisdictions:

- **Residency versus transfer.** A contractual in-region commitment is broken by every path the data actually takes — including telemetry destinations and disaster-recovery replicas in an unreviewed second region. Lawfulness of a transfer and compliance with your commitment are separate questions, and a transfer can satisfy the first while breaching the second.
- **Vendor assessment is a two-way flow-down.** Commitments a processor makes to a customer are only true if the same terms exist with its own subprocessors. Undisclosed gaps are contractual misrepresentation, not a passed questionnaire.
- **Deletion starts in the architecture.** You can only erase what you can enumerate: prompts, responses, evaluation fixtures, traces, analytics exports. Fewer incidental copies means fewer places to search.
- **GDPR Article 22 is a restriction, not a ban.** A solely automated significant decision is restricted; the question is always whether an authorising basis and safeguards exist. Public-benefit eligibility is *separately* a high-risk use under the EU AI Act, which imposes obligations rather than prohibition. Options that say "this is illegal, stop" are usually wrong, and options that say "the privacy notice mentions AI, so we are fine" always are.
- **Bias survives the removal of protected fields.** Fairness work means disaggregated performance against pre-registered thresholds, plus proxy analysis.

### 7. Where to place human review

Adjusters handle sixty to ninety recommendations a day and approve them faster than they could plausibly read them. The operations director wants the process redesigned rather than merely mandated, which is the right call: rubber-stamping comes from the design. Enforcing a minimum dwell time only adds a pause before the same approval. Displaying a confidence score makes it worse, because a high number licenses exactly the fast approval you are trying to stop.

What works: cut review to the cases where judgement changes the outcome, make the decision-relevant evidence visible in the time available, and prove oversight through **sampled independent re-review and outcome quality** — not through interface telemetry and not through the approval log. Route review to **irreversibility** and to known risk vectors, never uniformly.

Human factors under load, automation bias and the gap between the documented process and the one at the desk are change-management questions. If that is your weak side, [the Double Trinity Pyramid model](https://mohammed-brueckner.com/changemanagement/) helps diagnose where such a redesign stalls, and [**The Office Adventure Digital Transformation Quest**](https://a.co/d/iSCChrf) works through the same ground as branching scenarios, which is useful practice for a scenario exam.

### 8. Reliability: stopping a failure from propagating

A card-network gateway degrades to forty-second responses. The agent platform holds connections open, the worker pool saturates, and every workload queues behind the slow one — including workloads that never touch that gateway.

The damage came from the failure spreading to workloads that never depended on the gateway. Per-dependency timeouts, bulkheads, circuit breakers and retry budgets contain it; unconditional retry amplifies an outage.

Then the second incident in the same postmortem: a transient failure caused a retry of a settlement-adjustment call, and four hundred merchants were credited twice. **Idempotency belongs to the service that performs the effect**, because the caller can never distinguish a lost response from a lost request. The deduplication token must be derived from the triggering event, so every attempt at the same logical operation carries the same key.

Finally, **degraded mode is a design decision made in advance** — which capabilities are essential and can run without the model — rather than something an outage expresses for you as latency.

### 9. Claude Code, permissions, and the advisory/enforced boundary

Domain 7 is only seven percent, but the material is narrow and learnable.

Permission rules evaluate in the order **deny, then ask, then allow**, regardless of specificity. Managed settings sit above every other source, including command-line flags. Permissionless mode bypasses prompts — including writes to protected paths — and is documented as appropriate only in isolated environments; the setting that disables it is designed to be pinned in managed settings, which is the correct answer when engineers ask for it across four hundred seats and sixty repositories with export-control-sensitive code.

The principle underneath: repository context files shape *intent* and are reviewable, skills standardise recurring workflows, and **managed settings enforce authority in a way individual configuration cannot override**. The model is never the enforcement layer; this is the same advisory-versus-enforced distinction as the tenant-isolation prompt in decision #1.

If you are rolling agent tooling out at organisational scale, the product-not-project framing in [Internal Developer Platforms: From Tools to Products](https://mohammed-brueckner.com/developer-platforms/) is the enablement half of this domain.

### 10. Answer the stakeholder's real question

A board wants to know whether the system is safe enough to deploy. A context-free accuracy metric does not answer that. They are comparing against today's process, so the defensible response decomposes into per-failure-mode rates weighted by consequence, presented against the measured error rate of the current human-authored baseline.

For incidents, name the defect, the control and the date, and contact affected parties directly; vague statements read as evasion.

For handover, the receiving team's first unavoidable task is usually a **model deprecation migration**, which is survivable only if they inherit baselines and a regression procedure. Migration cost depends on coupling: nine workloads sharing one pinned model constant migrate as one large event, nine workloads each with their own pin and baseline as nine small ones.

---

## The three official sample questions

Section 8 of the guide contains three illustrative items with full rationale. They are not from the live bank, but they show the house style:

1. **Domain 3 — least privilege.** A support agent can read tickets, draft replies, issue refunds and delete accounts; staff only ever need the first two. The answer is removing the two unneeded tools; logging them or adding a confirmation step is wrong.
2. **Domain 2 — cache prefix ordering.** An 8,000-token system prompt and policy document on every request, followed by a short varying message, with cost and latency both a concern. The answer is placing the static content first and enabling prompt caching; truncating the policy or downsizing the model is wrong.
3. **Domain 4 — RAG diagnosis.** A system starts returning confident wrong answers after a document refresh, with latency and model version unchanged. The answer is to investigate retrieval and indexing, because nothing else is triggered specifically by a document refresh.

The rationales explain why each wrong option fails as well as why the right one succeeds, and the exam tests at that level. On the harder items, two options are defensible engineering and one of them is subordinate — a real diligence item that does not cure the problem the stem is about. Buffer encryption on a lawful disclosure does not fix an unlawful one elsewhere in the pipeline.

Stems are short: the official samples run roughly 25–35 words with options of 10–25. The difficulty lies in telling near-neighbour options apart, so re-reading a stem costs little and usually pays.

---

## Logistics: fee, retakes, validity

- **Registration** runs through the Anthropic Partner Academy; delivery is by **Pearson VUE**, online proctored or at a test center. The fee shown at checkout reflects any partner-tier discount.
- **Cancel or reschedule up to 24 hours before** your appointment. Inside 24 hours, the fee is forfeit.
- **Government-issued photo ID** on exam day, with the name matching your registration exactly. Corrections go to certifications support *before* scheduling.
- **Accommodations** must be requested and approved by Pearson VUE before you schedule. Do not book first.
- **Retakes:** 14 days after a first failure, 30 after a second, 90 after a third. Maximum four attempts per exam in a rolling twelve months. Limits are per exam, so failing one does not block a different one.
- **Validity is twelve months** from the award date.

---

## Frequently asked questions

The questions people actually type into search, answered from the official exam guide (version 1.0, effective July 2026) — the same source as every figure above.

### Is the CCAR-P exam proctored?

Yes. Delivery is proctored, either online or at a Pearson VUE test center. Registration runs through the Anthropic Partner Academy, and you need government-issued photo ID matching your registration name exactly.

### What is the exam format?

63 items in 120 minutes, multiple-choice and multiple-response — each item states how many options to select. Stems are short; the difficulty sits in discriminating between near-neighbour options. The passing score is 720 on a scaled range of 100–1,000.

### How much does the exam cost?

$175 USD. The fee shown at checkout reflects any partner-tier discount. Cancel or reschedule up to 24 hours before the appointment; inside 24 hours the fee is forfeit.

### Are there prerequisites?

None. Anthropic recommends three or more years in systems architecture or platform engineering plus six or more months of hands-on production work with Claude or comparable LLM systems — but the credential is awarded on exam performance alone.

### How long is the certification valid?

Twelve months from the award date. That is short for an architecture credential, and deliberately so: a meaningful share of the content is product mechanics with a shelf life.

### Can I retake it if I fail?

Yes: 14 days after a first failure, 30 days after a second, 90 days after a third — with a maximum of four attempts per exam in a rolling twelve months.

### Are there official practice questions or a mock exam?

The exam guide contains three official sample items with full rationale (covered [above](#the-three-official-sample-questions)); there is no official mock exam. Treat "dumps" and score-predicting practice tools with scepticism: the scaling function is not public, so no external tool can convert a practice percentage into a scaled score, and third-party summaries of this exam circulate with invented numbers.

---

## Limits of any preparation guide

**The scaled score cannot be reconstructed from outside.** Anthropic does not publish the scaling function that maps raw performance onto 100–1,000, and the cut score of 720 was set by a formal standard-setting study with subject matter experts judging minimally-qualified performance. Any practice tool claiming to predict your scaled score is guessing. Percentage correct on a practice set is a readiness signal, not an exam-equivalent number, and anyone telling you "38 out of 50 means you will pass" has invented a conversion that does not exist.

**Some of the material has a shelf life.** Cache multipliers and TTLs, batch limits, model tiers, context editing, MCP transports, Claude Code permission behaviour — all of it moves, and none of it is in the published objectives, which name capabilities rather than numbers. Every specific figure on this page was checked against first-party sources in **September 2026**. The principles in the ten decisions last longer than the numbers attached to them. Re-verify anything version-sensitive against current documentation before you rely on it, and be sceptical of any preparation material that does not date-stamp its claims.

---

## Related reading on this site

- [What Is a Platform Economy?](https://mohammed-brueckner.com/platform-economy/) — the structural argument behind Domain 3, one level up from the protocol.
- [From Discovery to Deployment with AI: A 2026 Reality Check](https://mohammed-brueckner.com/how-to-ai/) — why cost unpredictability and data readiness, not model capability, are the binding constraints.
- [APIOps as Code](https://mohammed-brueckner.com/apiops/) — lifecycle discipline for the integration surface.
- [Integration in a Serverless World](https://mohammed-brueckner.com/integration/) — the pattern vocabulary that transfers directly.
- [MLOps with Databricks on Azure: Complete Code Companion](https://mohammed-brueckner.com/mlopswithdatabricks/) — the evaluation and observability muscle Domain 4 assumes.
- [Change Management Never Really Changes](https://mohammed-brueckner.com/changemanagement/) — why human-in-the-loop redesigns stall.
- [Platform Compression Scorecard](https://mohammed-brueckner.com/scorecard/) — twelve questions on where your own platform sits.
- [All publications](https://mohammed-brueckner.com/publications/) — the full list, including [Platform Economies](https://mohammed-brueckner.com/platform-economies/).
- 🎧 [Podcast](https://mohammed-brueckner.com/podcast/) — platform economics and enterprise architecture, in audio.

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, working on IT strategy, enterprise architecture and digital transformation in global organisations. More at [mohammed-brueckner.com](https://mohammed-brueckner.com) — and if your team or conference wants this material live, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

---

*Official source for every exam figure on this page: the Claude Certified Architect – Professional Exam Guide, version 1.0, effective July 2026, published by Anthropic. This page is independent preparation commentary and is not affiliated with or endorsed by Anthropic.*

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is the CCAR-P exam proctored?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. The Claude Certified Architect – Professional exam is proctored, delivered either online or at a Pearson VUE test center. Registration runs through the Anthropic Partner Academy, and government-issued photo ID matching the registration name is required." }
    },
    {
      "@type": "Question",
      "name": "What is the CCAR-P exam format?",
      "acceptedAnswer": { "@type": "Answer", "text": "63 items in 120 minutes, multiple-choice and multiple-response; each item states how many options to select. The passing score is 720 on a scaled range of 100–1,000." }
    },
    {
      "@type": "Question",
      "name": "How much does the CCAR-P exam cost?",
      "acceptedAnswer": { "@type": "Answer", "text": "$175 USD, with any partner-tier discount reflected at checkout. Cancellation or rescheduling is free up to 24 hours before the appointment; inside 24 hours the fee is forfeit." }
    },
    {
      "@type": "Question",
      "name": "Are there prerequisites for CCAR-P?",
      "acceptedAnswer": { "@type": "Answer", "text": "None. Anthropic recommends three or more years in systems architecture or platform engineering plus six or more months of hands-on production work with Claude or comparable LLM systems, but the credential is awarded on exam performance alone." }
    },
    {
      "@type": "Question",
      "name": "How long is the CCAR-P certification valid?",
      "acceptedAnswer": { "@type": "Answer", "text": "Twelve months from the award date." }
    },
    {
      "@type": "Question",
      "name": "Can I retake the CCAR-P exam if I fail?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes: 14 days after a first failure, 30 days after a second, 90 days after a third, with a maximum of four attempts per exam in a rolling twelve months." }
    },
    {
      "@type": "Question",
      "name": "Are there official CCAR-P practice questions or a mock exam?",
      "acceptedAnswer": { "@type": "Answer", "text": "The official exam guide contains three sample items with full rationale; there is no official mock exam. The scaling function is not public, so no practice tool can predict a scaled score, and third-party summaries of this exam circulate with invented numbers." }
    }
  ]
}
</script>
