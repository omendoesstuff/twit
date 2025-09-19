# Security Notes

This project includes baseline protections. Review and adjust as you go to production.

## Content Security Policy (CSP)
- CSP set in `middleware.ts` with per-request nonce.
- In production tighten `script-src` to `'self' 'nonce-<nonce>'` only.
- Add domains to `style-src`, `img-src`, `connect-src`, etc. if you pull from CDNs.
- Violations are reported to `/api/csp-report`.

## Sessions & Auth (planning)
- Prefer cookie-based sessions with HTTP-only, Secure, SameSite=Lax/Strict.
- Add CSRF tokens for mutating POSTs if using cookies.
- Consider magic links or OAuth2 for client portal simplicity.

## Quote Builder validation
- Keep canonical price list on server and recompute totals server-side.
- Sign or checksum client selections to detect tampering.

## File uploads (if added)
- Restrict MIME types and size; sanitize filenames.
- Virus-scan uploads (e.g., ClamAV service) and store outside `public/`.

## Monitoring & Logging
- Log errors and important events (ticket submits, quote submits).
- Consider Sentry or a lightweight logger; avoid logging secrets/PII.

## Accessibility & UX
- Verify ARIA labels and keyboard navigation.
- Ensure forms are labeled and screen-reader friendly.
- Test responsive layout across devices.

## Rate limiting & CAPTCHA
- Replace in-memory rate limits with a shared store (e.g., Upstash Redis).
- Add CAPTCHA/Turnstile to public forms; verify server-side.
