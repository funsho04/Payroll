# Payroll Management System

Markdown
# Ambike Financials Inc. — Payroll & Attendance Management System

![Architecture](https://img.shields.io/badge/Architecture-Single--File_Web_App-0E6B5C?style=flat-square)
![Database](https://img.shields.io/badge/Database-Firebase_Firestore_%2B_Offline_Fallback-1F6FEB?style=flat-square)
![Security](https://img.shields.io/badge/Auth-PBKDF2_SHA--256_%2B_4--Tier_RBAC-12B76A?style=flat-square)
![Exports](https://img.shields.io/badge/Exports-PDF_%7C_Excel_%7C_CSV-F79009?style=flat-square)

A zero-build, single-page **Payroll, Attendance & Workforce Management Portal** engineered for **Ambike Financials Inc.** (supporting contractor operations such as *Nelson Wealth Limited*). Built as a self-contained HTML5/CSS3/ES6+ application (`index.html`), it combines real-time Cloud Firestore synchronization, offline `localStorage` fallback, role-based access control (RBAC), automated pro-rata payroll calculations, monthly approval locking, and one-click PDF/Excel/CSV reporting.

---

## Application Walkthrough

| Screen | What Viewers See |
| :--- | :--- |
| **Sign In** | Centered authentication card with dark/light theme toggle, username/password inputs, password visibility toggle, and PBKDF2-backed sign-in validation. |
| **Overview** | Period selector (`Year` & `Month`), approval & lock banner, **Payroll Report** & **Export Ledger** actions, net payable summary (`₦21,536,317` across `102 staff` in the sample run), 3-stage progress bar (`Review` → `Approve` → `Locked`), component breakdown (`Base Salary`, `Overtime Allowance`, `Feeding Allowance`, `Leave encashment`, `Service charge`), daily attendance heatmap, headcount by designation (`Junior Driver`, `Semi-Senior Driver`, `Senior Driver`), and payroll activity feed. |
| **Payroll** | Action toolbar (`Excel`, `PDF`, `Print view`, `Export Bank Schedule`, `All pay stubs (PDF)`, `+ Attach document`), designation & attendance filters, 5 KPI cards (`Total Net Payable`, `Total Gross Payable`, `Service Charge (5%)`, `Total Staff`, `Total Absent Days`), and detailed per-staff pay breakdown table. |
| **Attendance** | Monthly day-by-day grid (`1`–`31` with weekday headers and weekend indicators), status legend (`P Present`, `ABS Absent`, `TO Time off`, `SK Sick`), bulk `Mark all present for day` control, Excel import/export, PDF export, print view, and document attachment. |
| **Employees** | Searchable and filterable employee directory (`102 Total Employees`, `Active`, `On Leave`, and designation counts), `+ Add staff`, `Import Excel`, `+ Attach document`, and full staff records (`Employee ID`, `Full Names`, `Phone No`, `Email Address`, `Designations`, `Joining Date`, `Home Address`, `Mailing Address`, `Date of Birth`, `Gender`, bank details, and profile actions). |

> **Optional Screenshot Embedding:** Once you upload your images to your repository (e.g., `screenshots/login.png`, `screenshots/overview.png`, `screenshots/payroll.png`, `screenshots/attendance.png`, `screenshots/employees.png`), add Markdown image tags like `![Overview Dashboard](screenshots/overview.png)` under this section so visitors see them immediately on GitHub.

---

## Core Features & Payroll Logic

### 1. Automated Pro-Rata Payroll Engine
Every employee's monthly compensation is dynamically calculated from their attendance matrix, designation rate card, and system configuration:

* **Paid Days (`pr`):** Counts Present (`P`), Paid Time Off (`TO`), and Sick Leave (`SK`) days in the selected month. Unmarked days and `ABS` days are treated as unpaid.
* **Pro-Rata Factor (`f`):** Computed as $\text{Paid Days} \div \text{Days in Month}$.
* **Earnings & Allowances:**
  * **Base Fees, Other Benefits & Overtime:** Scaled by pro-rata factor $f$ from the designation rate card (*Junior Driver*, *Semi-Senior Driver*, *Senior Driver*).
  * **Feeding Allowance:** Monthly feeding allowance scaled by pro-rata factor $f$.
  * **Transport Allowance:** Configurable as per-day-present (`rate × Paid Days`) or fixed monthly rate.
  * **Public Holiday Pay:** Recorded public holiday days multiplied by the configured daily holiday rate.
  * **Leave Encashment:** Triggered on a staff member's anniversary month after completing a year of service: $\text{Base Salary} \times 0.5 \times \frac{\max(0, 14 - \text{TO Days Used})}{14}$.
* **Gross Payable, Service Charge & Net Payable:**
  * $\text{Gross Payable} = \text{Base} + \text{Benefits} + \text{Overtime} + \text{Public Holidays} + \text{Transport} + \text{Feeding} + \text{Leave Encashment}$
  * $\text{Service Charge} = \text{Gross Payable} \times \text{Service Charge \%} \quad (\text{default } 5\%)$
  * $\text{Net Payable} = \text{Gross Payable} + \text{Service Charge}$

### 2. Month-End Approval & Immutable Snapshots
* **Approve & Lock Workflow:** Team Leads and Admins can approve and lock a payroll month using a two-click confirmation safeguard.
* **Historical Snapshots:** Locking a month stores a snapshot (`snap`) of the active rate card (`S`) and employee roster (`R`) in `months/YYYY-MM` so later rate or roster updates do not retroactively alter approved months. Only an **Admin** can reopen a locked month.
* **Notifications & Audit Activity:** Tracks unapproved prior months, upcoming pay-stub deadlines, unmarked daily attendance, absence thresholds, leave encashment eligibility, and approval/lock timestamps.

### 3. Exports, Bank Schedules & PDF Pay Stubs
* **PDF Pay Stubs (`jsPDF` + `jsPDF-AutoTable`):** Generate individual or batch pay stubs with masked account numbers (`******1234`), earnings lines, service charge, net payable, attendance day counts, and approval status.
* **Operational Exports:** Export ledgers and schedules to **Excel (`.xlsx`)**, **CSV**, or **Print view**, plus attach supporting documents directly from the Payroll, Attendance, and Employees views.

---

## Role-Based Access Control (RBAC) & Security

Passwords are randomly salted (`crypto.getRandomValues`) and hashed client-side using **PBKDF2 (`SHA-256`, 120,000 iterations)** via the Web Crypto API.

| Role | Key | Access & Capabilities |
| :--- | :--- | :--- |
| **Admin** | `admin` | Full access to Overview, Payroll, Attendance, Employees, **Users**, and **Settings**; add/edit/delete staff; edit any attendance day (including locked months); approve and reopen months. |
| **Team Lead** | `tl` | View dashboards, payroll, attendance, and employee records; edit attendance in open months; approve/lock months; generate pay stubs. Cannot modify system settings, users, or reopen locked months. |
| **Attendance Staff** | `ac` | Restricted to marking/editing attendance for **today's date** when the current month is open. |
| **View Only** | `view` | Read-only access to dashboards, payroll, and attendance views. |

### Default Credentials
> Replace or rotate default passwords via **Users (Admin)** before using with real production data.

| Role | Username | Default Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` |
| **Team Lead** | `funsho.sayyid` | `123456` |
| **Attendance Staff** | `Attendant` | `123456` |
| **View Only** | `visitor` | `123456` |

---

## Architecture & Persistence

```text
index.html (Single-File Application)
 ├── UI & Styling ────────── Responsive layout, Dark/Light themes, Print stylesheet, Modal dialogs
 ├── Payroll & Analytics ──── Pro-rata calculation engine + Native SVG charts & heatmap
 ├── Reporting & Exports ──── jsPDF + AutoTable pay stubs, Excel/CSV exports, Bank schedules
 └── Data Layer ───────────── Dual-mode DB wrapper (doc / collection / onSnapshot)
      ├── Cloud Firestore ──── Real-time multi-user sync + IndexedDB persistence
      └── localStorage ─────── Automatic offline fallback & initial seed store
