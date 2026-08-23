# E-Commerce Platform

A production-grade, modular E-Commerce application built with **NestJS**, **Prisma ORM**, **PostgreSQL**, and **Next.js**.

---

## Tech Stack

* **Backend:** NestJS (TypeScript), Prisma 7 ORM (`@prisma/adapter-pg`)
* **Frontend:** Next.js (React, App Router, TypeScript)
* **Database:** PostgreSQL 16 (via Docker)
* **Database Management:** Adminer GUI (via Docker)

---

## Project Structure

```text
E-commerce/
├── backend/            <-- NestJS REST API Application
├── frontend/           <-- Next.js Web Application
├── docker-compose.yml   <-- Docker Services (PostgreSQL & Adminer)
├── .env                 <-- Shared Environment Variables
└── README.md
```

---

## Getting Started

### 1. Prerequisites
* [Node.js](https://nodejs.org/) (v20+)
* [Docker Desktop](https://www.docker.com/)

---

### 2. Environment & Database Setup

1. **Spin up PostgreSQL via Docker:**
   ```bash
   docker compose up -d
   ```

2. **Backend Setup & Migrations:**
   ```bash
   cd backend
   npm install
   npx prisma generate
   npx prisma migrate dev
   ```

3. **Start NestJS API Server:**
   ```bash
   npm run start:dev
   ```

The backend server will be running on `http://localhost:3000`.
Adminer Database GUI is accessible at `http://localhost:8080`.

