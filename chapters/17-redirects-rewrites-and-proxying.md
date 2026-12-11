# Chapter 17: Redirects, Rewrites, and Proxying

Redirect rules control what happens when a visitor requests a path. A redirect tells the browser to use a different URL; a rewrite serves content from another path while leaving the visible URL unchanged. A proxy rewrite can send a request to another service. Rules can be stored in a `_redirects` file in the publish output or in `netlify.toml`.

## 1. Permanent and temporary redirects

Use a permanent redirect when a page has moved for good, and a temporary redirect while a change is short-lived:

```toml
[[redirects]]
  from = "/old-guide"
  to = "/guides/getting-started"
  status = 301

[[redirects]]
  from = "/campaign"
  to = "/spring-sale"
  status = 302
```

Status 301 is commonly used for a permanent move; 302 is commonly temporary. Browsers and search engines may cache permanent redirects, so test carefully before publishing one.

## 2. Rewrite without changing the URL

Status `200` makes the rule a rewrite:

```toml
[[redirects]]
  from = "/api/*"
  to = "https://api.example.com/:splat"
  status = 200
```

The browser stays on `/api/...` while Netlify fetches the destination. Use proxying only with an API you control or are authorized to call. Consider CORS, authentication, caching, rate limits, and whether secrets are involved.

## 3. Single-page app fallback

A client-side router may need a fallback so a browser refresh on `/about` serves the app shell:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

This catch-all is usually placed after more specific rules. It can hide genuine missing pages or intercept server routes if applied blindly. Check your framework's Netlify routing guide.

## 4. Rule order and existing files

Netlify processes matching rules in order, and the first match may win. More specific rules should appear before broad patterns. Rules generally act as fallbacks when a matching static file exists; `force = true` can override existing content, so use it only when required.

Example:

```toml
[[redirects]]
  from = "/docs/*"
  to = "/documentation/:splat"
  status = 301

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

The docs folder rule comes before the SPA fallback.

## 5. Use `_redirects` syntax

The plain text `_redirects` format is one rule per line, for example:

```text
/old /new 301
```

The file must be included in the published output. If the build tool does not copy it, put it in the framework's public/static input directory or use `netlify.toml`.

## 6. Test rules

Test old and new paths, query strings, static files, and missing routes in a deploy preview or with Netlify Dev. Check response status and the browser address bar. A rewrite should keep the original visible URL; a redirect should navigate to the destination URL.

## Exercises

### Exercise 1: Redirect or rewrite?

Which rule changes the browser's address bar: a 301 redirect or a 200 rewrite?

**Answer:** A 301 redirect changes it; a 200 rewrite keeps the requested URL visible.

### Exercise 2: Put rules in order

Should a catch-all `/*` SPA fallback come before or after `/old-page` → `/new-page`?

**Answer:** Put the specific redirect first, then the broad catch-all, so the specific rule can match.

### Exercise 3: Force option

What risk comes with `force = true`?

**Answer:** It can override a real static file at the source path and make that content unreachable through that URL.

## Challenges

### Challenge 1: Move a page permanently

Write a TOML rule for `/contact-us` to permanently redirect to `/contact`.

**Answer:**

```toml
[[redirects]]
  from = "/contact-us"
  to = "/contact"
  status = 301
```

### Challenge 2: Fix a broken SPA route

The `/settings` page works after clicking a link but fails after refresh. Add a fallback and explain where it belongs.

**Answer:** Add a 200 rewrite from `/*` to `/index.html`, after any specific redirects and API rules. Confirm that the framework uses an SPA architecture and that the rewrite does not intercept server routes.

## Key takeaways

- Redirects change the browser URL; rewrites serve different content behind the same URL.
- Use 301 for permanent moves and 302 for temporary changes.
- Rule order matters; put specific routes before broad fallbacks.
- `force` can shadow real files and should be deliberate.
- Test paths and status codes in a deploy preview.

## Further reading

- [Netlify redirects and rewrites](https://docs.netlify.com/manage/routing/redirects/overview/)
- [Rewrites and proxies](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/)
- [Redirect options](https://docs.netlify.com/manage/routing/redirects/redirect-options/)
