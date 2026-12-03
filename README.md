# AI Content Repurposing Pipeline — One Article to Every Channel with Brand Checks

Paste one blog post or video transcript and three AI workflows turn it into native posts for Facebook, LinkedIn, an X thread, Instagram, a YouTube Shorts script and an email newsletter, check every post against your brand rules and banned claims, and build a publishing calendar in Dhaka time.

**▶ Live demo:** https://n8n.saizul.com/form/demo-content-repurpose  
**📄 Case study:** https://saizul.com/project/?id=content-repurposing-pipeline

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Teams write one good article and then never reuse it, because rewriting it for six platforms takes a day. Copy-pasting the same text everywhere performs badly, and posts slip through with claims the brand should not make.

## Architecture

```mermaid
flowchart LR
  S0["Source<br/><small>article · transcript · newsletter</small>"]
  S1["SW1 · Analyst<br/><small>AI · key points + hooks</small>"]
  S2["SW2 · Channel writer<br/><small>AI · 6 native formats</small>"]
  S3["SW3 · Brand guard<br/><small>AI score + fixes</small>"]
  S4["Scheduler<br/><small>best time per channel</small>"]
  S5["Approval<br/><small>one tap</small>"]
  S6["Publish queue<br/><small>FB · LinkedIn · X · email</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Repurpose (public form) | Validates length and channels, calls the three sub-workflows and renders the content pack with scores and the schedule. |
| SW1 · Analyse the source | Extracts the core message, 4-6 key points, three hooks, audience, tone and keywords. |
| SW2 · Write every channel | Writes native copy per platform with length and style rules, without invented statistics. |
| SW3 · Brand check + schedule | Scores each post, lists issues and suggested fixes, flags banned words and proposes posting times. |

## Try the demo

1. Paste 300+ characters of your own article (or any public blog text).
2. Pick channels and optionally banned words such as "guaranteed".
3. Review the posts, brand scores and the publishing calendar.

## What it changes

- One article becomes a week of posts in about a minute
- Every post is checked against brand rules before a human sees it
- Posting times are planned, not random
- In production: approval in Telegram or Slack, then the Facebook, LinkedIn, X and Mailchimp APIs

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-analyse-the-source.json` — CS3 · Repurpose · 1 Analyse the source
   - `workflows/sub-2-write-every-channel.json` — CS3 · Repurpose · 2 Write every channel
   - `workflows/sub-3-brand-compliance-check-schedule.json` — CS3 · Repurpose · 3 Brand + compliance check, schedule
   - `workflows/main-content-repurposing-pipeline.json` — CASE 3 · AI Content Repurposing & Multi-Channel Publisher (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Does it post automatically?**  
The demo does not post anything. In production each post waits for a one-tap approval and then publishes through the platform APIs at the scheduled time.

**Can it write in Bangla?**  
Yes. Choose Bangla and every post is written in Bengali script.

**Can I add my own brand voice?**  
Yes. Tone, banned words and example posts are part of the configuration, and the brand guard scores against them.

**Can it start from a YouTube video?**  
Yes. The production version fetches the transcript first; the demo accepts pasted text.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
