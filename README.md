# AutoPulse API

Backend for a vehicle service management app: customers, vehicles, service records, bills and reminders.
The web app is in [serveefleet_frontend](https://github.com/PramodY2802/serveefleet_frontend).

## Features

- Sign-in with email or Google, refresh tokens, and password reset by OTP
- Customers, vehicles and service history
- Itemised bills that stay in step with service updates
- Reminders that can be acknowledged, snoozed or cancelled
- Rate limiting, security headers and request logging

## Tech

Node.js, Express 5, MongoDB (Mongoose), Passport, Jest, Docker

## Run it

```bash
npm install
npm run dev
```

Create a `.env` file first with these names:

`PORT`, `MONGO_URI`, `JWT_SECRET`, `REFRESH_TOKEN_SECRET`, `FRONTEND_URL`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_USER`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`

Run the tests with `npm test`. Check that the server is up at `GET /health`.

## API

| Path | Purpose |
|---|---|
| `/api/auth` | Sign-in and account |
| `/api/customers` | Customers |
| `/api/vehicles` | Vehicles |
| `/api/services` | Service records |
| `/api/bills` | Bills |
| `/api/reminders` | Reminders |
