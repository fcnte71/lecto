# Lecto AI Translation API: Free Trial, Plans from $3.99/mo, Up to 80× Cheaper Than Google Translate

You know that moment when you're building something multilingual and you run the numbers on Google Translate API — $20 per million characters — and you just kind of stare at the screen for a second? Yeah. That feeling.

That's exactly the problem Lecto AI was built to fix. It's a neural machine translation API that covers 90+ languages, handles text, HTML, and JSON, and starts at a price that won't make your eyes water. We're talking $3.99 a month for the entry plan, or as low as $0.30 per million characters on subscription — somewhere between 30 and 80 times cheaper than the big names.

👉 [Start your free Lecto AI trial — no credit card needed](https://dashboard.lecto.ai/docs?ref=li50)

<img width="3472" height="1732" alt="image" src="https://github.com/user-attachments/assets/7353f1e2-2a36-4b1a-8ce1-7c069a3444c9" />

---

## What Even Is Lecto AI?

Lecto AI is a machine translation API running on Neural Machine Translation models. The pitch is pretty simple: professional-grade translation, priced for people who don't have a Fortune 500 budget.

It handles text, HTML (with markup preserved), and JSON (with the option to protect specific keys from being translated — super useful when your payload mixes content with technical identifiers). You can send multiple source strings and target multiple languages in one API call, which cuts down on request overhead significantly. There's also automatic language detection, so if you don't know what language the input is in, the API figures it out for you.

The service is RESTful, the authentication is straightforward (just pass your API key as a header), and the documentation actually has working code samples in Python, PHP, and JavaScript. It also integrates directly with the Loco Translate plugin for WordPress, which makes it easy to add multilingual support to a site without building anything custom.

If you're on RapidAPI, Lecto is available there too. Either way, 👉 [grab your free API key and see how it handles your specific content](https://dashboard.lecto.ai/docs?ref=li50).

---

## Pricing Plans: What You Actually Pay

This is where Lecto genuinely stands apart. Here's the full breakdown:

### Monthly Subscription Plans

| Plan | Monthly Price | Included Characters | Extra Character Cost | Max Chars/Request | Parallel Requests | Target Languages/Request | Best For |
|---|---|---|---|---|---|---|---|
| **Flexible** | $3.99/mo | 1 million | $0.00001 | 1,000 | 1 | 2 | Solo devs, testing, small projects |
| **Sandbox** | $9.99/mo | 14 million | $0.00001 | 2,000 | 2 | 3 | Startups, early-stage apps |
| **Growth** | $89/mo | 200 million | $0.00001 | 5,000 | 6 | 4 | Growing products, content platforms |
| **Business** | $189/mo | 750 million | $0.00001 | 7,500 | 8 | 5 | High-volume apps, SaaS products |
| **Enterprise** | Custom | Unlimited | Custom | Custom | Unlimited | Unlimited | Large orgs, on-premise, dedicated support |

Every plan — even the cheapest one — includes multiple source texts per request and protected JSON values. Those are features some competitors hide behind enterprise tiers.

### Pay-As-You-Go Bundles (Valid for 1 Year)

| Bundle | Price | Characters | Cost per Million |
|---|---|---|---|
| Small | $4.99 | 1 million | $4.99 |
| Medium | $19.95 | 5 million | $3.99 |
| Large | $29.90 | 10 million | $2.99 |

All bundles include 1,000 max characters per request, 1 concurrent request, 2 target languages per request, and multiple source texts support.

Bundles make sense when your translation workload is unpredictable — you buy credits once and use them whenever, without the pressure of a monthly renewal. 👉 [Check out Lecto's pay-as-you-go options here](https://dashboard.lecto.ai/docs?ref=li50)

---

## The Price Gap Is Actually Ridiculous

Let's put some numbers on this. Google Translate API runs about $20 per million characters for standard translation. DeepL charges around $25. Microsoft Azure sits at roughly $10. Lecto's subscription plans average out to about $0.30 per million characters.

If you're processing 100 million characters a month — think mid-sized e-commerce catalog or a content platform — you'd be paying around $2,000 with Google, $2,500 with DeepL, and somewhere between $89–$189 with Lecto. That's not a rounding error. That's hiring money.

For smaller projects, the gap is even more noticeable. A solo developer building a multilingual app can start on the $3.99 Flexible plan and actually afford to ship the feature. With the big providers, that same developer might be quietly dreading the billing page.

---

## Features Worth Knowing About

A few things that come up a lot when people talk about actually using Lecto in production:

**HTML Translation Without Markup Chaos** — You can send raw HTML and get back translated HTML. Tags stay intact. No post-processing required to fix broken markup, which is a real quality-of-life thing if you've ever had to clean up a mangled paragraph tag.

**Protected JSON Values** — When you're translating API payloads or structured data, you often have fields that should never be translated (IDs, slugs, technical identifiers). Lecto lets you mark those as protected, so only the actual content strings get touched.

**Batch + Multi-Language Requests** — Send multiple strings at once, get multiple translations back in multiple languages, all in one API call. For apps that need to localize content in real time, this matters a lot for latency and API call efficiency.

**Auto Language Detection** — Useful for user-generated content, scraped data, or anything where the source language isn't labeled. You just send the text and Lecto figures out where to translate from.

**WordPress via Loco Translate** — If you're running a WordPress site and using Loco Translate, Lecto plugs straight in. Just paste your API key into the plugin settings. Themes, plugins, and page content — handled.

---

## Who's It Actually For?

It fits pretty naturally into a few different scenarios:

**App developers** building multilingual features who don't want translation API costs to blow up the infrastructure budget. The Flexible or Sandbox plan covers most early-stage workloads comfortably.

**E-commerce teams** translating product catalogs, category pages, and customer communications. Batch processing makes this fast; HTML support keeps formatting intact.

**Content platforms** with ongoing localization needs. The Growth plan at $89/month covers 200 million characters — a solid amount for a content operation that's actually moving.

**ML and data teams** who need to translate training datasets. The pricing difference between Lecto and the major cloud providers gets very significant at data scale.

**WordPress site owners** who want to go multilingual without a lot of setup friction. Loco Translate integration covers most of the work.

For any of these use cases, the free trial is the right starting point. 👉 [Sign up for free, get your API key, and test it against your real content](https://dashboard.lecto.ai/docs?ref=li50). No credit card required, and you get enough trial credits to actually evaluate translation quality — not just run one test sentence.

---

## How It Compares to the Alternatives

| Provider | Price per Million Chars | Multi-Format Support | Free Trial |
|---|---|---|---|
| **Lecto AI** | ~$0.30 (subscription) | Text, HTML, JSON | ✅ No card needed |
| Google Translate API | ~$20 | Text, HTML | Limited ($300 credit) |
| DeepL API | ~$25 | Text, HTML | Free tier available |
| Microsoft Azure Translator | ~$10 | Text, HTML | Free tier available |
| Amazon Translate | ~$15 | Text, HTML | Free tier available |

The honest version: translation quality between modern neural systems is fairly comparable for the most common language pairs. DeepL has a real edge in certain European language combinations. But for the vast majority of use cases — English/Spanish/French/German/Chinese/Japanese and their combinations — the quality differences between these services are small. The price difference is not small.

---

## A Few Things to Weigh

It's not a perfect fit for every situation. If you're in a procurement-heavy enterprise environment where every vendor needs to be a household name, selling Lecto internally might take extra effort. The brand is smaller and won't appear on the "approved vendor" list automatically.

Translation quality also varies across language pairs — more common pairings perform better than obscure ones. That's true across all NMT services, but it's worth actually testing your specific languages during the trial before committing to a paid plan.

The lower-tier plans also have per-request character and concurrency limits. If you need to process very large documents or run many simultaneous requests, you'll need to step up to Growth or Business — or contact the team about Enterprise pricing.

Support is via email (support@lecto.ai) and their Telegram channel (@lectoai). It's not round-the-clock enterprise SLA support, but users report that responses are helpful and timely, especially for integration questions.

---

## Getting Started

Sign up on the Lecto dashboard, get your API key immediately, and start testing. The authentication is one header (`X-API-Key`), the endpoint is a standard POST request with JSON, and the documentation has copy-paste examples ready to go.

If you're evaluating the service, translate a representative sample of your actual content — not just "Hello, world." Run your real product descriptions, your real UI strings, your real customer emails. That's the only way to know if the quality fits your bar.

Once you've confirmed it works for your use case, picking a plan takes about two minutes. Monthly subscription if your volume is consistent; bundles if you're more sporadic.

👉 [Get your free API key and start testing Lecto AI](https://dashboard.lecto.ai/docs?ref=li50)

---

The translation API space has been expensive for a long time, mostly because the major cloud providers could charge what they wanted. Lecto AI is a real alternative — not a gimped budget option, but an actual neural translation service with flexible pricing that makes multilingual development feasible for projects of all sizes. If translation costs have been a barrier, it's worth finding out if they still need to be.
