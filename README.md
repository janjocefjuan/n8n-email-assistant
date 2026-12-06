# Email Assistant

An n8n workflow that does the first pass on a shared inbox. It reads each new email, sorts it with Gemini, labels it, archives the junk, and writes a draft reply for a person to check. Every email is logged to Google Sheets. It never sends anything on its own.

**Demo video:** https://www.loom.com/share/fc812d03c60d4342b5a742d6a8c7e514

## Why I built it

I worked in insurance admin. I know what a shared inbox looks like there: renewal requests, certificate of insurance (COI) requests, billing questions, complaints, and newsletters, all mixed together. Somebody has to open each one, decide how urgent it is, and type a first reply. The important ones get buried. The low-priority ones eat time they don't deserve.

So I built the first pass. A person still owns every reply.

To be clear about what this is: I tested it end to end on dedicated test Gmail accounts with fake emails. No real customer data was used. It is a working build of a workflow I understand well, not a live client deployment.

## How it works

1. A Gmail trigger checks the inbox every minute for new mail.
2. A second Gmail node pulls the full email text.
3. Gemini reads it and returns JSON: a category, a one-sentence summary, and a draft reply.
4. The VIP check runs first. If the sender is a VIP (a manager, for example), the email gets `AI-VIP`, stays in the inbox, and gets no draft.
5. Everything else goes through a Switch node, one rule per category:
   - Renewal, COI, billing, and policy emails get `AI-Needs reply` and a draft.
   - Urgent and complaint emails get `AI-Urgent` and a draft for review.
   - Newsletters and spam get `AI-Low priority` and are archived. They stay searchable in All Mail.
   - Unsure emails, or any category I didn't expect, get `AI-Review` and stay in the inbox.
6. Every email is logged to Google Sheets: sender, subject, category, summary.

## Why I made it this way

- **Drafts only. It never sends.** An AI draft can promise something that isn't true. A person reads every reply first.
- **The VIP check comes first.** A VIP email is never archived and never gets an automatic reply, whatever the AI says.
- **The AI is allowed to say "unsure."** Unsure emails stay in the inbox for a person.
- **Failures stay visible.** If the Gemini step or the JSON parsing fails, the email gets `AI-Review` and stays put. Nothing gets skipped quietly.
- **The AI only uses what is in the email.** The prompt tells it not to promise dates or prices.
- **Archive is not delete.** Archiving only removes the inbox label.

## What broke and how I fixed it

- **The Gmail trigger only returns a short preview.** I added a Get a message node with Simplify turned off to read the full text.
- **Gemini sent back JSON as plain text.** I used `JSON.parse` in an Edit Fields node so later nodes can read each field by name.
- **Edit Fields drops everything I don't set.** I carried the message ID, sender, and subject forward so the labels, drafts, and log still had them.
- **A burst of emails hit the free Gemini rate limit.** The error path labeled them `AI-Review` instead of losing them. I also moved from a preview model to Gemini 2.5 Flash.
- **Test emails from a brand-new account landed in Spam.** I added a Gmail filter on the test inbox.

## How I built it

I built this in n8n. I wired every node, sent the test emails, read every node output, and fixed what broke.

## Tools

n8n, Gmail, Google Gemini (2.5 Flash), Google Sheets

## Setup

1. Import `email-assistant.json` into n8n.
2. Create a dedicated test Gmail account. Do not connect a real inbox.
3. In that account, create 5 labels: `AI-Needs reply`, `AI-Urgent`, `AI-Low priority`, `AI-Review`, `AI-VIP`.
4. Create a Google Sheet with the headers `Received`, `Sender`, `Subject`, `Category`, `Summary`.
5. Connect your own credentials for Gmail, Gemini, and Google Sheets. The file contains none.
6. In the `VIP sender?` node, replace `vip@example.com` with your VIP address.
7. Pick your labels in each Gmail label node, and your sheet in the log node.
8. Send test emails one at a time, about a minute apart.

## Limits

- I built and tested it on an n8n Cloud trial, with fake emails on test accounts.
- The free Gemini tier has a low per-minute limit. Emails that arrive in a burst may land in `AI-Review`.
- The trigger checks once a minute, so there can be a short delay.
- The drafts are generic. A person should always review and edit them.

## What I'd do next

- Use real templates for the common cases (COI and renewal requests) so drafts match how the team actually writes.
- Add a daily count of how many emails landed in each label, using the log sheet.
- Move to a paid Gemini tier so a burst of mail doesn't hit the rate limit.
