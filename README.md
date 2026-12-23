<div align="center">

# Gabriel Campeão

### Backend Developer | AI Agents and Evaluation

[Website](https://gabrielcampeao.xyz) | [LinkedIn](https://www.linkedin.com/in/gabrielcampe%C3%A3o/) | Curitiba, Brazil

</div>

## About Me

I'm a backend developer. At work I build APIs in Node.js and TypeScript with MongoDB and GraphQL, and I work on an internal reporting panel and data migrations. I came to development from technical support, and I still work the way I learned there: reproduce the problem first, then change the code.

In my own time I build AI assistants and test them. I want to know whether they find the right answer, what they are allowed to do, and what happens when someone attacks them. The numbers below come from tests you can run again, and I also publish what did not work.

**Technologies and tools I use:**

- Node.js, TypeScript, NestJS, and Next.js
- Python for document search, model evaluation, and fine tuning
- PostgreSQL, MySQL, MongoDB, and Redis
- Docker and Kubernetes for containerization and orchestration
- Git, GitHub, and GitHub Actions for version control and CI/CD
- Troubleshooting, from the support ticket to the root cause

---

## Selected Projects

**AI engineering.** Four projects that build an assistant, protect it, attack it, and train it.

| Project | What it does | Measured result |
| --- | --- | --- |
| [raglab](https://github.com/gabrielcampeao/raglab) | Answers questions from your documents, cites the sources, and shows which step caused a wrong answer | A small local model got 15 of 20 questions right and declined all 16 that the documents do not answer |
| [guardrails](https://github.com/gabrielcampeao/guardrails) | Decides what an AI agent may read, call, and say | Successful attacks on a small local model fell from 34% to 11% |
| [feint](https://github.com/gabrielcampeao/feint) | Attacks an AI agent and counts what got through | 675 attempts under five defense settings, all published with their transcripts |
| [llm-finetuning-lora](https://github.com/gabrielcampeao/llm-finetuning-lora) | Teaches a small language model one task on a 4 GB GPU | 84.8% right on 3,080 public questions, against 83.4% for a simple classifier |

**Backend and infrastructure.**

| Project | What it does | How it was tested |
| --- | --- | --- |
| [teserach](https://github.com/gabrielcampeao/teserach) | Sells each seat only once, in Rust, on a three node k3s cluster with GitOps deploys | No seat sold twice in 888,287 requests, with a deploy and pod failures during the load |
| [a-p-i](https://github.com/gabrielcampeao/a-p-i) | Turns alerts into incidents and pages the right people, for several customers, in NestJS, Prisma, and BullMQ | One test tries to reach everything a customer owns from another customer's account |

---

## Currently

I'm studying Software Engineering at UNINTER (2026 to 2029). In my own projects, I'm focused on:

- Backend APIs and software architecture
- Database design and optimization
- CI/CD pipelines and automation
- Safer AI agents: tool permissions, human approval, and attack tests
- AWS, while I study for a certification

---

## Tech Stack

<h3 align="center">Languages & Frameworks</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,nextjs,react,py,rust,laravel&theme=dark" alt="TypeScript, JavaScript, Node.js, NestJS, Next.js, React, Python, Rust, Laravel" />
</p>

<h3 align="center">Databases</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis&theme=dark" alt="PostgreSQL, MySQL, MongoDB, Redis" />
</p>

<h3 align="center">Messaging & Background Jobs</h3>

<p align="center">
  <img src="https://img.shields.io/badge/BullMQ-CB3837?style=for-the-badge&logo=redis&logoColor=white" alt="BullMQ" />
</p>

<h3 align="center">DevOps & Infrastructure</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,prometheus,grafana&theme=dark" alt="Docker, Kubernetes, AWS, Prometheus, Grafana" />
</p>

<h3 align="center">CI/CD & Version Control</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=git,github,githubactions&theme=dark" alt="Git, GitHub, GitHub Actions" />
</p>

<h3 align="center">AI & Development Tools</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Model_Context_Protocol-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/OpenAI_Codex-000000?style=for-the-badge" alt="OpenAI Codex" />
  <img src="https://img.shields.io/badge/Google_Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Antigravity" />
</p>
