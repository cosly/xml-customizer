# Security Scan Report - XML Customizer

**Date:** 2026-02-06
**Scope:** Full backend (Hono API) and frontend (SvelteKit) codebase review
**Severity levels:** CRITICAL, HIGH, MEDIUM, LOW, INFO

---

## Summary

| Severity | Found | Fixed |
|----------|-------|-------|
| CRITICAL | 2     | 2     |
| HIGH     | 5     | 5     |
| MEDIUM   | 4     | 2     |
| LOW      | 2     | 2     |
| INFO     | 2     | 0     |

---

## CRITICAL Findings

### 1. XSS via HTML Injection in Email Templates
**File:** `apps/api/src/services/email-service.ts`
**Status:** FIXED

User-controlled input (`name`, `senderName`, `message`, `organizationName`, `inviteeName`) was directly interpolated into HTML email templates without escaping. An attacker could inject arbitrary HTML/JavaScript into emails by crafting malicious names or messages, enabling phishing attacks against recipients.

**Most dangerous vector:** The `message` parameter in the feed share email endpoint (`POST /api/customers/:id/share`) was completely unescaped and fully user-controlled.

**Fix:** Added `escapeHtml()` utility function and applied it to all user-controlled values in all email templates.

### 2. Origin Header Injection (Phishing via Password Reset/Invite URLs)
**Files:** `apps/api/src/routes/auth.ts`, `team.ts`, `profile.ts`
**Status:** FIXED

Password reset, invitation, and email verification URLs were constructed using the `Origin` request header:
```typescript
const origin = c.req.header('origin') || c.env.APP_URL || '...';
```
An attacker could spoof the `Origin` header to redirect security-critical links to a malicious domain, enabling credential theft through phishing.

**Fix:** Changed all URL construction to use only the trusted `APP_URL` environment variable instead of the request `Origin` header.

---

## HIGH Findings

### 3. SSRF (Server-Side Request Forgery) in Feed URL Fetching
**File:** `apps/api/src/routes/feeds.ts`
**Status:** FIXED

Feed URLs were only validated for format (`new URL()`), allowing users to specify internal network addresses. This could be exploited to:
- Access cloud metadata endpoints (e.g., `http://169.254.169.254/`)
- Scan internal networks
- Access internal services via `localhost` or private IPs
- Use non-HTTP protocols like `file://`

**Fix:** Added comprehensive URL validation that blocks:
- Non-HTTP(S) protocols
- `localhost`, `127.0.0.1`, `0.0.0.0`, `[::1]`, cloud metadata hostnames
- Private IP ranges (10.x, 172.16-31.x, 192.168.x, 169.254.x)

### 4. Insecure Customer Hash ID Generation
**File:** `apps/api/src/routes/customers.ts`
**Status:** FIXED

Customer hash IDs (used as the only access control for public feed URLs) were generated using `Math.random()`, which is not cryptographically secure. These IDs could potentially be predicted, allowing unauthorized access to customer feeds.

**Fix:** Replaced `Math.random()` with `crypto.getRandomValues()` for cryptographically secure random generation.

### 5. Timing Attack in Password Verification
**File:** `apps/api/src/services/auth-service.ts`
**Status:** FIXED

Password hash comparison used JavaScript's `===` operator, which returns `false` early upon finding the first different character. This timing difference can be exploited to gradually determine the correct hash byte-by-byte.

**Fix:** Implemented constant-time comparison using XOR-based byte comparison that always checks all bytes.

### 6. Missing Blocked User Check on Login and Session Validation
**File:** `apps/api/src/services/auth-service.ts`
**Status:** FIXED

When an admin blocked a user, the login method did not check the `is_blocked` flag, and session validation did not verify the user's blocked status. This meant:
- Blocked users could still log in
- Existing sessions for blocked users continued to work

**Fix:** Added `is_blocked` check to both `login()` and `validateSession()` methods. Blocked users now receive `ACCOUNT_BLOCKED` on login and have their sessions invalidated.

### 7. Inconsistent Authorization on Feed Routes
**File:** `apps/api/src/routes/feeds.ts`
**Status:** FIXED

Two feed endpoints (`POST /:id/check-updates` and `GET /:id/analyze`) used `user_id` for authorization instead of `organization_id`. This broke multi-tenant isolation: only the original creator could access these endpoints, and another organization member could not. More critically, this inconsistency indicates a potential for cross-tenant access if user IDs collide or are manipulated.

**Fix:** Changed both endpoints to use `organization_id` for authorization, consistent with all other feed endpoints.

---

## MEDIUM Findings

### 8. No Rate Limiting on Authentication Endpoints
**Files:** `apps/api/src/routes/auth.ts`
**Status:** NOT FIXED (requires infrastructure change)

No rate limiting exists on:
- `POST /api/auth/login` - enables brute force attacks
- `POST /api/auth/register` - enables mass account creation
- `POST /api/auth/forgot-password` - enables email flooding
- `POST /api/team/invitations` - enables email bombing

**Recommendation:** Implement rate limiting using Cloudflare's built-in Rate Limiting rules or add rate limiting middleware (e.g., using KV-based counters).

### 9. Session Token Stored in localStorage
**File:** `apps/web/src/lib/api.ts`
**Status:** NOT FIXED (architectural decision)

Session tokens are stored in `localStorage`, making them accessible to any JavaScript running on the page. If any XSS vulnerability exists, the session token can be stolen.

**Recommendation:** Consider using `httpOnly` cookies exclusively (requires same-origin setup) or implement token rotation.

### 10. CORS Allows localhost in Production
**File:** `apps/api/src/index.ts`
**Status:** NOT FIXED (requires configuration change)

CORS configuration always includes `localhost:5173` and `localhost:4173` as allowed origins, even in production. An attacker running a local server on these ports could potentially make authenticated cross-origin requests.

**Recommendation:** Only include localhost origins when `NODE_ENV !== 'production'` or use environment-based configuration.

### 11. Excessive Debug Logging of Sensitive Information
**Files:** `apps/api/src/services/email-service.ts`, `apps/api/src/routes/auth.ts`, `apps/api/src/routes/team.ts`
**Status:** NOT FIXED (operational concern)

Extensive `console.log` statements output sensitive information including:
- Existence and length of API keys
- Password reset token details
- Email addresses
- Mailgun configuration status

While Cloudflare Worker logs are not publicly accessible, they may be visible to anyone with dashboard access.

**Recommendation:** Remove debug logging or use structured logging with appropriate log levels. Never log token existence or key lengths.

---

## LOW Findings

### 12. Customer Name Leaked in X-Customer Response Header
**File:** `apps/api/src/routes/public.ts`
**Status:** FIXED

The public feed endpoint included an `X-Customer` header containing the customer's name. This leaks PII in HTTP response headers, which may be logged by proxies and CDNs.

**Fix:** Removed the `X-Customer` header from the public feed response.

### 13. Internal Error Messages Exposed to Clients
**File:** `apps/api/src/index.ts`
**Status:** FIXED

The global error handler forwarded internal error messages directly to API clients:
```typescript
message: err.message || 'An unexpected error occurred'
```
This could leak information about the application internals, database structure, or third-party service details.

**Fix:** Changed to always return a generic error message (`'An unexpected error occurred'`) while still logging the full error server-side.

---

## INFO Findings (Best Practices)

### 14. Missing Content Security Policy Headers
The API does not set CSP headers on the public feed endpoint. While XML feeds are typically consumed by machines, a browser viewing the XML could be susceptible to content injection.

### 15. Missing Security Headers
The API does not set common security headers such as:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security`

**Recommendation:** Add a middleware that sets standard security headers for all responses.

---

## Positive Security Practices Already in Place

- Password hashing uses PBKDF2-SHA256 with 100,000 iterations (good)
- Session IDs are 32 bytes of cryptographic randomness (good)
- All SQL queries use parameterized statements preventing SQL injection (good)
- Session cookies are `httpOnly`, `secure`, and `sameSite: 'Lax'` (good)
- Password reset tokens are 64 bytes of cryptographic randomness (good)
- Password reset invalidates all existing sessions (good)
- Registration checks for existing emails (good)
- Organization-level data isolation for multi-tenancy (mostly good, was inconsistent)
- Email enumeration prevention on forgot-password endpoint (good)
