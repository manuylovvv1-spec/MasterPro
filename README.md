# MASTER PRO — Mobile-first admin panel

Static web admin panel for the existing Supabase project `MASTER PRO` (`tcennvdlxzkcrocgwrud`).

## Included
- Responsive layout for desktop, tablet and phone (mobile navigation and stacked table cards).
- Supabase email/password authentication.
- Explicit `platform_admins` gate before the dashboard is shown.
- Dashboard, companies, branches, organization memberships, subscriptions, license keys, courses/levels, technology cards, transmission families and platform audit log.
- CRUD actions use the existing `public` schema and existing RLS policies. No schema changes are made by this package.
- License key is generated in the browser; only SHA-256 hash is stored in `public.licenses`. The raw key is shown once.

## Run
1. Upload the folder contents to a static host (GitHub Pages works; `index.html` must be at the published root).
2. Open the site and sign in with the platform administrator's Supabase Auth account.
3. The panel verifies membership in `public.platform_admins` before showing admin data.

## Security notes
- Uses only the Supabase publishable key in the browser; never add a `service_role` or secret key to this project.
- Authorization is enforced by Supabase Auth + RLS. The admin UI does not bypass database policies.
- Creating Auth users / sending invitations is intentionally not implemented in this static frontend because it requires a trusted server-side Auth Admin API / Edge Function. The employees page currently lists existing organization memberships.
- Configure Supabase Auth redirect URLs for the deployed domain before production use.
- Enable leaked-password protection in Supabase Auth before opening public registration (the panel itself does not expose registration).

## Mobile
Optimized for 360px–430px wide viewports, safe-area bottom navigation, 44px-class touch controls, and card-style table rows under 720px.
