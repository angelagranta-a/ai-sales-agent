# AI Sales Agent for a Home Services Business

An AI agent that handles WhatsApp sales conversations end to end for [CleanSpace Panamá](https://cleanspacepanama.com), a cleaning services company in Panama City: it answers leads from paid ads, qualifies them, quotes, checks real availability, books visits and follows up, with a human approving the steps that matter.

I designed and built it as the company's founder after launching Meta ad campaigns that sent more conversations to WhatsApp than one person could answer.

> This repository documents the architecture, logic and results. The production code is not public because it runs a live business and handles customer data.

## Results

| Metric | Result |
| --- | --- |
| New leads handled without manual intervention | 100% |
| Existing-client conversations handled without manual intervention | 90%+ |
| Owner time saved | ~30 hours a week |
| Quote-to-booking conversion | 8.1% |
| Customer acquisition cost, month 1 to month 2 | −54% |
| ROAS, month 1 to month 2 | 1.8x to 3.8x |

## How it works

```mermaid
flowchart LR
    A[Meta ads] --> B[WhatsApp Business<br/>Cloud API]
    B --> C[Make.com<br/>orchestration]
    C --> D[Claude API<br/>conversation + decisions]
    D --> C
    C <--> E[(Airtable<br/>clients, visits, agenda)]
    C <--> F[(Conversation state<br/>per phone number)]
    C --> G[Owner approval<br/>+ daily digest]
    E --> H[Staff web app<br/>Netlify]
    C --> B
```

1. **A lead arrives** from a Meta ad. The ad that brought them in is stored with the conversation, so every booking can be attributed to the ad that generated it.
2. **The agent reads the full conversation state** (history, what was already quoted, pending questions) and the business rules, then replies through the WhatsApp Business API.
3. **It qualifies before it sells.** It asks one thing at a time, tells clients honestly when a service will not solve their problem, and never gives a price until the client has stated the size of the job.
4. **It checks real availability** against the live agenda in Airtable, applying capacity rules (team limits per service, equipment availability, time between visits, holidays) and proposes concrete dates instead of open questions.
5. **It books the visit** once it has the minimum data (name, address, date). The owner approves each booking before the client gets the confirmation.
6. **It follows up**: day-before reminders with confirm or reschedule handling, and timed follow-ups for leads who stopped replying.
7. **The rest of the business picks it up from there**: the visit shows in the staff web app, staff are offered specialized jobs on rotation, and the invoice is triggered when the visit is closed.

## Design decisions

- **Human in the loop where mistakes cost money.** Bookings, unusual cases and anything the agent is unsure about go to the owner. The agent is instructed never to improvise prices, dates or availability; when it lacks information, it asks.
- **The agent pauses when the owner writes.** If the owner steps into a chat from her phone, the agent stays quiet in that conversation.
- **Honesty over conversion.** The agent explains what each service does and does not fix, even when that loses the sale. Trust drives repeat bookings.
- **Tone as part of the product.** Messages are written to feel like a hotel concierge: formal, warm and specific, never transactional.
- **Two prompt versions in an A/B test** to measure which conversation style converts better.
- **Cost control.** Orchestration was redesigned to cut automation credits, since the agent is the largest consumer of operations.
- **Attribution by booking date**, so ad performance is measured when the decision happens, not when the service is delivered.

## Stack

WhatsApp Business Cloud API · Make.com · Claude API (Anthropic) · Airtable · Netlify Functions · React

## About me

Growth and revenue leader with 12+ years in digital monetization, CRO and performance marketing. [LinkedIn](https://www.linkedin.com/in/angela-grant-26449235/)
