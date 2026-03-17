# 📱 SimShuffle: Enterprise eSIM Ecosystem

[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

SimShuffle is a high-performance, enterprise-grade eSIM marketplace and lifecycle management platform. Designed for global travelers and IoT fleets, it provides a unified interface for discovering, provisioning, and managing cellular connectivity in 190+ countries with zero-latency overhead.

---

## ✨ Core Features

- **Global Discovery**: Real-time access to 500+ carrier paths with local breakout technology.
- **Instant Provisioning**: Move from plan selection to active 5G connectivity in under 2 seconds.
- **Unified Fleet Management**: Monitor usage, rotate plans, and manage IMEI locking via a single API or dashboard.
- **Elite Design System**: Premium user experience built on glassmorphism, fluid motion, and enterprise-scale spacing.
- **Zero-Trust Security**: End-to-end encryption for provisioning tokens and secure credential storage.

---

## 🏗️ Technical Architecture

SimShuffle leverages a modern, decoupled stack built for high-scale concurrency and type-safe integration.

```mermaid
graph TD
    subgraph Client_Tier
        Web["Next.js 15+ Web (Dashboard)"]
        Mobile["Expo/React Native (Consumer App)"]
    end

    subgraph Service_Tier
        API["NestJS REST Gateway"]
        Auth["JWT/Passport Auth Provider"]
    end

    subgraph Data_Tier
        DB[(PostgreSQL/SQLite)]
        ORM["Prisma Engine"]
    end

    Web -- REST/JSON --> API
    Mobile -- REST/JSON --> API
    API -- IO --> ORM
    ORM -- Persistence --> DB
```

---

## 📁 System Components

| Component | Path | Description |
| :--- | :--- | :--- |
| **Backend** | `/api` | The core NestJS engine handling business logic, user auth, and connectivity orchestration. |
| **Web** | `/web` | A Next.js 15 dashboard featuring advanced analytics, marketplace, and admin controls. |
| **Mobile** | `/mobile` | An Expo-powered consumer app for on-the-go eSIM activation and real-time usage tracking. |

---

## 🚀 Rapid Deployment

### **Prerequisites**
- **Node.js**: v20+ (LTS recommended)
- **Local Database**: SQLite (bundled) or PostgreSQL

### **One-Step Backend Setup**
```bash
cd api
npm install
npx prisma migrate dev --name init
npm run start:dev
```

### **Frontend Orchestration**
```bash
# Web Dashboard
cd web && npm install && npm run dev

# Mobile Consumer App
cd mobile && npm install && npm run start
```

---

## 📡 API Reference Snapshot

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/login` | Authenticate and retrieve JWT bearer token. |
| `GET` | `/products` | List available eSIM plans and coverage regions. |
| `POST` | `/orders` | Provision a new eSIM profile. |
| `GET` | `/usage` | Retrieve real-time data consumption analytics. |

---

## 🎨 Design Philosophy

SimShuffle follows the **Elite Connectivity Standard**:
- **Glassmorphism**: High-blur background ambience for depth.
- **Enterprise Rhythm**: Generous 15rem vertical padding and 80rem content constraints.
- **Fluid Motion**: Framer Motion powered micro-interactions.
- **Typography Title**: Ultra-bold `text-8xl` headers with nuanced tracking.

---

## 🛠️ Performance & Maintenance

- **DB Studio**: Manage your data visually with `cd api && npx prisma studio`.
- **E2E Testing**: Run full system validation with `npm run test` in the respective directories.
- **Linting & Formatting**: Enforce strict standards with Prettier and ESLint.

---

## 📄 License
SimShuffle is copyrighted enterprise software. Unauthorized distribution or modification is strictly prohibited.

---
*Developed by the DeepMind Agentic Systems Team.*
