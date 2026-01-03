# Security Reference (Node/Auth-focused)

## 1. Foundational Security Concepts

- **Cryptography Basics:** Symmetric (AES, ChaCha20); Asymmetric (RSA, ECC); Hashing (SHA-256, SHA-3, BLAKE2); KDFs (PBKDF2, Argon2, scrypt, bcrypt); MACs (HMAC); Digital signatures; Salt/pepper/nonces; CSPRNG/entropy.
- **Security Principles:** Least privilege; Defense in depth; Fail securely; Zero trust; Security by design; Separation of concerns.

## 2. Password Security

- **Hashing:** bcrypt (cost/work factor, salts); Argon2 (i/d/id, memory-hard); PBKDF2 (iterations); scrypt (memory/CPU hard); migration strategies; cost tuning.
- **Policies:** Strength meters (zxcvbn); complexity (length/diversity); blacklists; expiration (modern vs legacy); history/reuse limits; secure recovery flows.
- **Attacks:** Brute force; dictionary; rainbow tables; credential stuffing; password spraying; timing attacks.

## 3. Authentication Methods

- **Session-Based:** Session creation/storage/destruction; stores (memory/Redis/DB); ID entropy; fixation prevention (regenerate IDs); hijacking mitigations; cookie flags (httpOnly, secure, sameSite); CSRF protection; idle/absolute timeouts.
- **Token-Based:** JWT structure; signing algos (HS256, RS256, ES256); claims; storage choices; expiration/refresh; revocation (black/whitelists); stateless vs stateful; JWT pitfalls (alg confusion, key exposure).
- **OAuth 2.0:** Flows (Auth Code, Implicit, Client Credentials, PKCE); roles (RO, Client, AS, RS); scopes; state param; OAuth 2.1 updates; common providers; best practices (redirect/state validation).
- **OpenID Connect:** ID tokens; UserInfo; discovery; Auth Code + PKCE; claims/scopes; session/logout handling.
- **SAML 2.0:** Assertions; SP vs IdP; SSO; SAML vs OAuth/OIDC use cases; metadata exchange.
- **Passwordless:** Magic links; SMS/Email OTP; WebAuthn/FIDO2; passkeys; TOTP apps; push notifications.

## 4. Multi-Factor Authentication (MFA)

- **Concepts:** Something you know/have/are/where; adaptive/risk-based MFA.
- **TOTP:** RFC 6238; shared secrets/QR; 30s windows/clock skew; libs (speakeasy, otplib, node-2fa); backup codes; device enrollment.
- **SMS/Email OTP:** Generation; delivery; validation/expiration/rate limits; SIM swap/email compromise risks; push/app alternatives.
- **Hardware Tokens:** FIDO U2F/FIDO2; YubiKey; smart cards; NFC tokens.
- **Biometrics:** Fingerprint/face/iris/voice; privacy/storage concerns.
- **Best Practices:** Step-up auth; remember device; enrollment flows; recovery; MFA bypass threats.

## 5. Certificate-Based Authentication

- **PKI:** CAs/root/intermediate; CSR; validation (revocation/expiry); formats (PEM, DER, PKCS#12).
- **TLS/SSL Certs:** DV/OV/EV; wildcards; SAN; Let’s Encrypt.
- **mTLS:** Client certs; pinning; microservice mTLS; rotation; Node TLS config.
- **Management:** Lifecycle; secure storage/HSM; revocation (CRL/OCSP); transparency logs; automated ACME/cert-manager.

## 6. API Security

- **Authentication:** API keys; bearer tokens; Basic; Digest; HMAC signing; OAuth for APIs.
- **Authorization:** RBAC; ABAC; scope-based; resource-level perms; policy engines (OPA, Casbin).
- **Best Practices:** Rate limiting/throttling; versioning; input validation; output encoding; CORS; API gateways.
- **Standards:** OpenAPI/Swagger security schemes; OAuth 2.0 for APIs; GraphQL security (depth/rate limits); gRPC auth (TLS, tokens).

## 7. Web Security Vulnerabilities

- **OWASP Top 10:** Injection; broken auth; sensitive data exposure; XXE; broken access control; misconfig; XSS; insecure deserialization; vulnerable components; insufficient logging/monitoring.
- **XSS:** Stored/reflected/DOM; prevention (validation, encoding, CSP, Trusted Types).
- **CSRF:** Tokens; double-submit; SameSite; Origin/Referer checks; X-Requested-With.
- **SQLi:** Parameterized queries; ORM safety; validation; DB least privilege; stored procs.
- **Other:** Clickjacking; SSRF; path traversal; open redirects; race conditions; timing attacks.

## 8. Security Headers

- **Headers:** HSTS; CSP; X-Content-Type-Options; X-Frame-Options; X-XSS-Protection (legacy); Referrer-Policy; Permissions-Policy; COEP/COOP/CORP.
- **Implementation:** Helmet.js; testing (securityheaders.com); CSP reporting; progressive rollout.

## 9. Secrets Management

- **Storage:** Env vars (.env, never commit); encrypted configs (ansible-vault, SOPS); secret managers (Vault, AWS Secrets Manager); KMS (AWS/GCP); HSM.
- **HashiCorp Vault:** Dynamic secrets; secret engines; auth methods (AppRole, K8s, AWS); rotation; transit engine; audit logging.
- **Best Practices:** Rotation; least privilege; secret scanning; env separation; just-in-time access.

## 10. Authorization & Access Control

- **RBAC:** Roles/permissions; hierarchy; assignments; middleware/decorators.
- **ABAC:** Policies based on attributes; policy engines; dynamic authorization; XACML.
- **Models:** ACLs; capability-based; MAC; DAC.
- **Modern:** Policy-as-code (OPA/Rego); Zanzibar; relationship-based (SpiceDB/AuthZed); fine-grained perms.

## 11. Monitoring & Logging

- **Security Logging:** Auth events; authorization attempts; data access; config changes; incidents.
- **Log Management:** Centralization (ELK/Splunk/Datadog); retention; integrity; structured logs/IDs; sanitization.
- **Monitoring:** SIEM; IDS; anomaly detection; real-time alerts; dashboards.
- **Incident Response:** Detection; classification; containment/eradication/recovery; postmortems; documented runbooks.

## 12. Secure Development Practices

- **Secure Coding:** Input validation; output encoding; safe error handling; secure defaults; security-focused code review; static analysis.
- **Dependencies:** SCA; npm audit; Snyk/Dependabot; licensing; pinning; private registries.
- **Security Testing:** SAST; DAST; IAST; pentests; vuln scanning; regression testing.
- **DevSecOps:** Security in CI/CD; IaC scanning; container security; security gates; shift-left.

## 13. Compliance & Standards

- **Regulations:** GDPR; CCPA/CPRA; HIPAA; PCI DSS; SOC 2; ISO 27001; NIST frameworks.
- **Data Protection:** Classification; encryption at rest/in transit; retention; disposal; minimization; privacy by design; right to be forgotten.
- **Audit & Compliance:** Audit trails; reporting; periodic audits; automation/continuous compliance.

## 14. Advanced Topics

- **Zero Trust:** Continuous verification; micro-segmentation; least privilege JIT/JE; device trust; ZTNA.
- **Blockchain/Auth:** SSI; DIDs; verifiable credentials; Web3 wallet auth.
- **Biometric Security:** Liveness; template protection; multimodal; privacy-preserving/on-device.
- **AI/ML in Security:** Behavioral biometrics; anomaly detection; fraud scoring; adversarial ML.
- **Quantum-Resistant Crypto:** Post-quantum; lattice (Kyber, Dilithium); hash-based (SPHINCS+); crypto agility.

## 15. Node.js Specific Security

- **Best Practices:** Avoid eval; prevent prototype pollution; path traversal checks; command injection defenses; safe regex (ReDoS); resource cleanup; worker isolation.
- **Libraries/Tools:** helmet; express-rate-limit; express-validator; joi/zod; csurf; hpp; dotenv-safe.
- **Auditing:** npm audit; snyk test; retire.js; OWASP Dependency-Check.
