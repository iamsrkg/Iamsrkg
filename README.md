### Sudheer Kumar Gupta: backend engineer in Bangkok (Java, Spring Boot, Kafka, AWS)

I build backend services that stay correct when traffic jumps and parts fail. About 5 years at Accenture: Spring Boot microservices for a client platform serving 10,000+ concurrent users (client figure), then Microsoft Graph automation for a Microsoft 365 platform of 40,000+ users. As a freelancer I rebuilt a client management platform in NestJS as the sole engineer. Now I build and run **[SeamTrip](https://seamtrip.com)**, a door-to-door trip planner for Asia, end to end.

Based in Bangkok (UTC+7), open to on-site or remote roles. Thai citizen, so no visa or work permit needed. I can start now.

**Stack:** Java 21, Spring Boot, Spring Security, Kafka, PostgreSQL, Redis, Docker, Kubernetes, AWS · Node.js, TypeScript, NestJS, Next.js · Python

**Portfolio:** [iamsrkg.github.io/portfolio](https://iamsrkg.github.io/portfolio/): three case studies with architecture diagrams, [what I own when I ship a product alone](https://iamsrkg.github.io/portfolio/#solo) (database to release), and a live API you can try to break.

#### Selected projects

| Project | What it is |
|---|---|
| **SeamTrip** · [live site](https://seamtrip.com) · [Claude plugin](https://github.com/Seamtrip/seamtrip-plugins) | My flagship, what I run now. Plans whole trips door to door in 17 Asian countries and 39 languages: typical times for buses, trains and ferries (from official published timetables where they exist, otherwise estimates), connection checks, then booking on partner sites. Java 21 + Spring Boot 4 (Spring Modulith) on PostgreSQL with Flyway and a read replica, Next.js on Cloudflare Workers, a remote MCP server in the official MCP Registry (`com.seamtrip/mcp`). Transactional email outbox, locks for scheduled jobs, an audit log, each partner behind its own adapter. Every release passes a pre-production stage, automated release checks and end-to-end tests first. Built solo, with AI coding tools under my own architecture and reviews; code is private, happy to walk through any part. [Architecture](https://iamsrkg.github.io/portfolio/#case-stealth) |
| **JodoYatra** · [live site](https://jodoyatra.in) · [case study](https://iamsrkg.github.io/portfolio/#proj-jodoyatra) | A train and bus journey planner for India that finds other ways when there is no direct train. Own RAPTOR-style routing engine in TypeScript on worker threads, Next.js web app, 38 languages. Code is private; happy to walk through it. |
| [**OpsFlow AI**](https://github.com/iamsrkg/opsflow-ai) · [write-up](https://iamsrkg.github.io/portfolio/opsflow/) | A workflow backend in Spring Boot. Transactional outbox to Kafka, idempotent consumers, dead-letter topic, Redis rate limiting, pgvector search. 50 tests on real Kafka, PostgreSQL and Redis. About 590 requests a second at p95 188 ms in a k6 load test. |
| [**task-management-api**](https://github.com/iamsrkg/task-management-api) · [case study](https://iamsrkg.github.io/portfolio/#proj-task-api) | A multi-tenant REST API in Java 21 and Spring Boot 4. JWT with rotating refresh tokens, per-tenant queries, optimistic locking, Redis rate limiting, Flyway. 26 tests in CI. |
| [**JOB-HUNT**](https://github.com/iamsrkg/JOB-HUNT) | My 2020 college project, a PHP job portal, secured in 2026: prepared statements, bcrypt, CSRF, safe uploads, ownership checks, proved by end-to-end tests in CI. |
| [**Face gate**](https://github.com/iamsrkg/Video-Based-Dynamic-Human-Authentication-System) · [try it](https://iamsrkg.github.io/Video-Based-Dynamic-Human-Authentication-System/) | Logs who walks past a camera and when. OpenCV with LBPH; the browser version runs in a Web Worker and no frame leaves your device. |
| [**Tic-Tac-Toe**](https://github.com/iamsrkg/tic-tac-toe) · [play it](https://iamsrkg.github.io/tic-tac-toe/) | Real-time multiplayer for Android, iOS and the web. React Native and Expo with PubNub pub/sub and presence; game rules as tested pure functions. |

#### Open source

- [career-ops #9922](https://github.com/career-ops-hq/career-ops/pull/9922): fix + tests for job ads saying "N years of experience or equivalent" (closed: the same fix reached main first in #9813; the maintainer thanked me for the tests)
- [nestjs/swagger #4413](https://github.com/nestjs/swagger/pull/4413): fix + tests for nested optional groups in route paths (closed: the maintainer chose not to support this rare case)
- [agoda-com/api-agent #19](https://github.com/agoda-com/api-agent/pull/19): serve the last good schema when the tool listing cannot load it, with tests (in review)
- [PyThaiNLP #1631](https://github.com/PyThaiNLP/pythainlp/pull/1631): fix ThaiSum split marks landing one word early, with tests (in review)
- [omise/omise-java #195](https://github.com/omise/omise-java/pull/195): fix a race in the payments SDK where charges made at the same moment right after start-up could fail although the charge went through, with a concurrency test (in review)
- [juspay/hyperswitch #15875](https://github.com/juspay/hyperswitch/pull/15875): contributing guide brought up to date with the current crates and folders (in review)
- [awesome-remote-mcp-servers #10007](https://github.com/punkpeye/awesome-remote-mcp-servers/pull/10007): added SeamTrip to the Travel section (in review)
- [seamtrip-plugins](https://github.com/Seamtrip/seamtrip-plugins): the public Claude plugin and MCP server listing for SeamTrip

**Engineering notes:** [404, not 403](https://iamsrkg.github.io/portfolio/notes/404-not-403.html) · [rate limit before auth](https://iamsrkg.github.io/portfolio/notes/rate-limit-before-auth.html) · [optimistic locking](https://iamsrkg.github.io/portfolio/notes/optimistic-locking.html) · [idempotency keys](https://iamsrkg.github.io/portfolio/notes/idempotency-keys.html)

AWS Certified Solutions Architect - Associate ([Credly](https://www.credly.com/badges/1f077cc8-f8b9-416f-b686-b8c0348d51e6/public_url))

**CV on request:** [request it on my portfolio](https://iamsrkg.github.io/portfolio/#resume-form) or email [sudheerkgupta@outlook.com](mailto:sudheerkgupta@outlook.com) · [LinkedIn](https://www.linkedin.com/in/iamsrkg)
