---
layout: page
permalink: /projects/
hide_title: true
---

## Featured Engineering Projects

A collection of practical backend engineering work and learning projects focused on **distributed systems**, **payments architecture**, **reliability improvements**, and **scalable microservices design**.  
Most of these are inspired by real-world problems I’ve worked on in **fintech** and **high-volume transaction systems**.

---

## Payment Workflow Orchestration Platform

A multi-service payment platform built with Java, Spring Boot, Kafka, PostgreSQL and Docker. It is a personal project: bank, card and wallet providers are simulated.

**The problem:** one payment has to pass through several services, and it must stay traceable and safe to retry when a step fails.

**How a payment flows:** validation → risk check → routing → currency conversion (if needed) → provider → ledger

**Key design decisions**

- **Central orchestrator:** one service owns the payment state and records every step, so a failed payment is easy to trace
- **Idempotency keys:** a repeated request is rejected instead of creating a second payment
- **Provider adapters:** each provider sits behind the same interface, with a fallback provider when the first is unavailable
- **Double-entry ledger:** every completed payment is recorded as a matching debit and credit
- **Kafka for results:** payment events, audit logs and notification requests are published without slowing the main flow
- **One database per stateful service:** each service owns its own data

[Read the architecture article](/architecture/global-payment-workflow-orchestration/) · [GitHub Repository: payment-workflow-orchestration](https://github.com/SanjaiRamesh/fintech-architecture/tree/main/payment-workflow-orchestration) · [Design trade-offs](https://github.com/SanjaiRamesh/fintech-architecture/blob/main/payment-workflow-orchestration/docs/06-trade-offs.md) · [Sequence diagrams](https://github.com/SanjaiRamesh/fintech-architecture/blob/main/payment-workflow-orchestration/lld/05-sequence-diagrams.md)

---

## Distributed Systems Design

Small, focused implementations and design notes for common distributed system building blocks.

- **Circuit breaker:** a Spring Cloud Gateway demo using Resilience4j, plus a hand-written breaker with closed, open and half-open states
- **Caching:** LRU, LFU and time-limited caches in Java
- **URL shortener:** design notes covering requirements, API, data model and redirects

[GitHub Repository: distributed-systems-design](https://github.com/SanjaiRamesh/distributed-systems-design)

---

## Java Design Patterns

Design patterns in Java, using banking and payment examples.

- **Creational:** Singleton, Factory, Abstract Factory, Builder, Prototype
- **Behavioral:** Strategy
- **Structural:** Decorator

[GitHub Repository: java-design-patterns](https://github.com/SanjaiRamesh/java-design-patterns)

---

## Practical Backend Problems

Machine-coding style problems based on typical backend scenarios, written in plain Java.

- **Rate limiter:** fixed window and sliding window, per user
- **Circuit breaker:** count-based, sliding window and per-user versions
- **Wallet:** credit, debit and transfers between currency balances
- **Transaction log processing:** balances per user, with duplicate and invalid entries reported
- **Input parsing and normalization:** structured feeds and company names

[GitHub Repository: practical-system-thinking](https://github.com/SanjaiRamesh/practical-system-thinking)

---

## Data Structures & Algorithms

Java solutions grouped by pattern, including sliding window, prefix sum, two pointers, hashing, monotonic stack and linked lists.

[GitHub Repository: java-data-structures-algorithms](https://github.com/SanjaiRamesh/java-data-structures-algorithms)

---

## Platform Engineering Initiatives

### CI/CD & Deployment Modernization Concepts

Notes and examples based on **CI/CD improvements** I have worked on, especially around improving **release confidence** and reducing manual deployment effort.

Examples include:

- **CI/CD pipeline** structure ideas
- **Blue-green deployment** concept
- **Canary deployment** approach
- **Release safety** improvements
- **Deployment automation** practices

Tools referenced:

- **Jenkins**
- **Spinnaker**
- **Git workflows**
- **Container-based deployment**

---

## Cloud-Native Microservices

Examples of **microservice architecture** approaches commonly used in **cloud environments**.

Focus is on structuring services in a way that supports **scalability**, **resilience**, and easier maintenance.

**Key areas**

- **Spring Boot microservices** structure
- **Kubernetes deployment** considerations
- **AWS infrastructure** patterns
- **Observability integration**
- **Resilience patterns** for distributed services

Technologies referenced:

- **Java**
- **Spring Boot**
- **Kafka**
- **Docker**
- **Kubernetes**
- **AWS**

---

## Ongoing Work

I continue to gradually add more practical notes and examples based on topics I work on or explore:

- **system design** examples
- **architecture decision** notes
- **performance improvement** learnings
- **observability approaches**
- **microservice migration** learnings

---

For deeper architecture walkthroughs, see the **Architecture** section.