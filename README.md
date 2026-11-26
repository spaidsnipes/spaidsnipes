<div align="center">

# David Hardaman

**AI Product Engineer · Founder of [Above The Hill Developments](https://abovethehilldev.online)**

I design, build and run production web and AI products end to end, from the first mockup to live billing.

[Company site](https://abovethehilldev.online) · [Watch the product film](https://abovethehilldev.online/watch/) · [Contact](https://abovethehilldev.online/contact/)

</div>

---

### What I've shipped

Nine live products on one shared platform, with **WOW Passport** as the single sign-in and billing layer.

| Product | What it does | Live |
| --- | --- | --- |
| **Wealthy Mindsets Pro** | Real-time trading charts with live broker and market-data streams | [wealthymindsetspro.com](https://wealthymindsetspro.com) |
| **Spaidbot** | AI assistant with cited retrieval (RAG), task skills and browser agents | [spaidbot.cloud](https://spaidbot.cloud) |
| **WOW OS** | WOW TV (24/7 channel guide), WOW Music, WOW Academy and games | [thewow.online](https://thewow.online) · [WOW TV](https://thewow.online/wow-tv) · [WOW Music](https://thewow.online/wow-music) |
| **WAVEMOTION** | Creator home pages: one link for music, video, shop and bookings | [wavemotion.live](https://wavemotion.live) |
| **PowerTribes** | Business operations suite: AI phone agent, dialer, CRM and call review | [powertribes.cloud](https://powertribes.cloud) |
| **WOW Studios** | In-browser studio to record, mix, cut video and publish | [wowstudios.cloud](https://wowstudios.cloud) |
| **Dream Board** | Vision and goals app with a Book Studio for long-form writing | [spaidbot.cloud/dreamboard](https://spaidbot.cloud/dreamboard/) |
| **Above The Hill Developments** | Company site, product film and app commercials | [abovethehilldev.online](https://abovethehilldev.online) |
| **ATHOS Mission Control** | Private operations console: service health, outreach, revenue | Demo on request |

### Highlights

- **Wealthy Mindsets Pro:** 5,100+ commits since June 2026 and ~19,000 automated tests (Vitest). Streams live market data and broker accounts (tastytrade, Webull, Coinbase) into custom canvas charts.
- Fixed a self-inflicted HTTP 429 storm (every tab opened its own market-data WebSocket) with one shared hub per browser: a Web Locks leader tab plus BroadcastChannel.
- **Spaidbot:** retrieval over company documents with a cited source on every answer and a refusal when there is none, plus guardrails, multi-provider model fallback and an embeddable widget used across the sister apps.
- **Operations back office:** about 96 service health checks every 5 minutes, lead ranking and scheduled outreach, and a GitHub Actions job runner authenticated with OIDC (no stored secrets).
- I lead a multi-agent AI engineering team (Claude Code, Codex and others): I set priorities, write specs and acceptance criteria, and merge only when type checks and tests pass, with phone, tablet and desktop screenshots.

### Stack

`TypeScript` `React` `Next.js` `Node.js` `Cloudflare Workers (D1 · KV · R2)` `Supabase (Postgres · Auth · RLS)` `Stripe` `WebSockets` `LLM / RAG` `Vitest` `Playwright` `GitHub Actions`

### Video and commercials

[WOW OS](https://www.youtube.com/@WAVEMOTIONlive) · [WOW TV](https://www.youtube.com/@FruitRealmsTV) · [WAVEMOTION](https://www.youtube.com/@WavemotionATH) · [Dspaid](https://www.youtube.com/@Dspaid)

---

> **About the code.** The product source code is private to protect the company and its customers. The live products are linked above, and a guided code walkthrough is available on request through [the contact page](https://abovethehilldev.online/contact/).
