# NovaGPT

NovaGPT is a full stack AI chat application built with React, Express, and MongoDB. It uses Groq for AI responses and supports account registration, email verification, Google sign in, chat history, and password recovery.

**Live app:** [https://novagpt-one.vercel.app/](https://novagpt-one.vercel.app/)

## Features

- Chat with Groq models and choose a model for each conversation.
- Sign up with email verification, sign in with a password or Google, and reset a forgotten password.
- Keep, revisit, and delete conversation threads. Thread titles are generated from the conversation topic.
- Use a curated prompt library and view your account's prompt quota.
- Free accounts can send 20 prompts per 24-hour quota window.

### Available models

- `openai/gpt-oss-20b` — default model
- `openai/gpt-oss-120b` — for more complex queries
- `openai/gpt-oss-safeguard-20b` — safety-focused model

## Technology

| Area | Technologies |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| AI | Groq API |
| Authentication | JWT, Google OAuth, bcrypt |
| Email | Brevo API, Resend API, or SMTP |

## Run locally

### Requirements

- Node.js and npm
- A MongoDB database, local or hosted
- A Groq API key for live AI responses
- An email provider for verification and password reset emails

### 1. Get the code and install dependencies

```bash
git clone <your-repository-url>
cd NovaGPT

cd Backend
npm install

cd ../Frontend
npm install
```

### 2. Configure the backend

Create `Backend/.env`:

```env
PORT=5001
MONGO_URI=mongodb://localhost:27017/novagpt
GROQ_API_KEY=your_groq_api_key
JWT_SECRET_KEY=replace_with_a_long_random_secret

# The frontend address used for OAuth redirects and email links
FRONTEND_URL=http://localhost:5174

# Optional: enable Google sign in
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:5001/api/auth/google/callback

# Configure at least one email provider.
# Brevo:
BREVO_API_KEY=
BREVO_FROM_EMAIL=
BREVO_FROM_NAME=NovaGPT Support

# Or Resend (requires a verified sender address):
RESEND_API_KEY=
RESEND_FROM=

# Or SMTP for local development:
SMTP_USER=
SMTP_PASS=
SMTP_HOST=
SMTP_PORT=587
SMTP_FROM=
```

Google sign in is optional. Add the callback URL to the authorized redirect URIs in your Google OAuth client. For local email testing only, `DEV_SHOW_OTP=true` can expose the verification code when delivery is unavailable; do not enable it in production.

### 3. Configure the frontend

For local development, the Vite server runs on `http://localhost:5174` and the backend on port `5001`. The frontend resolves the local API address automatically, so no frontend environment file is needed.

When deploying the frontend and backend separately, set `VITE_API_URL` in the frontend build environment to the public backend origin, for example:

```env
VITE_API_URL=https://your-backend-domain.example
```

Set the backend's `FRONTEND_URL` to the deployed frontend URL as well. Configure `PUBLIC_FRONTEND_URL` if the backend should use a specific public URL for email links. The backend must allow the frontend origin through its production CORS settings.

### 4. Start both servers

In one terminal:

```bash
cd Backend
npm run dev
```

In another terminal:

```bash
cd Frontend
npm run dev
```

Open [http://localhost:5174](http://localhost:5174).

## Deployment

The frontend is configured for Vercel with the Vite build output in `Frontend/dist`. The Express API is a separate service and needs a persistent MongoDB connection. Configure the production environment variables above in the respective hosting dashboards; never commit API keys, database credentials, or JWT secrets. Set `VITE_API_URL` to the deployed API origin before building the frontend.

## Developer

**Shweta Vhannure**
