# Go Microservices Portfolio Project

## 🚀 Overview

This repository contains a Go-based microservices system inspired by practical real-world architectures and content from the Udemy course *Working with Microservices in Go (Golang)*.  
In this project, a set of loosely-coupled services work together as a distributed application using REST APIs, RPC, gRPC, and message-based communication. :contentReference[oaicite:1]{index=1}

This project aims to showcase:
- Real microservices architecture using Go
- Inter-service communication using JSON, RPC, and gRPC
- Asynchronous messaging with AMQP (RabbitMQ)
- Deployment with Docker Swarm and Kubernetes
- Professional Git workflows

---

## 🧠 Key Concepts Implemented

### ∙ **Microservices Architecture**
Each service is:
- Small and single-purpose
- Loosely coupled
- Independently deployable
- Owned around a specific business capability

These traits reflect practical distributed system design rather than monolithic application structures. :contentReference[oaicite:2]{index=2}

### ∙ **Inter-Service Communication**
This project demonstrates multiple communication methods:
- REST API for standard client-server interaction
- Remote Procedure Calls (RPC)
- gRPC for high-performance service communication
- AMQP messaging using RabbitMQ

---

## 📦 Services Included

- **Front End Service** – a simple UI that interacts with backend services  
- **Authentication Service** – user auth backed by Postgres  
- **Logging Service** – centralized logs stored in MongoDB  
- **Listener Service** – consumes RabbitMQ messages and handles actions  
- **Broker Service** – optional unified entry point for clients  
- **Mail Service** – formats and sends emails from a message payload

These services demonstrate real features you’d find in a scalable real-world system. :contentReference[oaicite:3]{index=3}

---

## 🛠 Requirements

- Go 1.20+
- Docker & Docker Compose
- Optional: Kubernetes (minikube, Docker Desktop, etc.)

---

## 📥 Running the Project

To run locally with Docker:

```bash
docker compose up
```
or using make commands if provided:

```bash
Copy code
make up
Adjust based on your project structure.
```
## 🧪 Testing
Add your tests using:

```bash
Copy code
go test ./...
go test -race ./...
Ensure concurrent parts and integration points are tested.
```

## 📬 Contact
If you’d like to connect:

GitHub: https://github.com/YOUR_USERNAME

LinkedIn: (add link here)

##📚 Credits
This project was inspired by the Udemy course Working with Microservices in Go (Golang) by Trevor Sawler, covering building and deploying distributed microservices using Go, REST, gRPC, AMQP, Docker, and Kubernetes. 
Udemy