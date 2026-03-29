# ShopEngine

> Multi-vendor marketplace with commissions and vendor dashboards

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
React, TypeScript, FastAPI, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with React, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/shopengine
cd shopengine

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
