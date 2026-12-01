---
title: "Which Gemini? A Map of Google's Gemini Product Landscape"
date: 2026-12-01
draft: true
description: "Gemini is a model, an app, a Workspace feature, an enterprise agent product, a developer API and a cloud platform. A map of the Gemini app and Google AI plans, Gemini in Workspace, Gemini Enterprise, the Gemini Developer API, the Gemini Enterprise Agent Platform (formerly Vertex AI) and the developer tools, with who each is for and how they relate."
summary: "Google sells at least six different things called Gemini, and two of them were renamed in 2026. Here is what each one is, who buys it, where your data goes, and how to pick."
tags: ["gemini", "google", "google cloud", "google workspace", "ai", "llm"]
---

Ask three people at a company what "we use Gemini" means and you can get three correct, different answers. One means the chat app on their phone. One means the "Help me write" button in Gmail. One means an API key in a Python script. All of them say Gemini, and they're three different products with different contracts, data terms and bills.

It got harder in 2026. In April, Google renamed **Vertex AI**, its cloud AI platform, to **Gemini Enterprise Agent Platform**.[^1] In the same week, **Gemini Enterprise**, which had replaced Agentspace only six months earlier, became the umbrella name for Google's whole enterprise agent offering.[^2] In May, the consumer plans were restructured,[^3] and the Gemini CLI started being folded into Antigravity.[^4]

This post is a map. It covers what each product is, who it's for, what it costs where Google publishes a price, and how they fit together. Names and prices are as of December 2026. Expect them to move again.

## The short version

| Product | What it is | Who buys it | Where you use it |
|---|---|---|---|
| **Gemini (models)** | The model family: Gemini 3.x Pro, Flash, etc. | Nobody directly | Inside everything below |
| **Gemini app** + **Google AI plans** | Consumer chat assistant; Plus / Pro / Ultra subscriptions | Individuals | gemini.google.com, Android, iOS |
| **Gemini in Workspace** | AI inside Gmail, Docs, Sheets, Meet, Drive | Workspace admins, for every user | The Workspace apps, plus the Gemini app with a work account |
| **Gemini Enterprise** | Company-wide agent and search app over all your business data | IT / business, per seat, for power users | A web app (the "Gemini Enterprise app") |
| **Gemini Developer API** | Pay-per-token API with keys from AI Studio | Developers, startups | `aistudio.google.com`, your code |
| **Gemini Enterprise Agent Platform** | Google Cloud's AI platform, formerly Vertex AI | Cloud and platform teams | Google Cloud console, your code |
| **Antigravity, Code Assist, Cloud Assist** | Coding agents and IDE help; an assistant for operating Google Cloud | Developers, cloud ops | IDE, terminal, Cloud console |

The quickest way to sort them is to ask **who is the user** (an individual, every employee, power users, a developer), and **whose contract applies** (Google's consumer terms, your Workspace agreement, or your Google Cloud agreement).

## Gemini, the model family

Under all the products sits the model family: Gemini 3.1 Pro at the top, cheaper and faster Flash variants below it, and the open-weights Gemma models next to it.[^1] You never buy "a model" from Google. You buy access through one of the products below, and each one decides which models you get, with what limits and under which terms.

Keep that in mind when someone says "Gemini is better/worse than X". The same model can behave differently in the app (with its system prompt, tools and memory), in Gmail (grounded on your mailbox) and over the raw API (with your prompt).

## The Gemini app and Google AI plans (consumer)

The **Gemini app** is the chat assistant at `gemini.google.com` and on phones, where it replaced Google Assistant as the default on Android. Anyone with a Google account can use it for free. Customisation happens through **Gems**, saved assistants with their own instructions.

Paid tiers are sold as **Google AI plans** (the successor to Google One AI Premium). After I/O 2026 there are four:[^3][^5]

- **Google AI Plus**: the entry tier, reported at under $10 per month (prices vary by country), with 200 GB storage.
- **Google AI Pro**: around $20 per month, higher limits, 5 TB storage.
- **Google AI Ultra ($100)**: new in May 2026, 5× the Pro usage limits in the Gemini app and Antigravity, 20 TB storage.
- **Google AI Ultra ($200)**: the top tier, cut from $250, with 20× the Pro limits.

Usage limits in the app are now compute-based and refill on a rolling window up to a weekly cap, rather than a fixed number of prompts per day.[^5]

The thing to know as an employer: **this is a consumer product under consumer terms.** With a personal account, conversations can be reviewed by humans and used to improve Google's products unless the user turns activity off.[^6] When an employee pastes a customer contract into the free app on their personal account, none of your company's agreements with Google apply. That's the whole argument for the two workplace products below.

## Gemini in Google Workspace

**Gemini in Workspace** is the AI built into the productivity apps: drafting in Gmail and Docs, formulas and tables in Sheets, slide generation, meeting notes and translation in Meet, summaries in Drive, plus Vids and Workspace Studio for simple automations.

It used to be a paid add-on ("Gemini Business" and "Gemini Enterprise" add-ons, up to $30 per user per month). Since January 2025, **Gemini is bundled into the Workspace Business and Enterprise plans**, and Google raised the base prices to match (Business Standard went from $12 to $14 per user per month on annual billing).[^7] There's nothing to buy separately for the basic features. If you're on a paid Workspace plan, your users already have Gemini.

On top of that there are two upgrade layers for heavy users:[^8]

- **AI Expanded Access** (since February 2026): an add-on for Business Standard/Plus and Enterprise Standard/Plus users who need higher limits on things like the strongest models, image and video generation, NotebookLM and Flow.
- **AI Ultra Access** (formerly "Google AI Ultra for Business"): the top tier.

Two details that confuse people:

1. **The Gemini app with a work account is a different product from the Gemini app with a personal account.** Signed in with a Workspace account, the same `gemini.google.com` runs under your Workspace terms: no human review, no training on your data, admin controls apply.[^6] Admins can see this in the Admin console.
2. **The old "Gemini Enterprise" Workspace add-on has nothing to do with today's Gemini Enterprise.** Google retired the add-on when it bundled AI into the plans, and reused the name nine months later for a Cloud product.[^9] Older blog posts and licence spreadsheets still use the old meaning.

## Gemini Enterprise

**Gemini Enterprise** launched on 9 October 2025, announced by Sundar Pichai and Thomas Kurian as "the new front door for Google AI in your workplace". It absorbed **Agentspace**, Google's earlier enterprise search and agent product.[^9] Since April 2026 the name covers three things:[^2]

1. The **Gemini Enterprise app**, which employees use to search, chat with and run agents across company data.
2. The **Gemini Enterprise Agent Platform**, the developer platform underneath (next section).
3. A **partner ecosystem** of third-party agents (Salesforce, ServiceNow, Oracle and others).

What makes the app different from Gemini in Workspace is **reach**. Workspace Gemini is good at your Gmail, Drive and calendar. Gemini Enterprise connects to the rest of the company: SharePoint, Confluence, Jira, Salesforce, ServiceNow, SAP, BigQuery and custom data stores. It answers questions across all of them, with permissions applied, and lets people build and share agents that act in those systems. It includes Deep Research, NotebookLM Enterprise and an Agent Designer for no-code agents. With partner models enabled, Claude models are available inside it, billed per use.[^10]

It is a **Google Cloud product**, licensed per seat, separate from Workspace. Buying it changes nothing about what your Workspace users already get. The editions:[^10][^11]

| Edition | Seats | Notes |
|---|---|---|
| **Business** | 1–500 | SaaS at `business.gemini.google`, no Cloud console needed; from $21/seat/month |
| **Standard** | 1+ | Annual commit; IAM, VPC Service Controls, CMEK, data residency; from $30/seat/month |
| **Plus** | 1+ | Annual commit; more storage and the full agent features; reported around $50/seat/month |
| **Frontline** | 150+ Standard/Plus seats | Cheap seats for frontline workers, custom priced |
| **Pay-as-you-go** | 1+ | Usage-based |

A useful rule of thumb from partners: Workspace Gemini is for **everyone**, Gemini Enterprise is for the **10 to 30 percent** of staff whose work spans many systems.[^11] Many companies that are 100 % on Microsoft 365 also buy Gemini Enterprise, because it doesn't need Workspace at all.

## The developer side: two APIs for the same models

For calling Gemini from your own code, Google offers two APIs.[^12] They share the **Google Gen AI SDK** (`google-genai`), so switching between them is mostly a client setting.

### Gemini Developer API (AI Studio)

You get an API key in **Google AI Studio** and start calling models. There's a free tier, pay-per-token pricing beyond it, and no Google Cloud project setup required. Google's own docs say most developers should start here.[^12]

```python
from google import genai

client = genai.Client()  # reads GEMINI_API_KEY
resp = client.models.generate_content(model="gemini-3.1-pro", contents="Hello")
```

Watch out for two things. On the free tier, your prompts may be used to improve Google's products.[^13] And an API key is a bearer secret with a credit card behind it: leaked keys run up real bills.

### Gemini Enterprise Agent Platform (formerly Vertex AI)

On 22 April 2026 Google announced that Vertex AI becomes the **Gemini Enterprise Agent Platform**, "the evolution of Vertex AI", and that "all Vertex AI services and roadmap evolutions will be delivered exclusively through the Agent Platform".[^1] AI Studio's docs call the API side the **Gemini platform API**, which is probably where the "Gemini Platform" you've heard comes from.[^12]

Same models, but with the Google Cloud wrapping:

- **Auth via IAM and service accounts** (or Workload Identity), not API keys.
- **VPC Service Controls, CMEK, data residency, audit logs** and the Cloud SLAs and data processing terms.
- **Model Garden** with 200+ models, including Gemma and third-party ones such as Anthropic's Claude.
- The agent stack: **Agent Development Kit (ADK)**, **Agent Runtime**, **Agent Studio** (low-code), **Memory Bank**, **Agent Identity**, **Agent Registry**, **Agent Gateway**, plus evaluation, observability and sandboxing.[^1]
- Everything Vertex AI already had: tuning, pipelines, batch prediction, vector search.

```python
client = genai.Client(vertexai=True, project="my-project", location="europe-west4")
```

The rename is mostly branding. Existing deployments keep working, and the API host is still `aiplatform.googleapis.com`. Expect "Vertex AI" in docs, Terraform resources and error messages for years.

**Which one?** Prototype on the Developer API. Move to the Agent Platform when you need IAM instead of keys, a data residency guarantee, private networking, an SLA, or billing on your existing Cloud account. Models you tuned in AI Studio don't move along; you retrain them on the platform.[^12]

## Developer and ops tools

A few more Gemini-branded tools sit around the edges:

- **Google Antigravity** is Google's agentic development environment, with a desktop IDE and the **Antigravity CLI**. In May 2026 Google announced it would move **Gemini CLI** into Antigravity CLI. Since 18 June 2026, free users and Google AI Pro/Ultra subscribers use Antigravity, while Code Assist Standard/Enterprise customers keep Gemini CLI for now.[^4] Antigravity usage counts against the Google AI plan limits above.
- **Gemini Code Assist** is the IDE plugin and code review assistant for companies. According to the release notes, new Standard and Enterprise subscriptions could no longer be bought from 9 October 2026,[^14] and Gemini Enterprise Standard/Plus now include Code Assist. Read that as Google bringing its coding offerings together under Antigravity and Gemini Enterprise.
- **Gemini Cloud Assist** is the assistant in the Google Cloud console: explaining resources, troubleshooting, drafting architectures and cost analysis.
- **Gemini in BigQuery, Looker, Colab, Firebase, Android Studio** and others are product-specific integrations, mostly included in or billed through those products.

## Where your data goes

Which product is in use matters most for data protection. Roughly:

| Product | Contract | Used for training / human review? |
|---|---|---|
| Gemini app, personal account | Google consumer terms | Can be, unless activity is turned off[^6] |
| Gemini Developer API, free tier | Gemini API terms | Can be[^13] |
| Gemini Developer API, paid tier | Gemini API terms | No[^13] |
| Gemini in Workspace / Gemini app with a work account | Workspace agreement | No[^6] |
| Gemini Enterprise | Google Cloud agreement | No |
| Gemini Enterprise Agent Platform | Google Cloud agreement | No |

For a company in the EU this is the whole compliance story in one table. The bottom three rows run under a data processing agreement you already signed. The top two don't. The [DSGVO for cloud architects](/posts/20261120_dsgvo-for-cloud-architects/) post goes into what that means in practice. Blocking the consumer app for managed accounts, and managing personal Google accounts that use the company domain (see [unmanaged accounts in Google Cloud](/posts/20261130_unmanaged-accounts-in-google-cloud/)), closes most of the gap.

## How to choose

- **"Our employees want AI help with email and documents."** You probably already have it: Gemini in Workspace is included in paid plans. Make sure people use the Gemini app with their work account, not a personal one. Buy AI Expanded Access only for people who hit the limits.
- **"We want one assistant that knows Confluence, Jira, Salesforce and SharePoint."** Gemini Enterprise. Start with a Business edition pilot for a small group, then move to Standard or Plus when you need VPC-SC, CMEK or residency.
- **"We're building a product feature on an LLM."** Prototype on the Gemini Developer API, then go to production on the Gemini Enterprise Agent Platform.
- **"We're building custom agents that act on internal systems."** Write them with ADK on the Agent Platform, run them on Agent Runtime, and publish them to employees through the Gemini Enterprise app.
- **"I personally want a better chatbot."** A Google AI plan. Keep company data out of it.

The products are less confusing once you stop reading "Gemini" as a product name. It's Google's brand for its AI, much like "Copilot" is for Microsoft. The real product is whatever comes after it: app, Workspace, Enterprise, API, Agent Platform. That second word tells you who it's for and which contract covers your data.

[^1]: [Introducing Gemini Enterprise Agent Platform, powering the next wave of agents](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform), Google Cloud Blog, 22 April 2026.
[^2]: [The new Gemini Enterprise: one platform for agent development, orchestration, and governance](https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development), Google Cloud Blog, 22 April 2026.
[^3]: [Everything new in our Google AI subscriptions, fresh from I/O 2026](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/), Google, 19 May 2026.
[^4]: [An important update: Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/), Google Developers Blog, May 2026.
[^5]: [Google overhauls its AI subscriptions at I/O 2026 with three tiers starting at $10 a month](https://the-decoder.com/google-overhauls-its-ai-subscriptions-at-i-o-2026-with-three-tiers-starting-at-10-a-month/), The Decoder; [Google's new AI subscription plans explained](https://techcabal.com/2026/06/05/google-ai-subscription-plans-explained/), TechCabal, June 2026.
[^6]: [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961), Google; [Generative AI in Google Workspace Privacy Hub](https://support.google.com/a/answer/15706919), Google.
[^7]: [The best of Google AI, now included in Workspace Business and Enterprise plans](https://workspace.google.com/blog/product-announcements/empowering-businesses-with-AI), Google Workspace Blog, January 2025.
[^8]: [Get higher access to advanced AI in Google Workspace](https://workspaceupdates.googleblog.com/2026/02/google-workspace-ai-expanded-access.html), Google Workspace Updates, 5 February 2026.
[^9]: [Gemini Enterprise: The new front door for Google AI in your workplace](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gemini-enterprise-sundar-pichai/), Google, 9 October 2025; [Google ramps up its AI-in-the-workplace ambitions with Gemini Enterprise](https://techcrunch.com/2025/10/09/google-ramps-up-its-ai-in-the-workplace-ambitions-with-gemini-enterprise/), TechCrunch, 9 October 2025.
[^10]: [Gemini Enterprise editions](https://docs.cloud.google.com/gemini/enterprise/docs/editions), Google Cloud documentation; [Gemini Enterprise](https://cloud.google.com/gemini-enterprise), Google Cloud.
[^11]: [Gemini in Workspace vs Gemini Enterprise](https://cobry.ai/articles/gemini-workspace-vs-gemini-enterprise), Cobry, 9 May 2026.
[^12]: [Gemini Developer API vs. Gemini platform](https://aistudio.google.com/docs/migrate-to-cloud), Google AI Studio documentation.
[^13]: [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms), Google.
[^14]: [Gemini Code Assist release notes](https://docs.cloud.google.com/gemini/docs/codeassist/release-notes), Google Cloud documentation.
