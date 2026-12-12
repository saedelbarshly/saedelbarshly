<div align="center">

# Hi, I'm Elsaed Elbarshly 👋

**Software Engineer · Backend, Python, Distributed Systems**

Cairo, Egypt · open to relocation

<a href="https://elsaed-elbarshly.vercel.app"><img src="https://img.shields.io/badge/Portfolio-elsaed--elbarshly.vercel.app-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/elsaeed-elbarshly/"><img src="https://img.shields.io/badge/LinkedIn-elsaeed--elbarshly-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:eelbarshly@gmail.com"><img src="https://img.shields.io/badge/Email-eelbarshly%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

I've spent 3+ years building and running backend systems in production: marketplaces, logistics platforms and enterprise services handling 100K+ requests a day. Several of them are live and serving real customers. Lately most of my work is on AI-heavy applications: document intelligence, retrieval pipelines and AI agents built into existing products.

I stay with what I ship after launch. I monitor it, track down failures and keep it fast as it grows.

## What I work on

| | |
|---|---|
| 🤖 **AI-powered applications** | Document intelligence, RAG pipelines, and agents that work safely with existing systems (MCP servers, tool calling, audit logs). |
| ⚙️ **Scalable backend systems** | Services and APIs that stay fast as traffic grows: caching, indexing, queues and background workers. |
| ☁️ **Cloud & delivery** | AWS, Docker and CI/CD pipelines with quality gates, plus monitoring in production. |
| 🔌 **Third-party integrations** | Payment, shipping and partner APIs, built to handle retries and failures. |

## Featured projects

<table>
  <tr>
    <td width="90" align="center" valign="top">
      <a href="https://aaleyat.com/"><img src="./assets/aaleyat.png" width="64" alt="Aaleyat" /></a>
    </td>
    <td valign="top">
      <b><a href="https://aaleyat.com/">Aaleyat</a></b> · Equipment rental and logistics marketplace for the UAE and Saudi Arabia<br/>
      <sub>Backend Engineer · Apr 2026 · <b>1,000+</b> customers · <b>200+</b> suppliers · <b>500+</b> bookings</sub>
      <ul>
        <li>One backend for 4 apps (client, driver, supplier dashboard, admin panel).</li>
        <li>Each rental modelled as a state machine (State pattern) that drives live tracking and writes every status change to an audit log.</li>
        <li>Payments through multiple gateways with webhooks; Redis caching, tuned queues and WebSocket chat.</li>
      </ul>
      <code>PHP</code> <code>Laravel</code> <code>MySQL</code> <code>Redis</code> <code>WebSockets</code>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="top">
      <a href="https://play.google.com/store/apps/details?id=com.alalmiyalhura.mkhdom"><img src="./assets/mkhdom.png" height="64" alt="Mkhdom" /></a>
    </td>
    <td valign="top">
      <b><a href="https://play.google.com/store/apps/details?id=com.alalmiyalhura.mkhdom">Mkhdom</a></b> · Service marketplace in Saudi Arabia<br/>
      <sub>Backend Engineer · Mar 2025 · <b>15,000+</b> users · <b>50K+ SAR</b> in payments · <b>70%+</b> faster</sub>
      <ul>
        <li>Made the platform over 70% faster after launch: found production bottlenecks, added indexes, optimized queues, restructured code.</li>
        <li>Processed 50,000+ SAR through secure gateways, with webhooks that confirm and record every payment.</li>
        <li>Real-time chat for 15,000+ users with Node.js and Redis alongside the main backend.</li>
      </ul>
      <code>PHP</code> <code>Laravel</code> <code>Node.js</code> <code>Redis</code> <code>MySQL</code>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="top">
      <a href="https://babylon-market.com/"><img src="https://www.google.com/s2/favicons?sz=128&domain=babylon-market.com" width="64" alt="Babylon Market" /></a>
    </td>
    <td valign="top">
      <b><a href="https://babylon-market.com/">Babylon Market</a></b> · B2B2C marketplace on web and mobile<br/>
      <sub>Backend Lead · Jun 2025 · <b>100K+</b> users · <b>1M+</b> rows imported · web + mobile</sub>
      <ul>
        <li>A catalog that fits any product type (EAV model), with inventory synced in real time across vendors.</li>
        <li>Imported 1M+ supplier rows without slowing the site, using chunked Excel imports on queued jobs.</li>
        <li>Payment and shipping providers plug in without touching order logic (Strategy pattern, DTOs, retry-safe webhooks).</li>
      </ul>
      <code>PHP</code> <code>Laravel</code> <code>MySQL</code> <code>Queues</code> <code>WebSockets</code>
    </td>
  </tr>
</table>

## Experience

<table>
  <tr>
    <td width="70" align="center" valign="top"><img src="./assets/flairstech.png" width="48" alt="FlairsTech" /></td>
    <td valign="top">
      <b>Senior Software Developer</b> · <a href="https://www.linkedin.com/company/flairstech/">FlairsTech</a> <sub>· Aug 2026 – Nov 2026</sub><br/>
      Built an async Python/FastAPI pipeline (OCR, chunking, embeddings, pgvector search) that made engineering documents searchable for an AI estimation product, plus an MCP server that gives AI agents scoped, audited access to project data.
    </td>
  </tr>
  <tr>
    <td width="70" align="center" valign="top"><img src="./assets/trueventures.jpeg" width="48" alt="True ventures" /></td>
    <td valign="top">
      <b>Backend Engineer</b> · <a href="https://alalmiyalhura.com">True ventures</a> <sub>· Nov 2024 – Jul 2026</sub><br/>
      Kept services handling 100K+ daily requests at 99.9% uptime, cut p95 latency on the busiest endpoints by ~35% (Redis, N+1 fixes, indexes) and cut issue-resolution time by 30% with AI-assisted log triage.
    </td>
  </tr>
  <tr>
    <td width="70" align="center" valign="top"><img src="./assets/pickappo.jpg" width="48" alt="Pickappo" /></td>
    <td valign="top">
      <b>Backend Developer</b> · <a href="https://www.linkedin.com/company/pickappo/">Pickappo</a> <sub>· Jan 2024 – Oct 2024</sub><br/>
      Backend for 100K+ daily orders across 50+ delivery apps and 300+ logistics companies; live location for 200K+ captains over RabbitMQ; partner onboarding cut from ~2 weeks to 3 days.
    </td>
  </tr>
  <tr>
    <td width="70" align="center" valign="top"><img src="./assets/techno.jpg" width="48" alt="Technomasr" /></td>
    <td valign="top">
      <b>Backend Developer</b> · <a href="https://www.linkedin.com/company/technomasr/">Technomasr For Web Solutions</a> <sub>· Mar 2023 – Dec 2023</sub><br/>
      CRM, e-commerce and e-grocery backends for 5+ clients; cut the slowest MySQL queries by up to 60%.
    </td>
  </tr>
</table>

## Tech stack

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=python,php,js,nodejs,java" alt="Languages" />

**Backend & APIs** · FastAPI, Laravel, Symfony, ASP.NET Core, Express, SQLAlchemy, REST, webhooks, microservices<br/>
<img src="https://skillicons.dev/icons?i=fastapi,laravel,symfony,dotnet,express" alt="Backend" />

**Databases** · PostgreSQL, MySQL, SQL Server, MongoDB, pgvector, Qdrant<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb" alt="Databases" />

**Caching & messaging** · Redis, RabbitMQ, AWS SQS, queues & workers<br/>
<img src="https://skillicons.dev/icons?i=redis,rabbitmq" alt="Caching and messaging" />

**Cloud & DevOps** · AWS (Lambda, EC2, S3, SQS, IAM, CloudWatch), Docker, GitHub Actions, GitLab CI/CD, SonarQube, Prometheus, Grafana<br/>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,gitlab,prometheus,grafana,git,linux" alt="Cloud and DevOps" />

**AI engineering** · RAG, embeddings, vector search, OCR, LLM tool calling, AI agents, MCP servers

**Security** · OAuth 2.0, JWT, payment gateway integration, secure file upload & SHA-256 validation, audit logging

**Practices** · System design, design patterns (Strategy, State, DTO), SOLID, unit & integration testing, code review, Agile/Scrum

## Education & certificates

- **B.Sc. Computer Science**, Mansoura University (2018 – 2022)
- **Leadership Program**, FlairsTech (2026)
- **Web Development using PHP/MySQL/Laravel**, NTI (2022)

---

<div align="center">
  <sub>Full CV and project details on my <a href="https://elsaed-elbarshly.vercel.app">portfolio</a>. Happy to talk about backend or AI work: <a href="mailto:eelbarshly@gmail.com">eelbarshly@gmail.com</a></sub>
</div>
