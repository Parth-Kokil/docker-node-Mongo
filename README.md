# Docker-Node-Mongo

A lightweight full-stack demo application showcasing how to build and run a containerized Node.js application with MongoDB using Docker.

## Tech Stack

- Frontend: HTML, CSS, Vanilla JavaScript
- Backend: Node.js + Express
- Database: MongoDB
- Database UI: Mongo Express
- Containerization: Docker & Docker Compose

---

## Project Overview

This project demonstrates:

- Running MongoDB in Docker
- Connecting a Node.js application to MongoDB
- Managing MongoDB visually using Mongo Express
- Container networking with Docker
- Multi-service orchestration using Docker Compose

---

## Architecture

```text
Browser
   │
   ▼
Node.js Application (Port 3000)
   │
   ▼
MongoDB (Port 27017)
   │
   ▼
Mongo Express UI (Port 8081/8080)
```

---

# Running the Application with Docker

## 1. Create a Docker Network

```bash
docker network create mongo-network
```

---

## 2. Start MongoDB Container

```bash
docker run -d \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb \
  --net mongo-network \
  mongo
```

---

## 3. Start Mongo Express

```bash
docker run -d \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  --name mongo-express \
  --net mongo-network \
  mongo-express
```

---

## 4. Access Mongo Express

Open in browser:

```text
http://localhost:8081
```

Default Login Credentials:

```text
Username: admin
Password: pass
```

---

## 5. Create Database & Collection

Inside Mongo Express:

- Create Database: `user-account`
- Create Collection: `users`

---

## 6. Start the Node.js Application

Navigate to the application directory:

```bash
npm install
node server.js
```

---

## 7. Access the Application

Open in browser:

```text
http://localhost:3000
```

---

# Running with Docker Compose

## Start Services

```bash
docker compose up -d
```

---

## Access Mongo Express

```text
http://localhost:8080
```

---

## Create Database & Collection

Using Mongo Express:

- Database: `my-db`
- Collection: `users`

---

## Start Node.js Server

```bash
npm install
node server.js
```

---

## Access the Application

```text
http://localhost:3000
```

---

# Build Docker Image for Application

```bash
docker build -t my-app:1.0 .
```

---

# Useful Docker Commands

## View Running Containers

```bash
docker ps
```

## View Container Logs

```bash
docker logs <container-name>
```

## Stop Containers

```bash
docker stop mongodb mongo-express
```

## Remove Containers

```bash
docker rm mongodb mongo-express
```

---

# Project Structure

```text
DOCKER-NODE-MONGO/
│
├── app/
│   ├── server.js
│   ├── package.json
│   └── public/
│
├── docker-compose.yaml
├── Dockerfile
└── README.md
```

---

# Learning Objectives

This project is useful for understanding:

- Docker container basics
- Docker networking
- MongoDB integration with Node.js
- Service orchestration using Docker Compose
- Building portable development environments

---

# Author

Parth

---
