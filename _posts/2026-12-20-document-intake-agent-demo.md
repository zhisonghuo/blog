---
title: "AI files it, people decide: a document intake demo for SharePoint and Teams"
description: A working demo that reads new contracts and price lists with AI, asks in Teams for what is missing, and files them in the right SharePoint library, with prices kept private.
date: 2026-12-20 15:50:00 +0800
categories: [Projects, Documents]
tags: [document management, document automation, sharepoint, copilot studio, ai agents, power automate, ai builder, teams approvals]
image:
  path: /assets/img/posts/document-intake/cover.png
  alt: AI files it, people decide, a document intake demo for SharePoint and Teams
---

In many companies, contracts, price lists and technical sheets land in one big shared folder. Somebody should open each file, type in the supplier and the dates, and move it to the right place. Often nobody does. Then you can't find the latest contract, and a confidential price list sits where everybody can open it.

I built a demo that does the routine part. You upload a document to SharePoint, AI reads it and fills in the details, and an agent in Microsoft Teams asks you for what is missing. A person approves, and the file goes to the right library.

> This is a working demo, not a client project. All companies, people and documents are made up.
{: .prompt-info }

## Watch it work

The film is under three minutes long.

<video class="embed-video file" controls preload="metadata" poster="/assets/img/posts/document-intake/film.jpg">
  <source src="/assets/video/document-intake-demo.mp4" type="video/mp4">
  <track kind="captions" src="/assets/video/document-intake-demo.en.vtt" srclang="en" label="English">
</video>

## What happens to a document

1. Somebody uploads a PDF or a scan to the Intake library. The file is then locked, so only that person and the site owners can open it.
2. AI reads it: the type, the supplier, the dates and other details. It marks what it can't find as missing. It is told never to guess.
3. A second AI check tests it against written rules, such as "signed by both parties".
4. The agent sends the uploader a card in Teams. They check the details, fill in what is missing and approve.
5. If a rule isn't met, a reviewer decides.
6. The file goes to Contracts, Technical sheets or Pricing, and every step is written to a log.

Three examples from the test run:

- **A price list that doesn't say which currency.** The card asks for it. After "Approve and file", the document is in Pricing, and the uploader can't open it any more.
- **A contract with a price table on page 3.** It is a contract, but it goes to Pricing because of that table.
- **A contract that only one side has signed.** The uploader can't file it. The reviewer rejects it, and the uploader is told why.

## The agent asks only for what is missing

Nobody has to fill in a long form. The card arrives with the details already in place, and the missing one is marked.

![The card in Teams has the supplier and dates filled in and asks for the currency](/assets/img/posts/document-intake/1-uploader-card.png){: width="1600" height="1200" }

When a rule isn't met, the reviewer sees the rule, the result and the words AI found in the document. They don't have to trust the AI. They can look at the evidence and decide.

![The reviewer's card shows which rule is not met and the quote from the document](/assets/img/posts/document-intake/2-reviewer-card.png){: width="1600" height="1200" }

## How the prices stay private

A document with prices goes to a library that only the pricing group can open. That part is normal SharePoint. The harder question is the AI agent: what if somebody just asks it?

The agent opens files with the sign-in of the person who asks. If SharePoint doesn't let you open a file, the agent can't tell you about it. I tested this with two people, one inside the pricing group and one outside. Both asked about the same price list.

![Two people ask the agent about the same price list and only the one with access gets an answer](/assets/img/posts/document-intake/4-same-question.png){: width="1600" height="1200" }

The person outside the group also couldn't open it with a direct link, and couldn't find it in the search. They had uploaded that price list themselves.

## What went wrong, and what I learned

**The agent mixed up two documents.** While its question about one file was still open, a test sent it a second one. It offered to file the second document with the supplier and dates of the first. A quick "yes" would have put wrong details on a file. Now every checked file gets its own code, and the filing step refuses when the code doesn't match.

**A late fee looked like a price.** One contract has no prices, only a late fee of 1% a month. With the first version of my instructions, AI marked it as a document with prices. I made the rule clearer, and then every test document was right, three times in a row. The lesson: write down what does *not* count, too.

**Six files in the same second were too many.** For three of them, the question in Teams failed. Nothing was lost: the files stayed locked, and the people were told. Uploaded again one by one, all three were filed. I haven't fixed this in the demo. A team that uploads many files at once needs a queue.

## The results, and the limits

In the final test run, all 10 documents ended as expected:

- Four needed one look and one click.
- Three needed one detail from the uploader.
- Two went to the reviewer.
- One didn't fit any type and was left for a person.

After the approval, filing took 11 to 14 seconds. 296 automated tests cover the flows, the cards and the tools.

Some things to know before you build something like this:

- It was tested with made-up documents. Real ones need their own test first.
- AI can miss a price. The uploader's look at the card is the second check.
- Site owners can always see everything, and the log is a SharePoint list that an owner could change. Where you need a tamper-proof record, plan for Microsoft Purview.
- An AI assistant answered the Teams cards in the test run, so it doesn't show how long real people take.

You may not need a project like this at all. If nothing is confidential and nobody has to approve, SharePoint's own autofill columns may be enough.

## How it is built

| Part | Used for |
|:-----|:---------|
| SharePoint | Libraries, details, access, the log |
| Power Automate | Five flows that read, ask and file |
| AI Builder | Reading the document, checking the rules |
| Copilot Studio | The agent that people talk to |
| Teams | Cards for the uploader and the reviewer |

The rules are rows in a SharePoint list. To change "signed by both parties" into something else, you edit a row. You don't have to change the automation.

I designed and reviewed it, and built it together with an AI coding assistant. The flows, the AI instructions and the full test reports are on [GitHub](https://github.com/zhisonghuo/document-intake-agent-demo).

My [invoice demo](/posts/ap-invoice-automation-demo/) follows the same idea with fixed rules: AI does the routine work, and people decide.

## How does your team file documents today?

If your shared folder looks like the one in the film, [send me a message on LinkedIn](https://www.linkedin.com/in/zhisonghuo). Tell me which documents you collect, and who may see them.
