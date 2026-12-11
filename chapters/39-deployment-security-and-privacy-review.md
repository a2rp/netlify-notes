# Chapter 39: Deployment Security and Privacy Review

Before a site goes live, review more than whether the homepage looks right. Check source code, deploy settings, access controls, server endpoints, dependencies, headers, data handling, and recovery plans.

## 1. Review the source and build

- Confirm the repository does not contain `.env` files, private keys, passwords, or database connection strings.
- Review new dependencies and lockfile changes.
- Confirm the build command and publish directory contain only intended deploy assets.
- Keep Function and Edge Function source outside the publish directory.
- Ensure debug pages, sample data, and local build artifacts are not unintentionally published.
- Check that the production branch and deploy contexts are understood.

## 2. Protect credentials

Use scoped environment variables for secrets. Never expose a private value through browser code, HTML, a static JSON file, or a public build log. Separate test and production credentials. Rotate a key immediately if it is exposed and check whether the provider supports restricted permissions or expiration.

Use a deliberate `.gitignore` for local secrets:

```gitignore
.env
.env.*
!.env.example
```

Review project configuration and log output after adding environment values; a secret's name and scope can still reveal useful information, even if its value is masked.

## 3. Secure functions and APIs

- Authenticate users when a route needs an identity.
- Authorize each operation and each record; authentication alone is not permission.
- Validate method, content type, body size, schema, and input values.
- Use parameterized database queries.
- Rate-limit or otherwise protect costly public actions.
- Return generic client errors and log useful non-sensitive diagnostics.
- Avoid trusting client-supplied user IDs, prices, roles, or file names.

## 4. Review redirects and proxy rules

Check for open redirects where user input controls a destination. Avoid proxy rules that forward sensitive headers to an untrusted host. Confirm API routes and static files are not accidentally captured by a catch-all SPA rule. Test canonical domain and HTTPS redirects for loops.

## 5. Security headers

Headers can reduce browser attack surface. Depending on the application, review Content Security Policy (CSP), `X-Content-Type-Options`, `Referrer-Policy`, framing protections, and permissions policies. Do not paste a strict CSP without testing the scripts, styles, fonts, images, and APIs the app needs.

Example starter headers (adapt and test for the actual site):

```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    X-Frame-Options = "DENY"
```

These headers are examples, not a complete security policy. Some sites need framing for trusted integrations; CSP is omitted because a correct policy depends on the site's resources.

## 6. CORS and cookies

CORS controls which browser origins may read certain cross-origin responses. It is not authentication. Avoid `Access-Control-Allow-Origin: *` for sensitive APIs, and do not combine wildcard origins with credentialed requests. Validate origins against an allowlist.

For cookies that carry session credentials, use appropriate `Secure`, `HttpOnly`, and `SameSite` attributes. Ensure server-side authentication and CSRF protections match the app's architecture.

## 7. Privacy and data minimization

Collect only the data needed for the stated product purpose. Define retention, deletion, and access policies. Avoid collecting sensitive data in analytics or logs. Consider privacy notice, consent, and data-subject requirements that apply to your users and regions; consult qualified counsel for legal obligations.

If a preview or branch database contains production-derived data, verify masking and access controls. Preview isolation does not automatically make copied personal data safe.

## 8. Supply-chain review

- Pin dependencies with a lockfile.
- Review package provenance and maintainer changes for critical packages.
- Remove unused packages and plugins.
- Minimize build plugins and third-party scripts.
- Monitor dependency alerts and patch in a tested branch.
- Restrict CI and deployment tokens to the repositories and actions they need.

## 9. Incident readiness

Document:

- Who can disable a compromised integration or rotate credentials
- How to identify the current published deploy and roll back
- How to stop builds or restrict traffic if required
- Where logs/audit records can be found and how long they are retained
- How to notify affected people or teams under the incident plan

Test the recovery steps before an emergency. A rollback does not revoke credentials or repair a compromised database.

## Exercises

### Exercise 1: Identify the risk

An API returns `process.env.PAYMENT_KEY` to the browser so the frontend can make a direct payment request. What is wrong?

**Answer:** The key is exposed to every visitor. Keep it server-side and make an authorized Function call the payment provider.

### Exercise 2: CORS misunderstanding

Does setting `Access-Control-Allow-Origin` prove the caller is authenticated?

**Answer:** No. CORS is a browser access policy, not authentication or authorization.

### Exercise 3: Preview data

Why should a preview database branch still be reviewed for privacy?

**Answer:** It may contain copied production records; isolation prevents writes from affecting production but does not anonymize data or restrict link access.

### Exercise 4: Rotate or delete?

A token was committed publicly but the commit was removed from the latest branch. What is the immediate action?

**Answer:** Revoke or rotate the token, then investigate usage and remove the exposure from source/history as appropriate.

## Challenges

### Challenge 1: Review an upload endpoint

List at least five checks before saving a public upload.

**Answer:** Authenticate the user, check authorization/quota, enforce request and file size limits, inspect actual file content, generate a safe random key, restrict allowed formats, scan content if needed, and prevent unsafe public access.

### Challenge 2: Write an incident first response

An API token appears in logs. Give the first four response actions.

**Answer:** Revoke/rotate the token; identify affected services and scope; inspect usage and relevant logs; remove/redact the logging path and update deployments. Follow the organization's incident communication and reporting process.

## Security review checklist

- [ ] No secrets in source, deploy artifacts, or logs.
- [ ] Function routes validate identity, permission, input, and size.
- [ ] Database queries are parameterized and least-privilege.
- [ ] Redirects, proxy rules, CORS, cookies, and headers are reviewed.
- [ ] Previews and test databases do not expose unnecessary real data.
- [ ] Dependencies and build plugins are reviewed and maintained.
- [ ] HTTPS, access roles, and credential rotation are understood.
- [ ] Rollback and incident response steps are documented.

## Key takeaways

- Security is a property of the whole release workflow, not just the hosting platform.
- Keep secrets server-side and rotate exposed credentials immediately.
- Validate, authenticate, and authorize on the server.
- CORS and preview URLs are not access-control substitutes.
- Minimize personal data and prepare incident recovery before launch.

## Official references

- [Netlify security overview](https://docs.netlify.com/manage/security/overview/)
- [Netlify security checklist](https://docs.netlify.com/resources/checklists/security-checklist/)
- [Secure access to sites](https://docs.netlify.com/manage/security/secure-access-to-sites/)
- [Headers](https://docs.netlify.com/manage/routing/headers/)
- [Environment variables](https://docs.netlify.com/build/configure-builds/environment-variables/)
- [Netlify Blobs sensitive data guidance](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)
