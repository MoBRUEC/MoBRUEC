---
permalink: /databricks/free-edition-tutorial/
title: "Databricks Free Edition Tutorial (2026)"
description: "Learn Databricks Free Edition with the Palmer Penguins: Bronze, Silver and Gold, declarative pipelines, lineage, a Genie agent you can test and a live app. Lab previews here; the full 30-lab workbook is on LeanPub."
image: /databricks/free-edition-tutorial/palmer-penguins-scatterplot.png
---

# Tutorial: Databricks Free Edition with Palmer Penguins

**Palmer field guide · Data engineering and AI · 16 November 2026**

The field team recorded 344 penguin observations over three seasons. How many have a weight? This page and the lab previews show the route from the original CSV to a dashboard and a chat answer you can check. The commands, both routes for every lab and the worked answers are in my workbook [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) on LeanPub, which adds ten labs on releasing the survey as a data product.

![Scatterplot of flipper length (mm) against bill length (mm) for Adelie, Chinstrap and Gentoo penguins](palmer-penguins-scatterplot.png)

## Seven minutes with Len from Leanpub

Len from Leanpub recorded this launch video for the workbook with me. We start with the two missing weights and get to why numbers in management reports don't add up, and to departments that each define "active customer" their own way.

<div id="launch-video" style="position:relative;aspect-ratio:16/9;max-width:960px;background:#000;">
  <a href="https://youtu.be/D-LTb_pRhyM" data-launch-start="0" style="display:block;height:100%;">
    <img src="leanpub-launch-video.jpg" width="960" height="540" alt="Play the Leanpub launch video: Len and Mohammed Brückner on either side of the cover of From CSV to Data Product with Databricks" style="display:block;width:100%;height:100%;object-fit:cover;">
    <span aria-hidden="true" style="position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);padding:.6em 1.1em;border-radius:.4em;background:#c00;color:#fff;font-weight:bold;">&#9654; Play (6:56)</span>
  </a>
</div>

<p><small>Pressing play loads the video from YouTube, which then receives your IP address and may store data in your browser. <a href="https://mohammed-brueckner.com/#datenschutz">Datenschutz</a></small></p>

<ul>
  <li><a href="https://youtu.be/D-LTb_pRhyM?t=91" data-launch-start="91">1:31</a> How do you know the answer you got is the right one?</li>
  <li><a href="https://youtu.be/D-LTb_pRhyM?t=187" data-launch-start="187">3:07</a> Len's investment banking days, and the Excel errors you answer for even under time pressure</li>
  <li><a href="https://youtu.be/D-LTb_pRhyM?t=282" data-launch-start="282">4:42</a> Why penguins, and doing the labs by hand or with Genie</li>
  <li><a href="https://youtu.be/D-LTb_pRhyM?t=374" data-launch-start="374">6:14</a> The mathematician who modelled how penguin eggs hatch at the zoo</li>
</ul>

Thank you, Len, for the conversation and for the zoo story. Leanpub records these launches with other authors too; you can watch them and subscribe on [Leanpub's YouTube channel](https://www.youtube.com/@leanpub). The workbook itself is [on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

<script>
(function () {
  var box = document.getElementById("launch-video");
  document.querySelectorAll("a[data-launch-start]").forEach(function (link) {
    link.addEventListener("click", function (event) {
      if (event.ctrlKey || event.metaKey || event.shiftKey) return;
      event.preventDefault();
      var frame = document.createElement("iframe");
      frame.src = "https://www.youtube-nocookie.com/embed/D-LTb_pRhyM?autoplay=1&rel=0&start=" + link.dataset.launchStart;
      frame.title = "Leanpub launch video: From CSV to Data Product with Databricks";
      frame.allow = "autoplay; encrypted-media; picture-in-picture; fullscreen";
      frame.allowFullscreen = true;
      frame.referrerPolicy = "strict-origin-when-cross-origin";
      frame.style.cssText = "position:absolute;inset:0;width:100%;height:100%;border:0;";
      box.replaceChildren(frame);
      box.scrollIntoView({ block: "nearest" });
    });
  });
})();
</script>


## Contents

Read the [field brief](#field-brief) first, then the lab previews. Each preview gives the task, the question the field notes start from and a review question. The labs themselves are in the guide.

| Lab | Field exercise | Preview |
| --- | --- | --- |
| 01 | Create your work area | [Lab 01](labs-01-05/#manual-lab-01) |
| 02 | Split the survey into two deliveries | [Lab 02](labs-01-05/#manual-lab-02) |
| 03 | Count the records and weights | [Lab 03](labs-01-05/#manual-lab-03) |
| 04 | Load the first file into Bronze | [Lab 04](labs-01-05/#manual-lab-04) |
| 05 | Keep each observation, then count by group | [Lab 05](labs-01-05/#manual-lab-05) |
| 06 | Let the late file start the job | [Lab 06](labs-06-10/#manual-lab-06) |
| 07 | Find out why the job failed | [Lab 07](labs-06-10/#manual-lab-07) |
| 08 | Rebuild the summary on canvas | [Lab 08](labs-06-10/#manual-lab-08) |
| 09 | Match the two names for each species | [Lab 09](labs-06-10/#manual-lab-09) |
| 10 | Inspect access and lineage | [Lab 10](labs-06-10/#manual-lab-10) |
| 11 | Define “weighed” once | [Lab 11](labs-11-15/#manual-lab-11) |
| 12 | Publish the station brief | [Lab 12](labs-11-15/#manual-lab-12) |
| 13 | Teach the analyst’s agent | [Lab 13](labs-11-15/#manual-lab-13) |
| 14 | Test a weight prediction | [Lab 14](labs-11-15/#manual-lab-14) |
| 15 | Find an observation by similarity | [Lab 15](labs-11-15/#manual-lab-15) |
| 16 | Use a tested lookup in chat | [Lab 16](labs-16-20/#manual-lab-16) |
| 17 | Catch a fluent wrong answer | [Lab 17](labs-16-20/#manual-lab-17) |
| 18 | Record the human decision | [Lab 18](labs-16-20/#manual-lab-18) |
| 19 | Serve the station brief | [Lab 19](labs-16-20/#manual-lab-19) |
| 20 | Answer the station lead | [Lab 20](labs-16-20/#manual-lab-20) |
| 21 | Release a product | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 22 | Place the workload | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 23 | Draw the tenant boundary | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 24 | Enforce row and column policy | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 25 | Let a consumer find the product | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 26 | Change the contract | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 27 | Choose a table format | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 28 | Rehearse a migration | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 29 | Build a telco product | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |
| 30 | Operate the release | [In the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) |

Labs 21 to 30 exist only in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks). They hand the workspace to a second team and release the survey as a data product, with tenant boundaries, row and column policy, a contract change and a rehearsed migration. BigQuery appears there as an architecture comparison, with no Google Cloud account needed.

**Briefing and reference**

- [Free Edition overview](#free-edition-overview)
- [Summit updates](#summit-updates)
- [Field brief](#field-brief)
- [Acceptance checks](appendix/#acceptance-checks)
- [Review questions](appendix/#answers-for-labs-01-to-05)
- [Sources and credits](#sources-and-credits)
- [Diagnosing a Genie answer](appendix/#diagnosing-a-genie-answer)
- [Choosing an agent](appendix/#choosing-an-agent)
- [Platform overview](#platform-overview)

**Worked answers**

The answers to all twenty review questions are at the back of [the LeanPub guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

## Is there a workbook for Databricks Free Edition?

Yes. I wrote [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), a PDF workbook with 30 labs that run on Free Edition and assume basic SQL. You can type labs 1 to 20 yourself or do them with Genie; in labs 21 to 30 you release the data to a second team. For a first look at the workspace, Databricks' own short course, [Get Started with Databricks Free Edition](https://www.databricks.com/training/catalog/get-started-with-databricks-free-edition-4486), is enough.

## Free Edition overview

### What Free Edition includes

You can run this tutorial in a browser with a free Databricks account. Choose Free Edition when you sign up. It replaced Community Edition in 2025 and is intended for personal, non-commercial work.

#### Account and compute

Choose Free Edition when signing up. No credit card or cloud contract is required. Your account has one workspace and one metastore, serverless compute and managed storage. Python and SQL are supported. The single SQL warehouse is capped at 2X-Small.

#### Quotas and recovery

The published limits include five concurrent job tasks per account and one active pipeline per pipeline type. If you exhaust fair use, compute can pause for the remainder of the day or, in extreme cases, the month. Your data and settings persist through the pause.

#### AI, apps and databases

You can experiment with selected foundation models, model serving and tool calling. AI Search allows one endpoint with one search unit. Direct Vector Access, Knowledge Assistant, GPU serving and provisioned throughput are excluded. You can run up to three Databricks Apps. An app automatically stops 24 hours after its latest start, update or redeployment. Lakebase allows one scale-to-zero project.

#### Administration

Free Edition omits R and Scala, custom compute configurations, the account console, SSO/SCIM, private networking and compliance controls. Outbound networking is restricted. The service has no SLA or official support. Commercial use is prohibited.

#### Genie terminology

Use Genie Code when you want help building a table or fixing a notebook. Ask a Genie Agent when you want an answer from data it can read. Genie One is a chat interface that can find an agent for your question.

**The more you know**

Eligible users can verify their identity for limited AI Runtime access. This guide uses ordinary serverless compute and its workspace volume.

**Sources** · [Free Edition overview](https://docs.databricks.com/aws/en/getting-started/free-edition) · [Edition limits](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations) · [Free Edition vs. trial](https://docs.databricks.com/aws/en/getting-started/free-trial-vs-free-edition) · [Genie Code](https://docs.databricks.com/aws/en/genie-code/) · [Genie execution boundaries](https://docs.databricks.com/aws/en/databricks-ai/databricks-ai-trust)

Everything in the guide runs on this free tier. [Get *From CSV to Data Product with Databricks* on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks) and work through it on your own account.

[Contents](#contents)

## Summit updates

### What changed at the summit

The summit covered everything from connecting a sales system to streaming events as they happen. With the penguin data, you can try the same basic sequence on a smaller scale: bring in a file, turn it into tables and start a job when the next file arrives.

#### 01  Lakeflow Connect

Databricks announced 100+ built-in connectors across its ecosystem. Managed SaaS and database connectors have source-specific credentials and prerequisites. Lab 04 uses the standard file-connector route. Zerobus Ingest also supports direct event writes to Delta, with writes under five seconds reported by Databricks. The lab measures file arrivals separately.

#### 02  Spark Declarative Pipelines

Real-Time Mode targets latency as low as five milliseconds in suitable continuous flows. In labs 04–06 the pipeline reads each new file once. When the second file arrives, you can watch the island totals change.

#### 03  Lakeflow Jobs

Databricks reported 50+ integrations. In lab 06, file arrival starts a job with a pipeline task and a dependent notebook. The job starts when the file arrives. You can see which file and run to check if the totals look wrong.

#### 04  Designer, Genie Code and ZeroOps

Designer reached general availability in June, and Databricks explicitly confirms Free Edition access. Genie Code can edit its canvas. ZeroOps can investigate failures and propose fixes but requires an enabled workspace preview. Lab 07 uses task output, Genie Code and a repair run.

#### 05  Unity Catalog and Genie Ontology

Unity Catalog shows who can read a table and where its data came from. Genie Ontology reached general availability in November 2026. Genie combines definitions you publish with context it learns from assets and usage. Lab 09 supplies species names. Lab 11 supplies the rule for “weighed”. Lab 13 tests whether the agent actually uses that rule.

**Sources** · [Summit announcement](https://www.databricks.com/blog/lakeflow-new-era-agentic-data-engineering) · [Lakeflow file connectors](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/file-connectors-overview) · [ZeroOps requirements](https://docs.databricks.com/aws/en/zeroops/get-started) · [Real-Time Mode](https://docs.databricks.com/aws/en/ldp/real-time) · [Designer availability](https://www.databricks.com/blog/whats-new-lakeflow-designer-october-2026-roundup) · [November release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/november) · [Genie Ontology](https://docs.databricks.com/aws/en/genie/genie-ontology/)

The guide turns each of these announcements into a lab you run yourself, from the file connector in lab 04 to the ontology test in lab 13. [See it on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

[Contents](#contents)

## Field brief

### The Palmer field brief

The field team has finished three seasons of penguin surveys. The station lead asks: “How many observations did we make on each island, and how many have a recorded weight?” You’ll follow one CSV all the way to a dashboard and a chat answer the lead can check.

#### The archive

Palmer Station Antarctica LTER and Kristen Gorman and collaborators collected the field data. The palmerpenguins project distributes the simplified CC0 file. It contains 344 records from three species, three islands and three survey years. The second source is a three-name extract from the ITIS taxonomy record in lab 09.

#### Why make three tables?

Bronze keeps the entries as the field team sent them. Silver gives you one row per observation with measurements you can use in calculations. Gold answers a question people ask often, such as “How many records have a weight on each island?” You can always go back to the individual entries to check a total.

#### Where your files go

The examples use your writable catalog, workspace. The project’s tables live in workspace.palmer_lab and its files go in /Volumes/workspace/palmer_lab/landing.

#### What runs where

Each notebook holds code in cells. For Python, choose Serverless in the notebook’s compute menu. A Serverless SQL warehouse runs SQL cells only. If you open a Python cell and see a warehouse selected, switch the compute to Serverless. For a saved notebook run by a job, choose Serverless again in the job task. Files saved in a volume stay there after the notebook session ends.

#### How to work through each lab

For a reading-first pass, start with the [platform overview](#platform-overview) and the lab previews. For hands-on work, the guide offers two continuous routes. The manual route gives you the commands to type. The Genie route walks through all 20 labs with prompts for the named editor, its own setup and the results to expect. Both operate on the same objects. [Get the guide on LeanPub](https://leanpub.com/from-csv-to-data-product-with-databricks).

#### Verification

The counts, missing weights, lookups and prediction errors were checked against the source data. Your messages confirm the volume, the Bronze repair and a successful file-triggered delivery with Gold at 344 / 342 / 2. The guide has a checkpoint for every lab, so you can compare your own run as you go.

**The more you know**

Already have bronze_obs? Check for 224 rows from first.csv in lab 04. Then continue with Silver and Gold in lab 05 of [the guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

**Sources** · [Publisher’s CSV](https://raw.githubusercontent.com/allisonhorst/palmerpenguins/main/inst/extdata/penguins.csv) · [Dataset and original studies](https://github.com/allisonhorst/palmerpenguins) · [CC0 licence](https://allisonhorst.github.io/palmerpenguins/LICENSE.html) · [ITIS taxonomic record](https://www.itis.gov/servlet/SingleRpt/SingleRpt?search_topic=TSN&search_value=174444) · [Genie Ontology](https://docs.databricks.com/aws/en/genie/genie-ontology/) · [Choose notebook compute](https://docs.databricks.com/aws/en/compute/serverless/notebooks)

[Contents](#contents)

## Platform overview

### How the pieces fit together

Follow one penguin observation through the platform. The field worker records a weight, the station counts it, and a colleague asks about it in chat. Along the way, the storage, the calculation and the meaning of the result each have a different owner.

#### What is a lakehouse?

A lakehouse lets you keep files in cloud storage and work with them as reliable, queryable tables. The publisher’s CSV in landing is an ordinary file. A Delta table adds a transaction log to column-oriented data files. The log records which files belong to a committed version. Someone reading during a write sees a consistent table snapshot. This is one reason the team can query results while new observations are arriving.

#### Which service does which job?

| When the team wants to… | Where it happens in this survey |
| --- | --- |
| Keep the original or name a table | A Unity Catalog volume holds the source CSV. The catalog and schema give the tables names, ownership and permissions. |
| Turn deliveries into a report | Spark processes data in the pipeline. Bronze captures inputs, Silver cleans measurements and Gold groups them. Lakeflow Jobs decides when the pipeline and its check run. |
| Ask a question or publish an answer | A SQL warehouse runs analytical queries. A metric view defines “weighed”. A dashboard, a Genie Agent and an app can present the resulting numbers. |
| Record a human decision | Lakebase Postgres holds the current review state. Checking the case changes the review record while the original observation still lacks a weight. |

#### A fast way to read this guide

Each lab preview opens with the task and the question its field notes start from. Try the review question from memory. The full lab, the field notes and the worked answer are in [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks).

**Sources** · [Lakehouse fundamentals](https://docs.databricks.com/aws/en/lakehouse/) · [Delta tables and transactions](https://docs.databricks.com/aws/en/delta/) · [Work with volume files](https://docs.databricks.com/aws/en/volumes/volume-files) · [Unity Catalog privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/best-practices) · [Pipeline refresh behavior](https://docs.databricks.com/aws/en/ldp/concepts/refresh)

[Contents](#contents)

> [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks) is the full version of this tutorial: 30 labs on 110 pages with every command for the manual and the Genie route, the field notes and the worked answers. It is sold on LeanPub.

## Sources and credits

### Sources and data credits

Each lab links to the Databricks instructions it uses. This section also tells you where the field records and the scientific names came from, so you can check either one against its source. The screens in this tutorial follow Databricks on AWS.

#### Free Edition and the summit

For account rules, use the Free Edition signup and limits pages. The summit announcement covers connectors and speed claims across the platform. The October Designer update confirms access on Free Edition. The ZeroOps guide explains which preview you would need.

#### Where Genie gets its answers

Genie can use definitions you publish and clues it learns from workspace activity. In lab 11 you supply a definition yourself: “weighed” counts records with a body mass. Unity Catalog controls which data a user can read.

#### Data sources

Palmer Station Antarctica LTER and Kristen B. Gorman collected the observations. Allison Horst, Alison Hill and Kristen Gorman prepared palmerpenguins (2020). The project repository links the original three Environmental Data Initiative study records. The simplified CSV is distributed under CC0. The genus record from the Integrated Taxonomic Information System supplies the scientific names in lab 09.

#### Reproducibility

Both ways of getting the CSV give you the same 344 rows and eight columns. The notebook checks the contents before it saves the file. If your workspace can’t reach the publisher, [the guide](https://leanpub.com/from-csv-to-data-product-with-databricks) contains the file itself. All the work stays in Databricks.

#### Edition note

Rebuilt 15 November 2026 for catalog workspace. Source checks for the platform guide were performed on 14 November. For counts and later steps, use the checks in your own workspace.

#### Following up on an agent answer

[Diagnosing a Genie answer](appendix/#diagnosing-a-genie-answer) previews the agent settings that change what a colleague sees, how a question is answered and how you test it. The full diagnosis is in [the guide](https://leanpub.com/from-csv-to-data-product-with-databricks).

**Sources** · [Free Edition overview](https://docs.databricks.com/aws/en/getting-started/free-edition) · [Publisher’s CSV](https://raw.githubusercontent.com/allisonhorst/palmerpenguins/main/inst/extdata/penguins.csv) · [ITIS taxonomic record](https://www.itis.gov/servlet/SingleRpt/SingleRpt?search_topic=TSN&search_value=174444) · [Editorial design reference](https://platformeconomies.com/)

[Contents](#contents)

---

## About the author

Mohammed Brückner is an enterprise architect in Munich, building production machine learning platforms on Azure and Databricks. More at [mohammed-brueckner.com](https://mohammed-brueckner.com). For talks or workshops on data platforms and enterprise AI, see [Speaking & Workshops](https://mohammed-brueckner.com/speaking/).

Books: [*From CSV to Data Product with Databricks*](https://leanpub.com/from-csv-to-data-product-with-databricks), the complete workbook behind this tutorial; [*Machine Learning Operations (MLOps) with Databricks on Azure End-to-End*](https://www.amazon.com/dp/B0FTSY78DR), the production-scale continuation; and [Platform Economies](https://platformeconomies.com) (2026), on what happens when the API becomes the product.
