# TransitOps — Intelligent Fleet Command Center

> A modern enterprise fleet management platform built for the OpenAI ChatGPT Codex Hackathon.

TransitOps is a full-stack fleet operations platform that replaces spreadsheets, paper records, and disconnected workflows with a centralized command center.

Built with **Next.js 15**, **TypeScript**, **Prisma**, and **Tailwind CSS**, the platform enables organizations to manage their complete fleet lifecycle through secure role-based dashboards, real-time analytics, automated dispatch workflows, compliance tracking, maintenance management, and financial intelligence.

---

##  Highlights

- Enterprise Role-Based Access Control (RBAC)
-  Complete Fleet Management System
-  Driver & Compliance Management
-  Intelligent Trip Dispatch Workflow
-  Preventive Maintenance Tracking
-  Fuel & Expense Management
-  Financial Dashboard & Fleet ROI
-  Real-Time Operational Analytics
-  CSV Report Export
-  Built with Next.js Server Actions
-  Modern Dark UI

---

## Architecture

```
Users
   │
   ▼
Next.js 15 App Router
   │
Server Actions
   │
Prisma ORM
   │
SQLite Database
   │
Real-Time Dashboards
```

---

##  Problem Statement

Fleet operations still rely on fragmented spreadsheets, manual dispatching, paper records, and disconnected systems.

This leads to:

- Delayed dispatch decisions
- Poor fleet utilization
- Compliance risks
- High maintenance costs
- Limited financial visibility
- Manual operational errors

TransitOps centralizes every fleet operation into a single intelligent platform with secure access for every department.

---

##  Key Features

✔ Fleet Management

✔ Driver Management

✔ Trip Dispatch

✔ Vehicle Maintenance

✔ Compliance Monitoring

✔ Fuel Logs

✔ Expense Tracking

✔ Financial Dashboard

✔ Fleet ROI Analytics

✔ CSV Export

✔ Real-Time Dashboards

✔ Secure Authentication

✔ Role-Based Access Control

---




---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Next.js 15 | Frontend & Server Actions |
| TypeScript | Type Safety |
| Tailwind CSS | UI Design |
| Prisma ORM | Database ORM |
| SQLite | Local Database |
| Lucide Icons | Icon System |

---

##  Local Setup

```bash
npm install

npx prisma db push

npx prisma generate

npx tsx prisma/seed.ts

npm run dev
```

Open:

http://localhost:3000

Repository

https://github.com/sabarishkumarr/TransitOps-ChatGPT-Codex

---

##  Developer

**R. Sabarish Kumar**

Chennai Institute of Technology

Developed for the **OpenAI ChatGPT Codex Hackathon 2026**.
