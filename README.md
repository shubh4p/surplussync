# 🔄 SurplusSync
> **Synchronizing Surplus for a Sustainable Future.** 

[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-black?style=for-the-badge&logo=vercel)](https://surplussync-chi.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-14-blue?style=for-the-badge&logo=nextdotjs)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

SurplusSync is a real-time platform designed to streamline the redistribution of surplus resources (food, supplies, or goods). By connecting donors (businesses, restaurants, individuals) with recipients (NGOs, shelters, community members) in real-time, we minimize waste and maximize social impact.

---

## 🚀 Key Features

- **🌐 Real-Time Synchronization:** Instant updates when new surplus items are listed.
- **📍 Geolocation Mapping:** Integrated maps to find the nearest pickup points.
- **🛡️ Verified Users:** Role-based authentication for Donors and Recipients.
- **📊 Inventory Dashboard:** Manage listings, track claims, and monitor impact statistics.
- **🔔 Smart Notifications:** Automated alerts for nearby available resources.

---

## 🏗️ System Architecture (Block Diagram)

SurplusSync follows a modern **Full-Stack Serverless Architecture**.

```mermaid
graph TD
    subgraph Client_Side
        A[Web App - Next.js/React] --> B[Tailwind CSS UI]
        A --> C[Client State Management]
    end

    subgraph Server_Side
        D[Vercel Serverless Functions] --> E[Authentication - Clerk/NextAuth]
        D --> F[Database ORM - Prisma/Drizzle]
    end

    subgraph Data_Layer
        G[(PostgreSQL Database - Supabase/Neon)] 
        H[Cloud Storage - Images]
    end

    A <--> D
    F <--> G
    D <--> H
