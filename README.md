# Deviz Auto

**Deviz Auto** is an offline-first Windows desktop application built for automotive repair shops and independent mechanics to manage vehicle service records, generate itemized repair estimates, track maintenance reminders, and export professional PDF documentation.

> **Status:** Active development · Functional desktop build · Local database storage (zero cloud dependency)

---

## Overview

Designed around speed, simplicity, and reliability in a workshop environment, **Deviz Auto** replaces manual paperwork and scattered spreadsheets with a structured local management system. Everything—from customer intake and dynamic cost calculation to PDF generation and database backups—runs locally on the workshop PC without requiring an internet connection or recurring SaaS subscriptions.

---

## Key Features

### 1. Vehicle & Customer Intake
* **Complete Vehicle Profiles:** Record license plate number, make, model, engine specification, manufacturing year, current mileage (km), VIN (chassis number), service entry date, and owner contact details.
* **Fast Search & Filtering:** Instantly locate records by license plate number or filter service entries by a **single date** or a **custom date range** directly from the sidebar.
* **Vehicle Service History:** Entries are automatically grouped by license plate, allowing quick access to past visits and individual record management.

### 2. Dynamic Estimates & Cost Calculation
* **Unlimited Line Items:** Add or remove as many repair tasks, parts, and labor entries as needed per service visit.
* **Real-Time Total Calculation:** Automatically sums all entered costs (in RON) as items are added or modified.
* **Built-In Input Validation:** Prevents incomplete records from being saved by alerting the user if any work description or cost field is left empty.
* **Post-Save Editing:** Reopen and update work items and costs on existing records at any time.

### 3. Automated Oil Change Reminders
* **365-Day Maintenance Tracking:** Enable the **Oil Change ("Schimb ulei")** toggle on any service entry to automatically schedule a 365-day maintenance cycle.
* **Proactive Dashboard Alerts:** Upcoming oil changes are surfaced in the **Dashboard** 30 days prior to the 365-day due date so workshops can notify returning customers in advance.

### 4. One-Click PDF Export
* **Single Estimate PDF (`Deviz PDF`):** Generate a clean PDF document for a specific service visit and its itemized costs.
* **Full Vehicle History PDF (`Istoric Deviz PDF`):** Export the complete chronological service history of a vehicle into a single consolidated PDF report.

### 5. Local Backup & Database Restore
* **On-Demand Backups:** Export the entire local database into a portable backup file at any time.
* **Easy Migration & Recovery:** Restore and replace the active database from a previous backup file—ideal for transferring data between workshop computers or safeguarding records.

---

## Screenshots

<img width="1040" height="990" alt="2025-06-23 12_05_09-" src="https://github.com/user-attachments/assets/897e65f4-c299-4cfb-a005-1a3062e3e131" />
<img width="1290" height="800" alt="2025-06-23 12_23_57-Deviz Auto" src="https://github.com/user-attachments/assets/4ce96453-38c1-407e-b82f-302c9a5e4ec5" />
<img width="1293" height="990" alt="2025-06-23 12_20_30-" src="https://github.com/user-attachments/assets/5028cde7-7dc5-45a1-8d30-83469ba2ab2b" />
<img width="613" height="586" alt="2025-06-23 12_17_27-Deviz Auto" src="https://github.com/user-attachments/assets/a3901a9a-df8a-497e-ae19-df083b495c76" />
<img width="1043" height="939" alt="2025-06-23 12_16_22-Deviz Auto" src="https://github.com/user-attachments/assets/cdb7715a-9e30-4abc-87e4-4e3c4a4952e3" />
<img width="1052" height="966" alt="2025-06-23 12_14_47-Deviz Auto" src="https://github.com/user-attachments/assets/15b8fa67-b4a2-4ad0-8b1c-6c83ce245b0d" />
<img width="1042" height="964" alt="2025-06-23 12_13_38-Deviz Auto" src="https://github.com/user-attachments/assets/da57b484-1767-4a58-96ab-538cf4660f7d" />
<img width="924" height="934" alt="2025-06-23 12_11_51-Deviz Auto" src="https://github.com/user-attachments/assets/b85acce8-08a4-44f1-963a-8a994d2aab51" />
<img width="1040" height="991" alt="2025-06-23 12_10_11-" src="https://github.com/user-attachments/assets/d450763d-1344-4ca9-a6d9-b1c70560e26c" />
<img width="1033" height="987" alt="2025-06-23 12_09_20-Deviz Auto" src="https://github.com/user-attachments/assets/ba2b641b-1a13-4748-a349-ecc544fac222" />
<img width="1033" height="982" alt="2025-06-23 12_08_53-Deviz Auto" src="https://github.com/user-attachments/assets/448fb9ce-544a-4827-ad64-38fe688f6855" />
<img width="1034" height="990" alt="2025-06-23 12_07_17-Deviz Auto" src="https://github.com/user-attachments/assets/de9eb97e-7e32-4291-b369-65278ab799f1" />



---

## Roadmap

* [ ] Expand **Dashboard** analytics (monthly revenue summaries, service volume, and upcoming reminders overview)
* [ ] Add customizable workshop branding (logo, company details, VAT/tax options) on exported PDF estimates
* [ ] Introduce predefined parts/labor templates and inventory lookup for faster intake
* [ ] Modernize UI/UX and optimize local database performance for multi-year workshop archives

---

## Author & Hardware Partnerships

* **Developer:** Țuna Daniel (Independent Software Developer, Romania)
* **Development Workflow:** Built using local database architectures and AI-assisted development tools to keep practical software lightweight, offline-capable, and accessible.
