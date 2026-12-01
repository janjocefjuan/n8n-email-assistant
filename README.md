# n8n-email-assistant
An AI email triage workflow built in n8n. It watches a Gmail inbox, classifies each incoming email with Google Gemini, labels it, archives low priority mail, writes draft replies for a person to review, and logs everything to Google Sheets.

Portfolio project. Designed for an insurance admin team's shared inbox and tested end to end with fake emails on dedicated test accounts. No real customer data is used.

## The scenario

An admin team gets a steady stream of email: renewal requests, certificate of insurance (COI) requests, billing questions, complaints, newsletters. Someone has to read each one, decide how urgent it is, and write a first reply. Important emails get buried, and low priority mail takes attention it doesn't deserve.

This workflow does the first pass and keeps a person in control of every reply. It never sends an email on its own.

## How it works

1. A Gmail trigger checks the inbox every minute for new mail.
2. A second Gmail node fetches the full email text.
3. Google Gemini reads the email and returns JSON with a category, a one sentence summary and a draft reply.
4. A VIP check runs first. Emails from a VIP sender, like a manager, are labeled `AI-VIP`, stay in the inbox, and get no automatic draft.
5. Everything else goes through a Switch node with one rule per category:
   - Renewal, COI, billing and policy emails: labeled `AI-Needs reply`, and a draft reply is created.
   - Urgent or complaint: labeled `AI-Urgent`, and a draft is created for review.
   - Newsletter and spam: labeled `AI-Low priority` and archived. They stay searchable in All Mail.
   - Unsure, or any unexpected category: labeled `AI-Review` and left in the inbox.
6. Every email is logged to Google Sheets with the sender, subject, category and summary.

## Design decisions

- **Drafts only, never auto-send.** An AI draft can promise things that aren't true. A person reviews every reply.
- **The VIP check comes before the category sort.** A VIP email is never archived and never gets an automatic reply, whatever the AI says.
- **The AI can answer "unsure".** Uncertain emails stay in the inbox for a person.
- **Failures keep the email visible.** If the Gemini step or the JSON parsing fails, the email gets `AI-Review` and stays in the inbox, so nothing is silently skipped.
- **The prompt tells the AI to use only the details in the email** and not to promise dates or prices.
- **Archive is not delete.** Archiving removes the inbox label only.

## Tools

n8n, Gmail, Google Gemini (3.1 Flash Lite), Google Sheets

## Demo

[Watch the 4 minute demo](https://www.loom.com/share/fc812d03c60d4342b5a742d6a8c7e514)

## Setup

1. Import `email-assistant.json` into n8n.
2. Create a dedicated test Gmail account. Do not connect a real inbox.
3. In that account, create 5 labels: `AI-Needs reply`, `AI-Urgent`, `AI-Low priority`, `AI-Review`, `AI-VIP`.
4. Create a Google Sheet with the headers `Received`, `Sender`, `Subject`, `Category`, `Summary`.
5. Connect your own credentials for Gmail, Gemini and Google Sheets. The file contains none.
6. In the `VIP sender?` node, replace `vip@example.com` with your VIP address.
7. Select your labels in each Gmail label node, and your sheet in the log node.
8. Send test emails, one at a time, about a minute apart.

## What I solved while building it

- The Gmail trigger only returns a short preview. I added a Get a message node with Simplify off to read the full text.
- Gemini returned JSON as plain text. I used `JSON.parse` in an Edit Fields node so later nodes can read each field by name.
- Edit Fields only outputs the fields I set, so I carried the message ID, sender and subject forward for the labels, drafts and log.
- A burst of emails hit the free Gemini rate limit. The error path caught it and labeled the email for review instead of losing it. I switched from a preview model to Gemini 3.1 Flash Lite.
- Test emails from a new account landed in Spam, so I created a Gmail filter on the test inbox.

## Limits

- Built and tested on an n8n Cloud trial with fake emails on test accounts. Not a production system.
- The free Gemini tier has a low per-minute limit. Emails that arrive in a burst may go to the `AI-Review` label.
- The trigger polls once a minute, so there can be a short delay.
- Drafts are generic. A person should always review and edit them.
