# 🚖 Real-Time Rider Updates with Kafka

A simple **Kafka + Node.js** demo project that simulates real-time rider location updates (like Uber/Ola).  
This project shows how to use **Kafka producers and consumers** to stream, process, and consume events.

---

## 📌 Features
- **Producer** sends rider location updates to Kafka (`rider-updates` topic).
- **Consumer** (multiple groups) read from Kafka:
  - `user-1` → could be a live dashboard service.
  - `user-2` → could be an analytics storage service.
- Uses **KafkaJS** (Node.js client).
- Kafka and Zookeeper run via **Docker Compose**.

---

## 🛠️ Tech Stack
- [Apache Kafka](https://kafka.apache.org/)
- [KafkaJS](https://kafka.js.org/)
- Node.js (Express optional)
- Docker + Docker Compose

---

## 🚀 Getting Started

### 1️⃣ Clone this repository
```bash
git clone https://github.com/<your-username>/kafka-ride-tracker.git
cd kafka-ride-tracker
docker-compose up -d
docker ps
npm install
```
```bash
node producer.js
node consumer.js user-1
```

##  Architecture

This is how the system works:

- **Producer** → sends rider updates to Kafka (`rider-updates` topic).
- **Kafka** → stores and distributes messages.
- **Consumers** → read updates in real time.

![Kafka Architecture](./assets/Arch.png)
