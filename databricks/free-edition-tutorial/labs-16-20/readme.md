---
permalink: /databricks/free-edition-tutorial/labs-16-20/
title: "Databricks Labs 16-20: Testing Agent Answers, Human Review and Apps"
description: "Labs 16-20 of the Databricks Free Edition tutorial: tested lookups in chat, catching a wrong agent answer, human review in Lakebase and a live Databricks App. Previews here; full labs in the LeanPub guide."
---

# Labs 16–20: Trustworthy Agent Answers and a Live App

*Part of the [Databricks Free Edition tutorial](../) with Palmer Penguins. This page previews labs 16 to 20. The full labs are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.*

<a id="manual-lab-16"></a><a id="genie-lab-16"></a><a id="field-notes-16"></a>

## Lab 16: Use a tested lookup in chat

The station wants the same island report every time someone asks for it. Write its calculation once, test it, and let the Playground model supply the island name. Palmer survey desk, the Genie Agent from lab 13, serves a different need: a colleague can change the grouping and ask it to write SQL for the new question.

The field notes in the guide start from *Where does the model’s discretion end?* and work through:

- Who does which part of the work?
- Specify what an empty result means
- Choose how much freedom the question needs

Review question: The tool returns “no observations” for Ross and the assistant reports “zero birds live there.” Which part would you change first?

This lab continues in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-17"></a><a id="genie-lab-17"></a><a id="field-notes-17"></a>

## Lab 17: Catch a fluent wrong answer

Both agents can say “one weight is missing on Biscoe.” One could have read the right data, the other could have guessed. Check the Playground tool call and the survey desk’s generated SQL. Then ask about Ross, an island the survey didn’t cover. That catches a different error: turning an empty result into a claim about the world.

The guide's notes on this lab ask: *How would you evaluate an agent you did not build?*

- Design the cases before reading the answers
- Diagnose the first wrong step
- Define success for a question with no answer

Review question: An agent gives the right count for Biscoe using a query filtered to another island. Would you mark the case as passed?

The steps and the checkpoint counts are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-18"></a><a id="genie-lab-18"></a><a id="field-notes-18"></a>

## Lab 18: Record the human decision

The team needs to record that someone checked the Biscoe case. Putting “reviewed” in the raw file would change the survey itself, and a pipeline refresh could overwrite a note kept in a derived table. Give the review its own Postgres row and a stable case ID. The report can still show the missing weight after a person has reviewed it.

The field notes in the guide start from *Why record a review in Postgres?* and work through:

- Analytical data and operational state
- Let a constraint do real work
- A current state and an audit trail answer different questions

Review question: The Biscoe record reads reviewed. Can you tell which colleague reviewed it on Tuesday?

Both routes for this lab, manual SQL and Genie, are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

> The full workbook, [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), has every lab previewed here with both routes, the worked answers and ten further labs that release the survey as a governed data product. It runs to 110 pages and is sold on LeanPub.

<a id="manual-lab-19"></a><a id="genie-lab-19"></a><a id="field-notes-19"></a>

## Lab 19: Serve the station brief

Databricks hosts the app. Streamlit, an open-source Python framework, builds the page the lead sees. We chose it because one line of Python can turn the three island rows into a table. The dashboard already shows those counts. An app gives you room to add a form later, for example to mark a case reviewed.

The guide's notes on this lab ask: *What happens after someone opens the app?*

- Trace one request
- Choose whose data permissions apply
- A rerun matters if your app writes data

Review question: The lead opens the app and sees the title, followed by a SQL permission error. Which identity should you investigate?

The SQL commands, the Genie prompts and the checkpoint counts for this lab are in [*From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

<a id="manual-lab-20"></a><a id="genie-lab-20"></a><a id="field-notes-20"></a>

## Lab 20: Answer the station lead

The lead asks where weights are missing and whether someone checked Biscoe. Gold and the metric view can answer the first part. Only the review register records the second. Bring the two results together in the handover so another person can check each sentence against the place where its evidence lives.

The field notes in the guide start from *What evidence belongs in the handover?* and work through:

- State the unit and the period
- Trace each claim to the place that records it
- Capture enough context to explain a later difference

Review question: The missing Biscoe value is still visible after the case is marked reviewed. Should the station report be corrected?

Both routes and the worked answer for this lab are in [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](../#contents)

---

← [Labs 11–15](../labs-11-15/) · [Answer key](../appendix/) →

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
