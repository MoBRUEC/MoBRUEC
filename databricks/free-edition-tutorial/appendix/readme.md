---
permalink: /databricks/free-edition-tutorial/appendix/
title: "Databricks Free Edition Tutorial: Review Questions and Appendices"
description: "The twenty review questions from the Databricks Free Edition tutorial, the acceptance checks, and how to diagnose a wrong Genie answer. Worked answers and the offline archive are in the LeanPub guide."
---

# Review Questions and Appendices

*Part of the [Databricks Free Edition tutorial](../) with Palmer Penguins. The worked answers, the full acceptance table and the offline archive are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.*

## Acceptance checks

### Find where a count went wrong

If a number looks wrong, start at the source file and work forward one layer at a time. For example, if the inbox has 224 records but Bronze has 448, check which files Bronze read before changing the dashboard. Save the result you saw and the run ID so you can return to that run.

The guide lists the expected result for each layer. [Get it on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

<a id="answers-for-labs-01-to-05"></a>

## Review questions, labs 01 to 05

**01** A scheduled query worked in your notebook yesterday but now reports that taxon cannot be found. What would you check before creating a new table?

**02** A colleague asks whether matching SHA-256 fingerprints prove that all the weighing scales were calibrated. What can the fingerprint establish?

**03** If a technician accidentally enters a weight of −1, will COUNT(TRY_CAST(body_mass_g AS INT)) include it? Which check would detect it?

**04** Two different filenames contain the same observation. Can a successful incremental pipeline update tell you which row to keep?

**05** Gold tells you a weight is missing on Biscoe. Can Gold alone recover the original text the worker entered?

<a id="answers-for-labs-06-to-10"></a>

## Review questions, labs 06 to 10

**06** Refresh and verify both succeeded, but Bronze still has 224 rows. Which part of the delivery has yet to be demonstrated?

**07** Verify fails after a successful refresh. What evidence would justify repairing only verify?

**08** The canvas and Gold both show 340 observations. What is a useful third comparison?

**09** There are 344 rows after the left join but only 343 populated scientific names. Where would you look first?

**10** The reader can see a table in Catalog. Is that enough evidence that they can inspect its Delta history through SQL?

<a id="answers-for-labs-11-to-15"></a>

## Review questions, labs 11 to 15

**11** If an island has no measured weights, what should its mean mass be? Why would reporting zero be misleading?

**12** The lead sees the updated title but the old counts. What would you inspect first?

**13** Your agent passes the benchmark for “weighed by island.” What question would test a different risk?

**14** A third prediction rule scores better after you choose its settings by repeatedly looking at 2009. What has happened to the test set?

**15** You double the flipper divisor in the index but leave the divisor in the query unchanged. Can you interpret the new nearest match?

<a id="answers-for-labs-16-to-20"></a>

## Review questions, labs 16 to 20

**16** The tool returns “no observations” for Ross and the assistant reports “zero birds live there.” Which part would you change first?

**17** An agent gives the right count for Biscoe using a query filtered to another island. Would you mark the case as passed?

**18** The Biscoe record reads reviewed. Can you tell which colleague reviewed it on Tuesday?

**19** The lead opens the app and sees the title, followed by a SQL permission error. Which identity should you investigate?

**20** The missing Biscoe value is still visible after the case is marked reviewed. Should the station report be corrected?

The worked answers to all twenty questions are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.

<a id="offline-archive-step-1"></a><a id="offline-archive-step-2"></a><a id="genie-offline-archive"></a>

## Offline archive

### Restore the field archive

If the notebook cannot fetch the survey, you can still do the exercise. [The LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks) carries a compressed copy of the original CSV and the cells that restore it to your volume.

## Diagnosing a Genie answer

### When the agent gives the wrong count

Suppose your colleague asks for the number weighed on Biscoe and gets 168. That is a real number in the survey. It answers a different question. Here’s how to find out what happened and decide whether the agent is ready to share.

The guide works through:

- Where did the question come from?
- Where did the answer come from?
- What if the benchmark says 168 is correct?
- Who decides whether a failure stops sharing?
- Will my colleague see the same thing?

The full diagnosis is on page 102 of [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub.

## Choosing an agent

### A fixed report or an open question?

The lead starts with “How many weights are missing on Biscoe?” and follows up with “Which species had the missing weight?” Those two questions are enough to see why you might choose a function, a Genie Agent, or a combination.

The guide works through:

- Try the follow-up after labs 13 and 16
- Can I use both approaches in one Genie Agent?

The comparison table and the follow-up exercise are on page 103 of [the guide on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

---

← [Labs 16–20](../labs-16-20/) · [Tutorial home](../)

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
