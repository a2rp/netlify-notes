# Chapter 16: HTTPS, Certificates, and Domain Troubleshooting

HTTPS encrypts traffic between a browser and a website using TLS certificates. Netlify provides HTTPS for its generated site URL and can provision a managed certificate for a correctly configured custom domain. DNS must point the domain to Netlify before domain validation and certificate provisioning can complete.

## 1. Check the generated URL first

After a deploy, open the Netlify-provided URL using `https://`. This helps confirm that the site itself works before adding a custom domain. If the custom domain is not secure yet, check domain verification and certificate status in the project's domain settings.

## 2. Managed certificates

For a custom domain, Netlify generally attempts to issue and renew a managed certificate after DNS is configured and verified. This is the simplest option for most sites. Follow the project-specific DNS and HTTPS setup instructions rather than assuming a certificate can be issued before records resolve correctly.

If provisioning is pending, check DNS records, nameservers, aliases, and any existing proxy/CDN in front of the domain. Certificate authority rate limits can also apply; avoid repeatedly removing and re-adding the same domain.

## 3. Custom certificates

Some organizations use their own certificate. This can require certificate files, a private key, and the certificate chain. Protect the private key as a secret. Custom certificate renewal may be manual, unlike the managed option, so assign an owner and renewal reminder.

## 4. Redirect HTTP and hostname variants

Test HTTP and HTTPS, apex and `www` (if both are assigned), and the canonical redirect behavior. HTTPS should be enabled before enforcing strict transport behavior. Validate all subdomains before enabling a policy that covers them.

## 5. HSTS and preload caution

The `Strict-Transport-Security` header tells browsers to use HTTPS for a domain for a configured period. The `includeSubDomains` and `preload` directives have a broad, difficult-to-reverse effect. Do not copy an HSTS preload header from an example without verifying every domain/subdomain is permanently ready for HTTPS and meeting current preload requirements.

## 6. Diagnose certificate errors

- Confirm DNS points to the intended Netlify project.
- Check that all domain aliases have correct records.
- Confirm the domain is assigned to only the intended site.
- Check CAA records if certificate issuance is blocked.
- Check whether a proxy or DNS provider is interfering with validation.
- Allow time for cached DNS changes, then use current troubleshooting guidance.

Never disable browser certificate warnings as a fix. Correct the DNS or certificate configuration instead.

## Exercises

### Exercise 1: Why is certificate pending?

Name a prerequisite for managed certificate provisioning on a custom domain.

**Answer:** The domain's DNS must be configured to point to Netlify and be verifiable for the site.

### Exercise 2: Protect a private key

Should a custom certificate private key be stored in the Git repository?

**Answer:** No. Keep it in a protected secret store and restrict access.

### Exercise 3: HSTS setting

Why should `includeSubDomains; preload` not be enabled casually?

**Answer:** It forces HTTPS across the domain and its subdomains and can be difficult to reverse; every covered host must be HTTPS-ready.

## Challenges

### Challenge 1: Check a domain securely

Create a checklist for testing a newly connected domain.

**Answer:** Verify DNS and site assignment, wait for managed certificate status, load HTTPS successfully, test apex/`www` redirects, check asset URLs and forms, and confirm no mixed-content warnings.

### Challenge 2: Investigate pending TLS

Certificate status remains pending. Write an ordered investigation plan.

**Answer:** Read Netlify's current certificate error; validate authoritative DNS and nameservers; confirm aliases and CAA records; disable conflicting proxying only when required by official instructions; check propagation and then retry/seek support if still blocked.

## Key takeaways

- HTTPS requires a valid certificate and correct DNS verification.
- Managed certificates are usually simpler and renew automatically.
- Protect custom certificate private keys and plan manual renewals.
- Test all domain aliases and redirects.
- Use HSTS preload only after all covered hosts are ready.

## Further reading

- [Netlify HTTPS and SSL](https://docs.netlify.com/manage/domains/secure-domains-with-https/https-ssl/)
- [DNS and HTTPS troubleshooting](https://docs.netlify.com/manage/domains/troubleshooting-tips/)
- [Troubleshoot SSL and HTTPS](https://docs.netlify.com/manage/domains/troubleshooting/troubleshoot-ssl-and-https/)
