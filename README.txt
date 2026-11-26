SCHOOL PORTAL PRO — Acode starter project

1) Extract this folder into your phone storage.
2) Open SCHOOL_PORTAL_PRO/frontend/index.html in Acode preview.
3) Create a Supabase project at https://supabase.com
4) Open SQL Editor and run database/schema.sql.
5) Copy Project URL and anon/public key from Supabase Project Settings > API.
6) Paste them into backend/supabase-config.js.
7) Create an admin user in Supabase Authentication > Users.
8) Open frontend/admin.html and sign in.

PAYMENTS:
The UPI ID supplied in chat is prefilled as 7892086028-2@axl.
The button only launches a UPI payment intent. It does NOT verify payment,
does NOT confirm settlement, and does NOT create a payment receipt.
Before collecting real school fees, obtain the school's written approval,
use its authorised merchant account, publish the approved fee amount,
and integrate a payment gateway with server-side signature/webhook verification.
Never trust a user-entered UTR or screenshot as proof of payment.

SECURITY / PRODUCTION:
This is a starter implementation, not a production-certified school system.
Before real student data is collected, add an admin allowlist/role-based RLS,
rate limiting/CAPTCHA, audit logs, backup policy, retention policy, secure
document storage, privacy notice, and school-approved consent process.
Do not collect Aadhaar numbers or sensitive documents in this starter.
Never expose Supabase service_role key in browser code.
Replace all sample school branding, fee amount, and contact details.
