# Export Buyer Dashboard

A full-stack B2B buyer discovery, email verification, Gemini AI classification, and compliant Gmail outreach platform built with **Next.js, TypeScript, Tailwind CSS, PostgreSQL (Prisma), BullMQ/Redis, Google Gemini, and Gmail API OAuth 2.0**.

## Core Features

- **Accounts & Isolation**: Email/password signup & login + Google Sign-In (`/` scoped strictly per user).
- **Multi-Campaign Management**: Separate campaigns per product & target market (e.g. *Singing Bowls — United States*), each with its own presentation PDF attachment and email template.
- **Automated Buyer Discovery**: Multi-source discovery jobs combining Google Places API, OpenStreetMap Overpass, polite `robots.txt`-respecting website contact crawling, Hunter/Apollo/Lusha enrichment, Yelp & Trade Directory search, plus the prototype's manual search builder.
- **Duplicate Prevention**: Normalizes email, phone, website domain, and company name; enforces PostgreSQL unique keys and smart merging on discovery, manual add, and CSV/XLSX/LinkedIn import.
- **Email Verification**: Syntax check, disposable domain check, real DNS MX lookup, and ZeroBounce/NeverBounce/Hunter API verification (`VALID`, `RISKY`, `INVALID`). Invalid emails are strictly blocked from outreach.
- **Gemini AI Classification**: Classifies leads as Business Buyer / Individual / Unknown, buyer category (Importer, Wholesaler, Retailer, Wellness Store, Distributor, Showroom), fit score (0–100), and rationale.
- **Compliant Gmail Outreach & Reply Tracking**: Sends personalized emails with the campaign PDF attached via Gmail OAuth 2.0, enforces daily limits + warm-up schedule + random send delays, injects signed one-click unsubscribe links + CAN-SPAM footer, and syncs replies & bounces automatically.
- **Reports & Exports**: Interactive breakdowns by country, state, source, category, and campaign reply rate, with CSV & Excel (`.xlsx`) export.

## Quick Start

See [docs/SETUP_AND_DEPLOYMENT.md](./docs/SETUP_AND_DEPLOYMENT.md) for full setup instructions, API keys, free vs. paid service notes, and Vercel/Railway/Render deployment steps.

```bash
npm install
npm run test
```
