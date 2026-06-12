# edimoMarket Bidding Tool - Design Document

## 1. Context

This document describes a proposed redesign/rebuild of the current bidding platform as a modern web application using:

- Frontend: Next.js, React, TypeScript
- Backend/data/auth: Supabase
- Database: Supabase Postgres
- Authorization: Supabase Row Level Security policies
- Server-side business actions: Supabase Edge Functions and/or Postgres RPC functions
- Hosting: Vercel for the web application, Supabase for backend services

The current PHP prototype validates the core business idea: buyers create tenders, suppliers submit bids, admins manage users/suppliers/currencies, and the system supports role-specific dashboards and tender workflows.

The goal of the new stack is to keep the business logic understandable and reviewable while improving maintainability, security boundaries, testing, and handover readiness.

## 2. Risk Level

Based on the Ecoprodukt x Bart.sk collaboration rules, this system is not a T1 tool once it is used by real suppliers.

Likely classification:

- T2 during internal pilot or limited supplier testing.
- T3 if exposed to external suppliers over the internet with real commercial bids, supplier accounts, company data, pricing, or integrations into core systems.

Important implications:

- Bart/security review should be required before production use.
- No production/customer data should be used in dev/test.
- Secrets must live only in environment/secret managers.
- Dev, staging, and production should be separated.
- Access, ownership, deployment, and incident response must be documented.

## 3. Product Scope

Core roles:

- Admin
- Buyer
- Supplier

Core workflows:

- Supplier login and account management
- Buyer creates a tender
- Buyer uploads optional tender/product image
- Supplier sees open tenders
- Supplier submits or replaces a bid
- Supplier withdraws own active bid
- Buyer sees bids on own tenders
- Buyer approves/rejects alternative goods
- Buyer closes/cancels tender
- Buyer awards winning bid
- Notifications and email events
- Admin manages users, suppliers, categories, currencies, and exchange rates

Non-core but likely future workflows:

- CRM/Odoo integration
- advanced analytics
- audit export
- supplier onboarding
- multi-company buyer model
- approval chains
- AI-assisted tender categorization or summarization

## 4. Proposed Architecture

High-level architecture:

```text
Browser
  |
  v
Next.js app on Vercel
  |
  |-- Supabase client for safe reads/writes protected by RLS
  |
  |-- Server actions/API routes for server-side rendering and controlled actions
  |
  v
Supabase
  |-- Auth
  |-- Postgres
  |-- Row Level Security
  |-- Storage
  |-- Edge Functions
  |-- Realtime/notifications where useful
```

Recommended split:

- Next.js owns UI, routing, forms, validation UX, and user flows.
- Supabase Auth owns login/session identity.
- Supabase Postgres owns source-of-truth data.
- RLS owns row-level access boundaries.
- Edge Functions/RPC own sensitive multi-step business actions.

## 5. Suggested Repository Structure

```text
.
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── login/page.tsx
│   ├── dashboard/page.tsx
│   ├── tenders/page.tsx
│   ├── tenders/[id]/page.tsx
│   ├── tenders/new/page.tsx
│   ├── my-bids/page.tsx
│   ├── admin/
│   │   ├── users/page.tsx
│   │   ├── suppliers/page.tsx
│   │   └── currencies/page.tsx
│   └── api/
│       └── health/route.ts
├── components/
│   ├── layout/
│   ├── tenders/
│   ├── bids/
│   ├── dashboard/
│   └── ui/
├── lib/
│   ├── supabase/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── middleware.ts
│   ├── auth.ts
│   ├── permissions.ts
│   ├── format.ts
│   └── validators.ts
├── supabase/
│   ├── migrations/
│   ├── functions/
│   │   ├── submit-bid/
│   │   ├── award-tender/
│   │   ├── send-notification/
│   │   └── sync-crm/
│   └── seed.sql
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── design.md
│   ├── security.md
│   └── operations.md
├── .env.example
├── .gitignore
└── README.md
```

## 6. Data Model Draft

Main tables:

```text
profiles
- id uuid primary key references auth.users(id)
- email text
- name text
- role text check in admin/buyer/supplier
- company_id uuid null
- currency_id uuid null
- is_active boolean
- must_change_password boolean
- created_at timestamptz

companies
- id uuid primary key
- name text
- company_number text
- vat_number text null
- country text null
- created_at timestamptz

suppliers
- id uuid primary key
- company_id uuid references companies(id)
- user_id uuid references profiles(id)
- status text
- created_at timestamptz

categories
- id uuid primary key
- name text
- is_active boolean

tenders
- id uuid primary key
- created_by uuid references profiles(id)
- category_id uuid references categories(id)
- title text
- quantity numeric
- unit text
- delivery_deadline date null
- note text null
- specs jsonb null
- image_path text null
- status text check in draft/open/closed/cancelled/awarded
- created_at timestamptz
- closed_at timestamptz null

bids
- id uuid primary key
- tender_id uuid references tenders(id)
- supplier_id uuid references suppliers(id)
- price_per_unit numeric
- currency_id uuid references currencies(id)
- price_eur numeric
- exchange_rate numeric
- availability text null
- payment_terms text null
- note text null
- status text check in active/withdrawn/outbid/won/lost
- is_alternative boolean
- alt_title text null
- alt_description text null
- alt_status text null
- created_at timestamptz
- updated_at timestamptz

awards
- id uuid primary key
- tender_id uuid references tenders(id)
- bid_id uuid references bids(id)
- awarded_by uuid references profiles(id)
- note text null
- notification_status text null
- notification_sent_at timestamptz null
- created_at timestamptz

notifications
- id uuid primary key
- user_id uuid references profiles(id)
- type text
- title text
- link text null
- read_at timestamptz null
- created_at timestamptz

audit_logs
- id uuid primary key
- actor_id uuid references profiles(id)
- entity_type text
- entity_id uuid
- action text
- old_values jsonb null
- new_values jsonb null
- ip inet null
- user_agent text null
- created_at timestamptz

currencies
- id uuid primary key
- code text unique
- symbol text
- is_base boolean

exchange_rates
- id uuid primary key
- currency_id uuid references currencies(id)
- rate numeric
- source text
- fetched_at timestamptz
```

## 7. IAM Model

Identity:

- User identity is provided by Supabase Auth.
- Application metadata lives in `profiles`.

Roles:

- Admin: manages users, suppliers, currencies, categories, platform settings.
- Buyer: creates tenders, sees bids on own tenders, manages own tender lifecycle.
- Supplier: sees open tenders, submits own bids, sees own bids and anonymized ranking.

Permissions:

- `create_tender`
- `view_tender`
- `close_tender`
- `cancel_tender`
- `submit_bid`
- `withdraw_own_bid`
- `approve_alt_bid`
- `award_tender`
- `manage_users`
- `manage_suppliers`
- `manage_currencies`

Scopes:

- own profile
- own supplier company
- own tender
- tenders visible to suppliers
- platform-wide admin scope

## 8. Row Level Security Strategy

RLS must be enabled for all public tables.

Recommended project setting:

- Enable Data API: yes
- Automatically expose new tables: no
- Enable automatic RLS: yes

Example policies:

```sql
alter table profiles enable row level security;
alter table tenders enable row level security;
alter table bids enable row level security;

create policy "users can view own profile"
on profiles for select
to authenticated
using (id = auth.uid());

create policy "buyers can create tenders"
on tenders for insert
to authenticated
with check (
  created_by = auth.uid()
  and exists (
    select 1 from profiles
    where profiles.id = auth.uid()
    and profiles.role in ('buyer', 'admin')
    and profiles.is_active = true
  )
);

create policy "buyers can view own tenders"
on tenders for select
to authenticated
using (
  created_by = auth.uid()
  or exists (
    select 1 from profiles
    where profiles.id = auth.uid()
    and profiles.role = 'admin'
  )
);

create policy "suppliers can view open tenders"
on tenders for select
to authenticated
using (
  status = 'open'
  and exists (
    select 1 from profiles
    where profiles.id = auth.uid()
    and profiles.role = 'supplier'
    and profiles.is_active = true
  )
);

create policy "suppliers can view own bids"
on bids for select
to authenticated
using (
  supplier_id in (
    select suppliers.id
    from suppliers
    where suppliers.user_id = auth.uid()
  )
);

create policy "buyers can view bids on own tenders"
on bids for select
to authenticated
using (
  exists (
    select 1 from tenders
    where tenders.id = bids.tender_id
    and tenders.created_by = auth.uid()
  )
);
```

Sensitive actions should not rely only on direct table inserts/updates from the browser. They should use Edge Functions or Postgres RPC functions.

## 9. Edge Functions

Use Edge Functions for actions that require secrets, multi-step transactions, external APIs, or strong auditability.

Recommended functions:

```text
submit-bid
- verifies authenticated supplier
- verifies tender is open
- validates price/currency
- marks previous active supplier bid as outbid
- inserts new bid
- writes audit log
- creates notification

award-tender
- verifies buyer/admin ownership
- verifies bid belongs to tender
- marks tender as awarded
- marks winning bid as won
- marks other bids as lost
- writes award record
- writes audit log
- sends notification/email

send-notification
- sends transactional email via Brevo/SendGrid
- writes delivery status

sync-crm
- pushes approved/awarded results to CRM/Odoo
- only enabled after Bart-approved integration review
```

Example frontend call:

```ts
const { data, error } = await supabase.functions.invoke("submit-bid", {
  body: {
    tender_id: tenderId,
    price_per_unit: price,
    currency_id: currencyId,
    note,
  },
});
```

## 10. Storage

Supabase Storage buckets:

```text
tender-images
attachments
exports
```

Rules:

- Allow only JPG, PNG, WEBP for tender images.
- Avoid SVG uploads unless sanitized and explicitly approved.
- Limit image size.
- Rename files server-side or use generated object paths.
- Keep sensitive exports private.
- Use signed URLs for private files.

## 11. Security Requirements

Baseline:

- No secrets in source code.
- Separate dev/staging/prod Supabase projects.
- RLS enabled on all public tables.
- Service role key only in server/Edge Function environments.
- Never expose service role key to browser.
- Strong password policy or SSO/MFA where appropriate.
- MFA recommended for admin and buyer roles.
- Audit log for all tender/bid lifecycle changes.
- Dependency scans via Dependabot/Renovate.
- SAST/security linting where practical.
- No production data in dev/test.

High-risk areas:

- IDOR/BOLA: supplier accessing another supplier's bid.
- Bid manipulation after close/award.
- Incorrect RLS policy exposing bids or company identities.
- File upload abuse.
- Leaked service role key.
- Missing audit trail.
- Incorrect CRM/core integration.

## 12. Testing Strategy

Unit tests:

- formatting helpers
- validators
- role/permission helper functions

Integration tests:

- RLS policy behavior using test users
- submit bid flow
- award tender flow
- alternative bid approval
- upload path handling

E2E tests:

- buyer creates tender
- supplier submits bid
- supplier cannot see competitor identity
- buyer awards tender
- unauthorized role cannot access admin pages

Security regression tests:

- supplier cannot read all bids
- buyer cannot modify another buyer's tender
- unauthenticated user cannot access protected data
- direct table insert fails where Edge Function is required
- expired/closed tender rejects bid submission

## 13. Deployment

Recommended environments:

```text
local
dev
staging
production
```

Deployment model:

- Vercel deploys Next.js.
- Supabase hosts Auth, DB, Storage, Edge Functions.
- Migrations are versioned in Git.
- Production deploys require PR review for T2/T3.

Required documentation:

- README with local setup
- environment variables
- deployment process
- Supabase project ownership
- recovery/backup process
- incident contact

## 14. Open Questions for Bart/Team Lead

1. Is Next.js + Supabase an acceptable stack for a T2/T3 tool?
2. Who owns Supabase production access and billing?
3. Should supplier-facing production be classified as T3 by default?
4. Are RLS policies acceptable as the primary authorization boundary?
5. Should bidding logic live in Edge Functions, Postgres RPC, or a separate backend service?
6. What audit log detail is required for commercial disputes?
7. What data must never leave controlled infrastructure?
8. Are Vercel and Supabase approved vendors for production?
9. What is the required backup and retention policy?
10. Is MFA mandatory for admin/buyer users?
11. How should CRM/Odoo integration be reviewed and deployed?
12. What SLA is expected for Bart review before production releases?

## 15. Recommendation

For prototyping and controlled pilot:

```text
Next.js + Supabase Pro + Vercel
```

For production supplier-facing use:

```text
Proceed only after Bart review of:
- architecture
- data model
- RLS policies
- Edge Functions/RPC design
- environment separation
- deployment process
- audit log
- incident response
```

The safest pattern is:

```text
Next.js for UI
Supabase RLS for row-level data protection
Edge Functions/RPC for sensitive business actions
Audit logs for accountability
Bart review for T2/T3 production readiness
```
