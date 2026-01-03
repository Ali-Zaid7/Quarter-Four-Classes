
## Concepts of Cloud-Native AI

### **Resilience**

Ability of a system to **detect, handle, and recover from failures** without complete shutdown.
Resilience is considered **during infrastructure and architecture design**, not after failure.

---

### **Scalability**

Ability of a system to **handle increased load** by scaling resources (horizontal or vertical).

---

### **Circuit Breaker**

A design pattern that **stops requests to a failing service** to prevent cascading failures.

---

### **Load Balancer**

Distributes incoming requests across **multiple service instances** to improve performance and availability.

---

### **Fail Fast**

Stop execution immediately when a failure is **detected or expected**, instead of wasting resources.

---

### **Fallback**

An **alternative response or action** when the main service is unavailable
(e.g., cached response, refund service, graceful error).

---

### **Transaction**

A **complete business process** consisting of multiple steps that should succeed or fail as a unit.

---

### **Rollback**

Reverting the system to a **previous consistent state** when a transaction fails.

---

### **Team Velocity**

The **speed at which a team delivers work**, usually measured per sprint or iteration.

---

### **Connection Pool (Limit Full)**

A fixed number of **reusable database connections** shared among services to avoid overload.

---

## Architecture Concepts

### **Microservices Architecture**

An approach where each service:

* Has its **own codebase**
* Is **independently deployable**
* Handles a **specific business capability**

---

### **Monolithic Architecture**

An approach where the entire application:

* Is built as **one codebase**
* Has tightly coupled components
* Is deployed as a **single unit**

---

### **Architecture**

Architecture is **never fixed**.
It evolves with **scale, business needs, and constraints**.

---

### **Python Services**

Python services are often **module-based**, but **can evolve** with architecture changes.

---

## Transaction Example: E-commerce Website

1. Client initiates **Add to Cart**
2. Checkout starts
3. Payment processing
4. Order status → Shipment
5. If failure occurs → **Fail Fast**
6. **Fallback**: Refund service is triggered on failed transaction

---

## Application Layers

* **Presentation Tier** → Frontend
* **Logic Tier** → Backend / Server
* **Data Tier** → Database

---

### **PostgreSQL**

A relational **Database Management System (DBMS)**.

---

### **Neon**

A **cloud-hosted PostgreSQL platform** providing serverless database infrastructure.

---

### **Microservices & Databases**

Each microservice should **own its database**.
Services must **not directly access another service’s database**.

---

### **Architecture Rule**

Prevent **chain reactions** so that one failure does not crash the entire system.

---

## Communication Patterns

### **Orchestrator (Upstream)**

A central service that **controls the workflow** and calls other services
→ **Synchronous communication**

Orchestrator = Backend service where workflow logic is written.

---

### **Upstream**

The service that **initiates a request and waits** for completion.

---

### **Downstream**

The service that **receives and processes** the request from upstream.

---

### **Monolithic Modular**

Single database with **logical separation** of modules, but still tightly coupled.

---

### **Choreography**

Services communicate via **events**, not direct calls
→ **Asynchronous communication**

---

### **Event Broker**

A system that **receives events and forwards them** to interested services
(e.g., Kafka, RabbitMQ).

---

### **API Calling**

API calls are usually **synchronous**.
Failure in a critical API can **impact the whole request flow**.

---

## Consistency Models

### **Highly Consistent**

All users see **the same data immediately** after a write.

---

### **Eventually Consistent**

Data becomes consistent **over time**, not immediately.

---

## Container Concepts

### **Metadata Spec**

Defines **how an image is built** (Dockerfile, image configuration).

---

### **Runtime Spec**

Defines **how a container runs** (CPU, memory, ports, environment).

---

### **Container**

An **isolated runtime environment** that packages application code and dependencies.

* Isolation is **logical**, not physical
* Uses host OS kernel

---

### **Container Networking**

Mapping ports to expose container services to the outside world.

Example:

```
0.0.0.0:5432 → 5433/tcp (Docker isolated environment)
```

### **Browser (Client System)**

The user’s browser interacts with the system through exposed services.

---



---

## Real Workflow Scenario: Cloud-Native E-Commerce System

A user opens the **browser (Presentation Tier)** and clicks **Add to Cart**.
The request reaches the **Backend (Logic Tier)**, which acts as the **Orchestrator (Upstream)** and starts a **transaction**.

The request is sent through a **Load Balancer**, which distributes traffic across multiple **microservices** to ensure **scalability**.

The **Cart Service** calls the **Inventory Service (Downstream)** using a **synchronous API call**. If the Inventory Service becomes slow, the **Circuit Breaker** detects failure and triggers **Fail Fast** to avoid wasting resources.

When the circuit is open, a **Fallback** response is returned, informing the user that the item is temporarily unavailable.

During checkout, the **Payment Service** uses a **connection pool** to safely connect to its own **PostgreSQL database** hosted on **Neon**. Each microservice owns its database to prevent **chain reactions**.

If payment fails, the system performs a **Rollback** to maintain **high consistency** for financial data.

After successful payment, an **event** is published to an **Event Broker**.
The **Shipment Service** and **Notification Service** consume the event asynchronously using **choreography**, achieving **eventual consistency**.

All services run inside **containers**, each with its own **runtime spec**, built from an **image (metadata spec)**. Containers are logically isolated and exposed using **port mapping**.

The overall system remains **resilient**, failures are contained, and the **team velocity** stays high because each service is developed and deployed independently.

---
