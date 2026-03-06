# SwapConnect Zambia 🇿🇲

A full-stack platform for Zambian civil servants to find transfer swap partners. Built with Next.js 14, Supabase, and DPO PayGate.

## Features

- 🔐 **Authentication** – Supabase Auth (email/password)
- 👤 **Civil Servant Profiles** – Employment details, location, preferences
- 🤝 **Smart Matching** – Perfect & close match algorithm by position, salary scale, location
- 💳 **DPO PayGate Payments** – Subscriptions via mobile money & card
- 📊 **Dashboard** – Matches, notifications, subscription management
- 📱 **SMS & Email Alerts** – Notifications for new matches
- 🗺️ **All 10 Zambia Provinces** – 80+ districts pre-loaded

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) |
| Backend | Next.js API Routes |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| Payments | DPO PayGate |
| Styling | Tailwind CSS |
| Hosting | Vercel (recommended) |

## Quick Start

### 1. Clone and Install

```bash
git clone <your-repo>
cd swapconnect-zambia
npm install
```

### 2. Set Up Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** and run the migration:
   ```sql
   -- Copy and paste the contents of: supabase/migrations/001_initial.sql
   ```
3. Get your project URL and keys from **Settings > API**

### 3. Set Up DPO PayGate

1. Register at [dpopay.com](https://dpopay.com) or contact DPO Group Zambia
2. Get your **Company Token** and **Service Type** from your DPO dashboard
3. Set the API URLs:
   - **Production**: `https://secure.3gdirectpay.com/API/v6/`
   - **Test**: `https://secure.3gdirectpay.com/API/v6/` (use test credentials)

### 4. Configure Environment Variables

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# DPO PayGate
DPO_COMPANY_TOKEN=your-company-token
DPO_SERVICE_TYPE=your-service-type-number
DPO_API_URL=https://secure.3gdirectpay.com/API/v6/
DPO_PAY_URL=https://secure.3gdirectpay.com/payv2.php
```

### 5. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Deployment to Vercel

### Option A: Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

### Option B: GitHub + Vercel Dashboard

1. Push code to GitHub
2. Connect repo at [vercel.com](https://vercel.com)
3. Add environment variables in Vercel dashboard
4. Deploy!

### After Deployment

1. Update `NEXT_PUBLIC_APP_URL` to your production URL
2. Add the production URL to Supabase **Authentication > URL Configuration**:
   - Site URL: `https://your-domain.com`
   - Redirect URLs: `https://your-domain.com/auth/callback`
3. Update DPO PayGate redirect URL to your production domain

## Project Structure

```
swapconnect-zambia/
├── app/
│   ├── page.tsx              # Home/landing page
│   ├── login/page.tsx        # Login
│   ├── register/page.tsx     # Registration
│   ├── how-it-works/         # How it works page
│   ├── pricing/              # Pricing page
│   ├── about/                # About page
│   ├── contact/              # Contact page
│   ├── payment/
│   │   └── success/          # Payment success/callback
│   ├── dashboard/
│   │   ├── page.tsx          # Dashboard home
│   │   ├── profile/          # Profile management
│   │   ├── matches/          # View matches
│   │   └── subscription/     # Subscription/payment
│   └── api/
│       ├── dpo/
│       │   ├── create-token/ # Create DPO payment token
│       │   └── verify-payment/ # Verify DPO payment
│       └── contact/          # Contact form submission
├── components/
│   ├── Navbar.tsx
│   └── Footer.tsx
├── lib/
│   ├── supabase.ts           # Browser Supabase client
│   ├── supabase-server.ts    # Server Supabase clients
│   ├── dpo.ts                # DPO PayGate integration
│   └── matching.ts           # Transfer matching algorithm
├── supabase/
│   └── migrations/
│       └── 001_initial.sql   # Full database schema
└── middleware.ts             # Auth middleware
```

## Database Schema

| Table | Purpose |
|-------|---------|
| `profiles` | Civil servant profiles |
| `transfer_requests` | Active transfer requests |
| `matches` | Matched pairs |
| `subscriptions` | Payment subscriptions |
| `payments` | Payment records |
| `notifications` | User notifications |
| `messages` | Match messaging |
| `contacts` | Contact form submissions |
| `zambia_locations` | Province/district reference |

## Payment Flow

```
User selects plan
    ↓
POST /api/dpo/create-token
    ↓
DPO token created → redirect to DPO payment page
    ↓
User pays (mobile money / card)
    ↓
DPO redirects to /payment/success?subscription=ID&TransactionToken=TOKEN
    ↓
POST /api/dpo/verify-payment
    ↓
Payment verified → subscription activated → matching runs
```

## Matching Algorithm

The algorithm finds matches based on:
1. **Same position** (mandatory) – e.g., Teacher ↔ Teacher
2. **Same salary scale** (mandatory) – e.g., PS5 ↔ PS5  
3. **Bidirectional location desire** – A wants B's location, B wants A's location
4. **District/station precision** – More specific = higher score

Match types:
- **Perfect Match** (score 75+): Same position, salary scale, and bidirectional location match at province+district level
- **Close Match** (score 50-74): Same position, salary scale, with partial location match

## Subscription Plans

| Plan | Price | Duration |
|------|-------|----------|
| Monthly | K10 | 30 days |
| 3 Months | K22 | 90 days |
| 6 Months | K49 | 180 days |
| 9 Months | K76 | 270 days |
| Annual | K90 | 365 days |

## License

MIT License - © 2025 SwapConnect Zambia
