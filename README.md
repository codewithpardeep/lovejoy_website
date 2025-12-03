Lovejoy Antique Dealer – Secure Web Application (Coursework Project)

A secure web application built for Lovejoy, a local antique dealer who needs:

✔ Customer registration

✔ Secure login

✔ Password policy enforcement

✔ Password recovery

✔ Antique evaluation request form

✔ Photo upload support

✔ Listing of submitted evaluation requests

This project is developed as part of the University coursework using Python (Flask) as the backend.

🚀 Features (MVP Requirements)
1. User Registration

Users can create an account with:

Full name

Email address

Password

Contact number

Passwords stored securely using hashing (bcrypt)

2. Secure Login

Login using email + password

Secure session management

Protection against:

Brute force attacks

SQL injection

Credential stuffing

3. Password Policy

Enforces:

Minimum length

Uppercase + lowercase

Numbers

Symbols
Provides:

Strength meter

Password tips

Secure password reset flow

4. Password Recovery

Users can reset their password via email token

Time-limited reset links

Secure token generation

5. Request Evaluation Page

Users can:

Submit item name

Item description

Estimated age

Estimated origin

Additional comments

6. Photo Upload

Multiple images accepted

Secure file handling

File type validation

Prevents malicious upload exploitation

7. Request Listing Page

Logged-in users can view all evaluation requests they submitted

Admin/staff can view all requests (optional extension)

🛠️ Tech Stack
Backend

Python

Flask

Jinja2 templating

SQLite / PostgreSQL (your choice)

Security

bcrypt

Flask-Login

CSRF protection

Input validation

Secure cookies

Strong password rules
