# Hi, I'm Sivadarshan

AI product manager and solo builder. I take real problems, backed by user research, from 0 to 1, and I build with Claude Code. McKinsey Forward certified.

[Portfolio](https://sivadarshanus.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sivadarshanus/) · [Email](mailto:sivadarshanus@gmail.com)

## Products

| Product | Type | What it does | Status | Links |
|---|---|---|---|---|
| **Kuralio** | Web app · AI, B2B SaaS | People answer survey questions by speaking. Teams get the transcript, tone and themes. | Pre-launch | [Website](https://kuralio.vercel.app) · [Launch film and case study](https://sivadarshanus.vercel.app/work/kuralio) · [LinkedIn](https://www.linkedin.com/company/kuralio/) |
| **VizhaBook** | Android app · B2B SaaS | Bookings, stock, returns and bills for function-rental shops. Works offline, in six languages. | Google Play release in progress | [Website](https://vizhabook.sivaus-builds.workers.dev) · [Launch film](https://sivadarshanus.vercel.app/work/vizhabook-brand) |
| **Theliv** | Web app · AI (RAG), B2B SaaS | Turns a client discovery call into a design brief both sides agree on. | MVP, Round 2 of 3 at VibeCon India | |

The code for these products is private. I'm happy to walk through it on a call.

## Decisions I'd talk about in an interview

**Kuralio: why voice first?** I surveyed 50 form respondents and creators, and 77% gave short or rushed answers when they had to type a lot. I scored three solutions with RICE, and voice input won 13.5 to 4. I kept AI-led interviews and enterprise features out of v1. [Case study](https://sivadarshanus.vercel.app/work/kuralio)

**Kuralio: why pay more for transcription?** Every wrong word distorts the analysis that follows, so I chose a model at $0.22 an hour over one at $0.15. AI cost still stays near $0.006 an answer, which is why the price is per response, not per seat.

**Theliv: why RAG?** Client inputs arrive over time and have to be reused in each project, so prompting alone wasn't enough. Fine-tuning waits until there are 500+ quality reports to learn from.

**VizhaBook: why offline, with no sign-in needed?** It started in my family's rental shop, where bookings and bills were handwritten and returned items were hard to track. Its users are older and not technical, and venues and remote shops can have poor internet.

## Built with

Next.js · TypeScript · Supabase · Claude · ElevenLabs · PostHog · Base44 · Figma · Claude Code

## Public code

[Portfolio](https://github.com/sivausbuilds/Portfolio): my portfolio site, with the full case studies (React, TypeScript, Vite)
