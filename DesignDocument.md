# Design Document
**Project:** Smart Energy Canarias
**Status:** Final
**Last Updated:** 2025-11-11

## 1. Introduction
This document outlines the architectural decisions, trade-offs, and rationale behind the design of the Smart Energy Canarias platform. It explains why specific technologies were chosen over others to meet the requirements of real-time energy monitoring and forecasting.

---

## 2. Architecture Overview
We adopted a **Microservices-based architecture** rather than a Monolith.
* **Reasoning:** This allows the AI Engine to scale independently from the basic API. If the heavy AI processing slows down, it does not block the user from logging into the mobile app.

---

## 3. Key Technical Decisions

### 3.1. Programming Language: Python vs. Java
**Decision:** Use **Python** for the Backend and AI Engine.
* **Why:** While Java is robust and was considered for the Android integration, Python provides the richest ecosystem for Data Science (TensorFlow, Pandas). Using Python for both the API (Flask) and the Model allows seamless sharing of data structures without complex serialization overhead.
* **Alternative:** A Java Backend (Spring Boot) was considered but rejected because integrating TensorFlow models in Java is more complex and less documented.

### 3.2. IoT Protocol: MQTT vs. HTTP
**Decision:** Use **MQTT** for sensor communication.
* **Why:** Energy sensors are often low-power devices on unstable Wi-Fi networks. MQTT is lighter than HTTP, maintains a persistent connection, and handles network drops better (QoS levels).
* **Alternative:** HTTP REST hooks were rejected because the overhead of opening a new connection for every second of data was too high for the sensors.

### 3.3. Database: PostgreSQL vs. MongoDB
**Decision:** Use **PostgreSQL** (TimescaleDB extension).
* **Why:** Energy data is highly structured (timestamp, value, unit). Relational databases ensure data integrity.
* **Alternative:** MongoDB (NoSQL) was considered for flexibility, but consistency in financial/energy calculations is critical, making SQL the safer choice.

---

## 4. AI Model Selection
**Decision:** **LSTM (Long Short-Term Memory)** Neural Networks.
* **Why:** Energy consumption is a time-series problem where "context" matters (e.g., consumption at 8 PM depends on what happened at 7 PM). LSTM networks are specifically designed to remember long-term dependencies in sequence data.
* **Alternative:** Simple Linear Regression was tested in the Alpha phase but failed to capture complex non-linear patterns like weekends or holidays.

---

## 5. Security Design
* **Token-Based Auth (JWT):** We chose stateless JWTs so the server doesn't need to store session data in memory, allowing for easy horizontal scaling.
* **Encryption:** All sensor data is encrypted in transit using TLS 1.2 to prevent "Man-in-the-Middle" attacks on the smart meter network.