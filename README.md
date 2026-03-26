# Next.js + Stripe + Supabase (Template)

This project is a production-ready starter that includes:
- Authentication with Supabase
- Subscription payments with Stripe
- Transactional email workflows (via Resend)

## Requirements
- Node.js 18+
- A Supabase project
- A Stripe account (webhooks enabled)
- A Resend account (verified sending domain)

## Setup
1. Install dependencies:
   - `npm install`
2. Copy environment variables:
   - `cp .env.example .env.local`
3. Fill in the required values in `.env.local`:
   - Supabase: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
   - Stripe: `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_STRIPE_BUTTON_ID`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
  - Resend: `RESEND_API_KEY`, `INTERNAL_API_KEY`, `EMAIL_FROM`

## Run locally
1. Start the dev server:
   - `npm run dev`
2. Open:
   - `http://localhost:3000`

## Notes
- Do not commit `.env.local`.
- Stripe webhook endpoint is expected at: `/api/stripe/webhook`.
- Email sending uses the `EMAIL_FROM` value (see `services/emailService.ts`).

