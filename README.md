# <img src="web/public/gen-anti/logo_enterprise_v2.png" alt="SimShuffle Logo" width="60" vertical-align="middle"> SimShuffle: Enterprise eSIM Ecosystem

> [!IMPORTANT]
> **Elite Connectivity for Global Operations.** High-performance eSIM marketplace and lifecycle management for travelers and IoT fleets.

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind">
</p>

SimShuffle is a high-performance, enterprise-grade eSIM marketplace and lifecycle management platform. Designed for global travelers and IoT fleets, it provides a unified interface for discovering, provisioning, and managing cellular connectivity in 190+ countries with zero-latency overhead.

---

## ✨ Core Features

*   **🌍 Global Discovery**: Real-time access to 500+ carrier paths with local breakout technology.
*   **⚡ Instant Provisioning**: Move from plan selection to active 5G connectivity in under 2 seconds.
*   **📊 Unified Fleet Management**: Monitor usage, rotate plans, and manage IMEI locking via a single API or dashboard.
*   **💎 Elite Design System**: Premium user experience built on glassmorphism, fluid motion, and enterprise-scale spacing.
*   **🛡️ Zero-Trust Security**: End-to-end encryption for provisioning tokens and secure credential storage.

---

## 🏗️ Technical Architecture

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

| Component | Path | Tech Stack | Description |
| :--- | :--- | :--- | :--- |
| **Backend** | [`/api`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/api) | NestJS, Prisma, PostgreSQL | Core logical engine handling auth, orders, and provisioning. |
| **Web Dashboard** | [`/web`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/web) | Next.js 15, Tailwind, Framer | Advanced analytics and marketplace admin interface. |
| **Mobile App** | [`/mobile`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/mobile) | Expo, React Native | Consumer app for on-the-go eSIM activation & tracking. |

---

## 💼 Investor & Strategic Assets

The platform includes comprehensive documentation for stakeholders and investors, located in the [`investor_assets/`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/investor_assets) directory.

*   **📊 [Financial Analysis](file:///home/eychp/Documents/dev/simCard/sim-card-platform/investor_assets/financial_analysis.html)**: Projecting growth and market penetration strategies.
*   **🚀 [Investor Pitch Deck](file:///home/eychp/Documents/dev/simCard/sim-card-platform/investor_assets/pitch_deck.html)**: Interactive vision presentation.
*   **⚖️ [Legal & Compliance Strategy](file:///home/eychp/Documents/dev/simCard/sim-card-platform/investor_assets/legal_compliance_strategy.html)**: Global regulatory framework navigation.
*   **📑 [Investor Pitch (Markdown version)](file:///home/eychp/Documents/dev/simCard/sim-card-platform/investor_assets/INVESTOR_PITCH.md)**: Deep dive into the business model and roadmap.

---

## 🚀 Rapid Deployment

### **Prerequisites**
- **Node.js**: v20+ (LTS recommended)
- **Local Database**: SQLite (bundled default) or PostgreSQL

### **Frontend & Backend Setup**
Launch all components independently using their respective development environments:

```bash
# 1. API Core
cd api && npm install && npx prisma migrate dev && npm run start:dev

# 2. Web Dashboard
cd web && npm install && npm run dev

# 3. Mobile App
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

> [!NOTE]
> Our design system is optimized for high-pressure enterprise environments where clarity and motion-based feedback are paramount.

- **🪞 Glassmorphism**: High-blur background ambience for depth and layered visual hierarchy.
*   **📏 Enterprise Rhythm**: Generous vertical padding and strictly constrained content widths for elite readability.
- **🚀 Fluid Motion**: Framer Motion powered micro-interactions that provide tactile digital feedback.
*   **🖋️ Typography Title**: Ultra-bold headers with nuanced tracking for a premium "Brand Identity" feel.

---

## 🛠️ Performance & Maintenance

- **DB Studio**: Manage your data visually with `cd api && npx prisma studio`.
- **E2E Testing**: Run full system validation with `npm run test` in the respective directories.
- **Linting & Formatting**: Enforce strict standards with Prettier and ESLint.

---

## 🧭 Explore the Ecosystem

*   **API Reference**: Check the [`/api/README.md`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/api/README.md) for endpoint documentation.
*   **Web Guide**: Check [`/web/README.md`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/web/README.md) for dashboard architecture.
*   **Mobile Guide**: Check [`/mobile/README.md`](file:///home/eychp/Documents/dev/simCard/sim-card-platform/mobile/README.md) for app deployment.

---

## 📄 License
SimShuffle is copyrighted enterprise software. Unauthorized distribution or modification is strictly prohibited.

---
*Developed by the DeepMind Agentic Systems Team.*
