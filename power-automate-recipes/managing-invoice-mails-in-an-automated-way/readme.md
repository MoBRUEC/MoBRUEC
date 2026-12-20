---
title: "Managing Invoice Mails in an Automated Way"
description: "Save invoice attachments from email to cloud storage automatically with Power Automate — the pragmatic recipe."
permalink: /power-automate-recipes/managing-invoice-mails-in-an-automated-way/
---

## Save taxi receipts from email to OneDrive

When a taxi receipt arrives by email, my flow saves the attachment to OneDrive and creates a To Do task linking to it. I use that link when I file the expense.
![inbound invoice e-mails](../images/7.png)

In the trigger, make sure "Include attachments" is turned on.

Beyond some boiler plate details like initiating variables I am checking here for the type of ride service and do add some prefix/suffix based on that, together with the time of the day (using Convert To TimeZone).
![switch clause in Power Automate](../images/8.png)

What you basically want to make sure is that you end up with a unique file name for your attachment because sooner or later those files could end up in the same directory somewhere. (In my case I am stashing them all into the same OneDrive folder, in fact. Good practice? Well I am not talking about hundreds of thousands of files there so I am not worried.)
![switch clause in Power Automate](../images/9.png)

For generating unique file names you can always take advantage of the unique attachment IDs for example, like I do in this example:
```slice(outputs('Get_Attachment_(V2)')?['body/id'], -6)```

What I would like to do is create an attachment in my personal OneDrive and a new Todo together with it.
Why? Simply that will make using it later on for uploading a receipt to the Expense management system so much easier - just follow the link to the file, upload it, done. (Yes, this part would get a lot more complex and eventually would come down to having a very good understanding of the Finance Management solution used including APIs.)
![store attachments on OneDrive and create link shares](../images/10.png)
And some tweaking and creating the Todo:
![switch clause in Power Automate](../images/11.png)

Each receipt now sits in the OneDrive folder under a unique name, with a To Do task that links to it, so the mail itself can go. Next step if you want it: [save the receipt to OneNote as well](../turn-newsletters-into-onenote-entries/).

Cheers!
[Mo](https://platformeconomies.com)

---

← [All Power Automate recipes](https://mohammed-brueckner.com/power-automate-recipes/) · [mohammed-brueckner.com](https://mohammed-brueckner.com/)
