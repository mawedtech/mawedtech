# 🩺 MawedTech | موعدتك

### Smart Clinic Management & AI-Powered Booking Platform

**MawedTech** is an Arabic-first, AI-powered SaaS platform built to transform how clinics manage appointments, communicate with patients, and organize their daily operations.

By combining intelligent WhatsApp booking, online appointment scheduling, patient management, and digital medical records, MawedTech brings the entire clinic workflow together in one centralized platform.

**Less administrative work. Smarter communication. Better patient experiences.**

<p align="center">
  <img src="./mawedtech-Laptop.png" alt="MawedTech Clinic Management Dashboard" width="100%">
</p>


---

##  What is MawedTech?

MawedTech is designed for clinics, doctors, and medical centers that want to simplify their operations and provide patients with a smoother booking experience.

Clinics can subscribe to the platform, add their doctors and working schedules, and share a dedicated booking link or connect their WhatsApp number.

Patients can then book appointments independently through a public booking page or an AI-powered WhatsApp assistant that understands Egyptian Arabic.

Every confirmed booking is connected to the clinic dashboard, with availability validation and an automatically assigned queue number.

---

##  Key Features

###  AI-Powered WhatsApp Assistant
- Conversational booking in Egyptian Arabic.
- Understands natural date and time expressions.
- Helps patients select doctors and available appointments.
- Creates real appointments directly in the clinic system.
- Generates appointment queue numbers and management codes.
- Answers clinic-related questions using actual clinic data.
- Prevents invented doctors, prices, and unavailable appointments.

###  Smart Appointment Management
- Real-time appointment availability.
- Automatic conflict prevention.
- Doctor-specific working schedules.
- Appointment status tracking.
- Automatic queue number assignment.
- Rescheduling and cancellation.
- Daily appointment summaries.
- Automatic archiving of completed appointment records.

###  Public Online Booking
- Dedicated booking page for every clinic.
- Public booking links.
- Doctor and specialty selection.
- Available dates and time slots.
- Booking management using a unique management code.
- Appointment lookup, cancellation, and rescheduling.

###  Doctor & Clinic Management
- Multiple doctors per clinic.
- Doctor specialties and consultation fees.
- Custom working schedules.
- Appointment duration configuration.
- Clinic profile and contact information.
- Clinic-specific timezone settings.

###  Patient Management & Digital Medical Records
- Centralized patient profiles.
- Duplicate patient prevention within each clinic.
- Medical history and chronic conditions.
- Allergies and current medications.
- Previous visits and diagnoses.
- Digital prescriptions.
- Medical attachments and documents.
- Patient-to-doctor relationships.

###  Digital Prescriptions
- Structured prescription entries.
- Medication name, dosage, and duration.
- Prescription history linked to patient visits.

###  Website AI Assistant
- WhatsApp-inspired chat experience.
- Arabic voice input.
- Interactive booking and appointment management inside conversations.
- AI-powered text conversations.

###  WhatsApp Notifications
- Appointment reminders.
- Confirmation and cancellation messages.
- Customizable message templates.
- Message delivery status tracking.
- Conversation history.

###  Subscription & Billing Management
- Monthly and annual subscription plans.
- Clinic subscription limits.
- Manual payment verification.
- InstaPay and Vodafone Cash payment methods.
- Subscription activation and management.

###  Platform Administration
- Centralized clinic and user management.
- Subscription and payment verification.
- User role management.
- Platform statistics.
- CSV user export.
- Account activation and suspension.

---

##  System Architecture

MawedTech is built as a multi-tenant SaaS application, designed to support multiple clinics while keeping their data isolated.

Each clinic operates within its own data scope, users, doctors, patients, appointments, and subscription.

### User Roles

| Role | Responsibilities |
|---|---|
| `PLATFORM_ADMIN` | Platform administration, subscriptions, payments, and users |
| `CLINIC_ADMIN` | Full clinic management and medical record administration |
| `RECEPTIONIST` | Appointment management and patient record access |
| `PATIENT` | Public appointment booking and booking management |

Authorization is enforced at the backend API level, not just through frontend visibility.

---

##  Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, TypeScript |
| UI & Styling | Tailwind CSS, Framer Motion |
| Backend | Java 21, Spring Boot 3.5 |
| Database | PostgreSQL, H2 |
| Database Migrations | Flyway |
| Security | Spring Security, JWT, BCrypt |
| AI Integration | Agnes AI, OpenAI Whisper |
| WhatsApp | Meta WhatsApp Cloud API |
| Email | Resend |
| Deployment | Docker, Docker Compose, Nginx |
| Web Security | HMAC Webhook Signature Verification |

---

##  Security & Multi-Tenancy

Security and data isolation are core parts of the platform architecture.

- JWT-based authentication.
- BCrypt password hashing.
- Token revocation and logout invalidation.
- Role-based access control.
- Backend authorization using Spring Security.
- Strict clinic-level data isolation.
- Database-level tenant relationship constraints.
- Login rate limiting.
- Environment-based secret management.
- Secure WhatsApp webhook signature verification.
- File type and size validation.

---

##  Platform Overview

| Component | Current Implementation |
|---|---|
| Clinic Management | Implemented |
| Doctor & Schedule Management | Implemented |
| Appointment Booking | Implemented |
| Queue Number Management | Implemented |
| Patient Management | Implemented |
| Digital Medical Records | Implemented |
| Public Booking Pages | Implemented |
| AI Website Chat | Implemented |
| WhatsApp Integration | Requires Meta configuration |
| Subscription Management | Implemented |
| Manual Payment Verification | Implemented |
| Platform Administration | Implemented |
| Docker Deployment | Configured |

---

##  What Makes MawedTech Different?

**1. Arabic-First Experience**

Built around the needs of Egyptian clinics and patients, with native Arabic RTL interfaces and conversational Egyptian Arabic support.

**2. Real WhatsApp Booking**

Not just automated replies. The assistant can complete real appointment booking workflows and save them directly into the clinic system.

**3. Smart Queue Management**

Every appointment receives a doctor-specific daily queue number, helping clinics organize patient visits.

**4. Complete Clinic Workflow**

From patient booking and appointment management to medical records, visits, prescriptions, and follow-up reminders.

**5. Multi-Tenant SaaS Architecture**

A centralized platform designed to serve multiple independent clinics with separate data and permissions.

---

##  Development Roadmap

MawedTech is continuously evolving.

Planned improvements include:

- Automated online subscription payments.
- Advanced clinic analytics and reporting.
- Dedicated staff invitation and management.
- Clinic holiday management interface.
- Multi-branch medical center support.
- Expanded clinic customization.
- Enhanced production monitoring and reliability.

---

##  Project Status

 **Active Development — MVP Stage**

The core clinic management, appointment booking, patient records, subscription workflows, and platform administration are implemented.

Some integrations and production capabilities require external provider configuration and further development.

MawedTech is being continuously improved with a focus on security, reliability, scalability, and user experience.

---

##  Our Vision

We believe managing a clinic should be easier for doctors, receptionists, and patients.

Our vision is to make intelligent clinic management accessible by connecting AI, automation, and everyday healthcare operations in one simple platform.

**MawedTech — Your Clinic, Smarter.**

<br/>

<p align="center">
  Made with ❤️ in Egypt 🇪🇬
  <br/>
  <b>موعدتك | MawedTech</b>
</p>
