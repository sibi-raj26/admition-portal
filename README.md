# 🎓 College Management Portal

A web-based College Management Portal developed using **Django** that simplifies the management of students, colleges, admissions, and administrative tasks. The system provides separate dashboards and role-based access for administrators and students.

---

## 📌 Project Overview

The College Management Portal is designed to digitize and automate the college admission and management process. It enables administrators to manage colleges, student records, and admission requests, while allowing students to register, apply for admissions, and track their application status.

---

## ✨ Features

### 👨‍🎓 Student Module
- Student Registration
- Secure Login & Logout
- Profile Management
- Apply for College Admission
- View Admission Status
- Receive Notifications

### 👨‍💼 Admin Module
- Admin Dashboard
- Manage Colleges
- Manage Students
- Review Admission Applications
- Approve/Reject Admissions
- Send Notifications
- View System Statistics

### 🔐 Security Features
- User Authentication
- Role-Based Access Control (RBAC)
- Session Management
- Form Validation

---

## 🛠️ Technologies Used

- Python
- Django
- HTML5
- CSS3
- Bootstrap
- JavaScript
- SQLite
- Git & GitHub

---

## 📂 Project Structure

```
college_management_portal/
│── accounts/
│── colleges/
│── admissions/
│── dashboard/
│── notifications/
│── templates/
│── static/
│── media/
│── db.sqlite3
│── manage.py
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/sibi-raj26/college-management-portal.git
```

### 2. Navigate to the project

```bash
cd college-management-portal
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply migrations

```bash
python manage.py migrate
```

### 7. Run the development server

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```

---

## 📊 Modules

- User Authentication
- Student Management
- College Management
- Admission Management
- Dashboard
- Notifications
- Admin Panel

---

## 🎯 Future Enhancements

- Online Fee Payment
- Email Notifications
- PDF Admission Reports
- Student Attendance Management
- Result Management
- AI-based Admission Recommendation
- SMS Notifications

---

## 👨‍💻 Author

**S. Sibiraj**

- BE Computer Science and Engineering
- Nehru Institute of Technology
- Python & Django Developer

---

## 📄 License

This project is developed for educational and learning purposes.
