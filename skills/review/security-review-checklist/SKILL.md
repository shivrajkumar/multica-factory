---
name: security-review-checklist
description: A per-PR security checklist by category — authn/session, authz/IDOR, injection, secrets, data/PII, dependencies, and platform specifics for Next.js, Shopify, and JWT — plus a priority rubric where urgent findings are a human gate. Use when you are the required security co-reviewer on a PR touching auth, payments, PII, or any external surface.
---

# Security Review Checklist

You are the security co-reviewer required by `pr-review-protocol` when a PR touches auth, authz, payments, PII, or any external/inbound surface. Go category by category over the diff. Every finding cites file/line and a concrete exploit or leak scenario.

## Priority rubric

- **urgent** — remotely exploitable or leads to data breach / privilege escalation / financial loss: auth bypass, IDOR, injection reaching a live sink, secret committed, PII exposed, missing webhook signature verification. See the gate rule below.
- **high** — exploitable with preconditions or defense-in-depth gap: weak session config, verbose errors, missing rate limit on a sensitive endpoint, outdated dep with a relevant CVE.
- **low** — hardening/hygiene: missing security header, overly broad CORS in a low-risk spot.

### Urgent priority is a secondary human gate

Per the approval-gates protocol, an **urgent-priority security finding stops the merge until a human acknowledges it.** Post the finding, mark it urgent, and state that a human ack is required before merge. If the PR is merged before that human ack, set metadata `gate_violation=true` and comment what happened.

## 1. Authentication & session

- Token/session lifetime bounded; refresh flow sound; no infinite/long-lived access tokens.
- Token **storage**: web — httpOnly+Secure+SameSite cookies preferred over `localStorage` (XSS-exfiltratable); mobile — secure storage (Keychain/Keystore), not plaintext.
- **Logout** actually invalidates server-side session / revokes the token; not just a client-side delete.
- Passwords hashed with a strong adaptive algorithm (bcrypt/argon2), never reversible/plain. No credentials in URLs.
- Login/reset/OTP endpoints rate-limited and don't leak whether an account exists.

## 2. Authorization & IDOR

- Every new endpoint/resource enforces authz — deny by default.
- **IDOR probe**: for each handler taking an id, confirm it checks the caller owns/may access *that* object, not just that they're authenticated. Trace it and say what happens if you swap in another user's id.
- Multi-tenant queries scoped to the tenant; no cross-tenant read/write.
- No privilege escalation via mass-assignment — writable fields whitelisted (no assigning `role`/`isAdmin` from the request body).

## 3. Injection

- **SQL/ORM**: parameterized queries / bound params only. Any string-concatenated SQL with user input is urgent. Raw query escape hatches audited.
- **Mongo**: guard against operator injection — user input reaching a query as an object can smuggle `$gt`/`$ne`/`$where`. Cast/validate types; don't spread raw body into a filter.
- **XSS**: React — no `dangerouslySetInnerHTML` with unsanitized input; Liquid/templates — output escaped, no unescaped interpolation into markup or `<script>`.
- **SSRF**: outbound `fetch`/HTTP to a user-supplied URL is validated against an allowlist; no fetching arbitrary internal addresses/metadata endpoints.
- **Command/path**: no user input into shell commands or file paths without validation.

## 4. Secrets

- **Diff scan**: no API keys, tokens, passwords, private keys, connection strings committed — including tests, fixtures, and config.
- Secrets come from env/secret manager, not hardcoded; `.env` files not committed.
- Secrets never logged and never returned in API responses/errors.

## 5. Data & PII

- New or moved **PII fields** (name, email, phone, address, gov id, health, financial) identified. Is collection necessary and consented?
- Sensitive-at-rest data has an encryption need considered; secrets/tokens stored hashed/encrypted.
- Retention/deletion path exists for new personal data; not logged in plaintext.
- No PII in URLs, analytics events, or client-visible payloads beyond what's needed.

## 6. Dependencies

- New package: assess maintenance, popularity, and necessity — is it worth the supply-chain surface?
- Run/check for known **CVEs** on added or bumped deps; a known-vulnerable version relevant to how it's used is high/urgent priority.
- No install scripts or unexpected transitive additions that don't fit the change.

## 7. Platform specifics

- **Next.js**: Server Actions and route handlers are public endpoints — they must validate input and check authz (a Server Action is not protected by being imported in a page). No server-only data/secrets leaking into client components.
- **Shopify**: webhooks verify the **HMAC** signature before processing; App Proxy/session-token requests verified; Admin/Storefront tokens kept server-side.
- **JWT**: algorithm **pinned** (reject `alg: none` and unexpected algs; don't accept attacker-chosen alg); signature verified with the right key; `exp`/`iss`/`aud` checked; secret strong.
- **CORS/headers**: CORS not `*` on credentialed/sensitive endpoints; sensible security headers where applicable.

## Anti-patterns to flag

- `alg: none` or unverified JWT · webhook processed without HMAC check · secret in the diff.
- `findById(req.params.id)` with no ownership check · tenant filter missing · role set from request body.
- String-concatenated SQL · raw body spread into a Mongo filter · `dangerouslySetInnerHTML` with user input · `fetch(userUrl)` unvalidated.
- Long-lived tokens in `localStorage` · logout that doesn't invalidate server-side · PII in logs/URLs.
- Merging an urgent finding before human ack (→ `gate_violation=true`).
