---
permalink: /how-to-ai/
redirect_from:
  - /excel/
  - /excel/excel-magic.html
title: "AI Adoption: From Discovery to Deployment"
description: "Why company AI pilots stall between the demo and daily work, in six explainers: value, data, operations, architecture, people and practice. Each one leads to a book."
image: /assets/ai-adoption/legacy-enterprises-ai-butler-wide-v2.jpg
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "From Discovery to Deployment with AI",
  "description": "Why company AI pilots stall between the demo and daily work: value, data, operations, architecture, people and practice.",
  "url": "https://mohammed-brueckner.com/how-to-ai/",
  "image": "https://mohammed-brueckner.com/assets/ai-adoption/legacy-enterprises-ai-butler-wide-v2.jpg",
  "inLanguage": "en",
  "dateModified": "2026-12-26",
  "author": { "@id": "https://mohammed-brueckner.com/#person" },
  "mainEntityOfPage": "https://mohammed-brueckner.com/how-to-ai/"
}
</script>

# From Discovery to Deployment with AI

The butler in this picture is very good at his job. He has brought a decent bottle and a clean towel, and he pours without spilling a drop. His guest will finish the glass and go back to turning meat over an open fire.

<figure markdown="0" style="margin:1.5em 0;">
<img src="/assets/ai-adoption/legacy-enterprises-ai-butler-v3.webp" width="1024" height="1024" alt="A caveman in furs sits on a rock at the mouth of a cave while a butler in tails pours him red wine. A badge beside the caveman reads Legacy Enterprises; beside the butler stand the names OpenAI, Anthropic, Kimi, DeepSeek and Google AI." style="display:block;width:100%;max-width:640px;height:auto;border-radius:6px;">
<figcaption><em>The service is excellent. The kitchen has not changed.</em></figcaption>
</figure>

Most arguments about AI adoption are about which butler to hire. The six explainers below look at the cave: what has to change in your own company once the pilot has gone well. Each ends at the book where I work the subject out properly. There are eight books by now, and I will shamelessly recommend all of them.

## The gap both cloud vendors describe

At the end of 2025, Microsoft's Satya Nadella wrote about a ["model overhang"](https://snscratchpad.com/posts/looking-ahead-2026/): the models can do more than we currently manage to use. Amazon's Werner Vogels asked for ["AI in the human loop, not the other way around"](https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html). They run competing clouds, and both were describing work that starts after the purchase.

[McKinsey's State of AI 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025) puts numbers on it. In that survey, 88% of organisations use AI in at least one function, and 39% report any effect on EBIT. About 6% of respondents report significant value together with an EBIT effect of at least 5%.

## 1. Decide what would count as success

Before anybody builds a pilot, write down the number it has to reach, whose budget will show it and the date on which you stop if it has not. My [Threshold Test](https://mohammed-brueckner.com/threshold-test/) is a one-page sheet for this, free to download.

The awkward case is the pilot that succeeds. Say a consulting firm uses AI to do the analysis in half the time and still bills by the hour. Its dashboards are green, and sooner or later a client works out what the hours are now worth. I call this the Status-Quo Trap, and it has its own chapter in **[Platform Economies](https://platformeconomies.com)**, next to the two responses that get a company out of it. Read this book first if you sign off the budget.

## 2. Agree on what the data means

A pipeline passes all its checks with 224 records. Finance needs all 344. Nobody has made an error the software could see: a season is missing, and the checks never asked for it. Put an assistant on top of that table and it will answer from 224 records without saying so.

You repair this by hand once, so that you recognise it later. **[From CSV to Data Product with Databricks](https://leanpub.com/from-csv-to-data-product-with-databricks)** takes you from the raw file to a dashboard and an AI agent that share one definition, in 30 labs on the free edition of Databricks. The data is about penguins, which keeps the department politics out of it. You can look at [previews of twenty labs](https://mohammed-brueckner.com/databricks/free-edition-tutorial/) before you buy.

## 3. Run it like software

A pilot has one user group, one patient developer and a bill nobody looks at. In production, inference cost grows with use, a new model version changes answers that people had come to rely on, and somebody has to notice at a weekend.

The unglamorous parts are separate environments, a model registry, monitored cost and a deployment you can repeat. **[Machine Learning Operations (MLOps) with Databricks on Azure End-to-End](https://www.amazon.com/dp/B0FTSY78DR)** goes through them in the order you would build them. I have put [scripts and field notes](https://mohammed-brueckner.com/mlopswithdatabricks/) from it on this site.

## 4. Give it a place in the architecture

Put on a diagram what the system reads, what it writes to and who answers for it, because the risk review will ask.

**[IT's not magic, it's architecture](https://www.amazon.com/dp/B0CVZ1BWPN)** covers the groundwork: how to connect IT strategy to what the business wants, and what agility and architecture can expect of each other. It is a short book, and you can hand it to a manager.

**[Diagrams That Don't Lie](https://leanpub.com/diagrams-that-dont-lie)** is for whoever keeps the drawings. The pipeline rejects a change when a diagram no longer matches the system. One part tests what a coding agent invents when it draws without rules, and the last part models an AI agent together with the person who answers for it. If agents are already on your roadmap, read [AI Agents in TOGAF](https://mohammed-brueckner.com/enterprise-architecture/ai-agents-togaf/) as well.

## 5. Look at Monday morning

The tool is live, the training was well attended, and the requests still arrive by email. It may be that nobody has the mandate to work differently, or that the old way is what gets rewarded.

**[Change Starts and Ends with People](https://leanpub.com/change-starts-and-ends-with-people)** has 20 tools and 8 exercises for finding out which it is, before you book a second training course. The running case is a purchasing unit that moves its approvals into a workflow system and later adds an AI assistant. The model behind it, the [Double Trinity Pyramid](https://mohammed-brueckner.com/changemanagement/), is explained on this site.

## 6. Let people practise where nothing breaks

Judging what an agent delivers takes practice, and a payroll system is a poor place to get it.

In **[Building Indie Games with AI Agents](https://leanpub.com/building-indie-games-with-ai-agents)** the agent writes the code for five browser games, and you say what is wrong with the jump. You learn to put a wish into numbers and to ask for proof, and you will need both again when the agent writes a report. [Citizen Developers and Coding Agents](https://mohammed-brueckner.com/citizen-developers/) explains where an engineer should take over.

For a team that is tired of transformation slides, there is **[The Office Adventure: Digital Transformation Quest](https://www.amazon.com/dp/B0DS5YT1KX)**, a pen-and-paper gamebook. You play Milton Paperclip or Sandra "The Spreadsheet" Martinez, roll a twenty-sided die, and try to introduce AI without upsetting the coffee machine.

## Which book first?

| What you hear in the meeting | Start with |
|---|---|
| "The pilot was a success. What did it save?" | [Platform Economies](https://platformeconomies.com) |
| "Why do our two reports disagree?" | [From CSV to Data Product with Databricks](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| "It worked on my machine." | [MLOps with Databricks on Azure](https://www.amazon.com/dp/B0FTSY78DR) |
| "What does the architect actually do here?" | [IT's not magic, it's architecture](https://www.amazon.com/dp/B0CVZ1BWPN) |
| "Is this diagram still right?" | [Diagrams That Don't Lie](https://leanpub.com/diagrams-that-dont-lie) |
| "We trained everybody and nobody uses it." | [Change Starts and Ends with People](https://leanpub.com/change-starts-and-ends-with-people) |
| "I have an idea and no developer." | [Building Indie Games with AI Agents](https://leanpub.com/building-indie-games-with-ai-agents) |
| "Please, no more slides." | [The Office Adventure](https://www.amazon.com/dp/B0DS5YT1KX) |

The four LeanPub titles are PDFs; the other four are on Amazon.

## If you would rather talk

I run [workshops](https://mohammed-brueckner.com/speaking/#workshops) on finding AI use cases and on getting Copilot into daily work. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/mbrueckner/).

If you design these systems for a living, my notes on the [Claude Certified Architect exam](https://mohammed-brueckner.com/claude-certified-architect/) include ten architecture decisions to practise on.

## Podcast episodes on getting started

🎧 [**Making the Business Case for AI**](https://spotifycreators-web.app.link/e/1yRFBbintVb)
How to build a business case for an AI project, from the first idea to an outcome you can measure.

🎧 [**Demystifying AI for the Non-Technical Leader**](https://spotifycreators-web.app.link/e/5zcp3cintVb)
AI concepts explained for leaders without a technical background, so they can run AI initiatives and talk with their engineering teams.

🎧 [**AI and the Future of the Workplace**](https://open.spotify.com/episode/4EQ2llgOgRtS9ra98PoIJv?si=xSPpDY4xQgyYfrihtMksKg)
How AI changes roles, skills and organizational structures, for anyone preparing a team.

🎧 [**Building Ethical AI: Beyond the Hype**](https://open.spotify.com/episode/0m5AGZWoHlU7fqoeO5DLxL?si=R4T5xJVpStCVolA5MHT19g)
How to build ethical considerations into an AI project from the start.

🎧 [**AI Opportunities: From Idea to Implementation**](https://open.spotify.com/episode/6r5omWJ43c6Hm5GXs01OW8?si=WDBO0I4qS0WnXHH0OJNamw)
Step by step from an AI idea to a working implementation.

🎧 [**AI and Your Data Strategy**](https://open.spotify.com/episode/0omnwslz1RDNTbwQ9C709F?si=5RtQBjprQoeIW00lwMgCZQ)
Why AI results depend on the data strategy behind them.

🎧 [**Crafting an AI Business Strategy**](https://open.spotify.com/episode/3a6FpbumwmJhoaw6nWQGKS?si=gvasr7A9TuKfSsfH1d9NRA)
How leaders build an AI strategy that fits their business goals.
