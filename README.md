# RMG Workforce 360

A proposed workforce information platform for Bangladesh's Ready-Made Garment sector.

## Current release: Demo foundation

This repository contains a responsive Next.js demo with:
- National overview dashboard and illustrative charts
- Worker registry with search and status filtering
- Fictional worker profile drawer and employment timeline
- Session-only demo worker registration
- CSV export
- Factory directory
- National analytics sample view
- Navigation scaffolds for employment, separation, verification, training, grievances, reports, audit, stakeholder portals and administration
- Responsive desktop/mobile layout

**Important:** This is not yet a production workforce system. The additional modules are interface foundations, not fully implemented workflows. Demo metrics and identities are fictional. No BGMEA, BKMEA, DIFE or government integration or endorsement is represented.

## Run locally

Requirements: Node.js 20+

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000

The public demo works without Supabase credentials. Supabase is not wired into the demo UI yet.

## Production implementation path

1. Provision Supabase project and configure Auth.
2. Apply reviewed SQL migrations in `supabase/migrations`.
3. Implement server-side authorization and tenant-scoped queries.
4. Add secure document storage, retention and consent flows.
5. Complete workflow modules and automated tests.
6. Complete security, privacy and legal review before importing any real worker data.

Never put a Supabase service-role key in browser code. Do not import actual worker personal information into this demo.
