💻 Windows PC Health Checker
> A production-grade Python desktop application for real-time system monitoring, health scoring, and automated IT reporting — built to simulate tools used in enterprise IT support environments.
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square&logo=windows)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
---
📋 Project Overview
Windows PC Health Checker is a fully functional IT support utility that provides real-time visibility into the health and performance of a Windows workstation. Built with Python and Tkinter, the application collects metrics across CPU, RAM, disk, and network layers, calculates a composite health score, and generates exportable reports in TXT, CSV, and PDF formats.
This project was developed to demonstrate practical skills relevant to IT Support, Help Desk, Desktop Support, Junior SysAdmin, and SOC Analyst roles — including system diagnostics, log management, hardware monitoring, and documentation.
---
✨ Features
System Monitoring
Real-time CPU usage with animated progress bars
Per-core CPU utilisation breakdown
CPU specifications: name, physical cores, logical processors, frequency
Temperature monitoring (hardware sensors or realistic simulation)
RAM usage: total, used, available, percentage
Virtual memory (page-file) statistics
Disk usage per partition: total, used, free, percentage, status label
System Information
Computer name, logged-in username, hostname
Windows version and OS build string
System architecture
System uptime and last boot time
Network Information
Primary IP address and hostname
Full interface table (name, IP, MAC, up/down status)
Internet connectivity check via ICMP ping
Gateway latency display
Health Scoring Engine
Composite health score (0–100) with configurable thresholds
Weighted scoring across CPU (25%), RAM (25%), Disk (30%), Temperature (20%)
Status labels: Good | Warning | Critical
Automated plain-English recommendations based on detected issues
Reporting System
Export reports to TXT, CSV, and PDF
All reports timestamped and saved to the `reports/` folder
PDF includes colour-coded tables and health summary (via ReportLab)
Logging System
Three separate log streams: `app.log`, `error.log`, `activity.log`
Rotating log files (5 MB per file, 3 backups)
In-app log viewer with live refresh
User activity audit trail
GUI Dashboard
Dark-themed professional IT dashboard
Notebook layout with 5 tabs: System · CPU/RAM · Network · Reports · Health Status
Animated progress bars with colour-coded thresholds
Background threading — UI stays responsive during scans
Run Scan, Refresh, Export, and Clear Logs controls
---
🛠️ Technologies Used
Technology	Purpose
Python 3.8+	Core language
Tkinter	GUI framework (built into Python)
psutil	System metrics (CPU, RAM, disk, network)
ReportLab	PDF report generation
logging (stdlib)	Rotating log files
threading (stdlib)	Non-blocking background scans
subprocess (stdlib)	ICMP ping for connectivity checks
csv (stdlib)	CSV export
winreg (stdlib)	CPU name from Windows Registry
---
📦 Installation
Prerequisites
Python 3.8 or higher — Download Python
Git — Download Git
Windows 10 / 11 (primary target; runs on Linux/macOS with reduced hardware access)
Step 1 — Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/Windows-PC-Health-Checker.git
cd Windows-PC-Health-Checker
```
Step 2 — (Recommended) Create a virtual environment
```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
```
Step 3 — Install dependencies
```bash
pip install -r requirements.txt
```
> **Note:** ReportLab is optional. If not installed, PDF export falls back to a rich plain-text file. The application runs fully without it.
---
▶️ How to Run
```bash
python main.py
```
The application window will open. Click ▶ Run Scan to collect system data. The dashboard updates automatically on startup.
---
🖼️ Screenshots
> *(Replace the placeholders below with actual screenshots after running the app)*
Dashboard — System Tab
![System Tab](assets/screenshot_system.png)
Displays computer name, username, OS version, uptime, and boot time.
CPU / RAM Tab
![CPU RAM Tab](assets/screenshot_cpu_ram.png)
Real-time CPU usage bar, per-component specs, temperature reading, and RAM usage with colour-coded progress bars.
Network Tab
![Network Tab](assets/screenshot_network.png)
Shows IP address, MAC addresses, interface statuses, and live connectivity check with latency.
Health Status Tab
![Health Tab](assets/screenshot_health.png)
Composite health score out of 100 with component breakdown and plain-English recommendations.
Reports Tab
![Reports Tab](assets/screenshot_reports.png)
Export controls for TXT / CSV / PDF and the in-app log viewer.
---
📁 Folder Structure
```
Windows-PC-Health-Checker/
│
├── main.py                  # Application entry point & GUI
├── config.py                # Centralised configuration & constants
├── requirements.txt         # Python dependencies
├── README.md
│
├── modules/
│   ├── __init__.py
│   ├── system_info.py       # OS and machine information
│   ├── cpu_monitor.py       # CPU usage, specs, temperature
│   ├── ram_monitor.py       # Physical and virtual memory
│   ├── disk_monitor.py      # Disk partitions and I/O
│   ├── network_info.py      # Interfaces, connectivity check
│   ├── health_engine.py     # Scoring algorithm & recommendations
│   ├── report_generator.py  # TXT / CSV / PDF export
│   └── logger.py            # Rotating log file setup
│
├── reports/                 # Auto-generated reports (git-ignored)
├── logs/                    # Rotating log files (git-ignored)
└── assets/                  # Screenshots and icons
```
---
🧠 What I Learned
System administration fundamentals — reading hardware metrics, interpreting CPU/RAM/disk thresholds, and understanding what constitutes a healthy Windows workstation.
Python OOP and modular architecture — separating concerns into clean, testable modules with clearly defined responsibilities.
Tkinter GUI development — building multi-tab dashboards, custom widgets, background threading for responsive UIs, and styling with ttk.
Logging best practices — rotating log files, separating error logs from activity logs, and building an in-app log viewer.
Report generation — producing structured output in multiple formats (TXT, CSV, PDF) from the same data model.
Network diagnostics — ping-based connectivity checks, parsing subprocess output, MAC/IP address enumeration.
Error handling patterns — graceful degradation when hardware sensors are unavailable, try/except at every I/O boundary.
Git and GitHub — version control workflow, repository structure, and writing professional documentation.
---
🔮 Future Improvements
[ ] Software Inventory tab — list installed applications from the Windows Registry and export to CSV.
[ ] Alert notifications — system tray notifications when CPU/RAM thresholds are breached.
[ ] Historical graphing — time-series charts of CPU and RAM usage using matplotlib or tkinter Canvas.
[ ] Remote monitoring — agent mode that sends metrics to a central server via REST API.
[ ] Dark/light theme toggle — user-selectable colour scheme.
[ ] Auto-scheduled scans — configurable interval for automated background scans.
[ ] Event Viewer integration — pull recent Windows Event Log entries (Application/System) into the Reports tab.
[ ] Executable packaging — PyInstaller build pipeline to produce a standalone `.exe`.
---
📄 License
This project is licensed under the MIT License — see the LICENSE file for details.
---
👤 Author
Adelana Lasisi
GitHub: torylasisi19-cmd
LinkedIn: https://www.linkedin.com/in/adelana-lasisi-abb898265/
Email: torylasisi19@gmail.com
---
🙏 Acknowledgements
psutil — cross-platform system and process utilities
ReportLab — PDF generation library
Built as a portfolio project to demonstrate IT support and Python development skills
---
Built with Python · Designed for IT professionals
