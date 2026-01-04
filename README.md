

# 💳 Distributed Payment Wallet System

### Paytm / Uber Wallet – Distributed Systems Clone

## 📌 Overview

This project is a **distributed wallet system** inspired by real-world payment platforms like **Paytm / Uber Wallet**.
It demonstrates how **financial-grade transactions** are handled in a **microservices architecture**, focusing on **consistency, fault tolerance, scalability, and resiliency**.

The system supports:

* Wallet balance management
* Money transfers between users
* Failure handling and rollbacks
* High-concurrency transaction safety
* Horizontal scalability using sharding

This project is designed to **mirror real industry payment systems**, not a toy CRUD application.

---

## 🎯 Key Objectives

* Understand **distributed transactions** in financial systems
* Implement **SAGA pattern** instead of risky 2PC
* Handle **double-spending, retries, idempotency**
* Design **scalable wallet storage using sharding**
* Apply **event-driven architecture** with eventual consistency
* Simulate **real-world failure scenarios**

---

## 🏗️ System Architecture

### High-Level Components

* **Wallet Service** – balance management
* **Transaction Service** – money transfer logic
* **Saga Orchestrator / Choreography**
* **Event Queue (Kafka / Mock Queue)**
* **Shard Router**
* **Analytics / Rewards (Eventually Consistent)**

```
Client
  ↓
API Gateway
  ↓
Wallet Service  ←→ Transaction Service
  ↓
Saga Orchestrator / Events
  ↓
Shard-based Database
```

---

## 🔹 Core Features

### 1️⃣ Distributed Transactions

* Atomic wallet operations: **add, deduct, transfer**
* Handles **concurrent transactions safely**
* Prevents **double spending**
* Uses **idempotency keys** to avoid duplicate processing

---

### 2️⃣ ACID vs BASE Trade-offs

* **Immediate Consistency** for wallet balances
* **Eventual Consistency** for analytics, rewards, history
* Realistic handling of **partial failures**

---

### 3️⃣ SAGA Pattern Implementation

#### Supported Approaches:

* **Saga Orchestration**

  * Central orchestrator controls transaction steps
* **Saga Choreography**

  * Services react to events and trigger next actions

#### Failure Handling:

* Automatic **compensation transactions**
* Rollback when failures occur mid-flow

---

### 4️⃣ Sharding for Scalability

* **User-ID based sharding**
* **Modular / Range-based shard logic**
* Metadata-driven shard resolution
* Optimized shard lookups for performance

---

### 5️⃣ Consistency Strategy

| Use Case               | Consistency |
| ---------------------- | ----------- |
| Wallet Balance Updates | Immediate   |
| Transfers              | Strong      |
| Analytics              | Eventual    |
| Rewards                | Eventual    |

* Outbox pattern for reliable event publishing
* Event logs via Kafka or mock queue

---

## 🧪 Testing & Simulations

* Multi-step **SAGA rollback simulations**
* Concurrent money transfer testing
* Failure injection (service down, timeout)
* Balance anomaly detection
* Mock Kafka event testing

---

## 🛠️ Tech Stack

| Layer        | Technology                        |
| ------------ | --------------------------------- |
| Backend      | Java, Spring Boot                 |
| Architecture | Microservices                     |
| Transactions | SAGA Pattern                      |
| Database     | High-consistency DB (Shard-based) |
| Messaging    | Kafka / Mock Queue                |
| API          | REST                              |
| Testing      | JUnit, Integration Tests          |

---

## 📚 Learning Outcomes

* Apply **distributed transaction techniques** used in fintech
* Design **resilient microservices**
* Understand **SAGA, sharding, idempotency**
* Handle **concurrency edge cases**
* Build systems aligned with **real production constraints**

---

## 🚀 Why This Project Matters

✅ Not a CRUD app
✅ Mirrors real payment systems
✅ Strong backend + system design focus
✅ Ideal for **backend / distributed systems roles**
✅ Excellent discussion project for interviews

---

## 📈 Future Enhancements

* Authentication & Authorization (JWT / OAuth)
* Rate limiting & fraud detection
* Blockchain-backed ledger (optional)
* Multi-currency support
* Cloud deployment (AWS)

---

## 👤 Author

**Asmit Kumar Singh**
📧 [asmit.kumarsingh.cse26@heritageit.edu.in](mailto:asmit.kumarsingh.cse26@heritageit.edu.in)
📞 +91 6207668570
