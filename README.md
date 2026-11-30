# apptizo — what the apps you install carry inside

> **Showcase repository.** apptizo is a live product and its source code is private. This repo documents what it does, how it is built and what it achieved. Technical walkthroughs are available on request.

[![Live site](https://img.shields.io/badge/live-apptizo.com-5B5BD6?style=for-the-badge)](https://apptizo.com/)
![Status](https://img.shields.io/badge/status-in%20production-2EA043?style=for-the-badge)
![Role](https://img.shields.io/badge/role-founder%20%26%20editor-555555?style=for-the-badge)

![apptizo home page](docs/apptizo-home.png)

## What it does

apptizo is an independent registry of Android apps. Instead of trusting what the store listing says, it opens the file people actually install — the real APK — and reports what is inside:

- the **tracking libraries** each app ships with,
- the **permissions** it really asks for,
- how much its **price changes from country to country**.

Every figure keeps a reference to the exact file it came from, with its hash, so anyone can check it.

## My role

Founder and editor. I own the product, the data pipeline, the render engine and the analytics, and I write the analysis.

## Architecture (high level)

```mermaid
flowchart LR
    A[App files<br/>real APKs] --> B[Analysis pipeline<br/>Python]
    B -->|trackers · permissions · hashes| C[(PostgreSQL)]
    C --> D[Render engine<br/>Python]
    E[Editorial review<br/>rubric + LLM reviewer] --> D
    D --> F[Static site<br/>English + Spanish]
    F --> G[nginx + Cloudflare]
    H[Release watcher] -->|new APK version| E
    G --> I[Self-hosted analytics<br/>with bot filtering]
```

## Stack

Python · PostgreSQL · Next.js (editorial dashboard) · Docker · nginx · Cloudflare · Umami (self-hosted analytics)

## Highlights

| Metric | Result |
| --- | --- |
| Published listings | **71**, in English and Spanish, each one reviewed against an editorial rubric and an LLM reviewer |
| Google Search | From **5 to 180 clicks per 28 days** between June and October 2026; **32.5k impressions** in 3 months |
| PageSpeed Insights (mobile) | **100** performance · **100** SEO · **100** best practices · **92** accessibility |
| Agent-friendly navigation | Forms that work without JavaScript and a structure an AI agent can navigate |

## Engineering decisions

- **Static output on purpose.** The site is rendered by a Python engine into static pages. Fast, cheap to serve, and nothing to exploit at request time.
- **Evidence before prose.** A listing is only written from data the pipeline measured; the release watcher flags a listing when a new APK version ships, so pages don't go stale silently.
- **Honest analytics.** Audience numbers come from self-hosted analytics with bot filtering, so the traffic I report is people, not crawlers.

---

Built by [Maximilian Kirschberg Castillo](https://github.com/MaxiKirCas) · [LinkedIn](https://www.linkedin.com/in/maximilian-kirschberg-castillo/) · [Portfolio](https://team.kramaru.es/en/maxi/)
