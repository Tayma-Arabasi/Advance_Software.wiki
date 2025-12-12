1. System Overview
HealthPal follows a two‑tier architecture:

Application Layer (Backend) – Node.js + Express REST API handling business logic, authentication, authorization, and external integrations.

Data Layer (Database) – MySQL relational database storing structured healthcare data.

2. Core Backend Components
Authentication & Authorization

JWT‑based authentication.

Role‑based middleware for access control (admin, doctor, patient, donor, volunteer, NGO).

User Management

Registration, login, profile updates, role assignment.

Consultation Service

Appointment scheduling.

Remote consultations (chat/audio).

Donation & Sponsorship Service

Donor funding workflows.

Transparent tracking of invoices and receipts.

Medication & Equipment Coordination

Requests for urgent medications.

Inventory management for medical devices and supplies.

Mental Health Support

Support groups.

Anonymous therapy chat.

Notifications & Alerts

Real‑time health alerts (outbreaks, air quality).

Appointment and donation notifications.

3. External Integrations
Air Quality API → Provides AQI, PM2.5, PM10 data for health alerts.

WHO Disease Outbreak Feeds → Supplies outbreak and emergency data.

Translation API → Enables Arabic ↔ English communication.

Medication Info API → Validates drug safety and availability.

4. Database Layer (MySQL)
Tables:

Users (id, name, email, role, password hash).

Appointments (doctor_id, patient_id, date, status).

Donations (donor_id, patient_id, amount, invoice).

Medications (request_id, status, NGO_id).

SupportGroups (id, name, moderator_id).

Articles (id, title, content, author_id).

Notifications (id, user_id, message, type).

Relationships:

One‑to‑Many: Doctor → Appointments.

Many‑to‑Many: Donors ↔ Patients (via Donations).

One‑to‑Many: NGO → Medication Requests.

5. Security & Logging
Security

JWT tokens for authentication.

Role‑based middleware for authorization.

Input validation and sanitization.

Logging

Request logging for monitoring.

Error logging for debugging and audits.

6. Deployment & Scalability
Deployment: Node.js backend hosted on a cloud service (Heroku, AWS, or similar).

Scalability: Non‑blocking I/O supports real‑time features (chat, notifications).

Future Expansion: Modular microservices (e.g., separate donation service, consultation service).                  ┌───────────────────────┐
                │   External APIs        │
                │  (Air Quality, WHO,    │
                │   Translation, Meds)   │
                └───────────▲───────────┘
                            │
                            │
┌───────────────┐     ┌─────┴─────┐     ┌───────────────┐
│ Authentication │     │  Node.js  │     │   Controllers │
│   & Roles      │◄───►│  Express  │◄───►│ (Users,       │
│ (JWT, RBAC)    │     │   API     │     │  Doctors,     │
└───────────────┘     └─────▲─────┘     │  Donations…)  │
                            │            └───────────────┘
                            │
                     ┌──────┴──────┐
                     │   MySQL DB   │
                     │ (Users,      │
                     │ Appointments,│
                     │ Donations,   │
                     │ Medications…)│
                     └──────────────┘
