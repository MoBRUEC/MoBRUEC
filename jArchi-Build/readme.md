---
permalink: /jArchi-Build/
title: "Build jArchi 1.11.0 for Archi 5.6 from Source"
description: "Which jArchi version runs on Archi 5.6, why GitHub has no ready-made plug-in, and what usually breaks a source build."
---

# Building jArchi 1.11.0 for Archi 5.6 from source

<a id="compatibility-which-jarchi-for-which-archi"></a>For Archi 5.6, build **jArchi 1.11.0**. Version 1.12.0 needs Archi 5.8 or newer and will not install.

| jArchi | Needs Archi at least | Works with Archi 5.6 |
|---|---|---|
| 1.11.0 | 5.5.0 | Yes |
| 1.12.0 | 5.8.0 | No |

<a id="why-build-from-source"></a><a id="faq"></a>The [jArchi repository](https://github.com/archimatetool/archi-scripting-plugin) on GitHub offers source tags and no compiled plug-in. The finished binary goes to the author's Patreon supporters, so supporting the project there is the quick route. Some corporate desktops allow neither that download nor an unvetted binary. For those, you compile jArchi inside Archi's own Maven build, from the official tags.

---

<a id="the-8-traps-read-first"></a><a id="troubleshooting"></a>

## Where builds usually fail

- **Java 17 instead of 21.** Tycho stops while resolving `com.archimatetool.editor`. Archi's root POM has to name `JavaSE-21`.
- **A renamed ZIP.** Archi rejects the GitHub source archive even with the extension `.archiplugin`, because there are no compiled bundles in it.
- **Bundles in a folder.** The four JARs and the `archi-plugin` marker file belong at the root of the archive.

<a id="verification"></a>Two correct builds have different checksums, since each one carries its build time. To compare them, look at the source tags and the manifests.

---

<a id="clean-build-procedure"></a><a id="packaging-the-installable-plugin"></a><a id="installation-into-archi"></a><a id="prerequisites"></a>

## The build as a script

The complete procedure is now in Part VI of [*Diagrams That Don't Lie*](https://leanpub.com/diagrams-that-dont-lie), as one script for bash and one for PowerShell. They handle all eight traps I know of and refuse to write a package with the wrong structure. Both were run on 18 December 2026 and produced plug-ins that installed into Archi 5.6. I have not run the PowerShell version on Windows itself, only with PowerShell 7 on Linux.

The same part prints what I wanted jArchi for: scripts that load a PlantUML view into Archi, export it again and compare the two. The test view came back with 14 elements, 11 relationships and no differences. [Get the book on LeanPub](https://leanpub.com/diagrams-that-dont-lie).

---

**Related:** [Your first ArchiMate diagram in PlantUML](../plantuml-how-to/) · [Archi](https://www.archimatetool.com/) · [Architecture as Code](../archimate/)
