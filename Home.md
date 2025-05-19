#  Welcome to HopeConnect Wiki

This is the official documentation hub for **HopeConnect** — a full-stack humanitarian platform that connects **donors**, **NGOs**, and **volunteers** to support **orphaned children in Gaza** through **secure**, **transparent**, and **real-time services**.

---

##  Project Vision

HopeConnect bridges the gap between donors and vulnerable children by offering a centralized and intelligent system that enables users to:

- Sponsor orphans with real-time updates
- Track how donations are used
- Match volunteers with orphanage service needs
- Launch and respond to emergency campaigns
- Coordinate delivery and logistics for donated goods

---

##  Core Features

| Feature                        | Description |
|-------------------------------|-------------|
| **Orphan Profiles & Sponsorships** | Browse and sponsor orphaned children with live profile updates |
| **Donation Management**        | Donate money, clothes, food, or school items with category filters |
| **Volunteer Matching**         | Intelligent matching between registered volunteers and posted needs |
| **Trust & Transparency**       | Donor dashboards, verified NGOs, reviews & ratings system |
| **Emergency Support System**   | Real-time emergency relief campaigns with email notifications |
| **Logistics & Delivery Tracking** | Real-time tracking of deliveries using integrated maps |
| **Revenue Model & Sustainability** | Small fees and NGO partnerships for long-term support |
| **External API Integration**   | Integrate email, and weather APIs (dose not depend on the project) |

---

##  System Architecture

HopeConnect uses a **Modular MVC Architecture** (Model–View–Controller), designed for scalability, performance, and separation of concerns:

- **Model Layer**: Defines the database structures (MySQL).
- **Controller Layer**: Handles business logic and processing requests/responses.
- **Route Layer (API Layer)**: Defines endpoints exposed to clients (tested via Postman).
- **Middleware Layer**: Implements JWT auth, validation, error handling, logging, etc.
- **Database Layer**: Relational schema in MySQL to manage users, donations, orphans, messages, and more.

> ✅ View more on [Architecture](Architecture)

---

# 🗃️ Database Architecture - HopeConnect

The `hopeconnect` database is designed using a **relational schema** that supports the platform's modular features such as orphan sponsorship, donations, volunteer services, emergency support, logistics, and real-time messaging.

---

## 📊 Tables Overview

| Table Name            | Description |
|----------------------|-------------|
| **users**             | Stores user accounts (Admin, Donor, Volunteer) with hashed passwords and roles. |
| **orphans**           | Contains profiles of orphaned children including age, health, background, and status. |
| **sponsorships**      | Tracks sponsorship relationships between donors and orphans. |
| **donations**         | Records financial donations made to the platform (general or linked to causes). |
| **organizations**     | Stores verified NGOs/orphanages registered in the system. |
| **reviews**           | Feedback left by donors about organizations (used in Trust & Transparency). |
| **volunteers**        | Volunteer profiles and service info (skills, availability). |
| **volunteer_requests**| Requests made by organizations for volunteer services. |
| **volunteer_matches** | Stores matches between volunteers and specific requests. |
| **emergency_campaigns** | Campaigns for urgent aid (e.g., food, medical). |
| **campaign_donations**| Donations linked to specific emergency campaigns. |
| **deliveries**        | Tracks logistics of donated items (e.g., food, clothes) and their delivery status. |
| **orphan_updates**    | Posts or status updates about orphans (health, schooling) to keep donors informed. |
| **chatrooms**         | Metadata for donor-NGO chat sessions. |
| **messages**          | Stores actual messages between donors and NGOs (real-time chat). |


---

## 🛠️ Tech Stack

| Layer              | Technology |
|--------------------|------------|
| Backend            | Node.js + Express.js |
| Database           | MySQL with MySQL2 |
| Authentication     | JWT (JSON Web Tokens) |
| Real-time Messaging| Socket.IO |
| Email Notifications| Nodemailer |
| API Testing        | Postman |
| External APIs      | Weather API, Maps API (optional) |

---

## 👤 System Roles

| Role      | Capabilities |
|-----------|--------------|
| **Admin** | Manage users, data, and platform settings |
| **Donor** | Donate, sponsor orphans, and chat with NGOs |
| **Volunteer** | Provide services and respond to posted needs |

---

## ✅ Highlights

- 🛡️ JWT-based Authentication & Role-based Access Control  
- 📬 Email Alerts for Emergency Campaigns  
- 📦 Delivery Tracking via Logistics Module  
- 💬 Real-Time NGO–Donor Chat System  
- 🧪 Fully Tested with Postman  
- 🧱 Modular, Clean Code Structure

---