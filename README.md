# Soumabrata Ghosh

Backend engineer building distributed systems, search infrastructure, and concurrent applications with Python and TypeScript.

B.Sc Computer Science student · India

[LinkedIn](https://www.linkedin.com/in/soumabrata-ghosh-85862530b/) · [Email](mailto:soumabrataghosh57@gmail.com) · [Writing](https://dev.to/souma061)

## Selected Projects

| Project | What it does & engineering challenge | Links |
| --- | --- | --- |
| **Search-Engine (DevDocs)** | Developer documentation search.<br/>Asynchronous BFS crawling, robots.txt compliance, Turso/libSQL FTS5 indexing, Okapi BM25 ranking, and sliding-window rate limiting. | [Code](https://github.com/Souma061/Search-Engine) |
| **Event-Booking-Service** | Event ticketing with Cashfree payments.<br/>Coordinates seat reservations under contention; reached 1,013 req/s in a local load test. | [Code](https://github.com/Souma061/Event-Booking-Service) · [Benchmarks](https://github.com/Souma061/Event-Booking-Service#load-test--scalability-report) |
| **kafka-learning** | Order, inventory, and notification microservices.<br/>Transactional outbox publishing, leader election, idempotency, circuit breakers, and dead-letter queues. | [Code](https://github.com/Souma061/kafka-learning) |
| **Webhook-Relay-Service** | Self-hostable webhook ingestion, transformation, and delivery.<br/>Kafka pipelines, idempotency, exponential retry backoff, circuit breakers, and dead-letter replay. | [Code](https://github.com/Souma061/Webhook-Relay-Service) |
| **LinguaChat** | Real-time chat with automatic translation.<br/>Socket.IO messaging and room state across active conversations. | [Code](https://github.com/Souma061/LinguaChat) |

## AI Engineering

Exploring language model fundamentals and GPT implementations in [Ai-Engineering](https://github.com/Souma061/Ai-Engineering).

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)

## Open Source

- **[elixpo/sketch.elixpo #352](https://github.com/elixpo/sketch.elixpo/pull/352) — merged:** Added 17 Vitest tests for SVG graph rendering, covering axes, themes, XML escaping, invalid equations, and discontinuous domains. Verified against the full 810-test unit suite.

## Experience

**Technical Lead & Full-Stack Software Engineer @ [ShapeNXT](https://shapenxt.com)**  
Jul 2026 – Present · Remote

- Shipped features across the company website, [LMS](https://learn.shapenxt.com), and internal CRM using Next.js, TypeScript, PostgreSQL, and MongoDB.
- Enabled LMS content authoring and publishing without engineering support; rebuilt the marketing platform and automated deployment pipelines.
- Led production database migrations to maintain schema consistency and data integrity; currently rebuilding the internal HRMS.

## Technical Deep Dive

- **1,013 req/s in Event Booking:** Increasing server workers from 4 to 33 improved throughput by **394%** and reduced **p95 latency from 3,100ms to 44ms**. Local Locust spike test: 500 simulated users, PostgreSQL + Redis, 90-second configured duration. [Results and reproduction steps](https://github.com/Souma061/Event-Booking-Service#load-test--scalability-report).
- **Zero reported booking-race failures:** **46,576 booking-race requests** across that test run with **0 reported race failures**.
- **Search and crawling:** Built an asynchronous multi-worker BFS crawler with robots.txt compliance, rate limiting, FTS5 inverted indexing, and Okapi BM25 relevance scoring.
- **Transactional Kafka outbox:** Implemented PostgreSQL outbox publishing with Redis caching and spillover handling for 1,000+ queue overflows.
- **Non-blocking authentication:** Moved CPU-intensive bcrypt hashing to thread executors with `run_in_executor` to avoid blocking the event loop.

## Core Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

## Currently Learning

- Distributed tracing with OpenTelemetry and Jaeger for Kafka microservices.
- System design patterns for rate limiting, consensus, distributed caching, and sharding.
