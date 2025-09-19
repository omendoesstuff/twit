# Pre-Go-Live Security Checklist

- [ ] Environment secrets set in hosting (no defaults):
  - SESSION_SECRET (32+ chars), ADMIN_USER, ADMIN_PASSWORD_HASH
  - NEXT_PUBLIC_TURNSTILE_SITE_KEY, TURNSTILE_SECRET_KEY
  - SMTP_HOST/PORT/USER/PASS, MAIL_FROM, MAIL_TO (if email enabled)
- [ ] `.data/` not publicly served and not committed to git
- [ ] Admin rate limit + lockout backed by shared store (optional, recommended)
- [ ] CAPTCHA enforced on admin login and public forms (portal)
- [ ] Security headers present:
  - CSP with nonce on inline JSON-LD
  - X-Frame-Options=DENY, X-Content-Type-Options=nosniff
  - Referrer-Policy=strict-origin-when-cross-origin
  - Permissions-Policy minimal
  - HSTS (only on HTTPS)
- [ ] Origin checks enforced in production for POST endpoints
- [ ] No plaintext emails in HTML (use ObfuscatedEmail labels)
- [ ] Test admin auth flow (wrong passwords get lockout; success sets httpOnly cookie)
- [ ] Backups for `.data/tickets.json` (if using file storage) and data retention policy
