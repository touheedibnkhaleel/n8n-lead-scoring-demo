# Lead Scoring Demo (n8n)

A small n8n workflow that sorts incoming sales leads into hot, warm
or cold, and emails the business owner about the hot ones. Built as
a demo for small businesses. Two versions: one with simple rules, one
with free AI scoring.

## Why
Small businesses get inquiries all day. A serious buyer can wait two
days while the owner replies to someone who was only browsing. This
workflow sorts leads automatically so the hot ones get attention first.

## Versions

### v1: rule-based (no AI, no API key)
Scores by order quantity:
- hot: 10 or more
- warm: 2 to 9
- cold: 1

### v2: AI scoring (free tier)
Google Gemini reads the whole message and replies hot, warm or cold.
This catches things quantity alone misses, such as an urgent request
for one bag.

## How it works
1. Schedule Trigger runs every day at 9am
2. Google Sheets reads the leads
3. (v2 only) Gemini scores each lead, and an Edit Fields node
   attaches the score to the lead's details
4. Switch node sorts each lead into hot, warm or cold
5. Hot leads: Gmail emails the owner, then the sheet is updated
6. Warm and cold leads: the sheet is updated with the score

## Sheet format
received_date | name | message | quantity | score | alert_status
Leave score and alert_status empty. The workflow fills them in.

## Setup
1. Import `v1-rule-based.json` or `v2-ai-scoring.json` into n8n
2. Create your own Google Sheets and Gmail credentials
3. Open each Google Sheets node and pick your own sheet and tab
4. In the Gmail node, change the "To" address to the owner's email
5. v2 only: create a free API key in Google AI Studio and add it
   as a Gemini credential in n8n

## Notes
- Demo with test data, not a client project.
- v2 uses the Gemini free tier. Limits depend on the model and can
  change, so check the rate limits page in Google AI Studio.
- Use test data only with the free tier. Free-tier prompts may be
  used by Google to improve its products, so do not send real
  customer messages through it.
- AI answers can vary slightly between runs.
- Never commit API keys or credentials to this repo. Credentials
  are not included in the exported workflows.
