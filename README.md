# `jwt` — RFC 7515/7517/7518/7519 JWT (`HS256`, `HS512`, `RS256`, `ES256`, `EdDSA`), JWKS & OAuth2 PKCE

Pure Syntra + native constant-time C11 JWT/JWKS/OAuth2 library supporting all production OIDC identity providers (Google, Firebase, Auth0, AWS Cognito, Microsoft Entra ID, Okta, Keycloak, Apple Sign-In).

## Features
- **Algorithms:** `HS256`, `HS512`, `RS256` (RSA 1024–4096 PKCS#1 v1.5 + SHA-256), `ES256` (NIST P-256 + RFC 6979 deterministic signing & verification), and `EdDSA` (Ed25519).
- **RFC 7517 JWKS:** `JwtKeyRing.loadJwksJson(...)` & `JwtKeyRing.fetchJwks(...)` for `RSA`, `EC` (`P-256`), and `OKP` (`Ed25519`) with thread-safe live `kid` rotation and secret zeroization.
- **RFC 8725 Hardening:** Rejects `alg: "none"`, key-algorithm confusion, empty HMAC secrets, unsupported `crit` headers, duplicate JSON keys, non-canonical/padded Base64URL signatures, and wrong-type registered claims; supports RFC 7519 multi-audience `aud` arrays and `typ` pinning.
- **OAuth2 + PKCE (`S256`):** `client_secret_basic` & `client_secret_post`, OIDC `nonce`, RFC 6749 structured error handling.
- **RFC 6750 `JwtMiddleware`:** Isolated `ctx.locals` claim storage, CORS `OPTIONS` & path exclusions, single-key and JWKS key-ring modes.
