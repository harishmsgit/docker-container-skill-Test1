<<<<<<< HEAD
# Microservices-Task

## Overview
This document provides details on testing various services after running the `docker-compose` file. These services include User, Product, Order, and Gateway Services. Each service has its own endpoints for testing purposes.

---

## Services and Endpoints

### **User Service**
- **Base URL:** `http://localhost:3000`
- **Endpoints:**
  - **List Users:**  
    ```
    curl http://localhost:3000/users
    ```
    Or open in your browser: [http://localhost:3000/users](http://localhost:3000/users)

---

### **Product Service**
- **Base URL:** `http://localhost:3001`
- **Endpoints:**
  - **List Products:**  
    ```
    curl http://localhost:3001/products
    ```
    Or open in your browser: [http://localhost:3001/products](http://localhost:3001/products)

---

### **Order Service**
- **Base URL:** `http://localhost:3002`
- **Endpoints:**
  - **List Orders:**  
    ```
    curl http://localhost:3002/orders
    ```
    Or open in your browser: [http://localhost:3002/orders](http://localhost:3002/orders)

---

### **Gateway Service**
- **Base URL:** `http://localhost:3003/api`
- **Endpoints:**
  - **Users:**  
    ```
    curl http://localhost:3003/api/users
    ```
  - **Products:**  
    ```
    curl http://localhost:3003/api/products
    ```
  - **Orders:**  
    ```
    curl http://localhost:3003/api/orders
    ```

---

## Instructions
1. Start all services using the `docker-compose` file:
   ```
   docker-compose up
   ```
2. Once the services are running, use the above endpoints to verify the functionality.

Happy testing!
=======
# Microservices Task - Docker Containerization

## Objective
Containerize a Node.js microservices application using Docker and Docker Compose, then validate all services locally.

This project includes:
- User Service (3000)
- Product Service (3001)
- Order Service (3002)
- Gateway Service (3003)

Note: Some assignment text mentions only 3 services, but this codebase also includes `order-service` and the `gateway-service` depends on it. Therefore, all 4 services are containerized for a complete working solution.

## Repository Structure

```text
Microservices-Task/
|-- docker-compose.yml
|-- README.md
`-- Microservices/
    |-- user-service/
    |   |-- app.js
    |   |-- package.json
    |   |-- Dockerfile
    |   `-- .dockerignore
    |-- product-service/
    |   |-- app.js
    |   |-- package.json
    |   |-- Dockerfile
    |   `-- .dockerignore
    |-- order-service/
    |   |-- app.js
    |   |-- package.json
    |   |-- Dockerfile
    |   `-- .dockerignore
    `-- gateway-service/
        |-- app.js
        |-- package.json
        |-- Dockerfile
        `-- .dockerignore
```

## Prerequisites

Install the following:
- Docker Desktop (Windows/Mac) or Docker Engine + Docker Compose plugin (Linux)
- Git
- Optional: Postman or curl for API testing

Verify installation:

```bash
docker --version
docker compose version
git --version
```

## Step 1: Dockerfile Details (Per Service)

Each service Dockerfile follows the same standard pattern:

1. Use lightweight official Node image: `node:20-alpine`
2. Set working directory to `/app`
3. Copy dependency manifest (`package*.json`)
4. Install dependencies with `npm install`
5. Copy app source
6. Expose service-specific port
7. Run app with `node app.js`

### Dockerfile Template

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

### Compose Structure Example

```yaml
services:
  user-service:
    build:
      context: ./Microservices/user-service
      dockerfile: Dockerfile
    container_name: user-service
    ports:
      - "3000:3000"
    networks:
      - microservices-net
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  product-service:
    build:
      context: ./Microservices/product-service
      dockerfile: Dockerfile
    container_name: product-service
    ports:
      - "3001:3001"
    networks:
      - microservices-net
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3001/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  order-service:
    build:
      context: ./Microservices/order-service
      dockerfile: Dockerfile
    container_name: order-service
    ports:
      - "3002:3002"
    networks:
      - microservices-net
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3002/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  gateway-service:
    build:
      context: ./Microservices/gateway-service
      dockerfile: Dockerfile
    container_name: gateway-service
    ports:
      - "3003:3003"
    depends_on:
      user-service:
        condition: service_healthy
      product-service:
        condition: service_healthy
      order-service:
        condition: service_healthy
    networks:
      - microservices-net
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3003/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

networks:
  microservices-net:
    driver: bridge
```

### Why this matters
- **Shared network:** Enables service-to-service DNS (e.g., `http://user-service:3000`)
- **Health checks:** Uses Node's native `fetch()` with 30s start period to wait for services to initialize
- **depends_on conditions:** Gateway waits until user, product, and order services are healthy before starting
- **Port mapping:** External access on localhost ports 3000–3003

## Step 3: Build and Run Locally

From the repository root (`Microservices-Task`), run:

```bash
docker compose up --build
```

Run in detached mode (optional):

```bash
docker compose up --build -d
```

Stop services:

```bash
docker compose down
```

Stop and remove volumes/networks created by compose:

```bash
docker compose down -v
```

## Step 5: Logs and Runtime Checks

Check running containers:

```bash
docker compose ps
```

View all service logs:

```bash
docker compose logs -f
```

View logs for a specific service:

```bash
docker compose logs -f gateway-service
```

## Troubleshooting Guide

1. Port already in use

Symptoms:
- Docker reports bind error on 3000/3001/3002/3003

Fix:

```bash
docker compose down
```

Then stop the conflicting process or change host ports in `docker-compose.yml`.

2. Service exits immediately

Symptoms:
- Container status is `Exited`

Fix:

```bash
docker compose logs <service-name>
docker compose up --build <service-name>
```

3. Gateway returns 500 for downstream APIs

Symptoms:
- `/api/users`, `/api/products`, or `/api/orders` gives error

Fix:
- Ensure dependent services are healthy (`docker compose ps`)
- Confirm gateway is using service DNS names:
  - `user-service:3000`
  - `product-service:3001`
  - `order-service:3002`

4. Cached image issue after code changes

Fix:

```bash
docker compose down
docker compose build --no-cache
docker compose up
```

## Submission

Capture the following screenshots and add them to your report/repository:

1. `docker compose up --build` output showing all services started
2. `docker compose ps` showing all services in running/healthy state
3. Browser or terminal response for:
   - `http://localhost:3000/users`
   - `http://localhost:3001/products`
   - `http://localhost:3002/orders`
   - `http://localhost:3003/api/users`
4. Successful POST order via gateway
5. `docker compose logs -f gateway-service` sample logs

## Submission Packaging (ZIP)

Assignment asks for this structure:

```text
submission/
|-- user-service/
|   `-- Dockerfile
|-- product-service/
|   `-- Dockerfile
|-- order-service/
|   `-- Dockerfile
|-- gateway-service/
|   `-- Dockerfile
|-- docker-compose.yml
`-- README.md
>>>>>>> af0f9d8d894210da0793fb2508f4b119eb774cee
