# 🔐 SafeVault Secure Application

This project is a secure backend application developed as part of a security-focused capstone assignment. It includes secure coding practices for input validation, SQL injection prevention, authentication, and role-based access control (RBAC). The application also features testing and logging to ensure reliability and traceability.

---

## ✅ Features

- **Input Validation:** All user input is sanitized and validated to prevent injection and malformed data.
- **SQL Injection Prevention:** Uses parameterized queries or ORM to eliminate risks of SQL injection.
- **Authentication:** JWT-based authentication system for secure login and session handling.
- **Authorization:** Role-based access control to manage user permissions (`Admin`, `User`, etc.).
- **Security Testing:** Includes unit and integration tests for authentication and input validation.
- **Vulnerability Fixes:** Resolved common issues such as XSS, unvalidated inputs, and raw SQL.

---

## 🛠️ Technologies Used

- ASP.NET Core / Node.js / Python (choose based on your stack)
- SQL Server / PostgreSQL / SQLite
- JWT (JSON Web Tokens)
- Microsoft Copilot (for assisted development and debugging)
- Unit Testing Framework (xUnit / Jest / Pytest)

---

## 📁 Project Structure
/safevault-secure-app
│
├── /auth # Authentication logic (JWT, login, registration)
├── /routes # Secured API endpoints
├── /models # Database schemas / ORM models
├── /middleware # RBAC and input validation middleware
├── /tests # Unit and integration tests
├── README.md # Project documentation
└── app.config / .env # Configuration and secrets
---

## 🚨 Security Summary

| Issue                       | Resolved By                              |
|-----------------------------|------------------------------------------|
| SQL Injection               | Parameterized queries                    |
| XSS                         | Escaping user input on output            |
| Unvalidated Input           | Input validation using regex and checks  |
| Broken Auth                 | JWT with expiration and signature check  |
| Role Escalation             | Role-based route protection              |

---

## 🤖 LLM (Copilot) Contribution

- Suggested secure coding patterns and parameterized query usage
- Helped structure RBAC middleware logic
- Identified potential null and edge cases
- Recommended tests for high-risk endpoints

---