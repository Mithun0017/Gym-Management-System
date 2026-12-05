
# 🏋️ GYM MANAGEMENT SYSTEM

### Version 2.0 — Smart Fitness Management Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.7%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyQt5-GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-Analytics-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>Manage Smarter. Train Better. Grow Stronger.</b>
  <br>
  A modern desktop application designed to simplify gym operations through an intuitive graphical interface, powerful management tools and analytics.
</p>

---

## 📌 Overview

**Gym Management System 2.0** is a Python-based desktop application built with **PyQt5 and SQLite** to streamline everyday gym administration.

Designed with a modern **Glassmorphism-inspired interface**, the application brings essential gym operations into one centralized platform.

From managing members and trainers to tracking payments, monitoring equipment and analyzing gym performance, everything is accessible through a single dashboard.

## ✨ Features

<table>
<tr>
<td width="50%">

### 👥 Member Management
- Register new members
- Update member information
- View member records
- Manage membership details

</td>
<td width="50%">

### 🏋️ Trainer Management
- Add and manage trainers
- Store specialization details
- Maintain contact information
- Track trainer records

</td>
</tr>
<tr>
<td width="50%">

### 💳 Payment Management
- Record member payments
- Track payment transactions
- Maintain payment history
- Generate payment insights

</td>
<td width="50%">

### 📦 Equipment Management
- Register gym equipment
- Track equipment condition
- Maintain purchase information
- Organize equipment records

</td>
</tr>
<tr>
<td width="50%">

### 🎫 Membership Management
- Create membership plans
- Manage membership fees
- Configure plan durations
- Organize membership types

</td>
<td width="50%">

### 💪 Workout Management
- Create workout plans
- Assign trainers
- Define fitness goals
- Manage workout levels

</td>
</tr>
<tr>
<td width="50%">

### 📈 Analytics Dashboard
- Visual data representation
- Member statistics
- Payment insights
- Performance monitoring

</td>
<td width="50%">

### ⚖️ Body Metrics
- Record body weight
- Store height measurements
- Calculate BMI
- Maintain fitness records

</td>
</tr>
</table>

## 🎨 Interface & Design

The application features:
- Glassmorphism-inspired visual styling.
- Organized navigation and modular screens.
- Dashboard-oriented design.
- Interactive management interfaces.
- Data visualization using Matplotlib.

## 📸 Screenshots

<table>
  <tr>
    <td><img src="screenshots/1.png" width="300"></td>
    <td><img src="screenshots/2.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="screenshots/3.png" width="300"></td>
    <td><img src="screenshots/4.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="screenshots/5.png" width="300"></td>
    <td><img src="screenshots/6.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="screenshots/7.png" width="300"></td>
    <td><img src="screenshots/8.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="screenshots/9.png" width="300"></td>
    <td><img src="screenshots/10.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="screenshots/11.png" width="300"></td>
    <td><img src="screenshots/12.png" width="300"></td>
  </tr>
</table>

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Python 3.7+ | Application logic |
| PyQt5 | Desktop GUI |
| SQLite | Local database |
| Matplotlib | Charts and analytics |
| sqlite3 | Database connectivity |

## 🏗️ Project Structure

```text
Version_2.0/
│
├── main.py
├── login.py
├── dashboard.py
│
├── database.py
│
├── members.py
├── trainers.py
├── equipment.py
├── payments.py
├── memberships.py
├── plans.py
│
├── metrics.py
├── analytics.py
│
├── gym.db
├── requirements.txt
│
├── install.bat
├── install.sh
│
└── docs/
└── screenshots/
        ├── 1.png
        ├── 2.png
        ├── 3.png
        ├── 4.png
        ├── 5.png
        ├── 6.png
        ├── 7.png
        ├── 8.png
        ├── 9.png
        ├── 10.png
        ├── 11.png
        └── 12.png
```

### Application Workflow

```text
        Application Start
               |
               v
          Login Screen
               |
               v
           Dashboard
               |
       +-------+-------+
       |       |       |
       v       v       v
    Members Trainers Payments
       |       |       |
       +-------+-------+
               |
               v
        SQLite Database
               |
               v
       Analytics & Metrics
```

## 🗄️ Database Design

The application uses **SQLite**, providing lightweight and offline database storage.

### Main Database Tables

| Table | Description |
|---|---|
| `memberships` | Membership plans and fees |
| `members` | Member personal information |
| `trainers` | Trainer information |
| `body_metrics` | Weight, height and BMI |
| `workout_plans` | Member workout plans |
| `payments` | Payment records |
| `equipment` | Equipment information |

### Database Highlights

- Automatic table creation.
- Default membership plan initialization.
- Centralized database management.
- Persistent local storage.
- No external database server required.

## ⚡ Installation

### Prerequisites

- Python 3.7 or above.
- Windows, Linux or macOS.
- Git (optional).

### 1. Clone the Repository

```bash
git clone https://github.com/Mithun0017/Gym-Management-System.git
```

### 2. Navigate to Version 2.0

```bash
cd Gym-Management-System/Version_2.0
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

**Windows PowerShell**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Launch the Application

```bash
python main.py
```

<p align="center">
  <b>🎉 You're ready to manage your gym!</b>
</p>

The application creates or opens the local `gym.db` database and initializes default membership plans.

## 📦 Build Executable

To package the application as a standalone executable, use PyInstaller.

```bash
pip install pyinstaller
```

```bash
pyinstaller --onefile --windowed main.py
```

## 🤝 Contributing

Contributions and suggestions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes.
5. Open a Pull Request.

## 👨‍💻 Developer

<p align="center">
  <b>Mithun</b>
  <br>
  Computer Science Engineering Student | Python Developer
  <br><br>
  <a href="https://github.com/Mithun0017">
    <img src="https://img.shields.io/badge/GitHub-Mithun0017-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://github.com/Mithun0017/Gym-Management-System">
    <img src="https://img.shields.io/badge/Project-Gym%20Management-blue?style=for-the-badge&logo=github" />
  </a>
</p>

## ⭐ Support

If you like this project:

- Give the repository a ⭐ Star.
- Share it with other developers.
- Report bugs through GitHub Issues.
- Suggest new features.

---

<p align="center">
  <b>BUILT WITH ❤️ USING PYTHON & PYQT5</b>
  <br>
  <sub>Gym Management System — Version 2.0</sub>
</p>
