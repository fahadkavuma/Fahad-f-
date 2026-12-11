# Fahad — Personal Finance & Wealth

Mobile-first personal finance workspace built with Next.js, Supabase Auth/Postgres, and Recharts. Black/white visual system with restrained glassmorphism.

## Current scope
- Email/password sign-up and sign-in
- Supabase session middleware and protected dashboard
- Auto-created personal accounts on signup
- Income, expense, transfer and debt-payment capture
- Balance-derived overview, six-month cash-flow line chart and account allocation donut
- Date display uses Africa/Kampala; transaction dates default to the device's current date
- User-owned rows protected by Supabase RLS

## Setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Copy `.env.example` to `.env.local` and set:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. In Supabase Auth settings, configure the site URL and redirect URLs for local and production domains.
5. Run `npm install`, then `npm run dev`.
6. Deploy the repository to Vercel and add the same environment variables.

## Important
This is an initial authenticated application scaffold, not a finished financial product. Before real use, add robust debt/asset records, transaction editing/reversal, reconciliation, audit history, backup/export, server-side validation and automated tests. Opening balances are currently zero; don't treat them as verified until entered and reconciled. The dashboard's account totals are not yet a full net-worth calculation because liabilities and separately tracked asset valuations are not yet implemented.
