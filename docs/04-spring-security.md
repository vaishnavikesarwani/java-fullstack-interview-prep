# Spring Security

## Checklist
- [ ] Authentication vs authorization, `SecurityFilterChain`, filter order
- [ ] `UserDetailsService`, `PasswordEncoder` (BCrypt), `AuthenticationManager`
- [ ] Stateless JWT auth: structure, signing, expiry, refresh tokens, revocation strategies
- [ ] OAuth2 and OpenID Connect: authorization code + PKCE, client credentials, resource server
- [ ] Keycloak or AWS Cognito as identity provider
- [ ] Method security: `@PreAuthorize`, roles vs authorities
- [ ] CORS and CSRF: when each applies (CSRF mostly for cookie sessions)
- [ ] Security headers, HTTPS, input validation, SQL injection and XSS
- [ ] OWASP Top 10 awareness
- [ ] Secrets management (no secrets in Git)

## Common interview questions
1. Walk through what happens on a request in Spring Security.
2. How do you implement JWT authentication in Spring Boot 3?
3. Where would you store a JWT in a React app, and what are the trade-offs (localStorage vs httpOnly cookie)?
4. How do you handle token refresh and logout with stateless JWT?
5. OAuth2 grant types and which to use for SPA, mobile, and service-to-service.
6. What is the difference between `hasRole` and `hasAuthority`?
7. When do you disable CSRF, and why is it safe in a token-based API?
8. How do you configure CORS for a React frontend?
9. How do you secure microservices (gateway validation, resource servers, mTLS)?
10. How do you store passwords? Why BCrypt?
11. How do you prevent SQL injection and XSS?

## Hands-on
- Add register/login with JWT, access + refresh tokens, and roles (`USER`, `ADMIN`).
- Protect endpoints with `@PreAuthorize` and write security tests with `@WithMockUser`.
- Put Keycloak in front and make your service an OAuth2 resource server.
