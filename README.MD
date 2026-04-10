# Database Design Portfolio 

A collection of Entity-Relationship Diagrams (ERDs) for three real-world database design challenges. Each schema adheres to **Third Normal Form (3NF)** and uses standard **Primary Key / Foreign Key** notation.

---

## Projects Overview

| # | Project | Description | Diagram |
|---|---------|-------------|---------|
| 1 | **Fitness Influencer Coaching** | Multi-tenant platform for coaches to manage clients, subscriptions, check-ins, and payments. | [View ERD](./fitness-coaching-platform/fitnesscoachingplatformERD.png) |
| 2 | **Clinic Appointment & Diagnostics** | Clinic system tracking appointments, consultations, test orders, and medical reports. | [View ERD](./clinic-diagnostics-platform/clinicdiagnosticsplatformERD.png) |
| 3 | **Comic-Con Parking System** | Multi-zone event parking with spot categories, sessions, and payment tracking. | [View ERD](./comiccon-parking-system/comicconparkingssystemERD.png) |

---

## Repository Structure

```text
.
├── fitness-coaching-platform/
│   └── fitnesscoachingplatformERD.png
├── clinic-diagnostics-platform/
│   └── clinicdiagnosticsplatformERD.png
├── comiccon-parking-system/
│   └── comicconparkingssystemERD.png
└── README.md
```

---

## Design Highlights

### 1. Fitness Influencer Coaching

- **Multi-tenancy** is achieved through a dedicated `Trainer` table.
- **Plan** and **Subscription** are separated to preserve historical pricing accuracy.
- **Check-In** is modeled as a standalone fact table to maintain a complete progress history.

### 2. Clinic Appointment & Diagnostics

- **Appointment** and **Consultation** are distinct entities, enabling accurate no-show tracking.
- **Specialty** is normalized into a dedicated lookup table.
- A **Test Order → Report** chain maintains a full clinical audit trail.

### 3. Comic-Con Parking System

- A **session-centric** design where `exit_time IS NULL` indicates an active parking session.
- A clear **geographic hierarchy**: Zone → Level → Spot.
- **SpotCategoryAssignment** supports multiple tags per spot (e.g., EV + VIP).

---

## Tools & Notation

| Tool | Purpose |
|------|---------|
| [Eraser.io](https://eraser.io) | Diagram-as-Code ERD authoring |


---

