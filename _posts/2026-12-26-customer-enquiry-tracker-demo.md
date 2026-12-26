---
title: "Many emails, one record: a customer enquiry tracker for Outlook and Microsoft Lists"
description: A working demo that reads customer emails in a shared Outlook mailbox with AI and keeps one Microsoft Lists record per enquiry, without duplicates.
date: 2026-12-26 17:00:00 +0800
categories: [Projects, Email]
tags: [email automation, outlook, microsoft lists, sharepoint, power automate, ai builder, human in the loop]
image:
  path: /assets/img/posts/enquiry-tracker/cover.png
  alt: Many emails, one record, a customer enquiry tracker for Outlook and Microsoft Lists
---

Many small teams share one mailbox for customer enquiries. Somebody reads each email and copies the details into a list. On a busy day a reply gets missed, or two people add the same customer. Then nobody is sure which row is right.

I built a demo that keeps the list up to date. AI reads each email, and Power Automate keeps one record per enquiry in Microsoft Lists. The record moves from New to Proposal sent to Confirmed. The team keeps working in Outlook. When an email isn't clear, a person decides.

> This is a working demo, not a client project. The caterer, the customers and all emails are made up.
{: .prompt-info }

## Watch it work

The film is about two minutes long.

<video class="embed-video file" controls preload="metadata" poster="/assets/img/posts/enquiry-tracker/film.jpg">
  <source src="/assets/video/enquiry-tracker-demo.mp4" type="video/mp4">
  <track kind="captions" src="/assets/video/enquiry-tracker-demo.en.vtt" srclang="en" label="English">
</video>

## What happens to an email

1. Every email that reaches or leaves the shared mailbox is logged once.
2. AI reads the newest message. Is it an enquiry, new details, a proposal, a yes or a no? It also picks out the date, guests, location, budget and special requests.
3. The flow looks for the right enquiry: first by conversation, then by reference number, then by the customer's address.
4. Fixed rules decide what changes in the record.

Here is one enquiry from start to end. Emma asks about a lunch, the team sends a proposal, and Emma says yes. That is three emails and one record.

![Three emails about a summer lunch lead to one record that ends as Confirmed](/assets/img/posts/enquiry-tracker/2-one-enquiry.png){: width="1600" height="1200" }

An email in Spanish works too. The record is in English, and the list notes the customer's language.

## Why the same email never counts twice

Duplicates were the main problem to solve, so there are three protections:

- Each email has its own ID, and the log accepts that ID only once.
- Each enquiry remembers which emails were already applied to it.
- Emails are processed one at a time, so two of them can't create the same enquiry at the same moment.

To test this, I had finished emails processed a second time. No enquiry changed.

## When an email isn't clear, a person decides

"Yes please, but for 35 people" is not a plain yes. The price may change, and so may the room. The flow doesn't guess. It puts the email in a "Needs checking" view and says why.

![The Needs checking view shows two emails, each with a note that says why it waits](/assets/img/posts/enquiry-tracker/3-person-decides.png){: width="1600" height="1200" }

The person makes one choice: apply it to the enquiry, create a new one, or ignore it. The flow does the rest.

What a person typed stays safe as well. If an email brings a different value, the flow asks and doesn't overwrite it. It also never writes to a customer.

## Nobody is forgotten

On weekday mornings, a check looks for customers who have waited too long for an answer. It posts one message in Teams, and only if there is something to do. The same check adds emails that were missed.

![A Teams message lists two waiting customers and two emails that need a decision](/assets/img/posts/enquiry-tracker/4-reminder.png){: width="1600" height="1200" }

## What went wrong, and what I learned

**A yes can bring news.** All 20 test emails gave the right result, and I could have stopped there. A review of the flows then found a gap: if a customer said yes and added the missing budget in the same email, the budget could get lost. I fixed it and ran the whole test again. The lesson: a perfect test only covers the cases you thought of.

**Old conversations come back.** Some customers answer an old email to ask about a new event. The same review showed that this could create a second enquiry when another one was open. Now that email waits for a person.

**AI doesn't always give the same answer.** On a second reading, it called "our budget is 6,000 euros" just "other". Nothing changed, because that email was already applied. For new emails, a fixed rule now catches this: if there are event details in it, it counts as details. That is why AI only reads here, and the rules decide.

## The results, and the limits

In the final test run, 20 emails became the 7 expected enquiries. There were no duplicates, and no differences from the results I had written down before. 157 automated tests cover the flows, the rules and the tools.

Some things to know before you build something like this:

- **It suits a small team.** It handles about two emails a minute, not hundreds an hour.
- **Test emails are short and tidy.** Real ones aren't, so start by testing the AI with your own emails.
- **Attachments are noted, not read.**
- **You need one premium licence.** The flow that uses AI needs Power Automate Premium, and each AI reading costs a little. The team only needs Outlook, Lists and Teams.

You may not need this at all. If you get a few enquiries a week, a shared list and a clear owner are enough. If most enquiries come through your website, a form that writes to the list is simpler.

## How it is built

| Part | Used for |
|:-----|:---------|
| Outlook | The shared mailbox, as before |
| AI Builder | Reading each email, one prompt |
| Power Automate | Four flows and the rules |
| Microsoft Lists | Enquiries and the email log |
| Teams | The reminder on weekdays |

I designed and reviewed it, and built it together with an AI coding assistant. The flows, the AI prompt and the test results are on [GitHub](https://github.com/zhisonghuo/customer-enquiry-tracker-demo).

My [document intake demo](/posts/document-intake-agent-demo/) handles single documents. This one follows a conversation: many emails, one record.

## How does your team track enquiries today?

If you copy emails into a list by hand, [send me a message on LinkedIn](https://www.linkedin.com/in/zhisonghuo). Tell me what your customers ask for, and what you need to know before you can answer.
