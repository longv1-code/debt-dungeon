# Debt Dungeon

Debt Dungeon turns debt payoff into an RPG. Add each debt as a boss, record payments as attacks, and track your progress as you work toward defeating them.

## Features

- Track debts by type, balance, interest rate, and minimum payment.
- Log payments and review payment history.
- View total debt, total paid, active bosses, and defeated bosses.
- Explore advanced debt and payment analytics with charts.
- Sign in with Clerk and check out securely through Stripe.
- Choose between two tiers:
  - **Adventurer:** free, with up to 3 active bosses.
  - **Knight:** a one-time purchase, with unlimited active bosses and advanced analytics.

## Tech stack

- **Frontend:** React, Vite, React Router, Clerk, and Chart.js
- **Backend:** Node.js, Express, TypeScript, and Clerk
- **Database:** PostgreSQL with Prisma
- **Payments:** Stripe Checkout and webhooks

## Requirements

- Node.js and npm
- PostgreSQL database
- Clerk application
- Stripe account (needed for Knight checkout and payment webhooks)

## Local development

The frontend and backend are separate npm projects. Open two terminals from the repository root.

### 1. Configure the backend

Create `backend/.env`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/debt_dungeon?schema=public"
PORT=5000
FRONTEND_URL="http://localhost:5173"

CLERK_SECRET_KEY="your-clerk-secret-key"
CLERK_WEBHOOK_SECRET="your-clerk-webhook-signing-secret"

STRIPE_SECRET_KEY="your-stripe-secret-key"
STRIPE_KNIGHT_PRICE_ID="your-stripe-knight-price-id"
STRIPE_WEBHOOK_SECRET="your-stripe-webhook-signing-secret"
```

Use your own credentials and database URL; do not commit secret keys. Configure Clerk to send user events to `POST /webhooks/clerk`. Configure Stripe to send `checkout.session.completed` events to `POST /api/stripe/webhook`.

Install dependencies, apply the existing database migrations, and start the API:

```bash
cd backend
npm install
npm run prisma:migrate
npm run dev
```

The API listens on port `5000` by default. Its health endpoint is `http://localhost:5000/api/health`.

### 2. Configure the frontend

Create `frontend/.env`:

```env
VITE_CLERK_PUBLISHABLE_KEY="your-clerk-publishable-key"
VITE_API_URL="http://localhost:5000/api"
```

In another terminal, install dependencies and start Vite:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). The backend's CORS configuration allows this development origin.

## Useful commands

Run these from the corresponding `backend` or `frontend` directory:

| Command | Project | Purpose |
| --- | --- | --- |
| `npm run dev` | Frontend | Start the Vite development server |
| `npm run build` | Frontend | Build the production frontend |
| `npm run lint` | Frontend | Run ESLint |
| `npm run dev` | Backend | Start the API with automatic reload |
| `npm start` | Backend | Start the API |
| `npm run build` | Backend | Compile the TypeScript backend |
| `npm run prisma:generate` | Backend | Generate the Prisma client |
| `npm run prisma:migrate` | Backend | Apply committed migrations |

## API overview

Protected endpoints require a valid Clerk session.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Check API availability |
| `GET`, `POST` | `/api/debts` | List or create debts |
| `GET`, `PATCH`, `DELETE` | `/api/debts/:id` | Read, update, or delete a debt |
| `GET`, `POST` | `/api/debts/:id/payments` | List or record payments |
| `GET` | `/api/stats` | Get debt and payment statistics |
| `GET` | `/api/user/me` | Get the signed-in user's profile and tier |
| `POST` | `/api/stripe/checkout` | Create a Knight checkout session |

## Project structure

```text
backend/
  controllers/   API handlers
  middleware/    Authentication, validation, and error handling
  prisma/        Database schema and migrations
  routes/        API and webhook routes
  services/      Business logic
frontend/
  src/
    components/  Reusable UI components
    hooks/       Data and profile hooks
    pages/       Landing, pricing, dashboard, and stats pages
    utils/       Formatting and other shared utilities
```