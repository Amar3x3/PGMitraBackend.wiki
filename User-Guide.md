# User Guide
This guide explains the features of the PGMitra application from the perspective of a property owner or manager.
## 1. Accessing the Application
Once the application is running, you can access it at http://localhost:3000.
You will be greeted with a splash screen with two options:
Get Started: Navigates to the registration page (/signup).
Sign In: Navigates to the login page (/login).
## 2. Test Credentials
For quick testing and demonstration, you can use the following default admin credentials:
Email: admin@example.com
Password: admin123
## 3. Core Features
The PGMitra system offers distinct functionalities for Owners and Tenants.
### **🔐 Authentication**
Secure Login & Registration: Separate registration and login flows for property Owners and Tenants.
Client-Side Validation: Ensures data integrity before it's sent to the server.
### **📊 Dashboard (/mypg)**
The main landing page after logging in. It provides a visual summary of key statistics:
Total Occupancy vs. Capacity
Summary of Payments Received
Quick links to other management modules.
**### 👥 Member (Tenant) Management (/members)**
This module allows owners to manage all tenant information.
View & Search: See a list of all tenants and search for specific individuals.
Profile Details: View a tenant's profile, including their contact information and assigned room.
Payment History: Get a quick preview of a tenant's payment history.
**### 🏘️ Room Management (/rooms)**
Manage all the rooms within your PG property.
Room Overview: A dashboard showing all rooms with their capacity, rent, and current occupancy status (e.g., "Available," "Full").
Add/Edit Rooms: Easily add new rooms or edit details of existing ones, such as rent amount and capacity.
Assign/Unassign Tenants: Functionality to link a tenant to a specific room or remove them.
**### 💸 Payment Tracking (/payments)**
A centralized place to track all financial transactions.
Rent Requests: Owners can generate and send rent requests to tenants.
Payment History: View a complete history of all payments received, including who paid, how much, and when.
Automated Reminders: The system automatically sends email reminders for due and overdue payments.
**### 📣 Announcements & Communication**
Owners can post announcements that are visible to all tenants of a specific property. This is great for maintenance alerts, events, or general notices.
**### 🍽️ Dining Menu Management**
Owners can set and update the daily dining menu (breakfast, lunch, dinner).
Tenants can view the menu for the current day or any upcoming date.
**### 💬 Feedback & Support**
Tenants can submit feedback or complaints through the system.
This creates a trackable record, allowing owners to address issues systematically.