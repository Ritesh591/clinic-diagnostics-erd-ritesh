# Clinic Appointment and Diagnostics Platform — ER Diagram

---

## What This Repository Contains

This repository contains the database design (Entity–Relationship Diagram) for a modern clinic that manages doctors, patients, appointments, consultations, diagnostic tests, reports, and payments.

| File              | Description                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `index.html`      | Full interactive HTML page with the ER diagram, legend, entity walkthrough, and business Q&A |
| `erd_diagram.png` | Exported image of the ER diagram                                                             |
| `README.md`       | This file                                                                                    |

---

## The Business

A clinic wants to digitally manage its end-to-end operations:

- Patients book **appointments** with doctors
- A doctor sees the patient and creates a **consultation** record
- During consultation, the doctor may **prescribe diagnostic tests**
- Tests are conducted and **reports** are generated
- **Payments** are tracked per appointment

The key distinction this design handles carefully: an **appointment** is just a booking. A **consultation** is what actually happened during the visit. Not every appointment results in a consultation (cancellations, no-shows).

---

## ER Diagram Overview

The diagram models **9 entities**:

| Entity            | Type        | Purpose                                                |
| ----------------- | ----------- | ------------------------------------------------------ |
| `PATIENT`         | Core        | Stores patient demographics and contact info           |
| `DOCTOR`          | Core        | Stores doctor details, linked to a department          |
| `DEPARTMENT`      | Reference   | Clinic specialties (e.g. Cardiology, General Medicine) |
| `APPOINTMENT`     | Transaction | A booking event — patient + doctor + time slot         |
| `CONSULTATION`    | Transaction | The actual visit, created only if patient showed up    |
| `DIAGNOSTIC_TEST` | Reference   | Catalog of all test types the clinic offers            |
| `PRESCRIBED_TEST` | Junction    | Links consultations to tests (many-to-many bridge)     |
| `TEST_REPORT`     | Output      | Results generated after a test is conducted            |
| `PAYMENT`         | Financial   | Tracks payment per appointment with status and method  |

---

## Key Design Decisions

### 1. Appointment and Consultation are separate tables

An appointment is a booking — it has a status (scheduled, completed, cancelled, no-show). A consultation only exists when the patient actually sees the doctor. The relationship is `||--o|` — one appointment results in zero or one consultation. This cleanly handles cancellations without leaving empty consultation rows.

### 2. Prescribed_Test as a junction table

A consultation can prescribe many tests; a test type can appear across many consultations — this is a many-to-many relationship. `PRESCRIBED_TEST` resolves it and also stores `urgency` and `notes` specific to each prescription (not on the test catalog itself).

### 3. Test_Report links to Prescribed_Test, not directly to Patient

A report traces back to: which test was prescribed → which consultation → which appointment → which patient and doctor. This full chain of traceability is preserved. Linking directly to patient would lose the clinical context.

### 4. Department is a separate entity

Rather than storing specialty as a string inside Doctor, `DEPARTMENT` is its own table. This means multiple doctors share the same department row, and department details (name, description) are stored once without repetition.

### 5. Payment links to Appointment

Clinics can charge a fee at booking, before a consultation even happens. The `payment_for` field distinguishes between consultation fees and test fees within the same visit. Multiple payment rows can exist per appointment to cover different charges.

---

## Relationships and Cardinality

| Relationship                      | Notation    | Meaning                                               |
| --------------------------------- | ----------- | ----------------------------------------------------- |
| Patient → Appointment             | `\|\|--o{`  | One patient, zero or many appointments                |
| Doctor → Appointment              | `\|\|--o{`  | One doctor, zero or many appointments                 |
| Department → Doctor               | `\|\|--o{`  | One department, zero or many doctors                  |
| Appointment → Consultation        | `\|\|--o\|` | One appointment, zero or one consultation             |
| Consultation → Prescribed_Test    | `\|\|--o{`  | One consultation, zero or many prescribed tests       |
| Diagnostic_Test → Prescribed_Test | `\|\|--o{`  | One test type used in zero or many prescriptions      |
| Prescribed_Test → Test_Report     | `\|\|--o\|` | One prescription, zero or one report (may be pending) |
| Appointment → Payment             | `\|\|--o{`  | One appointment, zero or many payments                |

---

## Notation Used

This diagram uses **Crow's Foot notation**:

| Symbol | Meaning      |
| ------ | ------------ |
| `\|\|` | Exactly one  |
| `o\|`  | Zero or one  |
| `o{`   | Zero or many |
| `\|{`  | One or many  |

**PK** = Primary Key — unique identifier for each row  
**FK** = Foreign Key — reference to the Primary Key of another table
