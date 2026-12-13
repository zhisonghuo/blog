---
title: "From email to Xero in 58 seconds: an accounts payable demo"
description: A working demo that reads supplier invoices with AI, checks them against the purchase order, asks for approval in Teams and creates the bill in Xero.
date: 2026-12-13 16:47:00 +0800
categories: [Projects, Finance]
tags: [accounts payable, invoice automation, power automate, copilot studio, document intelligence, azure functions, teams approvals, xero]
image:
  path: /assets/img/posts/ap-invoice/cover.png
  alt: From email to Xero in 58 seconds, an accounts payable demo
---

In many companies, somebody opens every supplier invoice, types it into the accounting system, looks up the purchase order and chases a manager for an approval. It is slow, and the mistakes cost money: an invoice paid twice, or a price that is higher than agreed.

I built a demo that does the routine part by itself. A supplier emails a PDF, and the bill appears in Xero. People step in when something is wrong, or when the amount is large.

> This is a working demo, not a client project. All suppliers, invoices and people are made up, and the bills go into Xero's demo company.
{: .prompt-info }

## Watch it work

The film is under two minutes long.

<video class="embed-video file" controls preload="metadata" poster="/assets/img/posts/ap-invoice/film.jpg">
  <source src="/assets/video/ap-invoice-demo.mp4" type="video/mp4">
  <track kind="captions" src="/assets/video/ap-invoice-demo.en.vtt" srclang="en" label="English">
</video>

## What happens to an invoice

1. The supplier emails a PDF to the accounts payable mailbox.
2. AI reads it: supplier, invoice number, date, purchase order, lines, GST and total.
3. Fixed rules compare it with the purchase order. Is it the right supplier, price and quantity? Is the GST correct? Has this invoice been here before?
4. If everything fits, the bill goes into Xero with the PDF attached.
5. If something doesn't fit, a person decides in Microsoft Teams.

Three examples from the test run:

- **A correct invoice.** The bill is in Xero 58 seconds after the email. Nobody does anything.
- **An hourly rate of 173.25, where 165.00 was agreed.** The approver gets a card in Teams. After "Approve", the bill is in Xero in 13 seconds.
- **An invoice with the wrong GST.** No bill is created. AI drafts an email to the supplier, and a person sends it.

## The approver sees the problem, not just a PDF

The card in Teams shows the invoice, the purchase order and the reason it needs a decision. The approver can approve it, correct a value, reject it or ask the supplier. Amounts above 5,000 AUD go to the finance manager. If nobody answers, there is a reminder after 24 hours, and after 48 hours the finance manager is asked.

![The approval card in Teams shows the invoice price, the order price and the buttons](/assets/img/posts/ap-invoice/1-teams-approval-card.png){: width="1600" height="1200" }

When the supplier has to fix something, AI writes the email. It never sends it. A person reads the draft, changes it if needed and presses Send. The address comes from Xero and never from the invoice, because an invoice can be faked.

![AI drafts the email to the supplier and a person presses Send](/assets/img/posts/ap-invoice/2-ai-email-draft.png){: width="1600" height="1200" }

## What went wrong, and what I learned

**The AI was wrong and very sure of it.** I tested damaged scans on purpose. On one of them, the AI read the supplier's tax number wrong and was 99% sure of it. A check that only asks "how sure are you?" would have let it through. So the rules also test whether the number is a valid one. The AI reads and writes, the rules decide what is safe, and a person decides the rest.

**A failed test doesn't always mean a broken system.** In the final run, one case first showed as failed. The system was right, and my expected result was incomplete: the invoice was a duplicate, and its order was also already billed. I corrected the expectation and wrote that down in the report.

**Creating the same bill twice is the easy mistake.** Automations get interrupted and run again. This one looks in Xero first, and if the bill is already there, it doesn't create a second one.

![The decision log shows who decided what, when and why](/assets/img/posts/ap-invoice/4-decision-log.png){: width="1600" height="1200" }

## The results, and the limits

In the final test run, all 8 invoices ended as expected: clean ones, a duplicate, a wrong price, wrong GST, an unknown order, a large amount and a bad scan. 261 automated tests cover the rules and the connections.

Some things it doesn't do, or that I haven't tested yet:

- It compares the invoice with the order. It doesn't check whether the goods arrived.
- The 58 seconds were measured in a test run with a handful of invoices, not with hundreds a day.
- An AI assistant answered the Teams cards in the test run, so it doesn't show how long real approvers take.

## How it is built

| Part | Used for |
|:-----|:---------|
| Power Automate | Six flows that move the invoice from step to step |
| Azure AI Document Intelligence | Reading the PDF |
| Azure Functions (Python) | The rules |
| Teams | Approvals, corrections and messages |
| Copilot Studio | Drafting the email to the supplier |
| Dataverse and SharePoint | The decision log and the PDF files |
| Xero API, through a custom connector | Orders, bills and attachments |

The limits are settings: approval amount, price tolerance, GST rate and reminder times. The rules are separate from the connection to Xero, so another accounting system can take its place with some development.

I designed and reviewed it, and built it together with an AI coding assistant. The code, the rules and the full test report are on [GitHub](https://github.com/zhisonghuo/ap-invoice-automation-demo).

## Does your team still type invoices?

If this looks like your accounts payable process, [send me a message on LinkedIn](https://www.linkedin.com/in/zhisonghuo). Tell me which accounting system you use and what usually goes wrong.
