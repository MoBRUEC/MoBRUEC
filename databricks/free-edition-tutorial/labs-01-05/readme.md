---
permalink: /databricks/free-edition-tutorial/labs-01-05/
title: "Databricks Free Edition Labs 1-5: CSV to Bronze with SQL or Genie"
description: "Labs 1-5 of the Databricks Free Edition tutorial: a workspace volume, the Palmer Penguins CSV, TRY_CAST counts, Bronze with read_files and a declarative pipeline, Silver. Previews here; full labs in the LeanPub guide."
---

# Labs 01–05: From Raw CSV to Bronze and Silver

*Part of the [Databricks Free Edition tutorial](../) with Palmer Penguins. This page previews labs 01 to 05. The full labs are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.*

<a id="manual-lab-01"></a><a id="genie-lab-01"></a><a id="field-notes-01"></a>

## Lab 01: Create your work area

Tomorrow a job will need to read the file you save today, after your notebook session has ended. Give both a permanent address. Use workspace as the catalog, palmer_lab as the schema for the project’s tables, and a volume called landing for its files. A path inside that volume works in both the notebook and the job.

The field notes in the guide start from *Where does my work actually live?* and work through:

- The workspace and the catalog
- What serverless changes
- An experienced practitioner checks the resolved name

Review question: A scheduled query worked in your notebook yesterday but now reports that taxon cannot be found. What would you check before creating a new table?

The SQL commands, the Genie prompts and the checkpoint counts for this lab are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-02"></a><a id="genie-lab-02"></a><a id="field-notes-02"></a>

## Lab 02: Split the survey into two deliveries

The publisher gives you all three seasons in one CSV. You need a second delivery to find out whether a new file can start a job. Keep the original for comparison, put 2007–08 in the inbox now and hold back 2009. Using real survey years gives each delivery a count you can check.

The guide's notes on this lab ask: *Can another run reproduce the delivery?*

- What a notebook remembers
- Preserve an input you can identify
- A retry should have a predictable effect

Review question: A colleague asks whether matching SHA-256 fingerprints prove that all the weighing scales were calibrated. What can the fingerprint establish?

Both routes and the worked answer for this lab are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-03"></a><a id="genie-lab-03"></a><a id="field-notes-03"></a>

## Lab 03: Count the records and weights

If the dashboard later says 342 penguins were weighed, how will you know it counted correctly? Get an answer directly from the original CSV before writing the pipeline. Count every observation, then count the weights that really are numbers. Break the totals down by year so you can check each delivery separately.

The field notes in the guide start from *What exactly did you count?* and work through:

- Give a row a meaning
- Why the type matters
- A tolerant conversion can hide a new problem

Review question: If a technician accidentally enters a weight of −1, will COUNT(TRY_CAST(body_mass_g AS INT)) include it? Which check would detect it?

The full lab, with every command and expected result, is in [the guide on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

> The full workbook, [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), has every lab previewed here with both routes, the worked answers and ten further labs that release the survey as a governed data product. It runs to 110 pages and is sold on LeanPub.

<a id="manual-lab-04"></a><a id="genie-lab-04"></a><a id="field-notes-04"></a>

## Lab 04: Load the first file into Bronze

In lab 03 a one-off SQL query read the CSV. Running that query again won’t tell you which deliveries you’ve already loaded. This time let Auto Loader keep track of incoming files and save their rows in Bronze. Keep the original text and filename so you can trace an odd value back to the file that supplied it.

The guide's notes on this lab ask: *How does ingestion know what is new?*

- The file and the processing record
- A new file and a new observation are different things
- Two useful clues in Bronze

Review question: Two different filenames contain the same observation. Can a successful incremental pipeline update tell you which row to keep?

This lab continues in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-05"></a><a id="genie-lab-05"></a><a id="field-notes-05"></a>

## Lab 05: Keep each observation, then count by group

In 2007 the team recorded 20 Adelie penguins on Torgersen, but only 19 weights. Dropping the incomplete row loses a sighting. Treating its NA as zero invents a weight. Silver keeps the sighting and leaves its numeric weight empty. Gold turns those rows into a report with both counts. Keep Silver too: the two totals alone can’t tell you which entry needs checking.

The field notes in the guide start from *What changes between Bronze, Silver and Gold?* and work through:

- Decide what one row stands for
- What declarative means
- Decide what should happen to a bad measurement

Review question: Gold tells you a weight is missing on Biscoe. Can Gold alone recover the original text the worker entered?

The steps and the checkpoint counts are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

---

[Tutorial home](../) · [Labs 06–10](../labs-06-10/) →

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
