---
permalink: /databricks/free-edition-tutorial/labs-11-15/
title: "Databricks Labs 11-15: Metric Views, Genie Agents, ML and Vector Search"
description: "Labs 11-15 of the Databricks Free Edition tutorial: a metric view, a published brief, a Genie agent, a weight prediction with MLflow and vector search. Previews here; full labs in the LeanPub guide."
---

# Labs 11–15: Shared Definitions, Agents and ML

*Part of the [Databricks Free Edition tutorial](../) with Palmer Penguins. This page previews labs 11 to 15. The full labs are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.*

<a id="manual-lab-11"></a><a id="genie-lab-11"></a><a id="field-notes-11"></a>

## Lab 11: Define “weighed” once

Two reports can both say “weighed” and silently count different things. On Biscoe, counting all observations gives 168 while counting recorded weights gives 167. Put the agreed calculation in a metric view. Then a dashboard author and an agent can both ask for weighed by island or by species without rewriting that rule.

The field notes in the guide start from *Which numbers can you safely add?* and work through:

- Measures and dimensions
- Why averages need their denominators
- The metric name carries a promise

Review question: If an island has no measured weights, what should its mean mass be? Why would reporting zero be misleading?

The steps and the checkpoint counts are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-12"></a><a id="genie-lab-12"></a><a id="field-notes-12"></a>

## Lab 12: Publish the station brief

The station lead wants the same overview every week. A chart makes the busiest island easy to spot, while a table lets the reader check the one-record gap between 168 observed and 167 weighed on Biscoe. Build both from the metric view so one display can’t silently adopt a different definition of weighed.

The guide's notes on this lab ask: *What does a published dashboard promise?*

- Follow one visual back to its data
- Publishing and refreshing answer different questions
- Check whose access the dashboard uses

Review question: The lead sees the updated title but the old counts. What would you inspect first?

Both routes for this lab, manual SQL and Genie, are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-13"></a><a id="genie-lab-13"></a><a id="field-notes-13"></a>

## Lab 13: Teach the analyst’s agent

The dashboard answers the questions you chose when you built it. A colleague may ask a new one tomorrow, such as “Which species had missing weights?” Give a Genie Agent the metric view so it can write a query for the question that arrives. Use a known island count to test whether it picks the intended measure before you trust it with a new question.

The field notes in the guide start from *What does an analyst’s Genie Agent learn?* and work through:

- From a question to a query
- Three places to teach three different things
- Keep a few questions out of the examples

Review question: Your agent passes the benchmark for “weighed by island.” What question would test a different risk?

The SQL commands, the Genie prompts and the checkpoint counts for this lab are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

> The full workbook, [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), has every lab previewed here with both routes, the worked answers and ten further labs that release the survey as a governed data product. It runs to 110 pages and is sold on LeanPub.

<a id="manual-lab-14"></a><a id="genie-lab-14"></a><a id="field-notes-14"></a>

## Lab 14: Test a weight prediction

If you had to estimate a missing weight, would knowing the species improve the guess? The overall average is the simplest baseline. Compare it with an average for each species, using exactly the same 2009 birds to judge both. Keeping the two scores in MLflow lets a colleague see how much accuracy the extra detail bought.

The guide's notes on this lab ask: *How good is a simple prediction?*

- Draw a line between learning and judging
- Read the unit as well as the score
- What MLflow saves, and what you may need later

Review question: A third prediction rule scores better after you choose its settings by repeatedly looking at 2009. What has happened to the test set?

Both routes and the worked answer for this lab are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-15"></a><a id="genie-lab-15"></a><a id="field-notes-15"></a>

## Lab 15: Find an observation by similarity

A field note gives a 39.1 mm bill and a 181 mm flipper. SQL equality can find that exact pair. AI Search earns its place when a later note has slightly different readings and you want the closest records. Start with the known pair so you can check the index and the order of the measurements.

The field notes in the guide start from *What does “similar” mean to a search index?* and work through:

- A vector is just an ordered list here
- Scaling changes which neighbor wins
- The source, the index and its serving compute

Review question: You double the flipper divisor in the index but leave the divisor in the query unchanged. Can you interpret the new nearest match?

The full lab, with every command and expected result, is in [the guide on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

---

← [Labs 06–10](../labs-06-10/) · [Labs 16–20](../labs-16-20/) →

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
