# AI Automation Workflows

Automation projects built with n8n, running in Docker.

## Workflows

### 1. Daily Briefing
Every morning, fetches a quote and the weather from public APIs,
cleans the data, and emails a summary.
**Skills:** Schedule trigger, HTTP requests, data cleaning, SMTP email.
![Daily Briefing](screenshots/Daily-briefing.png)

### 2. Support Desk Router
Receives messages through a webhook, routes them by type with a Switch,
flags urgent support requests with an IF node, and emails the right alert.
**Skills:** Webhooks, Switch/IF logic, expressions, production mode.
![Support Desk Router](screenshots/support-desk-router.png)

### 3. A multi-quote digest
This n8n workflow manually fetches five random quotes from DummyJSON, splits them into individual items, formats each as "quote" - author, and runs a string check (!= "120") in the filter step. It then aggregates the kept items into one payload and sends an email via SMTP. Note that the email body uses $json["line "][1], so it only sends the second quote rather than a full multi-quote digest.
**Skill:** Split Out, filter, Aggregate.    
![A multi-quote digest](screenshots/A-multi-quote-digest.png)



## Tech stack
n8n (self-hosted), Docker, REST APIs, JSON, SMTP

## How to run
1. Install Docker Desktop.
2. Start n8n:
   docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
3. Open http://localhost:5678, then Import from file and choose a JSON from `workflows/`.
4. Add your own SMTP credentials (Gmail app password).

## What I learned
APIs, webhooks, and the Executions tab work together to connect apps, automate workflows, and troubleshoot data flow. Understood the concepts of GET,POST. How data is send and received.
API call (what you did): you call out and ask for data.
Webhook: someone calls you and hands you data.
