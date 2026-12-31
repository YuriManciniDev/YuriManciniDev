<h1 align="center">Yuri Mancini</h1>

<p align="center">
  <strong>Senior Full Stack Developer</strong><br>
  Node.js · NestJS · TypeScript · React · React Native · C#/.NET · Google Cloud · Azure
</p>

<p align="center">
  Itabira, MG, Brazil · Remote (UTC-3)<br>
  <a href="https://www.yurimancini.dev">yurimancini.dev</a> ·
  <a href="https://www.linkedin.com/in/yuri-mancini">LinkedIn</a> ·
  <a href="mailto:yurimancinidevs@gmail.com">yurimancinidevs@gmail.com</a>
</p>

---

I work from architecture to production: back end in Node.js, NestJS and C#/.NET, front end in React and mobile in React Native/Expo, on Google Cloud and Azure. I've been on production web platforms since 2020, first in IT support and, since 2023, in development, building loyalty, CRM and Salesforce-integrated sales products.

## Highlights

- **Campaign platform ownership.** Technical owner of the NestJS campaign service at ClubPetro, integrated with 6 microservices via gRPC, REST and Pub/Sub (~1,460 commits across 18 repositories).
- **WhatsApp Business Platform (Meta Tech Provider).** Built the multi-tenant integration with Embedded Signup, Graph API and AES-256-GCM encrypted tokens, and enabled the official channel in 4 services with a Cloud Tasks queue and a feature flag.
- **Salesforce sales superapp (MRV Engenharia).** Built opportunity creation from leads end to end, across a React Native/Expo app, a BFF and a .NET 10 microservice integrated with Salesforce, on Azure.
- **Production reliability.** Fixed silent campaign loss with an execution event log, exponential-backoff retries and reprocessing, plus race conditions (pessimistic locking), under-segmentation (keyset pagination) and timezone bugs.
- **Modernization and security.** Led the upgrade of 8 services to Node.js 18, NestJS 10, TypeORM 0.3 and Fastify 4. Hardened security with Workload Identity Federation across 9 repositories, Private Service Connect, OIDC and SQL injection mitigation.
- **Mobile delivery.** Automated iOS and Android builds with Expo EAS on Azure DevOps across 3 environments, with automatic TestFlight/App Store submission.

## Experience

**Senior Full Stack Developer** · ClubPetro · Feb 2023 – present · contract, remote  
Loyalty and CRM for fuel stations: 34 Node.js/NestJS services on Google Cloud (GKE).

**Senior Full Stack Developer** · Igma, client MRV Engenharia · Jul 2026 – Dec 2026 · contract, remote  
Sales Force Superapp: React Native/Expo app, BFF and .NET 10 microservices integrated with Salesforce, on Azure.

**IT Support Analyst II** · ClubPetro · Mar 2020 – Feb 2023 · full-time  
Advanced support for the same loyalty and CRM platform, working with the L1 and development teams.

**Education** · Universidade Estácio de Sá · 2022–2024  
Technologist Degree in Systems Analysis and Development.

## Selected projects

- **cerebro:** project memory for AI agents. Node.js CLI and MCP server with Markdown memory versioned with the code and local hybrid search (SQLite and embeddings), used with Claude Code, Codex and Gemini CLI. Private repository.
- **WashPass (Nordyc):** subscription SaaS for car washes. Freelance back end (2025): scheduling with available-slot calculation, Iugu subscriptions and ClickSign contract signing.
- **[Glocal](https://play.google.com/store/apps/details?id=com.glocalaudioguide.glocal_app):** audio-guided, geolocated tours. Freelance back end (2023–2024): API built from scratch in NestJS with Stripe, Firebase Auth and FCM push notifications.
- **[BeOn](https://play.google.com/store/apps/details?id=br.com.beon.app.production) (now Seja Mais):** health and wellness app. Freelance back end (2023–2024): API built from scratch in NestJS with 17+ modules, gamification and role-based Firebase Auth.

## Stack

| Area | Technologies |
|---|---|
| Back end | Node.js, NestJS, Fastify, TypeScript · C#, .NET 10, ASP.NET Core · REST, gRPC, BFF, microservices, event-driven, CQRS |
| Front end | React, TanStack Query, Vite |
| Mobile | React Native, Expo (EAS) |
| Data | PostgreSQL, ClickHouse, SQL Server, MySQL, Redis · TypeORM, Prisma |
| Cloud | Google Cloud (GKE, Cloud Functions, Pub/Sub, Cloud Tasks) · Azure Functions |
| DevOps | Kubernetes, Docker, CI/CD, Azure DevOps |
| Integrations | WhatsApp Business Platform, Salesforce, Stripe, Iugu, ClickSign, Firebase |
| Quality | TDD, Jest, xUnit, SonarQube, code review |
| Security | OAuth 2.0, OIDC, JWT, LGPD |
| Applied AI | Context engineering, multi-agent orchestration, spec-driven development, Claude Code, MCP |

## How I work

- **Product first.** Before any code, I stress-test the idea with the people involved until everyone shares the same understanding of the expected behavior.
- **The whole system.** I map the impact on services, queues, secrets, database, cache and indexes, and check whether the cost of maintaining the solution makes sense for what the customer pays.
- **Spec before code, tests first.** Small tasks, each closed with green tests. When the documentation diverges from the code, the code wins.
- **AI as a multiplier.** Agents read a versioned knowledge base and work in parallel, but nothing reaches production without my approval.

---

<p align="center">
  <sub>Most of my professional work lives in private repositories (Bitbucket and Azure DevOps).<br>
  Open to senior full stack and back-end roles: remote, full-time or contract.</sub>
</p>
