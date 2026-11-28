# Passport authentication demo

An Express and PostgreSQL application with two ways to reach a protected EJS page: register a local email and password, or sign in with Google. Passport maintains the login session. Local registration hashes passwords with bcrypt using 10 salt rounds.

## Configure the application

Install Node.js, npm and PostgreSQL. Create a local database and a table compatible with the queries in [index.js](index.js):

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL
);
```

Create a private root `.env` with these settings:

| Variable | Value to supply |
| --- | --- |
| `DATABASE_URL` | PostgreSQL URL for the development database |
| `SESSION_SECRET` | Fresh random secret for signing session cookies |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Credentials for your Google OAuth web application |
| `GOOGLE_CALLBACK_URL` | For local use, register `http://localhost:3000/auth/google/gradit` with Google and set the same value here |
| `PORT` | Optional, defaults to 3000 |

The Google strategy is registered at startup, so provide its configuration even when testing local login.

```sh
npm ci
node index.js
```

## Try each flow

Open `http://localhost:3000/register` to create a local account, then visit `/batman`. An unauthenticated browser visiting that page should redirect to `/login`. For Google, begin at `/auth/google`; the callback looks up or creates the user's email record before redirecting to the protected page. The [views](views) hold the forms, shared partials and protected content.

## Before hosting

Parameterize the email lookups and inserts in every authentication path. The current code interpolates email values into SQL. Store only a stable user ID in the session and configure a persistent session store and secure cookie settings for HTTPS. The repository's test command is a placeholder.
