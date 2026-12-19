# Repair Tracker - Security Threat Model and OWASP Review

## Project Overview

Repair Tracker is a web application designed to manage repair tickets, customer requests, technician accounts, and inventory. The application uses Python, Flask, SQLite, Redis, and Docker.

## Threat Model

The main assets that need protection are customer information, technician accounts, repair records, uploaded photos, inventory information, and application configuration.

Potential threats include unauthorized users, malicious file uploads, stolen login credentials, database attacks, and accidental data loss.

| Threat | Risk Level | Recommended Mitigation |
|---|---|---|
| Unauthorized access | High | Verify authentication and role permissions on protected routes. |
| Password theft | High | Store passwords using secure password hashing. |
| Exposed secret key | High | Store the secret key in an environment variable. |
| SQL injection | Medium | Continue using parameterized SQL queries. |
| Malicious file uploads | High | Validate file types, filenames, and upload sizes. |
| Customer data exposure | High | Restrict access to customer records and uploaded photos. |
| Data loss | High | Create database backups and test recovery. |
| Cross-site request forgery | Medium | Add CSRF protection to forms that change data. |

## OWASP Security Review

### Broken Access Control

The application includes login checks and administrator role checks. Additional testing should verify that all protected routes enforce the correct permissions.

### Cryptographic Failures

Passwords appear to be stored without hashing, and the application uses a hardcoded secret key. These should be improved before production deployment.

### Injection

Several database operations use parameterized SQL queries, which help reduce SQL injection risks. All remaining database queries should be reviewed.

### Security Misconfiguration

Debug mode is enabled when the application is started directly. The Docker configuration uses Gunicorn instead. Debug mode should remain disabled in production.

### Authentication Failures

The application includes login validation, logout functionality, and a 60-minute session expiration. Password hashing and login rate limiting would improve security.

### Vulnerable Dependencies

The application uses external Python packages. Regular dependency scans and updates should be performed to identify known vulnerabilities.

### Security Logging and Monitoring

GitHub Actions provides pipeline and container logs. Additional application-level logging should be implemented to monitor suspicious activity and failed login attempts.

## Security Verification

The automated test suite contains 33 passing tests, including login, inventory, ticket management, and integration tests. The login tests verify valid and invalid credentials, protected ticket access, and logout functionality.

These tests provide useful verification but do not guarantee that the application is free of security vulnerabilities.

## Conclusion

Repair Tracker has several basic security protections, but there are improvements that should be made before using it in a real business environment. My main priorities would be improving password storage, protecting the application secret key, validating uploads, and reviewing access permissions.