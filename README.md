🏢 Multi-Tenant SaaS Platform
Project & Task Management with Institutional-Grade Isolation
🌟 The "Why"
Managing multiple organizations under one roof is hard. Most apps struggle with data leaks or complex permission layers. I built this platform to solve that. It’s a production-ready SaaS skeleton that handles the "boring but critical" stuff—like strict data isolation, subscription limits, and audit trails—so you can focus on building features.

✨ Key Features
🔒 Hardened Multi-Tenancy: We use a shared database model but enforce strict isolation at the middleware layer. Your data never "meets" another tenant's data.

🛡️ Role-Based Power: Whether you're a Super Admin managing the whole system or a User just trying to finish a task, the RBAC system ensures you only see what you’re allowed to.

📈 Smart Subscriptions: The system automatically knows when a tenant has reached their limit. No more manual gatekeeping of Free vs. Pro accounts.

📜 Audit Integrity: Every critical action—from creating a user to deleting a project—leaves a permanent footprint in our audit logs.

🎨 "Graphite" Dark UI: A clean, professional, high-contrast dark theme designed to reduce eye strain for teams working long hours.

🛠️ The Tech Stack
Frontend: React 18 powered by Vite for lightning-fast HMR.

Backend: Node.js & Express (Robust, scalable, and stateless).

Database: PostgreSQL 15 (The gold standard for relational data integrity).

DevOps: Docker & Docker Compose for a "it works on my machine" guarantee.

🚀 Getting Started
1. Prerequisites
Make sure you have Docker Desktop installed and running.

2. Setup
Clone the project and fire it up with a single command:

git clone <https://github.com/Divya1523/Multi-Tenant-Saas-Platform---23A91A61D2>
cd saas-platform
docker-compose up --build -d

3. Check the Pulse
Interface: http://localhost:3000
API Health: http://localhost:5000/api/health

🔑 Test Drives (Default Credentials)

Role	           Email	            Password
Super Admin	   superadmin@system.com	Admin@123
Tenant Admin	admin@aditya.com      	aditya@123
Standard User	user1@demo.com	        User@123