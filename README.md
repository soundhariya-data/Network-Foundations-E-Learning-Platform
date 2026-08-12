# 🎓 E-Learning Platform – Network Foundations

## 📌 Project Overview

This project demonstrates how an **E-Learning Platform** communicates over a network and how modern networking and application architecture concepts work together.

The platform allows students to log in, access courses, participate in live classes, and receive notifications when new lessons are published.

## 🏗️ Architecture

The platform is divided into three main services:

* **User Service** – Manages students, instructors, and authentication.
* **Course Service** – Manages courses, lessons, and course content.
* **Notification Service** – Sends alerts and notifications to students.

```text
                         E-LEARNING PLATFORM
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
    User Service            Course Service        Notification Service
          │                       │                       │
          │                       │                       │
       Login                  Courses/Lessons          Alerts
          │                       │                       │
          └─────────── HTTPS ─────┘                       │
                                  │                       │
                                  └── New Lesson Event ──►│
                                                          │
                                                          ▼
                                                   Enrolled Students
```

## 🌐 Networking Concepts

### TCP/IP

TCP provides reliable communication, while IP handles addressing and routing of packets between the student's device and the server.

**Example flow:**

```text
Student Device → Internet → Router → E-Learning Server
```

### HTTP / HTTPS

* **HTTP** – Used for basic request-response communication.
* **HTTPS** – Used for secure communication using TLS.

Example:

```text
Student → HTTPS → E-Learning Server
```

HTTPS protects sensitive information such as login credentials and course data.

### WebSocket

WebSocket provides **real-time, two-way communication**.

It can be used for:

* Live classroom updates
* Real-time notifications
* Chat functionality

```text
Student ◄──── WebSocket Connection ────► Server
```

### gRPC

gRPC is used for efficient **service-to-service communication**.

Example:

```text
Course Service ── gRPC ──► User Service
```

The Course Service could use gRPC to check whether a student is enrolled in a particular course.

## 🔐 Secure Communication

### TLS

TLS protects data exchanged between the student's device and the server.

During the TLS handshake, the server presents a **TLS certificate**, which the browser verifies before establishing a secure connection.

```text
Browser → Server
           │
           ▼
      TLS Certificate
           │
           ▼
     Certificate Check
           │
           ▼
     Secure Connection 🔒
```

### VPN

A VPN can allow employees to securely access internal company systems when working outside the office.

```text
Employee → Encrypted VPN Tunnel → Internet → Company Network → Internal Systems
```

## ⚡ Latency and Throughput

The project also demonstrates the difference between:

* **Latency** – Time taken for data to travel from one point to another.
* **Throughput** – Amount of data transferred in a given period.

For example, a **5-second delay in live classroom updates** is mainly a latency problem.

Possible improvements include:

1. Using WebSocket for real-time communication.
2. Reducing server and network processing delays.

## 🏢 Distributed System

The platform is a **distributed system** because multiple independent services work together over a network.

```text
User Service
      │
      ├──── Network Communication ────┐
      │                               │
Course Service ───────────────────────┤
                                      ▼
                              Notification Service
```

Each service has its own responsibility and can potentially be developed, deployed, and scaled independently.

## 📢 Event-Driven Architecture

When an instructor publishes a new lesson, the Course Service generates an event.

```text
Instructor
     │
     ▼
Course Service
     │
     ▼
"New Lesson Published"
     │
     ▼
Notification Service
     │
     ▼
Enrolled Students
```

This is an example of **event-driven architecture** because an event triggers an action in another service.

## 🎯 Concepts Covered

* TCP/IP
* TCP 3-way handshake
* IP addressing and routing
* HTTP and HTTPS
* TLS certificates
* WebSocket
* gRPC
* Latency
* Throughput
* VPN
* Distributed systems
* Event-driven architecture
* Microservices

## 📚 Learning Objective

The goal of this project is to understand how a modern application communicates across a network and how different protocols and architectural patterns are selected based on the communication requirement.


