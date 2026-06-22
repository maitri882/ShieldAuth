# ShieldAuth

A secure desktop authentication system built with Python that combines password-based login with Two-Factor Authentication (2FA) for enhanced account security.

---

## Overview

ShieldAuth Desktop is a modern authentication application designed to demonstrate secure login workflows commonly used in real-world software systems. The application integrates password hashing, email-based OTP verification, and a user-friendly graphical interface to provide strong protection against unauthorized access.

The project follows security best practices by ensuring that passwords are never stored in plain text and that users must successfully complete a second verification step before gaining access to their accounts.

---

## Features

### User Authentication

* User Registration
* Secure Login System
* Email Validation
* Password Strength Checker
* User-Friendly Error Handling
* Secure Session Management

### Security Features

* bcrypt Password Hashing
* Two-Factor Authentication (2FA)
* One-Time Password (OTP) Verification
* OTP Expiration Mechanism
* Protected Authentication Workflow
* Security Event Logging

### Graphical User Interface

* Built with CustomTkinter
* Modern Desktop Design
* Dark Mode Support
* Light Mode Support
* Responsive Forms
* Smooth Navigation Between Screens

### Database Management

* SQLite Database Integration
* Secure User Storage
* OTP Session Tracking
* Login Activity Records
* Unique Email Enforcement

### User Dashboard

* Profile Information Display
* Last Login Information
* Security Status Overview
* Secure Logout Functionality

---

## Technology Stack

| Component            | Technology     |
| -------------------- | -------------- |
| Programming Language | Python 3.10+   |
| GUI Framework        | CustomTkinter  |
| Database             | SQLite         |
| Password Security    | bcrypt         |
| OTP Generation       | pyotp          |
| Email Service        | smtplib        |
| Architecture         | Modular Design |

---

## Project Structure

```
ShieldAuthDesktop/
│
├── main.py
├── config.py
├── database/
├── models/
├── services/
├── ui/
├── utils/
├── security/
└── assets/
```

---

## Installation

### Clone the Project

```bash
git clone <repository-url>
cd ShieldAuthDesktop
```

### Create Virtual Environment

```bash
python -m venv venv
```

#### Linux / macOS

```bash
source venv/bin/activate
```

#### Windows

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

```bash
python main.py
```

When launched, the application will:

* Create required database tables automatically
* Open the login screen
* Allow new user registration
* Support OTP-based login verification

---

## Authentication Workflow

### Registration Process

1. Create a new account.
2. Enter username, email address, and password.
3. Password is securely hashed using bcrypt.
4. User information is stored in the database.
5. Account becomes available for login.

### Login Process

1. User enters email and password.
2. Credentials are validated.
3. OTP is generated.
4. OTP is sent to the registered email address.
5. User submits the OTP.
6. OTP verification is completed.
7. Access is granted to the dashboard.

---

## Email Configuration

To enable email-based OTP delivery, configure SMTP credentials in the application settings.

Example:

```python
EMAIL_ADDRESS = "your_email@example.com"
EMAIL_PASSWORD = "your_app_password"
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 465
```

### Important

* Never store credentials directly in public repositories.
* Use environment variables whenever possible.
* Use application-specific passwords instead of account passwords.

---

## Security Practices Implemented

* Password Hashing with bcrypt
* Two-Factor Authentication
* OTP Expiration Control
* Input Validation
* Duplicate Account Prevention
* Secure Authentication Flow
* Database Integrity Constraints
* Modular Security Architecture

---

## Future Enhancements

Potential upgrades include:

* Google Authenticator Integration
* Time-Based OTP (TOTP)
* Password Reset via Email
* Login Attempt Limiting
* Device Recognition
* Session Timeout Controls
* Administrative Dashboard
* Multi-User Role Management
* Audit Reports
* Account Recovery Features

---

## Educational Value

This project demonstrates practical implementation of:

* Authentication Systems
* User Management
* Cybersecurity Fundamentals
* Password Security
* Two-Factor Authentication
* Database Design
* Python GUI Development
* Secure Coding Practices

---

## Disclaimer

This project is intended for educational, learning, and portfolio purposes.

Before deploying in a production environment, consider implementing:

* Environment Variable Management
* Encrypted Data Storage
* Secure Secret Management
* Centralized Logging
* Advanced Session Handling
* HTTPS-Based Communication
* Comprehensive Security Auditing

---

## License

This project is available for educational and personal use. Modify and extend it according to your requirements.