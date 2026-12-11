# Bitlock Starter Template

A reusable Django authentication and verification template for building secure account workflows quickly.

## Stack

- Django and Django REST Framework
- PostgreSQL and Django ORM
- Google Identity Services OAuth
- JWT access and refresh tokens
- Gmail SMTP for verification and password-reset OTPs

## Authentication architecture

For Google sign-in, the frontend sends a Google ID token to the backend. Django verifies the token using the configured Google client ID, reads the verified email and display name, creates or matches the user, and issues application JWTs.

The application stores only the minimum account records needed by the starter: email, derived username, display name, verification status, account type, and normal Django authentication metadata. It does not request Google contacts, Drive files, photos, or other broad scopes, and it does not save the raw Google token.

The separate email/password path hashes passwords through Django and uses short-lived OTPs for verification and password reset. Gmail credentials are supplied through environment variables and should use a Google app password.

## Infrastructure

- PostgreSQL for application data
- Google OAuth and Gmail SMTP as managed identity/email services
- JWT-based API authentication
- Environment-based provider credentials
- Migration, backup, and restore workflow documented in `README_DATABASE.md`

## Template use

Use **Use this template** on GitHub, copy `backend/.env.example`, set provider values in the local/deployment environment, migrate the database, and start the Django application.

## Privacy and security

- Never commit Google client secrets, database credentials, SMTP app passwords, or JWT secrets.
- Grant only identity scopes required for sign-in.
- Rotate provider credentials if a hosting or repository owner changes.
- Use HTTPS and a restricted allowed-origin configuration in production.