# Security and implementation status

## Included in this package
- Demo-only responsive interface
- Fictional worker/factory records
- Search, status filter, profile drawer, session-only add form and CSV export
- PostgreSQL starting schema with RLS enabled and no permissive policies

## Not implemented yet
- Supabase Auth wiring and server-side data access
- Production RBAC policy functions and tested RLS policies
- Persistent worker/factory CRUD
- Actual grievance, appeal and verification workflows
- PDF/XLSX reporting
- Email/SMS provider integration
- BGMEA/BKMEA/DIFE/government API connections
- Automated test suite and security penetration testing

## Production gates
1. Define data controller/processor responsibilities and lawful basis with Bangladesh legal counsel.
2. Obtain institutional approvals and data-sharing agreements.
3. Establish worker notice, consent where applicable, correction, appeal and retention policies.
4. Implement least-privilege server-side authorization and factory tenancy.
5. Add security-reviewed RLS policies and test with adversarial test accounts.
6. Encrypt sensitive fields where appropriate; restrict document storage and signed URL lifetimes.
7. Establish backups, incident response, monitoring and independent security review.
8. Conduct accessibility, load, restore and penetration testing.

Never use employment disputes or separation records to automatically blacklist workers or calculate an employability score.
