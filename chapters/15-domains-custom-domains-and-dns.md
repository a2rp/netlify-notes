# Chapter 15: Domains, Custom Domains, and DNS

A custom domain lets visitors use an address you own, such as `www.example.com`, instead of only the Netlify-provided subdomain. A domain registrar sells/renews the domain; a DNS provider stores records that point names to services; Netlify hosts the website. These can be separate companies.

## 1. Domain terminology

- **Apex/root domain:** `example.com`.
- **Subdomain:** `www.example.com`, `docs.example.com`, or `shop.example.com`.
- **DNS provider:** controls records such as A, CNAME, and MX.
- **Registrar:** manages domain registration and renewal.
- **Nameservers:** identify which provider is authoritative for DNS.

You can host a site on Netlify while keeping DNS at an external provider. You can also use Netlify DNS where supported. Changing nameservers affects every DNS record for the domain, including email, so do not switch them casually.

## 2. Add a custom domain to a project

In the project's domain settings, add a domain you own or a subdomain you control. Netlify will provide the DNS records it expects for your particular project and setup. Use the exact values shown for your domain and network; do not copy record targets from an unrelated blog post.

If you use an external DNS provider, add the requested records there. A subdomain commonly uses a CNAME record; an apex domain cannot use a standard CNAME, so the provider may support ALIAS/ANAME/flattening or you may need the current Netlify-recommended A record. Netlify's instructions differ based on the DNS provider and account/network configuration.

## 3. Verify DNS

DNS changes can take time to propagate because resolvers cache old records. Check the records at the authoritative provider and compare them with Netlify's domain verification status. A command-line lookup such as `nslookup example.com` or `dig example.com` can show what a resolver currently returns, but it may not represent every location.

Do not delete existing records unless you know what they do. MX records may deliver email; TXT records can prove domain ownership or configure mail protection; other subdomains may point to different services.

## 4. Choose a canonical hostname

You may use the apex or `www` as the primary domain and redirect the other to it. Pick one canonical URL to avoid duplicate content and inconsistent links. Test both HTTP/HTTPS and both hostnames after setup.

## 5. Troubleshooting

- **Domain not verified:** compare DNS records and nameservers with Netlify's instructions.
- **Wrong site appears:** check that the domain is assigned to the intended project and that no other provider owns the same host record.
- **Email stops working:** review MX and TXT records; restore required mail records.
- **Changes seem delayed:** wait for DNS caches and check with authoritative lookups.
- **Apex vs subdomain issue:** use the correct record type for that hostname.

## Exercises

### Exercise 1: Apex or subdomain?

Which is the apex: `example.com` or `www.example.com`?

**Answer:** `example.com` is the apex; `www.example.com` is a subdomain.

### Exercise 2: Protect email DNS

Why should you preserve MX records when adding a website domain?

**Answer:** MX records route email. Removing them can stop mail delivery even if the website still works.

### Exercise 3: DNS record target

Should you copy a DNS target from another person's Netlify site?

**Answer:** No. Use the exact domain-specific values Netlify shows for your site and current setup.

## Challenges

### Challenge 1: Plan a domain migration

Before moving `example.com` to Netlify, list what you will record and check.

**Answer:** Inventory existing A/AAAA/CNAME/MX/TXT records, email and subdomain services, TTLs, current nameservers, Netlify's requested records, primary hostname, and rollback plan. Make changes in a low-risk window and verify website plus email afterward.

### Challenge 2: Verify a subdomain

Add `docs.example.com` to a practice project and verify it without changing the apex domain's email records.

**Answer:** Add only the subdomain to the Netlify project, create the exact requested record at the DNS provider, and wait for verification. Leave apex, MX, and unrelated records untouched.

## Key takeaways

- Registrar, DNS provider, and website host can be different services.
- Apex and subdomains use different DNS record rules.
- Use the exact record values displayed for your Netlify project.
- Inventory email and other DNS records before changes.
- Test the domain after DNS verifies and allow for resolver caching.

## Further reading

- [Netlify domain fundamentals](https://docs.netlify.com/manage/domains/domains-fundamentals/understand-domains/)
- [Get started with domains](https://docs.netlify.com/manage/domains/get-started-with-domains/)
- [Configure external DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns/)
