---
permalink: /citizen-developers/
title: "Citizen Developers and Coding Agents"
description: "Coding agents let people without a developer title build games and data products. What the agent takes over, what stays with you, and when to call an engineer."
image: /assets/indie-games/goat-scene-share.jpg
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Citizen Developers and Coding Agents",
  "description": "What people without a developer title can build with coding agents, what stays with them, and when to call an engineer.",
  "author": {
    "@id": "https://mohammed-brueckner.com/#person"
  },
  "publisher": {
    "@id": "https://mohammed-brueckner.com/#person"
  },
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-26",
  "inLanguage": "en",
  "image": "https://mohammed-brueckner.com/assets/indie-games/goat-scene-share.jpg",
  "mainEntityOfPage": "https://mohammed-brueckner.com/citizen-developers/",
  "about": [
    "Citizen developer",
    "Citizen data engineer",
    "AI coding agents"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://mohammed-brueckner.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Citizen Developers and Coding Agents",
      "item": "https://mohammed-brueckner.com/citizen-developers/"
    }
  ]
}
</script>

# Citizen Developers and Coding Agents

A citizen developer builds software without having "developer" in the job title. That used to mean a low-code form or a spreadsheet that only one colleague dared to touch. With a coding agent it can mean a 3D race down a hill, or a data pipeline that a second team relies on. I have written a book about each: [*Building Indie Games with AI Agents*](https://mohammed-brueckner.com/indie-games-with-ai-agents/) and [*From CSV to Data Product with Databricks*](https://mohammed-brueckner.com/databricks/free-edition-tutorial/).

## What the agent takes over

You give a coding agent a goal, a folder and some tools. It writes files, runs them, looks at what happened and tries again. If you can describe a game well, you can have a first version running before you have learned how to write a collision check.

The analyst who notices a wrong count can trace it to the source file and repair the pipeline, where the same person used to file a ticket and wait. Somebody with an idea for a game can find out this weekend whether it is any fun. Both get further with each new model, and the results look better every time.

<figure markdown="0" style="margin:1.5em 0;">
<img src="/assets/ai-adoption/legacy-enterprises-ai-butler-wide-v2.webp" width="1200" height="630" loading="lazy" alt="A caveman in furs sits on a rock at the mouth of a cave while a butler in tails pours him red wine. A badge beside the caveman reads Legacy Enterprises; beside the butler stand the names OpenAI, Anthropic, Kimi, DeepSeek and Google AI." style="display:block;width:100%;max-width:100%;height:auto;border-radius:6px;">
<figcaption><em>The company view of the same subject: <a href="https://mohammed-brueckner.com/how-to-ai/">From Discovery to Deployment with AI</a>.</em></figcaption>
</figure>

A company can put the best model on every desk and still publish a wrong count. A citizen developer is the colleague who knows the count is wrong and can now fix it.

## Two answers that looked right

In the Databricks workbook, field workers on Biscoe Island recorded 168 penguin observations and 167 weights. Ask an assistant how many penguins were weighed, and 168 sounds perfectly plausible. You only catch it if you know that one Gentoo has no weight, or if you have told the agent that "weighed" means a record with a body mass.

The games book is set in a fictional studio, where the designer Pim asks the agent to make the goat jump nicely. Nine seconds later the goat jumps, in a flawless parabola that is about as much fun as a tax form. Odalys, the programmer, asks how many milliseconds "nice" is.

Neither agent reported a problem.

## What stays with you

| | In a game | In a data product |
|---|---|---|
| **Say what you mean in numbers** | The goat rises for 0.40 seconds and falls for 0.31 | "Weighed" counts records with a body mass |
| **Ask for proof** | A computer player runs the game with five different seeds | The published figures are compared with the original archive |
| **Decide when it is good enough** | Somebody plays it and wants another go | You freeze a release before Finance uses it |

You can practise all three without a computer science degree, in [the games book](https://leanpub.com/building-indie-games-with-ai-agents) or in [the Databricks workbook](https://leanpub.com/from-csv-to-data-product-with-databricks). The [briefing guide](https://mohammed-brueckner.com/indie-games-with-ai-agents/brief-a-coding-agent/) shows the first two on a single jump.

## When to call an engineer

A small browser game without accounts or payments is a forgiving place to learn. If it breaks, somebody loses a run. I would draw the line where other people's data, money or access rights come in: from there, an engineer should review the work before anyone depends on it.

It helps to arrive at that review with something concrete. The last ten labs of the Databricks workbook are about this stage, with row and column policies, a changed contract and a rollback to rehearse. Knowing those words makes the conversation with the platform team much shorter.

Two more books help you prepare for it. [*MLOps with Databricks on Azure*](https://www.amazon.com/dp/B0FTSY78DR) shows what the platform team will want before a model goes live. [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) teaches you to draw what you built so that an architect can check it. If the architect is the part that puzzles you, [*IT's not magic, it's architecture*](https://www.amazon.com/dp/B0CVZ1BWPN) explains what they do all day.

## Will this hold when the next model arrives?

For now, I think it will. The next GPT or Opus will need fewer corrections and produce better-looking results from the same brief. It will still have to be told what counts as a weighed penguin, and whether your jump is a hop or a leap. That is why the games book keeps its models on one dated page and says "your agent" everywhere else.

## Where to start

- **With a game:** read the [book page](https://mohammed-brueckner.com/indie-games-with-ai-agents/) or go straight to the [free sample](https://leanpub.com/building-indie-games-with-ai-agents/sample.pdf). You need a rough idea of what a function and a variable are.
- **With data:** the [Databricks Free Edition tutorial](https://mohammed-brueckner.com/databricks/free-edition-tutorial/) previews twenty labs. You need basic SQL.
- **With a budget to defend:** [From Discovery to Deployment with AI](https://mohammed-brueckner.com/how-to-ai/) covers why pilots stall after the demo. For the business side, read [*Platform Economies*](https://platformeconomies.com).
- **With colleagues who would rather not:** [*Change Starts and Ends with People*](https://leanpub.com/change-starts-and-ends-with-people) has the tools for finding out why. [*The Office Adventure*](https://www.amazon.com/dp/B0DS5YT1KX) is a gamebook you can play with them, with a d20 and a stress level to keep an eye on.
