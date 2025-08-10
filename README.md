# Hackberry Pi CM5 Projects

This repository contains all my development work, experiments, and utilities for the **Hackberry Pi CM5**.  
Each project lives in its own folder with dedicated code, documentation, and assets.

---

## 📂 Repository Structure
```
📁 HackberryPiCM5/
│
├── battery_voltage_measure/
│   ├── get_battery_voltage.py
│   ├── README.md
│   └── assets/
│       └── wiring_diagram.png
│
├── wifi_portal_setup/
│   ├── setup_portal.py
│   ├── README.md
│   └── assets/
│       └── screenshot.png
│
├── servo_control/
│   ├── spray_servo.py
│   ├── README.md
│   └── assets/
│       └── wiring_diagram.png
│
├── shared/
│   ├── helper_functions.py
│   └── README.md
│
└── README.md
```

---

## 📜 How to Use

1. **Clone the Repository**
   ```bash
   git clone https://github.com/YourUsername/HackberryPiCM5.git
   cd HackberryPiCM5
   ```

2. **Navigate to a Project**
   ```bash
   cd battery_voltage_measure
   ```

3. **Follow Project Instructions**  
   Each project has its own `README.md` with:
   - Overview
   - Hardware requirements
   - Software dependencies
   - Setup and run instructions

---

## 🛠 Recommended Setup

- **OS:** Raspberry Pi OS (64-bit) or other compatible Linux distributions
- **IDE:** Visual Studio Code (via SSH) or nano/vim in terminal
- **Python:** Version 3.10+
- **Git:** Installed and configured for version control
- **Libraries:** Listed in each project's README

---

## 🔖 Notes

- Each project’s `assets/` folder contains wiring diagrams, screenshots, and reference materials.
- The `shared/` folder contains helper scripts and utilities used across multiple projects.
- Commit often and use descriptive commit messages to keep changes organized.

---

## 📌 Project List

- **battery_voltage_measure** – Reads and logs battery voltage from Hackberry Pi CM5.
- **wifi_portal_setup** – Sets up a Wi-Fi configuration portal for first-time setup.
- **servo_control** – Controls a servo for periodic hardware actions (e.g., spraying).

---

## 📜 License

This repository is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
