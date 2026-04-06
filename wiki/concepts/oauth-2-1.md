---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-oauth-2-1, 2026-04-06-envoy-gateway-extensions]
---

# OAuth 2.1

## Definition

The next version of the OAuth authorization framework (replacing OAuth 2.0 / RFC 6749). Consolidates the original spec with all subsequent security best practices into a single document. Not a new protocol — it's OAuth 2.0 with insecure features removed and security extensions made mandatory.

## Key Information

### Core Mechanism

OAuth separates authorization from authentication. Instead of sharing credentials, the client obtains an **access token** — an opaque credential with a specific scope and lifetime. The resource owner never shares their password with the client. The authorization server handles all user authentication, enabling MFA and passwordless auth without any client changes. (Source: [[2026-04-06-oauth-2-1]])

### What Changed from 2.0

| Removed (insecure) | Added (mandatory) |
|--------------------|--------------------|
| Implicit grant (`response_type=token`) | PKCE (`code_challenge`/`code_verifier`) |
| Resource Owner Password Credentials grant | Exact redirect URI matching |
| Bearer tokens in query strings | Sender-constrained or one-time refresh tokens for public clients |

The Implicit grant was removed because tokens in authorization responses are vulnerable to leakage and injection. PKCE was made mandatory because it prevents authorization code injection without needing the `redirect_uri` parameter at the token endpoint. (Source: [[2026-04-06-oauth-2-1]])

### Three Grant Types

1. **Authorization Code + PKCE**: User redirected to auth server → code → token exchange. The standard flow for web and native apps.
2. **Client Credentials**: Machine-to-machine, no user involved. Client authenticates directly.
3. **Refresh Token**: Exchange expired access token for a new one without re-authorization.

(Source: [[2026-04-06-oauth-2-1]])

### Security Design Principles

- **Least privilege**: Tokens scoped to minimum necessary access and lifetime
- **Sender constraint**: Tokens bound to the requesting client (prevents theft/replay)
- **TLS mandatory**: All endpoints must use TLS
- **External user agents**: Native apps must use system browser, not embedded web views
- **Separation of concerns**: Auth server handles all user authentication; clients are auth-agnostic

(Source: [[2026-04-06-oauth-2-1]])

## Relations

- Applied by: [[envoy-gateway]] SecurityPolicy (JWT validation, OIDC) (Source: [[2026-04-06-envoy-gateway-extensions]])
- Related security: [[mutual-tls]] (mTLS is one client authentication method for confidential clients)
- Design principle: [[information-hiding]] (access token as abstraction hiding auth details from resource server)
- Design principle: [[define-errors-out-of-existence]] (removing Implicit grant eliminates entire class of vulnerabilities)

## Open Questions

- How do sender-constrained access tokens (DPoP, mTLS-bound) affect caching and performance at scale?
- What's the migration path for systems still using the Implicit grant or ROPC?
