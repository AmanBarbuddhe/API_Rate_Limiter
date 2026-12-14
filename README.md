# 🛡️ API Rate Limiter & Monitoring System

A full-stack, real-time API Rate Limiting and Monitoring System built with **Spring Boot** and **Next.js**. It controls API traffic, prevents abuse using a sliding window algorithm, and provides live analytics through an interactive dashboard.

---

## 🚀 Key Features

* **🔐 Multi-Layer Authentication:** JWT-based login and registration with automatic, unique **API Key generation** for every user.
* **⚖️ Dynamic Rate Limiting:** Create and manage rules in real time without restarting the server using a **sliding window algorithm**:
  * **GLOBAL:** Apply limits across all users for specific endpoints.
  * **USER:** Set custom quotas for individual users.
  * **API_KEY:** Apply granular rate limits to specific developer keys.
* **📊 Real-Time Monitoring Dashboard:**
  * **Traffic Throughput:** Live visualizations tracking incoming request patterns.
  * **Filtering Efficiency:** Breakdown of allowed (`200`) versus blocked (`429`) requests.
  * **Live Audit Logs:** Real-time request feed showing status codes and activity.
  * **Top Targeted Endpoints:** Analytics highlighting high-traffic APIs most likely to hit limits.
* **🧪 Integrated API Tester:** Built-in terminal to test endpoints and rate limits directly from the browser.
* **👥 Role-Based Access Control (RBAC):** Admin-only control panel to manage system-wide rules and monitor logs.

---

## 📸 Screenshots

### 📊 Dashboard Overview
![Dashboard](./screenshots/dashboard.jpeg)

### 📜 Live Request Logs (200 vs 429)
![Logs](./screenshots/logs.jpeg)

### 📈 Traffic & Rate Limiting Analytics
![Analytics](./screenshots/analytics.jpeg)

### ⚙️ Applied Rate Limit Rules
![Rules](./screenshots/rules.jpeg)

---

## 🛠️ Tech Stack

### Backend
* **Java 17** & **Spring Boot 3**
* **Spring Security** (JWT Authentication, Custom Filters & Interceptors)
* **Spring Data JPA** (MySQL Persistence)
* **Lombok**

### Frontend
* **Next.js 14** (App Router)
* **TypeScript**
* **Recharts** (Visual Analytics)
* **Lucide Icons**
* **Vanilla CSS** (Custom Glassmorphism UI)

---

## ⚙️ How It Works (Core Logic)

1. **Interceptor Layer:** Validates the incoming `API-KEY` header on protected routes.
2. **Filter Layer:** `RateLimiterFilter` intercepts requests targeting protected endpoints (e.g., `/api/**`).
3. **Hierarchy Check:** Evaluates active rules in strict priority order: **`API_KEY` > `USER` > `GLOBAL`**.
4. **Sliding Window Check:** Counts request history within the configured `timeWindow` (e.g., 5 requests per 60 seconds).
5. **Decision:**
   * If `count < limit`, the request proceeds and is logged with status **`200 OK`**.
   * If `count >= limit`, the request is blocked and returns **`429 Too Many Requests`**.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
* **JDK 17+**
* **Node.js 18+**
* **MySQL Server**

### 2. Backend Setup
```bash
cd backend
# Update src/main/resources/application.properties with your MySQL credentials
./mvnw spring-boot:run
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
