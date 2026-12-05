---
permalink: /how-to-ai/
redirect_from:
  - /excel/
  - /excel/excel-magic.html
title: "From Discovery to Deployment with AI: A 2026 Reality Check"
description: "Nadella vs. Vogels, 405 billion dollars of AI capex, and why so few AI pilots become enterprise-wide deployments — a practitioner reality check on enterprise AI adoption in 2026."
---

# From Discovery to Deployment with AI, a reality check as of 2026

At the end of 2025, Microsoft's Satya Nadella and Amazon's Werner Vogels each published a vision for 2026, and the two disagree on where the constraint lies. Since ChatGPT arrived in late 2022, few doubt that AI affects how value is created. [It can certainly help you code against the Microsoft Graph API and Azure, as I found out.](https://mohammedbrueckner.medium.com/integrating-m365-graph-api-using-chatgpt-b22a15dc6ff)

![Satya Nadella and Werner Vogels AI Perspectives](satya-and-werner-vogels-ai-perspectives-end-of25-start-of-26.png)

Nadella frames 2026 as the year AI transitions from discovery to diffusion — from benchmarking models to deploying systems that solve actual problems. Vogels takes a different stance: AI capability is sufficient; the constraint is human-centered scaling. Both leaders are allocating billions to their bets. Microsoft deployed $34.9 billion in a single quarter's capex for AI infrastructure, up 74% year-over-year. Amazon announced $50 billion for U.S. government AI infrastructure plus quantum computing consolidation. The combined big-tech AI capex forecast for 2025 was $405 billion.

For anyone deciding whether to invest, the skills question comes next. Anthropic now certifies the role: see [what the Claude Certified Architect (CCAR-P) exam actually tests](https://mohammed-brueckner.com/claude-certified-architect/) — orchestration, cost control and governance, the gap described below.

## The Two-Speed AI World

Labs and mainstream enterprises are moving at different speeds. The labs ship new models and agent tooling every few months; mainstream enterprises run pilots that rarely become enterprise-wide deployments.

The gap reveals three core barriers: talent scarcity, cost unpredictability, and data readiness.

**Talent scarcity is the binding constraint.** The scarce developer is the one who understands when to trust the model, when to override it, when to escalate to human review, and how to integrate AI-generated components into a production system with proper observability, error handling, and rollback mechanisms.

**Cost unpredictability is the second barrier.** Inference costs grow with usage, so a pilot's monthly bill says little about the bill at full scale. Prompt length, caching and model choice decide how steeply it rises. Enterprises need tooling to monitor token usage, optimize prompts, cache frequent queries, and dynamically route requests to smaller models when appropriate.

**Data readiness is the third barrier.** Poor data quality, compliance risk and weak systems integration stop initiatives that worked in a demo. An AI model trained on high-quality public data performs brilliantly in demos. Deployed in an enterprise with messy, siloed, inconsistent data, it hallucinates, produces incorrect outputs, or fails silently. Enterprises need data governance frameworks, data quality pipelines, and integration layers that prepare data for AI consumption. It involves cleaning decades-old databases, normalizing schemas, enforcing access controls, and building APIs that expose enterprise data safely to AI systems. It is also the prerequisite for any AI deployment beyond demos.

## Where deployment pays off

The productivity gains where AI has been deployed with discipline are substantial. Sales teams with high Copilot adoption show 9.4% revenue per seller gains and 20% higher close rates. Security analysts show 68.44% fewer incident reopenings and 54.34% faster policy conflict resolution. Teachers save 5.9 hours per week — six weeks per school year. Students show 65% higher willingness to attempt challenging tasks. Khan Academy's Khanmigo reached 1.4 million users after one year — 1,400% above initial projections.

Coding is the largest departmental use case, capturing 55% of departmental AI spend at $4.0 billion in 2025, with 50% of developers now using AI coding tools daily. Healthcare captured nearly half of all vertical AI spend — approximately $1.5 billion — more than tripling from the prior year. Companies spent $37 billion on generative AI in 2025, up from $11.5 billion in 2024 — a 3.2x year-over-year increase.

Respondents who reported both significant value from AI and an EBIT impact of 5% or more (about 6% of [McKinsey's 2025 survey](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025)) pushed for transformative innovation via AI, redesigned workflows, scaled faster, and invested more.

## The Model Overhang Problem

Nadella's "model overhang" describes where the industry stands: it has built models with capabilities that vastly exceed current deployment readiness. GPT-4, Claude 3.5, Gemini Ultra — these models can generate astonishing outputs in labs. They fail unpredictably the moment they encounter real-world messiness: incomplete data, contradictory instructions, evolving context, missing permissions. An AI can draft a legal memo brilliantly but cannot determine if the user has authority to access the underlying case files. It can generate a sales forecast but cannot reconcile conflicting data sources or flag when assumptions have changed. What is missing is the orchestration around the model (memory, permissions, tool integration, failsafes) that would let its output be acted on.

Training compute for frontier models doubled every five months through 2025. Dataset sizes doubled every eight months. Performance improvements per unit of compute are flattening. High-quality public data is becoming exhausted. The industry is approaching a wall where simply scaling models larger yields diminishing returns. Smaller models trained on better, domain-specific data may outperform massive general-purpose models. If that holds, it undermines the investment thesis behind $405 billion in capex.

Nadella's solution is not to stop investing in compute but to redirect focus toward orchestration systems. Multiple specialized models working together. Memory systems that retain context across sessions. Permission frameworks that respect organizational data boundaries. Tool integration that allows AI to access APIs, databases, and external services safely. Failsafes that detect when an AI's output is unreliable and escalate to human review. These are engineering problems, not research problems. They require execution discipline, not more theoretical breakthroughs.

## Vogels' Human-Centered Counterpoint

Vogels' counter-narrative assumes AI capability is sufficient and reframes the challenge as human-centered scaling. His five predictions for 2026 — companion robots for loneliness, renaissance developers, quantum-safe security, defense tech acceleration, and AI-powered personalized learning — share a common thread: technology serving human flourishing rather than humans adapting to technology. Vogels writes, "We've caught glimpses of a future that values autonomy, empathy, and individual expertise. In the coming year, we will begin the transition into a new era of AI in the human loop, not the other way around."

Consider the companion robot prediction. WHO data shows loneliness affects one in six people worldwide and is designated a public health crisis. Social isolation increases death risk by 32% — comparable to smoking. Amazon's Astro robot has documented genuine emotional attachments forming between users and machines. Paro, a seal-like robot deployed in long-term care facilities, showed that 95% of dementia participants experienced measurable improvements in mood, reduced agitation, decreased medication usage, and improved sleep patterns. With clinical evidence of that kind, the open question is whether care systems will deploy companion robots at scale.

The renaissance developer prediction reflects Vogels' view that AI will raise the level developers work at rather than replace them. Early concerns that compilers would obsolete assembly programmers proved false. Higher abstractions enabled orders of magnitude more software creation. Generative AI will do the same. A renaissance developer combines AI-assisted code generation with systems thinking, domain expertise, business acumen, and understanding of real-world constraints.

## Practical Frameworks for Getting Started

The deepest insight from comparing these two leaders is that their visions are not contradictory — they are complementary. Nadella sees the engineering and resource-allocation problems clearly. Vogels sees the human-centered solution opportunities clearly. An enterprise that adopts both perspectives — building orchestration systems to deploy proven solutions at scale — will emerge stronger than those betting on only one framework.

**Start with strategic alignment, not crowdsourcing.** Instead of crowdsourcing AI efforts ground-up, successful companies followed enterprise-wide strategies centered on top-down programs where senior leadership picked focused AI investments in workflows or business processes where payoffs could be big. Half of AI high performers intended to use AI to transform their businesses, and most redesigned workflows rather than simply automating existing processes.

**Prioritize internal use cases first.** Sixty-three percent of organizations prioritized internal AI use cases before developing customer-facing applications in 2025, providing controlled environments for testing and refinement while building expertise and demonstrating ROI through internal efficiency gains.

**Understand the build-versus-buy shift.** By the end of 2025, 76% of AI use cases were being purchased rather than built in-house, compared to 53% purchased versus 47% built internally in 2024. This shift reflects the maturity of available solutions and the complexity of building production-ready AI systems from scratch.

**Establish governance early.** Sixty percent of organizations report that Responsible AI boosts ROI and efficiency, and 55% report improved customer experience and innovation, though nearly half say turning RAI principles into operational processes has been challenging.

The first half of 2026 may vindicate Nadella's emphasis on execution rigor. The second half may vindicate Vogels' bets on rapid scaling of specific applications. The year ahead will not be binary; it will be messy, iterative, and appropriately human-driven. The enterprises that recognize this complementarity — that capability without orchestration is useless, and orchestration without proven use cases is wasted effort — will capture the value both leaders envision.

## Key Resources for Getting Started

**Understanding AI's Business Impact**

* [**HBR: 6 Ways AI Changed Business in 2024**](https://hbr.org/2025/01/6-ways-ai-changed-business-in-2024-according-to-executives) - Organizations reporting real business value from AI investments, with transformation being gradual but measurable
* [**McKinsey: The State of AI in 2025**](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) - Comprehensive analysis of agents, innovation, and enterprise transformation with data from 1,993 participants across 105 nations
* [**Deloitte Tech Trends 2026**](https://www.deloitte.com/us/en/insights/topics/technology-management/tech-trends.html) - Five interconnected forces reshaping business, with emphasis on AI economics and organizational readiness
* [**Microsoft: 1,000+ AI Success Stories**](https://www.microsoft.com/en-us/microsoft-cloud/blog/2025/07/24/ai-powered-success-with-1000-stories-of-customer-transformation-and-innovation/) - Real-world examples of organizations transforming with AI across industries and use cases

**Implementation Strategy & Frameworks**

* [**PwC: 2026 AI Business Predictions**](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html) - Strategic guidance on enterprise-wide AI programs, AI agents, and orchestration layers
* [**Gartner: Scaling AI Strategy**](https://www.gartner.com/en/articles/scaling-ai) - Best practices for composable architecture, cost monitoring, and avoiding expensive infrastructure build-outs
* [**Weaviate: State of Enterprise AI 2025**](https://weaviate.io/blog/enterprise-ai-trends-2025) - Survey of 250+ technology leaders showing measured progress over hype, with focus on internal-first strategies
* [**Wharton: Business Model Innovation with AI**](https://executiveeducation.wharton.upenn.edu/thought-leadership/wharton-at-work/2024/03/business-model-innovation-with-ai/) - Companies embracing GenAI for business model innovation are 1.5x more likely to experience considerable revenue growth

**Case Studies & Practical Applications**

* [**Google Cloud: 1,000+ Gen AI Use Cases**](https://cloud.google.com/transform/101-real-world-generative-ai-use-cases-from-industry-leaders) - Real-world implementations from industry leaders across sectors
* [**Menlo Ventures: State of Gen AI in Enterprise**](https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/) - Data-driven analysis of $37B in enterprise AI spend, showing where money flows and what drives success
* [**Deloitte: State of Gen AI in Enterprise**](https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-generative-ai-in-enterprise.html) - Survey of 2,773 leaders with industry-specific insights and case studies on value creation

### Listen Up: Podcasts to Get You Started

Podcast episodes on getting started with AI in a business:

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

---

## Need Help Navigating This?

I work with teams moving AI from pilot to production: the orchestration around the model, the integration with existing systems, and the cost and data questions around it.

**Connect with me on LinkedIn:** [Mohammed Brueckner](https://www.linkedin.com/in/mbrueckner/) — or bring this reality check to your stage or team: [Speaking & Workshops](https://mohammed-brueckner.com/speaking/)

---

Most AI deployments also need integration work between tools and systems:

[Integration in a serverless world](https://mohammed-brueckner.com/integration/)

And even more reads:

**LinkedIn** > [LinkedIn Articles about Business & Tech](https://www.linkedin.com/today/author/mbrueckner)

**Medium** > [Articles about detailed topics around Cloud Computing and more](https://medium.com/@mohammedbrueckner)

Cheers!
[Mo](https://platformeconomies.com)
