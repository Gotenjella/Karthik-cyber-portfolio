
# Trishul USB Shield

## Overview

Trishul USB Shield is a Windows endpoint security application developed using Python and Tkinter to prevent unauthorized access through USB mass-storage devices.

The application provides administrators with USB access management, user authentication, role-based access control, device monitoring, and audit logging.

## Objectives

- Prevent unauthorized USB storage access.
- Reduce the risk of USB-based data leakage.
- Implement role-based access control.
- Monitor USB device insertion and removal.
- Maintain security audit logs.

## Key Features

- Enable and disable USB mass-storage access.
- Root, Administrator, and User roles.
- Two-step authentication.
- Account lockout after three failed login attempts.
- PBKDF2-HMAC-SHA256 password hashing.
- Background USB device monitoring.
- Integrity-protected audit logs.
- Graphical user interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Tkinter | Graphical user interface |
| Windows Registry | USB storage access control |
| PBKDF2-HMAC-SHA256 | Password security |
| SHA-256 | Audit log integrity verification |

## How It Works

1. The user authenticates to the application.
2. Role-based permissions determine available operations.
3. Authorized administrators manage USB storage access.
4. Background monitoring detects removable device activity.
5. Security-related activities are recorded in audit logs.

## System Requirements

- Windows 10 or Windows 11
- Python 3
- Administrator privileges for USB access management
- Required Python dependencies

## Installation and Usage

1. Download the project files.
2. Install Python 3.
3. Install any required dependencies using:

    pip install -r requirements.txt

4. Run the following command from an administrator terminal:

    python TRISHUL_USB_SHIELD.py

## Security Applications

- Endpoint security
- USB device access control
- Data leakage prevention
- Insider threat risk reduction
- Security monitoring and auditing

## Project Documentation

- [Project Report](Documentation/PROJECT%20REPORT%20final.pdf)
- [Project Presentation](Documentation/TRISHUL_USB_SHIELD_Presentation.pdf)
- [Application Screenshots](Screenshots.pdf)
- [Source Code](TRISHUL_USB_SHIELD.py)  

## Limitations

- Designed for Windows operating systems.
- Administrator privileges are required.
- Focuses on USB mass-storage devices.
- Does not replace enterprise EDR or DLP solutions.

## Developer

Jella Karthik Markandeya

Independently developed as a personal cybersecurity project.

## Disclaimer

This application is intended for educational purposes and authorized endpoint security management.
