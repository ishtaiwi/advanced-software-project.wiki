#  Welcome to HopeConnect Wiki

This is the official documentation hub for **HopeConnect** — a humanitarian platform that connects **donors** and **volunteers** to support **orphaned children in Gaza** through **secure**, **transparent**, and **real-time services**.



---

## Authors

* Osama Ishtaiwi 

* Jad Kawa

---

##  Core Features

| Feature                        | Description |
|-------------------------------|-------------|
| **Orphan Profiles & Sponsorships** | Browse and sponsor orphaned children with live profile updates |
| **Donation Management**        | Donate money, clothes, food, or school items with category filters |
| **Volunteer Matching**         | Intelligent matching between registered volunteers and posted needs |
| **Trust & Transparency**       | Donor dashboards, verified NGOs, reviews & ratings system |
| **Emergency Support System**   | Real-time emergency relief campaigns with email notifications |
| **Logistics & Delivery Tracking** | tracking of deliveries |
| **Revenue Model & Sustainability** | Small fees and NGO partnerships for long-term support |
| **External API Integration**   | Integrate email, and weather APIs (dose not depend on the project) |

---

##  System Architecture

HopeConnect uses a **Modular MVC Architecture** (Model–View–Controller), designed for scalability, performance, maintainability and tracking the code(best thing in this architecture):

- **Model Layer**: Defines the database structures (MySQL).
- **Controller Layer**: Handles business logic and processing requests/responses.
- **Route Layer (API Layer)**: Defines endpoints exposed to clients (tested via Postman).
- **Middleware Layer**: Implements JWT auth, validation, error handling, logging, etc.
- **Database Layer**: Relational schema in MySQL to manage users, donations, orphans, messages, and more.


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
| **chatrooms**         | Metadata for all users chat sessions. |
| **messages**          | Stores actual messages between users(real-time chat). |


---

## Technology Used

| Tool/Library               | Category             | Purpose |
|----------------------------|----------------------|---------|
| **Node.js**                | Backend              | Runs the server and enables JavaScript on the backend |
| **Express.js**             | Backend              | Builds RESTful APIs and manages routing logic |
| **JWT (JSON Web Token)**   | Backend              | Handles user authentication and role-based access control |
| **bcrypt.js**              | Backend              | Encrypts passwords before storing them in the database |
| **express-validator**      | Backend              | Validates user input and ensures data integrity |
| **Socket.IO**              | Backend              | Enables real-time communication (chat) between users |
| **dotenv**                 | Backend              | Stores environment variables like secrets and API keys |
| **Postman**                | Testing & Debugging  | Tests API endpoints and simulates client-server interaction |
| **console.log + logging**  | Testing & Debugging  | Helps trace runtime errors and debug the backend |
| **HTTP Status Codes**      | Testing & Debugging  | Uses standard HTTP responses (e.g., 200, 400, 403, 500) for consistent error handling |
| **MySQL**                  | Database             | Main relational database to store all persistent platform data |
| **mysql2**                 | Database             | Node.js client library for connecting to MySQL from the backend |
| **Nodemailer**             | External APIs        | Sends email notifications (e.g., emergency alerts) |
| **Weather API**(Additional unrelated to the project)| External APIs    | External service used to fetch and display weather-related data |


---


##  Dependencies

- `axios`  
- `bcrypt`  
- `cors`  
- `dotenv`  
- `express`  
- `express-validator`  
- `hopeconnect`  
- `jsonwebtoken`  
- `mysql2`  
- `nodemailer`  
- `socket.io`  

## Dev Dependencies

- `nodemon`  


---


## Highlights

-  JWT-based Authentication & Role-based Access Control  
-  Email Alerts for Emergency Campaigns  
-  Real-Time users Chat System  
-  Fully Tested with Postman  
-  Modular, Clean Code Structure

---