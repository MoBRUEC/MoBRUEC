---
permalink: /databricks/free-edition-tutorial/labs-06-10/
title: "Databricks Labs 6-10: File Arrival Triggers, Job Repair, Dashboards, Lineage"
description: "Labs 6-10 of the Databricks Free Edition tutorial: file arrival triggers, repairing a failed job run, a dashboard canvas, taxonomic names and Unity Catalog lineage. Previews here; full labs in the LeanPub guide."
---

# Labs 06–10: Triggers, Failures, Dashboards and Lineage

*Part of the [Databricks Free Edition tutorial](../) with Palmer Penguins. This page previews labs 06 to 10. The full labs are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.*

<a id="manual-lab-06"></a><a id="genie-lab-06"></a><a id="field-notes-06"></a>

## Lab 06: Let the late file start the job

The 2009 file can arrive while nobody is looking at the inbox. A file-arrival trigger starts the job when there’s work to do. Have it refresh the tables before it checks their counts. If the check ran first, yesterday’s valid totals could pass while the new file was still waiting.

The field notes in the guide start from *Did the arriving file cause the update?* and work through:

- How a job fits around a pipeline
- A trigger watches a path
- What a green check can establish

Review question: Refresh and verify both succeeded, but Bronze still has 224 rows. Which part of the delivery has yet to be demonstrated?

Both routes for this lab, manual SQL and Genie, are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-07"></a><a id="genie-lab-07"></a><a id="field-notes-07"></a>

## Lab 07: Find out why the job failed

A job can fail even when the field data is right. You’ll change the expected number of weights to 343 and see the check fail. Use the two missing weights in the original records to decide whether to repair the test or investigate ingestion. Changing the data just to pass the test would put a made-up measurement in the report.

The guide's notes on this lab ask: *What should you repair after a failure?*

- Locate the first failed task
- Repair has a scope
- When a retry can make things worse

Review question: Verify fails after a successful refresh. What evidence would justify repairing only verify?

The SQL commands, the Genie prompts and the checkpoint counts for this lab are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-08"></a><a id="genie-lab-08"></a><a id="field-notes-08"></a>

## Lab 08: Rebuild the summary on canvas

Putting the Gold totals on two screens would repeat any mistake in the Gold query. Instead, start from the individual Silver rows and count them by island using the Designer canvas. If both methods give 168 observations and 167 weights for Biscoe, you’ve checked how the totals were built.

The field notes in the guide start from *How independent is a second calculation?* and work through:

- Read the canvas as a series of operations
- Decide what the comparison can detect
- Look closely at the column being counted

Review question: The canvas and Gold both show 340 observations. What is a useful third comparison?

Both routes and the worked answer for this lab are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

> The full workbook, [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), has every lab previewed here with both routes, the worked answers and ten further labs that release the survey as a governed data product. It runs to 110 pages and is sold on LeanPub.

<a id="manual-lab-09"></a><a id="genie-lab-09"></a><a id="field-notes-09"></a>

## Lab 09: Match the two names for each species

A biologist asks for Pygoscelis adeliae, while the field sheets say Adelie. Keep those names together in one reference table so a correction can reach every report that uses it. Join each observation to its species once. A left join keeps an unfamiliar label visible as a missing match, so you can correct the lookup without losing the observation.

The guide's notes on this lab ask: *How do names acquire meaning for Genie?*

- A lookup records an explicit relationship
- What Genie Ontology adds
- Why name mapping also needs a row-count test

Review question: There are 344 rows after the left join but only 343 populated scientific names. Where would you look first?

The full lab, with every command and expected result, is in [the guide on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-10"></a><a id="genie-lab-10"></a><a id="field-notes-10"></a>

## Lab 10: Inspect access and lineage

The colleague reviewing a species name needs to know its source and whether the lookup table changed. Lineage traces the name back to taxon. Table history shows writes to taxon. Opening either as the owner tells you little about the colleague’s access, so you’ll also check history under their sign-in.

The field notes in the guide start from *Who can see what happened to a table?* and work through:

- Follow the access path
- Choose evidence that answers the question
- Think in terms of effective permissions

Review question: The reader can see a table in Catalog. Is that enough evidence that they can inspect its Delta history through SQL?

This lab continues in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

---

← [Labs 01–05](../labs-01-05/) · [Labs 11–15](../labs-11-15/) →

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
