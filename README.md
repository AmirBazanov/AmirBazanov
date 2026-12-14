<div align="center">

# Amir Bazanov

**Full-Stack Software Engineer at [AventraLLC](https://github.com/AventraLLC)**

SaaS products end to end · AI and LLM systems · Infrastructure and delivery

<img src="https://skillicons.dev/icons?i=go,py,ts,postgres,redis,nextjs,react,fastapi,docker,terraform,ansible,githubactions,prometheus,grafana,linux" alt="Go, Python, TypeScript, PostgreSQL, Redis, Next.js, React, FastAPI, Docker, Terraform, Ansible, GitHub Actions, Prometheus, Grafana, Linux" />

</div>

## Profile

I build software products end to end: architecture and data model, back end, web front end, AI integration, and the infrastructure the product runs on. My work spans multi-tenant SaaS platforms, LLM-driven services and e-commerce, delivered both as a sole developer and within a team.

Go is my primary back-end language, alongside Python for LLM and messaging integrations; on the front end I work with TypeScript, Next.js and React. I also own delivery: infrastructure as code, CI/CD, monitoring and backups.

Most of my work is commercial and lives in private repositories; the selection below is representative rather than complete.

## Areas of expertise

- **Architecture and back end** — modular monoliths and microservices, multi-tenancy with PostgreSQL row-level security
- **Front end** — Next.js and React with TypeScript, headless CMS (Payload), Telegram Mini Apps, Tailwind CSS
- **LLM integration** — retrieval-augmented generation, conversational agents, MCP servers for AI agents, OpenAI and GigaChat APIs
- **Service communication** — gRPC, GraphQL gateways, background processing with Celery and BullMQ, event-driven messaging with Kafka
- **Data** — PostgreSQL (including pgvector), Redis
- **DevOps and infrastructure** — infrastructure as code with Terraform and Ansible, containerised deployments with Docker, CI/CD on GitHub Actions, monitoring with Prometheus, Loki and Grafana, automated backups with restore verification

## Selected work

### Commercial — AventraLLC

| Project | Description | Stack |
| :-- | :-- | :-- |
| **AventraLMS**<br><sub>sole developer · in production</sub> | Hybrid LMS SaaS: a franchise model for schools (offices, sites, groups, lesson balances, royalties) combined with online course sales. Row-level multi-tenancy, observability, documentation site. | Go (modular monolith), PostgreSQL with row-level security, Next.js / TypeScript |
| **AventraManage** | Project control hub for a team working through AI agents: agent activity, git events, deployments and health checks in a single feed, with an MCP server for agents, task tracking and a knowledge base. | Go, TypeScript (Vite SPA), PostgreSQL with pgvector |
| **Mentorika** | Daily AI maths tutor for grades 5–9: finds the first incorrect line in a student's solution and explains only that line. Correctness is verified symbolically; the language model only explains. Delivered as a Telegram bot and Mini App. | Python / FastAPI, SymPy, PostgreSQL, React / TypeScript |
| **AlgoAgent** | Multi-tenant AI platform for client communications: Telegram bots with RAG, CRM integrations, broadcasts, analytics and billing. A companion Go service generates per-lesson feedback and delivers it to messenger chats. | Python / FastAPI, SQLAlchemy, Celery, PostgreSQL, Redis, Next.js, Go; OpenAI, GigaChat, Pinecone |
| **Infrastructure platform** | Infrastructure as code for the company's projects: provisioning, server configuration, monitoring and alerting, backups with restore verification, and a single deployment standard for all services. | Terraform, Ansible, Docker, Caddy, Prometheus, Alertmanager, Loki, Grafana, restic |
| **E-commerce platform**<br><sub>client project</sub> | Online store integrated with the client's 1C ERP: catalogue, stock with reservations, checkout with server-side recalculation, courier and pickup-point delivery, multi-warehouse and multilingual content managed from the admin panel. | Next.js 15, Payload CMS 3, PostgreSQL, Redis / BullMQ, Tailwind CSS |
| **Logistics company website**<br><sub>client project</sub> | Landing site and mini-CRM for a logistics company: content models and customer request intake through an API. | Python / Django 5 |

### Public

| Project | Description | Stack |
| :-- | :-- | :-- |
| **AMGym** | LLM-driven Telegram assistant and Mini App for training and nutrition tracking: natural-language, voice and photo input is parsed by a model and confirmed by the user. | Python, Telegram Bot API |
| **crm** | CRM back end built as microservices: a GraphQL gateway and authentication in NestJS, user and client services in Go. | Go, NestJS, gRPC, Kafka, PostgreSQL, Redis, Docker |
| **bedis** | In-memory key-value store with its own implementation of the Redis serialization protocol (RESP). | Go |

## Contact

GitHub: [@AmirBazanov](https://github.com/AmirBazanov)
