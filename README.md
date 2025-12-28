# Distributed Microservices Backend System

## Overview
A production-style distributed backend system built using microservices architecture. The project demonstrates service discovery, API gateway routing, containerized deployment, and performance optimization using Redis caching.

## Architecture
- API Gateway (single entry point)
- Service Registry (Eureka)
- Independent business services
- Redis caching layer
- Docker-based orchestration

## Services
| Service | Description |
|-------|-------------|
| API Gateway | Routes external requests |
| Service Registry | Dynamic service discovery |
| User Service | User management |
| Product Service | Product catalog with Redis caching |
| Order Service | Order processing |
| Inventory Service | Stock management |
| Notification Service | Async notifications |

## Tech Stack
- Java, Spring Boot
- Spring Cloud (Gateway, Eureka)
- Redis
- Docker & Docker Compose
- Maven

## Key Engineering Features
- Distributed microservices architecture
- Service discovery & dynamic routing
- Redis-based caching to reduce DB latency
- Containerized deployment using Docker Compose
- Fault-tolerant service communication

## How to Run
```bash
docker compose up --build
 
## Running Proof
The system runs locally using Docker Compose and registers all services
dynamically via Eureka.

Verified components:
- All services register with Eureka
- API Gateway routes requests dynamically
- Redis caching reduces response latency
- Services communicate reliably under Docker orchestration


## Engineering Decisions
- Used API Gateway to centralize routing and avoid tight coupling.
- Enabled service discovery to allow independent service scaling.
- Added Redis caching to optimize high-read endpoints.
- Used Docker Compose for reproducible local deployments.
