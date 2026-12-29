<p align="center">
  <img src="images/architecture-diagram.png" alt="Microservices Architecture" width="800"/>
</p>

<h1 align="center">Spring Boot Microservices Architecture</h1>

<p align="center">
   First hands-on microservices project built with Spring Boot
</p>

---

## Project Overview

This project is my **first complete Spring Boot microservices application**, built as part of a learning journey to understand **real-world microservices architecture**.

The system demonstrates:
- Service discovery
- API Gateway
- Secure authentication
- Synchronous & asynchronous communication
- Observability & monitoring
- Full Docker-based deployment

---

## Microservices

| Service | Description |
|-------|------------|
| API Gateway | Entry point for all client requests |
| Discovery Server | Service registry using Eureka |
| Product Service | Product catalog management |
| Order Service | Order creation and processing |
| Inventory Service | Stock availability check |
| Notification Service | Sends notifications after order placement |

---

## Databases

| Service | Database |
|-------|----------|
| Product Service | MongoDB |
| Order Service | MySQL |
| Inventory Service | MySQL |

---

## Security

- **Keycloak** for Authentication & Authorization
- OAuth2 / OpenID Connect
- Centralized security via API Gateway

---

## Communication

- **Synchronous:** REST (Order <-> Inventory)
- **Asynchronous:** Kafka (Order -> Notification)

---

## Observability & Monitoring

- **Zipkin** – Distributed tracing
- **Prometheus** – Metrics collection
- **Grafana** – Dashboards and visualization

<p align="center">
  <img src="images/zipkin-trace.png" width="600"/>
</p>

<p align="center">
  <img src="images/promethus-targets.png" width="600"/>
</p>

<p align="center">
  <img src="images/grafana-dashboard.png" width="600"/>
</p>

---

## Docker & Deployment

- Dockerized using **Jib**
- Images published to **Docker Hub**
- Orchestrated using **Docker Compose**
- All services run in a single Docker network

---

## ▶️ How to Run the Project

```bash
docker compose up -d
```

---

## Services will be available at

| Tool | URL |
|------|-----|
| API Gateway | http://localhost:8087 |
| Eureka | http://localhost:8761 |
| Keycloak | http://localhost:8181 |
| Zipkin | http://localhost:9411 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

---

## Testing

- APIs tested using **Postman**
- Order flow validation:
  - Order placed successfully
  - Inventory checked
  - Notification received via **Kafka**

---

## Learning Outcome

This project helped me understand:
- How microservices interact in real systems
- Service discovery and API Gateway patterns
- Event-driven architecture with Kafka
- Observability using tracing and metrics
- Docker-based microservices deployment

This is my **first microservices project**, and I am continuously learning and improving.

Feedback and suggestions are very welcome!

---
## Screenshots & Images Usage Policy

All screenshots and images in this repository are the exclusive property of **Hiba**.

- Unauthorized use, reproduction, modification, or distribution of these images is strictly prohibited.

- These images may be viewed for educational or demonstration purposes only.

If you wish to reuse any image, **explicit permission is required**.

## Tech Stack

- Java 21
- Spring Boot & Spring Cloud
- Eureka Discovery
- Spring Cloud Gateway
- Kafka & Zookeeper
- Keycloak
- MySQL & MongoDB
- Docker & Docker Compose
- Prometheus, Grafana, Zipkin

---

## Author

**Hiba Sebban**  
Computer Science & Emerging Technologies Student  
Learning Microservices & Cloud-Native Architecture