#  HopeConnect - Wiki Home

Welcome to the official documentation for **HopeConnect**, a humanitarian platform that empowers donors, NGOs, and volunteers to support orphaned children in Gaza through transparent, secure, and real-time services.

---

##  Project Vision

HopeConnect bridges the gap between donors and orphaned children by providing a centralized platform to:
- Sponsor orphans through different donation models
- Track and verify how funds and services are used
- Coordinate volunteers with specific orphanage needs
- Respond quickly to emergencies and crises
- Monitor and deliver physical donations efficiently

---

##  Key Features

| Feature                        | Description |
|-------------------------------|-------------|
|  Orphan Profiles & Sponsorships | View and sponsor orphans; real-time updates on well-being |
|  Donation Management         | Donate money, food, clothes, or school items; categorized giving |
|  Volunteer Matching         | Match registered volunteers with service needs |
|  Trust & Transparency        | Donor dashboards, verified orphanages, and reviews |
|  Emergency Support System    | Launch/join urgent relief campaigns with email alerts |
|  Logistics & Delivery Tracking | Track donation deliveries with mapping APIs |
|  Revenue & Sustainability    | Support platform through small fees and NGO partnerships |
|  External API Integration    | Integration with Email services, (use a weather external api dose not depend to the project) |

---

##  Tech Stack

- **Backend**: Node.js + Express.js  
- **Database**: MySQL 
- **Authentication**: JWT (JSON Web Token)  
- **Real-Time Communication**: Socket.IO  
- **Emailing**: Nodemailer  
- **Testing**: Postman  
- **external api**: weather 



---

##  Roles in the System

- **Admin**: Full access to manage users, orphanages, and content  
- **Donor**: Can donate, sponsor orphans, and communicate with NGOs  
- **Volunteer**: Offers services and gets matched with requests  

---
# 🏗️ System Architecture - HopeConnect

## Overview

The **HopeConnect** platform follows a **modular, layered architecture** using the **Model-View-Controller (MVC)** pattern. It is designed for scalability, maintainability, and security, enabling seamless interaction between users (Admins, Donors, Volunteers) and services (Sponsorships, Donations, Emergency Campaigns, etc.).

---

## ⚙️ Architecture Style: MVC (Model–View–Controller)

- **Model**: Represents the application's data structure and interacts with the database (MySQL). Examples: `Orphan`, `User`, `Donation`, `VolunteerRequest`.
- **View**: (Optional for now) Could be integrated with React or HTML/CSS for dashboards or chat interfaces.
- **Controller**: Contains the core business logic and handles client requests by calling appropriate models and services.

---

## 🧱 System Layers

```plaintext
|------------------------|
|   Client (Frontend)    |  → (Postman)
|------------------------|
|   API Layer (Routes)   |  → Defines endpoints and routes
|------------------------|
| Controller Layer       |  → Handles logic, validation, and processing
|------------------------|
| middelware/Helper Layer   |  → Reusable functions (e.g., JWT, logging)
|------------------------|
|   Data Access Layer    |  → MySQL with MySQL2 for queries
|------------------------|
|   Database (MySQL)     |  → Stores all persistent data
|------------------------|

---
#  Database Architecture - HopeConnect

The `hopeconnect` database is designed using a **relational schema** that supports the platform's modular features such as orphan sponsorship, donations, volunteer services, emergency support, logistics, and real-time messaging.

---

##  Tables Overview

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

##  Project Highlights

- Full **JWT-based authentication** system  
- **Role-based access control**  
- Email notification system for emergency updates  
- Centralized error handling and request logging  
- Modular code structure with MVC separation

---


