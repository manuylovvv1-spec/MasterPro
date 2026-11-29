# MASTER PRO — Platform Admin Panel

Responsive static web admin panel connected to the dedicated Supabase project `tcennvdlxzkcrocgwrud`.

## Run locally

1. Extract the ZIP.
2. Serve this folder over HTTP (for example: `python3 -m http.server 8080`).
3. Open `http://localhost:8080`.
4. Sign in with the platform administrator account `Mnvv093@gmail.com`.

The browser uses the Supabase publishable key only. Never put a service-role key in this frontend.

## Included sections

- Platform overview
- Companies and status changes
- Branches
- Company members and invitation via the `platform-invite-member` Edge Function
- Draft/published subscription plans
- Company subscriptions
- License issuance (only SHA-256 hash is stored; raw key is shown once)
- Training catalog and transmission encyclopedia (read-only in this first admin build)
- Platform audit log

## Deployment

Deploy the contents of this folder to any static HTTPS host. Configure Supabase Auth email delivery (SMTP) before testing invitations. The Edge Function `platform-invite-member` must be deployed in the same Supabase project and have its required server-side secrets configured by Supabase; never add service-role secrets to this folder.

## Notes

- This panel is a first working admin interface, not a complete production SaaS client application.
- Database RLS policies remain the final authority for every operation.
- The training catalog is intentionally read-only here; content remains unpublished until factory-source procedures have been verified by a technical reviewer.
- Test each workflow in a non-production test company before onboarding paying organizations.

## Password recovery

The login screen includes a password recovery action. Supabase Auth email delivery and the deployed site URL must be configured in Authentication URL settings (Site URL / Redirect URLs). The recovery link returns to this panel, where a new password can be saved.
