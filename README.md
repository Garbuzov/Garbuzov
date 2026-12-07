Andrey Garbuzov

Lead Frontend engineer (TypeScript / React) - hands-on. 18 years in web, 5+ of them as a technical lead: architecture, code every day, hiring and mentoring.

I write software, and I build the tooling that makes writing software faster. My current focus is running AI coding agents in a way a company can actually approve: local models for closed-source code, measured token budgets, and explicit rules about what an agent is not allowed to touch.

Open to Lead / Staff Frontend roles - remote or hybrid, Saint Petersburg.

What I am building

swamp-vault - a zero-knowledge vault for notes and passwords. Everything is encrypted in the browser before it reaches the server; the server stores opaque ciphertext and never sees the master password, the keys or the plaintext. React 19 + TypeScript on the client, Fastify 5 + PostgreSQL on the server, Argon2id + HKDF-SHA256 + AES-256-GCM composed from hash-wasm and the native WebCrypto API.

- One random data key per record, wrapped by the master key. The AEAD additional data binds the ciphertext to the record id and to its role, so blobs cannot be swapped between records.
- Two separate secrets: the service password is checked on the server with scrypt, the master password never leaves the browser. Losing it means losing the data, by design.
- A written threat model that names what it does not protect against, plus an adversarial test pass with its findings recorded - including the three bugs it caught and fixed.
- A blocking quality gate: format, typecheck on client and server, two lint tiers, tests with coverage floors (crypto 95/95/95/90), build and semgrep, mirrored in CI.
- Self-hosted on a single VPS: Docker Compose with PostgreSQL, API and a TLS edge, same-origin API, backups verified by a restore test.

Code: https://github.com/Garbuzov/swamp-vault
Demo: https://vault.swampfrog.ru/ (registration is closed; the demo is a showcase, not a service)

local-ai-dev-harness - the agent setup I use daily, published so others can adapt it.

- Two agent presets: light (one MCP server, ~1,307 tokens of overhead per request) and full (~15,567). Choosing per task instead of enabling everything is the single biggest cost lever.
- 10 engineering skills: code review, browser debugging, performance audits, git workflow, Node API scaffolding, interview preparation, vetting third-party skills.
- 4 tools: a scanner for untrusted third-party agent instructions, an MCP token-cost meter, a preset validator and a spend report.
- A verified React + TypeScript scaffold with strict types, tests and CI.

Every number in that repository was measured, not estimated.

What I do at work

Architecture of complex SPAs. Feature-Sliced Design and DDD, React 18 + Vite, MobX. Built an enterprise data dashboard for the public sector, including an interactive SVG map of Russia without mapping libraries: drill-down from district to region, custom pan and zoom on requestAnimationFrame, geometry recalculated on every filter change.

Performance by construction. A chart kit of 12 components behind one API, a declarative chart registry where every chart brings its own filters and data mapper, and a MobX cache keyed by request parameters so repeat queries never leave the browser. Filters: 25+ parameters synchronized with the URL, so any slice is shareable as a link.

Testing where it pays. Playwright on critical flows (sign-up, chat, file upload) plus Vitest for units - aimed at the regressions that unit tests structurally cannot catch.

Cross-stack work. Reading and patching C# (ASP.NET), and writing a Node.js API layer to unblock integrations without waiting on the backend team.

Hiring and growing people. 40+ interviews, 11 engineers hired and mentored, plus a set of fundamental questions that separates "knows React" from "understands the web".

Stack

TypeScript · React · Next.js · Vue · MobX · Redux · Vite · Playwright · Vitest · Node.js · Fastify · PostgreSQL · WebCrypto · C# (reading and patching) · Docker · CI/CD

MCP · local models (Ollama) · agent presets · prompt and context cost control

Contact

Telegram: @acidfrog (https://t.me/acidfrog)
Based in Saint Petersburg, Russia
