# Chapter 18: Headers, Security Policies, and CORS

HTTP response headers give browsers instructions about caching, content handling, referrers, and security. Netlify can attach headers using a `_headers` file or `netlify.toml`. The right policy depends on the site; copying a strict policy without testing can break scripts, fonts, embeds, or APIs.

## 1. Add headers with `netlify.toml`

Example of two relatively common security headers:

```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

This applies to matching static responses according to Netlify's header processing. Frameworks and server-side responses may need their own configuration. Verify the actual response in browser developer tools or with a request tool.

## 2. Content Security Policy (CSP)

CSP tells browsers which sources may load scripts, styles, images, and other content. A restrictive policy can reduce the impact of injection vulnerabilities, but it can also break a site. Start by inventorying required sources and test in a preview. Avoid permitting arbitrary inline scripts or `*` sources without a reason.

An illustrative restrictive policy might be:

```text
Content-Security-Policy: default-src 'self'; img-src 'self' data:; object-src 'none'; base-uri 'self'
```

This is not a universal drop-in policy. A site using analytics, a CDN, inline styles, or embedded media needs deliberate additions. Use report-only/testing mechanisms if supported by your chosen setup before enforcing a complex policy.

## 3. CORS basics

Cross-Origin Resource Sharing (CORS) controls whether browsers allow frontend JavaScript from one origin to read a response from another origin. It is not authentication and does not prevent non-browser clients from making requests. Configure the API's allowed origins narrowly. Avoid `Access-Control-Allow-Origin: *` for sensitive endpoints, especially when credentials are involved.

Netlify can set headers on static assets and proxy rules, but the API server may need to return CORS headers itself. Determine which service actually handles the request.

## 4. Cache headers

Cache-Control affects how browsers and intermediary caches store responses. Fingerprinted assets can often be cached for a long time; HTML should usually revalidate more frequently so visitors receive new deployments. Incorrectly caching HTML or personalized responses can show stale or private content.

## 5. Headers file format

A `_headers` file uses a path followed by indented `Header: value` lines. It must be available in the deploy output. TOML is useful when configuration already lives in `netlify.toml`. Do not define contradictory rules in several places without checking precedence.

## 6. Test and deploy safely

Add one header at a time in a deploy preview. Test navigation, forms, scripts, fonts, external embeds, and API requests. Inspect response headers and console errors. A security header that silently disables the site's core functionality is not a successful configuration.

## Exercises

### Exercise 1: CORS is not auth

Does allowing one origin with CORS prove that its users are authorized?

**Answer:** No. CORS is a browser response-access policy, not user authentication or server authorization. The API must enforce permissions itself.

### Exercise 2: CSP breakage

You add CSP and the page's analytics script stops loading. What should you inspect?

**Answer:** Identify the script's origin and whether CSP permits it. Decide whether that vendor is needed, add the narrowest appropriate source if trusted, then test in a preview.

### Exercise 3: Cache risk

Why can long-lived caching of HTML cause stale pages?

**Answer:** Browsers or intermediaries may keep serving the old HTML even after a new deployment. Use cache policy appropriate to HTML and fingerprinted assets.

## Challenges

### Challenge 1: Add and verify a header

Add `X-Content-Type-Options: nosniff` in TOML and verify the deployed response.

**Answer:** Use the sample `[[headers]]` block above, deploy a preview, and inspect the response headers in browser developer tools or a command-line HTTP request. Confirm the file is in the expected configuration location.

### Challenge 2: Design a CORS policy

An API should only be read by `https://app.example.com`. What is safer than allowing every origin?

**Answer:** Configure the API to return that exact allowed origin and handle preflight requests as needed. Independently authenticate and authorize requests; CORS does not replace those controls.

## Key takeaways

- Headers control browser behavior; use Netlify TOML or `_headers` intentionally.
- Test CSP before enforcing it because it can block required resources.
- CORS is not authentication or authorization.
- Cache policies must distinguish HTML, fingerprinted assets, and personalized data.
- Verify deployed response headers and test the full site in a preview.

## Further reading

- [Netlify custom headers](https://docs.netlify.com/manage/routing/headers/)
- [MDN Content Security Policy](https://developer.mozilla.org/docs/Web/HTTP/CSP)
- [MDN CORS](https://developer.mozilla.org/docs/Web/HTTP/CORS)
