### Hi, I'm Ewertton Bravo 👋

**AI Engineer · Senior Backend (Java, Python)** · Belém, Brazil · Remote

I build LLM agents that run in production. At Bravo Holding, my consultancy, 2 agents with RAG and tool calling serve small businesses on WhatsApp and Instagram: about 200 conversations a month, with 6% handed off to a human. The foundation is backend: at RecargaPay, a fintech app with millions of users, I built payment services in Java on AWS and, as Tech Lead, led the migration to a new payment gateway provider on a live platform with zero downtime and no lost transactions.

#### Featured projects

**[reforma-tributaria-classifier](https://github.com/ewerttonbravo/reforma-tributaria-classifier)** *(in development)*: suggests the tax classification (CST, cClassTrib) of each product for Brazil's consumption tax reform with Claude, and checks it against the Receita Federal's official tax calculator. An accountant confirms every suggestion.
- LLM inside a Java 25 / Spring Boot backend through the official Anthropic SDK: structured output into a typed record, official code list in a cached system prompt.
- Guardrails: the model can only choose from the official list; off-list or low-confidence answers go to human review with the reason; refusals and truncated or malformed answers are typed failures, never suggestions.
- Event-driven on Kafka, hexagonal architecture verified by ArchUnit, 100% line, branch and mutation coverage on domain and application.

**[wallet-service](https://github.com/ewerttonbravo/wallet-service)**: open-source digital wallet microservice in Java 25 and Spring Boot.
- Double-entry, append-only ledger with rules enforced by the database: any balance can be audited and rebuilt.
- Mandatory idempotency keys on deposits, withdrawals and transfers.
- Hexagonal architecture verified by ArchUnit; the build fails below 100% line, branch and mutation coverage on the domain (JaCoCo + PIT). Design decisions and trade-offs in [`docs/`](https://github.com/ewerttonbravo/wallet-service/tree/main/docs).

**[papo-reto](https://github.com/ewerttonbravo/papo-reto)** *(in development)*: on-device voice dictation for macOS and Windows in Brazilian Portuguese. Runs NVIDIA Parakeet locally, with a benchmark that fails when latency or memory goes over budget.

#### Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

#### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ewerttonbravo)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ewertton.bravo@gmail.com)

Open to remote AI Engineer and Senior Backend Engineer roles.
