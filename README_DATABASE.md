# Database and identity configuration

Bitlock uses PostgreSQL through Django ORM in production and supports a local development database.

## Environment values

Configure these variables in the deployment platform or an ignored local `.env` file:

- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_HOST`
- `DB_PORT`
- `DJANGO_SECRET_KEY`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `EMAIL_HOST_USER`
- `EMAIL_HOST_PASSWORD`
- `NEWSDATA_API_KEY` when the news integration is enabled

Never commit real database, OAuth, email, or API credentials.

## Google sign-in data flow

1. Google Identity Services supplies a short-lived ID token to the frontend.
2. The Django backend verifies the token against `GOOGLE_CLIENT_ID`.
3. The backend reads only the verified **email** and **display name** fields needed to create or match an account.
4. It stores the email, a derived username, the name, verification state, and an account-type flag in PostgreSQL.
5. The raw Google token is not persisted. Google contacts, Drive data, profile photos, and other scopes are not requested.
6. The application issues its own short-lived access token and longer-lived refresh token.

Google-account users authenticate through Google; password-based sign-in remains a separate flow for email/password users.

## Operations

- Run migrations with `python manage.py migrate`.
- Back up PostgreSQL with a secured `pg_dump` process controlled by the deployment environment.
- Keep OTP values short-lived and clear them after verification or reset.
- Rotate database, OAuth, and Gmail app-password credentials in the provider dashboards when ownership changes.