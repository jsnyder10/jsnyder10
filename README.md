<div align="center">

# Jon Snyder

**Software Engineer • U.S. Air Force Officer • Electronic Warfare Officer, RC-135S Cobra Ball**

*Twelve years operating national ISR systems. Eight years building and running production software.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jonathan_Snyder-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jonathan-snyder-b37b0598/)
[![Email](https://img.shields.io/badge/Email-jsnyder10%40gmail.com-red?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jsnyder10@gmail.com)

</div>

---

## Summary

I flew as an Electronic Warfare Officer on the RC-135S Cobra Ball for twelve years, finishing as Chief Evaluator and Wing Innovation Director, and now serve as a staff officer at Sixteenth Air Force. Over the same period I taught myself to program and built four full-stack products that are live today, including a three-year sabbatical (2023–2026) spent building software full-time.

I know what the operator in the seat needs from software, and I can build it: requirements, data model, API, web and mobile clients, deployment, and on-call.

- **Domain:** electronic warfare, ISR collection, mission systems test and fielding, aircrew training and evaluation
- **Clearance:** active TS/SCI
- **Engineering:** TypeScript, React, React Native, Node.js, PostgreSQL, Docker, AWS
- **Education:** M.A. Economics (University of Oklahoma), B.S. Physics (University of Texas at Austin)

---

## Air Force (2011–2026)

**Staff Officer, Sixteenth Air Force (2026)** — current assignment

**Sabbatical (2023–2026)** — full-time software engineering; see below

**Electronic Warfare Officer, RC-135S Cobra Ball (2011–2023)**

- Instructor → Evaluator → Chief Evaluator, Wing Innovation Director, Special Projects DO, and intel flight commander; led 55 Airmen, ran standards for 24 EWOs, and owned software for intelligence products used across multiple agencies.
- Deployed 194+ days (730+ total) across five FOLs and flew 1,000+ hours, including 20 HHQ-directed missions; part of the crew force behind the squadron's 12th Air Force ISR Unit of the Year award and O'Malley "#1 Recon Crew" honors.
- Led modernization work with Space Force and commercial SATCOM: ran the first Cobra Ball depot test, authored Baseline 6/6.1 tactics, coordinated exercises with SpaceX, DARPA, the Pentagon, and HMX-1, and delivered the first $160M aircraft upgrade on schedule.
- Rewrote three Cobra Ball checklists (57 improvements), cut 150 pages from the tactics bags, and removed redundant intel and contractor requirements, saving $50K and 20% of the timeline.
- Built the ops training plan: sole EWO scheduler for 16 FMT events, designed the OGT syllabus covering five crew positions across two squadrons, and secured dual-MCC training that cut qualification time in half.
- Managed 3,000+ secure-facility-approved iPads/EFBs, corrected security policy across three COCOMs, built secure signage servers, and ran Global Lightning exercises validating next-generation SATCOM.
- Recognition: 10 quarterly/annual awards (OG-level CGO, EWO, FE, Ops Support), Wing Aircrew Safety Award of Distinction, and briefings to SecDef and ODNI staff in support of capability funding.

---

## Software — Founder & Lead Engineer (2018–Present)

Part-time alongside flying from 2018, then full-time during a 2023–2026 sabbatical from the Air Force. Designed, built, and operate four production applications. I own each one end to end: customer conversations, data model, API, web and mobile clients, infrastructure, and incident response. On Factiii and GreaseMoto I also led a small team of contributing developers: scoping their work, reviewing it, and merging it.

| Project | What it is | Live | Notable engineering |
|---------|------------|------|---------------------|
| **Factiii** | Social platform with AI agents and a 3D globe interface | [factiii.com](https://factiii.com) | Cesium.js globe, WebRTC peer-to-peer sync, React Native app, remote MCP server |
| **GreaseMoto** | Motorcycle parts e-commerce, 150K+ SKUs | [greasemoto.com](https://greasemoto.com) | Stripe payments and webhooks, USPS address verification, full-text search, inventory |
| **Link3D** | NFC-based social networking | [link3d.io](https://link3d.io) | Native NFC read/write, real-time messaging, cross-platform mobile |
| **TapTrack** | NFC time tracking with payroll | [taptrack.io](https://taptrack.io) | Gusto payroll integration (OAuth 2.0), role-based access control |

### How they are built

- **Architecture:** TypeScript monorepos (Turborepo, pnpm workspaces) with end-to-end types from database to client through Prisma, tRPC, and shared Zod schemas.
- **Offline and real time:** offline-first mobile storage with server sync, WebRTC data channels for device-to-device sync, Socket.io rooms and presence.
- **Payments and payroll:** idempotent Stripe webhook processing for subscriptions, refunds, and invoices; Gusto employee sync and time-entry creation.
- **Auth:** my own open-source library, [`@factiii/auth`](https://github.com/factiii/auth): rolling JWT sessions, OAuth, passkeys and 2FA, used in production by Factiii.
- **AI:** LLM function calling with per-request token accounting.
- **Operations:** Docker multi-stage builds, Nginx with automated certificate renewal, AWS hosting, database migrations rehearsed against a copy of production before release, integration tests with Jest and Supertest, and a public status page checked every two minutes ([status.factiii.com](https://status.factiii.com)). The open-source packages release from CI through npm trusted publishing, with a dependency audit that fails the build on any finding.

### Open source

Public code from the [Factiii organization](https://github.com/factiii) that I wrote and maintain. Each package has its own repository, CI and release pipeline, and [factiii.io](https://factiii.io) shows the current version and status of each:

- [factiii/auth](https://github.com/factiii/auth) — authentication library for tRPC: JWT sessions, OAuth, passkeys, TOTP 2FA and email sign-in, with Prisma and Drizzle adapters. Published as [`@factiii/auth`](https://www.npmjs.com/package/@factiii/auth)
- [factiii/runner](https://github.com/factiii/runner) — run coding agents on your own computer and steer them from the web or a phone (MIT). Published as [`@factiii/runner`](https://www.npmjs.com/package/@factiii/runner)
- [factiii/skills](https://github.com/factiii/skills) — moderated agent skills, installable from the command line

### Stack

**Languages & frameworks:** TypeScript, React, Next.js, React Native, Node.js, Express
**Data:** PostgreSQL, Prisma, tRPC, Zod
**Infrastructure:** Docker, AWS, Nginx, Turborepo
**Specialized:** Cesium.js, WebRTC, Socket.io, NFC, Stripe, Gusto, USPS, LLM APIs

---

## Education

- **M.A., Economics** — University of Oklahoma (2017)
- **B.S., Physics** — University of Texas at Austin (2011)

---

## What I'm looking for

Engineering and mission-facing technical roles in **defense, aerospace, and national security**, where operator experience and software ability are both useful:

- Mission software / full-stack engineering
- Forward deployed and field engineering
- Technical product roles for EW, ISR, and mission systems

Based in the U.S. Open to remote work or relocation.

---

## Contact

**LinkedIn:** [linkedin.com/in/jonathan-snyder-b37b0598](https://www.linkedin.com/in/jonathan-snyder-b37b0598/)
**Email:** [jsnyder10@gmail.com](mailto:jsnyder10@gmail.com)
