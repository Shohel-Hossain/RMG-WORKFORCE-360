# Vercel deployment

1. Extract this project and push the repository to GitHub.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: Next.js. Build command: `npm run build`.
4. No environment variables are required for the demo-only release.
5. Deploy and test the generated URL on desktop and mobile.

## Before production
- Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` only after implementing the Supabase client and auth flows.
- Configure production secrets in Vercel, never commit `.env.local`.
- Complete the SQL migration review and test every RLS policy with separate test users.
- Enable backups, monitoring, rate limits and incident response.
- Obtain legal review and written institutional permissions before branding or data exchange with BGMEA, BKMEA, DIFE or public agencies.
- Do not publish real worker data or sensitive personal records in a public demo.

Deployment of this source package is not itself a deployment to Vercel. A live URL exists only after the owner completes the GitHub/Vercel steps.
