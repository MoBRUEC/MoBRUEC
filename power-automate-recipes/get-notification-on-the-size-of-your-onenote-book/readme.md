---
title: "Get Notified About Your OneNote Notebook Size"
description: "A Power Automate recipe that notifies you when your OneNote notebook grows beyond a size threshold."
permalink: /power-automate-recipes/get-notification-on-the-size-of-your-onenote-book/
---

## Get yourself a note about the size of your OneNote book. 

![Checking your OneNote book size](../images/01.png)
The expression converts the file size from bytes to MiB (dividing by 1024 twice):

```
div(div(outputs('Get_file_metadata_using_path')?['body/Size'],1024),1024)
```

In this simple flow, a notification via Teams is sent at regular intervals. I take 2 GB (about 2048 MiB) as my cue to review the notebook's performance and consider splitting it; where that point lies depends on your client and hardware, for example the OneNote desktop app on Windows or macOS.

Teams now tells you the notebook size at the interval you set. Related recipe: [turn newsletters into OneNote entries](../turn-newsletters-into-onenote-entries/).

Cheers!
[Mo](https://platformeconomies.com)

---

← [All Power Automate recipes](https://mohammed-brueckner.com/power-automate-recipes/) · [mohammed-brueckner.com](https://mohammed-brueckner.com/)
