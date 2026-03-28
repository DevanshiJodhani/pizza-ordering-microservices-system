# 🍕 Pizza Ordering Microservices System

![Node.js](https://img.shields.io/badge/Node.js-Backend-green)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue)
![Kafka](https://img.shields.io/badge/Event--Driven-Kafka-black)
![Docker](https://img.shields.io/badge/Container-Docker-blue)
![Kong](https://img.shields.io/badge/API--Gateway-Kong-purple)
![Stripe](https://img.shields.io/badge/Payments-Stripe-orange)

A distributed **event-driven pizza ordering system** built using microservices architecture.  
The system handles authentication, catalog management, order processing, payments, real-time updates, and notifications in a scalable and loosely coupled manner.

---

## 🚀 Overview

This project demonstrates how modern backend systems are designed using:

- Microservices architecture
- API Gateway pattern (Kong)
- Event-driven communication (Kafka)
- Real-time updates using WebSockets

Each service is independently deployable and communicates through events, ensuring scalability and fault isolation.

---

## 📸 Application Preview

| Client UI                                   | Admin UI                                       |
| ------------------------------------------- | ---------------------------------------------- |
| ![Client UI](./images/client-home.png) | ![Admin UI](./images/admin-dashboard.png) |

---

## 🧱 Architecture

![Architecture Diagram](./images/diagram.png)

---

## 🔑 Architecture Highlights

- Both **Client UI** and **Admin UI** communicate through **Kong API Gateway**
- **Auth Service** uses PostgreSQL
- **Order & Catalog Services** use MongoDB
- **Notification & WebSocket Services** are stateless (no DB)
- **Kafka** acts as the central event bus
- **WebSocket Service** connects with Kafka and Admin UI
- **Notification Service** sends email alerts
- **Stripe Payment** is integrated inside Order Service using webhooks

---

## 🧩 Services

### 🔐 Auth Service

- Handles authentication and authorization
- Uses PostgreSQL for user data

### 📦 Catalog Service

- Manages pizza items, categories, pricing
- Uses MongoDB

### 🧾 Order Service

- Handles order creation and lifecycle
- Integrates Stripe payments
- Processes Stripe webhooks

### ⚡ WebSocket Service

- Enables real-time updates
- Connected with Kafka and Admin UI

### 🔔 Notification Service

- Consumes Kafka events
- Sends email notifications

---

## 🖥️ Frontend

### Client UI (Next.js)

- User-facing pizza ordering interface
- Browse menu, place orders, track status

### Admin UI (React + Vite + TypeScript)

- Manage catalog and system
- Receives real-time updates

---

## 🛠️ Tech Stack

### Backend

- Node.js
- TypeScript
- Kafka
- REST APIs

### Frontend

- Next.js
- React + Vite (TypeScript)

### Infrastructure

- Docker
- Kong API Gateway
- Stripe (Payments + Webhooks)

### Database

- PostgreSQL
- MongoDB

---

## 📦 Repository Structure

This repository acts as a **central documentation hub**.

| Service              | Repository                                                            |
| -------------------- | --------------------------------------------------------------------- |
| Auth Service         | [https://github.com/DevanshiJodhani/mernspace-c-auth-service]         |
| Catalog Service      | [https://github.com/DevanshiJodhani/mernspace-c-catalog-service]      |
| Order Service        | [https://github.com/DevanshiJodhani/mernspace-c-order-service]        |
| Notification Service | [https://github.com/DevanshiJodhani/mernspace-c-notification-service] |
| WebSocket Service    | [https://github.com/DevanshiJodhani/mernspace-c-ws-service]           |
| Client UI            | [https://github.com/DevanshiJodhani/mernspace-c-client-ui]            |
| Admin UI             | [https://github.com/DevanshiJodhani/mernspace-c-admin-ui]             |
| Kafka Broker         | [https://github.com/DevanshiJodhani/mernspace-c-kafka-broker]         |

---

## ⚙️ Running the Services

Each microservice is containerized using Docker and managed independently.

- Docker images and containers are created per service
- Services communicate via Kafka
- Kong API Gateway routes all external requests

> This repository is a central documentation hub.  
> Refer to individual service repositories for setup and execution details.
