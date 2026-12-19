---
permalink: /plantuml-how-to/troubleshooting/
title: "PlantUML Troubleshooting: Silent Failures"
description: "PlantUML cropped your PNG, ignored linetype ortho or dropped a skinparam? Four quick fixes, and where to find the full symptom table."
---

# PlantUML troubleshooting: four failures it does not report clearly

Start with two commands. They show which PlantUML you are running and whether it can find Graphviz:

```bash
java -jar plantuml.jar -version
java -jar plantuml.jar -testdot
```

If both look right, check these four. I reproduced each one on PlantUML 1.2026.10:

| Symptom | Cause | Fix |
|---|---|---|
| <a id="size-and-rendering-limits"></a><a id="export-quality"></a>The right half of a wide PNG is missing, exit code 0 | PNG output stops at 4096 pixels per side | Export SVG, or start Java with `-DPLANTUML_LIMIT_SIZE=16384` |
| <a id="graphviz-problems"></a><a id="layout-problems-linetype-skinparam-direction"></a>`linetype ortho` is set and the lines still curve | Graphviz is missing, so the built-in Smetana engine drew the diagram | Install Graphviz ([details](../skinparam/)) |
| <a id="theme-and-styling-conflicts"></a>A `skinparam` changes nothing | It stands above `!theme`, or its name is misspelt | Move it below the theme and check the spelling |
| <a id="editor-and-tooling-issues"></a>VS Code preview: "Could not create the Java Virtual Machine" | A PlantUML option sits in `plantuml.commandArgs`, which goes to Java | Move it to `plantuml.jarArgs` |

The same extension ignores `plantuml.jarPath`, which I used to recommend on this site. The key is `plantuml.jar`.

---

## When the pipeline publishes an error message as a diagram

<a id="include-and-library-errors"></a>On a syntax error PlantUML still writes an image under the normal file name, and the image shows the error text. A build step that checks whether the SVG exists will publish it. Check the exit code, which is 200 for a syntax error.

<a id="archimate-specific-traps"></a>The rest of the symptom table is in [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie) on LeanPub, including the misspelt alias that quietly adds a box. So is an exercise with five errors in one file, of which PlantUML reports only the first.

---

<a id="still-stuck"></a>**Related:** [Your first ArchiMate diagram](../) · [skinparam linetype ortho](../skinparam/) · [PlantUML Q&A forum](https://forum.plantuml.net/)
