# JWT Complete Study Notes

An interactive, comprehensive study guide for JSON Web Tokens (JWTs) — spanning prerequisites through advanced real-world applications.

## What's Inside

**40+ pages of content across 4 sections:**

1. **Prerequisites & Fundamentals** — HTTP basics, AuthN vs AuthZ, stateless vs stateful, hashing vs encryption, Base64, digital signatures, symmetric vs asymmetric crypto, JWT history, common misconceptions
2. **JWT Structure & Theory** — header.payload.signature format, all registered claims (iss, sub, aud, exp, nbf, iat, jti), signature creation/verification, token lifecycle, refresh token flow
3. **Implementation & Security** — code examples (JS/Python), client-side storage strategies, Bearer header usage, all major attacks (none algorithm, algorithm confusion, key confusion, timing, XSS, CSRF) with mitigations, best practices checklist
4. **Advanced Topics & Real-World** — OAuth 2.0 / OpenID Connect, refresh token rotation, JWE vs JWS, JWK/JWKS endpoints, nested JWTs, microservices patterns, SSO, API gateways, performance optimization, real-world case studies (Auth0, Netflix, Google, Stripe)

**15+ real-world analogies** to make abstract crypto concepts click.

## Features

- 🔍 **Interactive JWT Decoder** — paste any token to instantly decode header/payload and check expiration
- 🌓 **Dark/Light mode** toggle
- 📑 **Sidebar navigation** with full-text search
- 📋 **Copy buttons** on all code blocks
- 📊 **Reading progress bar**
- ❓ **6-question knowledge check quiz**
- 📱 **Responsive** — works on desktop, tablet, and mobile

## Usage

Open `jwt-complete-notes.html` in any modern browser. No build step, no dependencies, no server required.

```bash
# Clone the repo, then just open the file
git clone <repo-url>
open jwt-complete-notes.html
```

## Tools Used

Content was researched and compiled using AI subagents working in parallel, then assembled into a single self-contained HTML file. The interactive features are vanilla HTML/CSS/JS — no frameworks or libraries.

## License

MIT
