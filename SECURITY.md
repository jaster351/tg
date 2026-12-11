# Security and privacy

Public code only. Report sensitive issues privately to the repository owner; never post credentials or live logs in issues. Store credentials outside the checkout with minimal OS permissions, separate user identities, and scoped access. Do not share session keys with an assistant. Do not store passwords in browser localStorage. Browser session state is protected with origin isolation and normal client security; the owner must understand browser-visible configuration is not secret.

Require HTTPS, certificate verification, authentication, rate limiting, restricted destinations, secure session handling, CSRF protection for cookie-authenticated writes, and redacted audit logs. Fail closed if a protected route is unavailable. Test with synthetic data. Never relay arbitrary private-network requests from the public internet.

Secret scanning and staged review are mandatory; add automated checks before first release. If exposure occurs, revoke/rotate affected material and follow incident handling; deleting a commit does not revoke a secret.
