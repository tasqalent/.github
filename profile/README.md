# TASQALENT | Where Tasks Meet Talent

TASQALENT is a microservices-based freelance marketplace inspired by platforms like Fiverr and Upwork.  
It connects clients with freelancers through gigs, real-time communication, and rich analytics, with a strong focus on scalability, observability, and clean architecture.

> Note: TASQALENT is currently under active development and not open for external contributions yet.

## High-level architecture

TASQALENT is built as a set of independently deployable services, running on Docker and Kubernetes (EKS) with RabbitMQ for asynchronous messaging and Elasticsearch/Kibana for observability.

Key ideas:

- **Microservices** → each core domain (auth, users, gigs, orders, chat, notifications, reviews, gateway) lives in its own service.
- **Event-driven** → services communicate via RabbitMQ for decoupled, reliable messaging.
- **Polyglot backend** → Go, Python (Flask), and TypeScript/Express.js, chosen per domain.
- **Cloud-native** → designed to run on AWS EKS with managed databases and monitoring.



## Services overview

Planned/implemented services include:

- **API Gateway (Go)** → entry point for web/mobile clients, routing, auth, and WebSocket support.
- **Authentication Service (TypeScript/Express.js)** → registration, login, JWT/OAuth, credential storage.
- **Users Service (TypeScript/Express.js)** → profiles, skills, followers, and caching via Redis.
- **Gig Service (TypeScript/Express.js)** → gig CRUD, search, filtering, and moderation.
- **Chat Service (Go)** → real-time messaging and chat history with Socket.IO.
- **Order Service (Go)** → order lifecycle, status updates, and real-time order events.
- **Review Service (Python/Flask)** → ratings, reviews, and review analytics.
- **Notification Service (Python/Flask + Celery)** → email/push/in-app notifications driven by events.
- **Infra / Observability** → Redis, MongoDB, MySQL, PostgreSQL, RabbitMQ, Elasticsearch, Kibana, and future Prometheus/Grafana.

Each service lives in its own repository under this organization, with shared libraries where appropriate.

## Shared components

To keep cross-cutting concerns consistent, TASQALENT uses shared libraries and infra:

- **Shared Node/Python/Go packages** → common types, queue names, logging config, and helpers.
- **Infra repo** → Docker Compose setup for local development (databases, RabbitMQ, Elasticsearch, Kibana, workers, etc.).

## Development status & contributions

TASQALENT is in an internal development phase:

- The core architecture and services are being built and iterated.
- Tooling, CI/CD, and coding standards are still being formalized.
- External contributions are **not accepted yet** while the foundation is being stabilized.

If you are interested in the project:

- You can **browse the public repositories** to see how each service is structured.
- You may use the ideas, patterns, or setups as inspiration for your own projects, respecting the license terms in each repo.

Contribution guidelines, issue templates, and a public roadmap will be published once the project is ready for community involvement.

## Contact

For questions about TASQALENT or potential future collaboration, you can reach us at:

**TASQALENT**
- Email: [tasqalent@gmail.com](mailto:tasqalent@gmail.com)
- LinkedIn: [linkedin.com/company/tasqalent](https://www.linkedin.com/company/tasqalent)

**Founder**
- Email: [youssef7931@gmail.com](mailto:youssef7931@gmail.com)
- LinkedIn: [linkedin.com/in/yousseftawakal](https://www.linkedin.com/in/yousseftawakal)
