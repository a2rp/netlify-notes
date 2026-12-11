# Chapter 29: CDN Caching, Performance, and Asset Delivery

A Content Delivery Network (CDN) serves files from locations distributed around the world. Netlify's CDN caches static assets and can cache eligible dynamic responses when you configure caching. Good caching lowers repeat-request latency and reduces work, but incorrect caching can show stale or private content.

## 1. What should be cached?

Static files such as hashed JavaScript, CSS, fonts, and images are good candidates for long-lived caching because a new build gives changed content a new filename. HTML is often more changeable. Personalized API responses may contain private data and should not be shared in a public cache.

Example filename pattern:

```text
assets/app.a91c2e.js
assets/app.72bc41.css
```

The hash changes when the content changes, so old cached versions cannot be mistaken for the new file.

## 2. Cache-control basics

The browser and CDN use HTTP response headers to understand caching. `max-age` is a freshness period in seconds. `public` allows shared caches to store a response. `private` is intended for a browser cache and not shared proxies. `no-store` instructs caches not to store the response.

Example for immutable fingerprinted static assets:

```toml
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

Only use a long immutable lifetime when filenames change whenever contents change. If you overwrite the same URL with new bytes, visitors may keep the old asset.

## 3. HTML and dynamic responses

Netlify's default behavior treats static assets and dynamic function responses differently. Static asset caching is tied to deploys and automatically invalidated as content changes. Function, Edge Function, and proxy responses are generally not cached by default because their output may change between requests.

You can set CDN-specific cache headers for a dynamic response, but only do this when you understand which users and requests may share it. A public cache key must not accidentally mix private accounts or authorization states.

Example pattern for a public product list cached briefly at the CDN:

```js
export default async () => {
  const products = await getPublicProducts();
  return Response.json(products, {
    headers: {
      "Netlify-CDN-Cache-Control": "public, max-age=60, stale-while-revalidate=300",
    },
  });
};
```

The response is public only if `getPublicProducts()` returns the same data for every visitor. Do not apply this pattern to user profiles or account-specific data.

## 4. Browser cache and CDN cache

`Cache-Control` can affect browsers and shared caches. Netlify also provides CDN-specific cache-control headers, such as `Netlify-CDN-Cache-Control`, for CDN behavior. Use the current caching docs to understand precedence and supported directives.

Think about two questions separately:

1. How long may the visitor's browser reuse this response?
2. How long may Netlify's CDN serve this response to many visitors?

## 5. Cache keys and variation

A cache key determines which requests share a cached response. A route may vary by query parameter, header, language, country, or cookie. If the response varies but the cache key does not, one request's response might be served to another visitor incorrectly.

For example, if `/api/catalog?currency=USD` and `/api/catalog?currency=EUR` return different prices, the cache must distinguish the relevant query parameter. Avoid varying on every irrelevant header because it can fragment the cache and reduce cache hits.

## 6. Invalidation and purging

Each deploy normally invalidates relevant deploy-context assets. For dynamic responses, you may use cache tags and on-demand invalidation when content changes. Purging an entire site's cache is broader and can cause a temporary increase in origin/function work as requests refill it.

Before purging, verify that stale cache is the problem. A purge cannot fix a broken build or wrong response source. It may also remove useful cache entries and increase load.

## 7. Measure before tuning

Use real request data and browser tools to identify slow resources. Look at:

- Time to first byte and page rendering milestones
- Asset size and compression
- Cache status and hit/miss trends
- Build frequency and how many assets change each deploy
- Function duration and external service latency
- Mobile performance on realistic network conditions

Avoid optimizing only a synthetic test while harming real-user experience. Compare before and after with the same page and conditions.

## 8. Common mistakes

- **Long cache on mutable filename:** visitors keep stale code. Use content-hashed filenames.
- **Public caching of private data:** user information can leak across requests. Use private/no-store behavior and correct authorization.
- **Cache key misses a variation:** one language/currency/tenant may receive another's output. Include the relevant variation.
- **Purge as first response:** diagnose headers and deploy context first.
- **`immutable` on HTML:** can make content updates confusing if the URL is stable.
- **Trusting local cache tests:** CDN cache behavior may differ from local development.

## Exercises

### Exercise 1: Pick a lifetime

Which is a safer long-cache candidate: `app.abc123.js` built with content hashing, or `/app.js` overwritten on each deploy?

**Answer:** The content-hashed file. The URL changes with content, so a long cache is safe when the build guarantees correct hashing.

### Exercise 2: Protect private data

Can a public CDN cache be used for a response containing a signed-in user's email?

**Answer:** Not as a shared public cache. Keep the response private and ensure authorization and cache headers prevent cross-user reuse.

### Exercise 3: Cache variation

An API returns different results for `?lang=fr` and `?lang=en`. What must caching account for?

**Answer:** The language query parameter must be part of the cache variation/key or the route should not use a shared cache.

## Challenges

### Challenge 1: Write an asset rule

Create a `netlify.toml` rule for `/assets/*` that permits one-year caching for fingerprinted assets.

**Answer:**

```toml
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

Use this only when assets are fingerprinted and replaced with new filenames after content changes.

### Challenge 2: Review an API cache

An endpoint returns public weather for a city and is called often. What questions should you answer before caching it for 5 minutes?

**Answer:** Does output vary by query, location, user, or authorization? Is 5-minute staleness acceptable? Are errors cached? How is updated data invalidated? Does the cache key include the city? If private or user-specific fields exist, remove them or avoid a shared cache.

## Key takeaways

- Cache immutable, fingerprinted assets for a long time; handle HTML and dynamic data separately.
- Understand browser cache versus CDN cache.
- Cache keys must include every input that changes the response.
- Never share private responses through a public cache.
- Measure hit rates and latency, and purge only after diagnosing the issue.

## Official references

- [Caching overview](https://docs.netlify.com/build/caching/caching-overview/)
- [Cache API](https://docs.netlify.com/build/caching/cache-api/)
- [Netlify headers](https://docs.netlify.com/manage/routing/headers/)
- [Cache status and observability](https://docs.netlify.com/manage/monitoring/observability/reference/cache-status/)
