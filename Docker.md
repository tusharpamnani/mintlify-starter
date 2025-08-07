# 🐳 Docker Lab Manual

*Beginner to Real‑World Project with Rust + Next.js CRUD*

---

## 📌 Lab Overview

This lab will take you from **zero Docker knowledge** to running a **full-stack CRUD application** with:

* **Backend:** Rust (Axum framework)
* **Frontend:** Next.js (React-based)
* **Database:** PostgreSQL
* **Orchestration:** Docker Compose

You will learn:

1. What Docker is and why we use it.
2. Installing Docker & Docker Compose.
3. Understanding images, containers, volumes, and networks.
4. Running simple Docker containers.
5. Building your own Docker images.
6. Creating a multi-container application (Rust + Next.js + Postgres).
7. Testing CRUD operations in your application.

Estimated duration: **6–8 hours** (including coding).

---

## 🟢 Part 1: Introduction to Docker

### 🔹 1.1 The Problem Without Docker

Imagine you build a Rust web API on your laptop.

* On your laptop: Works fine.
* On your friend’s laptop: Fails (missing Rust, Postgres not installed, Node.js mismatch).
* On server: Fails again (different OS).

### 🔹 1.2 Solution: Docker

Docker packages your app **and all its dependencies** into a *container* that runs the same everywhere.

💡 Analogy:

* **Container** = Tiffin box with everything you need for lunch.
* **Image** = Recipe to prepare that lunch.
* **Docker Engine** = Kitchen where the lunch is cooked.

---

## 🟢 Part 2: Installing Docker

### 🔹 2.1 On Windows/Mac

* Download [Docker Desktop](https://www.docker.com/products/docker-desktop/).
* Install with default settings.
* Open Docker Desktop and ensure it’s running.

### 🔹 2.2 On Linux

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```

**Optional (avoid sudo every time):**

```bash
sudo usermod -aG docker $USER
```

Log out & back in.

### 🔹 2.3 Verify Installation

```bash
docker --version
```

Expected output (example):

```
Docker version 24.0.5, build ced0996
```

Test run:

```bash
docker run hello-world
```

You should see:

```
Hello from Docker!
```

---

## 🟢 Part 3: Docker Basics

### 🔹 3.1 Checking Docker Images

```bash
docker images
```

Expected:

```
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
hello-world  latest    e7c70bb24b15   2 weeks ago   13kB
```

### 🔹 3.2 Running a Container

```bash
docker run -it ubuntu bash
```

Inside container:

```bash
ls
```

Exit:

```bash
exit
```

### 🔹 3.3 Managing Containers

```bash
docker ps -a         # Show all containers
docker stop <id>     # Stop container
docker rm <id>       # Remove container
```

---

## 🟢 Part 4: Writing Your First Dockerfile

**Dockerfile:**

```dockerfile
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y curl
CMD ["echo", "Hello from my first Dockerfile"]
```

Build:

```bash
docker build -t hello-docker .
```

Run:

```bash
docker run hello-docker
```

Output:

```
Hello from my first Dockerfile
```

---

## 🟢 Part 5: Volumes and Networking

### 🔹 5.1 Volumes (Persistent Storage)

```bash
docker volume create crud_data
docker volume ls
```

### 🔹 5.2 Networking

```bash
docker network create crud_net
docker network ls
```

---

## 🟢 Part 6: Real-World Project — Rust + Next.js CRUD

Now, we’ll build a real app.

### 🔹 6.1 Project Layout

```
crud-app/
│── backend/        # Rust API
│── frontend/       # Next.js app
│── docker-compose.yml
```

---

### 🔹 6.2 Backend (Rust + Axum)

#### backend/Cargo.toml

```toml
[package]
name = "backend"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.6"
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
sqlx = { version = "0.7", features = ["postgres", "runtime-tokio-rustls"] }
```

#### backend/src/main.rs

```rust
use axum::{routing::get, Router};
use std::net::SocketAddr;

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(|| async { "Hello from Rust backend!" }));

    let addr = SocketAddr::from(([0, 0, 0, 0], 8000));
    println!("Backend running on {}", addr);
    axum::Server::bind(&addr)
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```

#### backend/Dockerfile

```dockerfile
FROM rust:1.72 as builder
WORKDIR /usr/src/app
COPY . .
RUN cargo build --release

FROM debian:buster-slim
COPY --from=builder /usr/src/app/target/release/backend /usr/local/bin/backend
CMD ["backend"]
```

---

### 🔹 6.3 Frontend (Next.js)

```bash
npx create-next-app@latest frontend
```

Edit **frontend/pages/index.js**:

```js
import { useEffect, useState } from "react";

export default function Home() {
  const [message, setMessage] = useState("Loading...");

  useEffect(() => {
    fetch("http://localhost:8000/")
      .then(res => res.text())
      .then(setMessage);
  }, []);

  return (
    <div>
      <h1>Rust + Next.js CRUD</h1>
      <p>{message}</p>
    </div>
  );
}
```

#### frontend/Dockerfile

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

---

### 🔹 6.4 Docker Compose

**docker-compose.yml**

```yaml
version: "3.9"
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: cruddb
    volumes:
      - crud_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgres://admin:secret@db:5432/cruddb
    depends_on:
      - db
    ports:
      - "8000:8000"

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  crud_data:
```

---

### 🔹 6.5 Running the App

```bash
docker-compose up --build
```

* **Frontend:** [http://localhost:3000](http://localhost:3000)
* **Backend API:** [http://localhost:8000](http://localhost:8000)
* **Database:** internal container

---

## 🟢 Part 7: Testing CRUD

1. Visit frontend → should display backend message.
2. Extend backend with CRUD endpoints (users).
3. Use `fetch` in Next.js frontend to call backend APIs.
4. Verify database updates.

---

## 🟢 Part 8: Cleanup

```bash
docker-compose down -v
```

This removes containers, networks, and volumes.

---

## 🟢 Part 9: Extra Challenges

* Add Redis cache as a service.
* Mount local code with volumes for hot-reload.
* Deploy on cloud (AWS, GCP, DigitalOcean).

---

⚡ With this manual, a student can go from *never used Docker* → *deploying a working Rust + Next.js CRUD stack*.

