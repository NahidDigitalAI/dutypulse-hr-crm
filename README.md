# DutyPulse HR CRM — Smart Attendance, Duty Sheet & Payroll Tracker

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-Excel_Import%2FExport-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

**DutyPulse HR CRM** is a zero-backend, single-file web application built for HR teams to manage daily employee attendance, duty hours, break deductions, overtime (`+`), loss time (`-`), paid weekly offs, and festival holidays—complete with automatic `.xlsx` Excel import/export and real-time analytics.

---

## Key Features

### 1. Automated HR Policy & Time Engine
* **Standard Shift (`10:00 AM – 10:00 PM`):** Targets **10:00 hours** of net daily duty alongside a **2:00-hour** break window.
* **Humanity Grace Period (`10:00 AM – 10:15 AM`):** Check-ins up to `10:15 AM` are marked **Grace** without a Late penalty. Arrivals after `10:15 AM` are automatically flagged as **Late**.
* **Flexible Break & Loss Time (`-`) Tracking:** Supports a 1-hour standard rest or up to a 2-hour continuous break (`2:00 PM – 4:00 PM` deduction). Any break exceeding 2 hours automatically deducts from net work hours and adds to **Loss Time (`-`)**.
* **Overtime (`+`) Calculation:** Duty past `10:00 PM` (or net work exceeding `10:00h`) automatically calculates **Overtime (`+`)**.
* **Configurable Policy Rules:** HR can adjust shift start/end times, grace minutes, break allowance, and paid off credits anytime with instant recalculation across all staff sheets.

### 2. Paid Fridays & Festival Holiday Management
* **Automatic Friday Paid Off (`+10h Auto`):** Every Friday automatically credits **10:00 hours** of full duty with zero loss time across all employee sheets.
* **Eid, Puja & Public Holiday Manager:** Declare single-day or multi-day holidays (for all employees or specific staff) with one-click presets (`Eid Holiday`, `Puja Holiday`, `Govt Holiday`, `Company Holiday`) to automatically credit full duty hours.

### 3. Smart Old Excel (`.xlsx` / `.xls` / `.csv`) Import & Export
* **Multi-Sheet Workbook Parser:** Upload legacy multi-tab duty sheets via **SheetJS**—each worksheet is automatically parsed as an employee profile.
* **Live Import Preview:** Inspect detected employees, select specific tabs, choose **Replace** or **Merge** mode, and optionally anonymize staff names into demo names before importing.
* **Full Workbook Export:** Download a sample `.xlsx` template or export updated multi-sheet attendance reports and payroll CSVs in one click.

### 4. Dual Manual Entry Modes
* **One-by-One Fast Entry Form:** Select an employee and date, enter punch times, preview live duty/overtime/loss calculations, and use **Save & Next Day** or **Save & Next Employee** for rapid data entry.
* **Daily All-Staff Register:** View and update the entire team's attendance for any selected date on a single screen.

### 5. HR Executive Dashboard
* **KPI Summary Strip:** Tracks Total Staff, Total Duty Hours (including paid Fridays & holidays), Total Overtime (`+`), Total Loss Time (`-`), and Late/Absent alerts.
* **Interactive Charts:** Overtime vs. Loss Time grouped bar chart and Attendance Status breakdown doughnut chart powered by **Chart.js**.
* **Offline Browser Persistence:** All records, holidays, and policy settings persist automatically in `localStorage`.

---

## Attendance Policy Logic Summary

| Condition / Rule | Default Setting | System Calculation |
| :--- | :--- | :--- |
| **Office Start Time** | `10:00 AM` | Baseline shift start |
| **Humanity Grace Window** | Up to `10:15 AM` | Status: `Grace` (No Late flag) |
| **Late Arrival** | After `10:15 AM` | Status: `Late` + minutes added to Loss Time (`-`) |
| **Break Allowance** | `2h 00m` (`2:00 PM – 4:00 PM`) | Breaks `≤ 2h` have no penalty; breaks `> 2h` add excess to Loss Time (`-`) |
| **Overtime (`+`)** | After `10:00 PM` | Net work `> 10h 00m` credited as Overtime (`+`) |
| **Weekly Off (Friday)** | Every Friday | Automatic `10h 00m` full duty credit |
| **Declared Holidays** | Eid / Puja / Govt Holidays | Automatic `10h 00m` full duty credit |

---

## Tech Stack

* **Frontend:** HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)
* **Data Visualization:** Chart.js
* **Spreadsheet Processing:** SheetJS (`xlsx`)
* **Storage:** Browser `localStorage` (Zero external database required)

---

## Quick Start & Deployment

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/nahiddigitalai/dutypulse-hr-crm.git](https://github.com/nahiddigitalai/dutypulse-hr-crm.git)
   cd dutypulse-hr-crm
