# Chapter 22: Edge Functions and Request Processing

An Edge Function is server-side code that Netlify can run near a visitor while a request is moving through the site. It can return a response, redirect, rewrite to another path on the same site, or modify a response before it reaches the visitor. Use it for small request-time decisions that benefit from running close to the visitor; use a regular Function for ordinary API work or background processing.

## 1. First Edge Function

Create `netlify/edge-functions/hello.js`:

```js
export default () => new Response("Hello from the edge!");

export const config = {
  path: "/edge-hello",
};
```

The default edge-functions directory is `netlify/edge-functions`. The `path` declares which requests invoke this code. Test locally with the current Netlify CLI by starting `netlify dev`, then requesting `/edge-hello` on the local server address it prints.

## 2. Edge request and context

The handler receives a Web `Request`; it can also receive Netlify `Context` for platform data such as geographic metadata and route parameters. The exact available values depend on the request and platform API. In TypeScript, import the types from `@netlify/edge-functions`:

```ts
import type { Config, Context } from "@netlify/edge-functions";

export default async (request: Request, context: Context) => {
  const country = context.geo?.country?.code ?? "unknown";
  return Response.json({ path: new URL(request.url).pathname, country });
};

export const config: Config = {
  path: "/where-am-i",
};
```

Geographic information is useful for choosing a default language or showing a regional notice. Do not use location as proof of identity or as the only security check.

## 3. Return, redirect, or rewrite

### Return a response

Returning a `Response` ends request processing for that request path:

```js
export default async () =>
  new Response("This route is temporarily unavailable.", { status: 503 });

export const config = { path: "/maintenance" };
```

### Redirect the visitor

A redirect tells the browser to navigate to another URL:

```js
export default async () =>
  Response.redirect("https://example.com/new-page", 302);

export const config = { path: "/old-page" };
```

Use `301` or `308` only when the move is permanent and you understand browser and search-engine caching implications. Use a temporary code while testing a temporary change.

### Rewrite within the same site

A rewrite serves another same-site path while keeping the visitor's requested URL:

```js
export default async () => {
  return await fetch(new URL("/regional/welcome.html", "https://example.com"));
};

export const config = { path: "/welcome" };
```

For a real project, build the target from the current site URL safely rather than hard-coding `example.com`. Edge rewrites are for same-site URLs; use ordinary `fetch()` when you need to request an external service. Avoid using an Edge Function to fetch an asset from the same site when that can create a request loop.

## 4. Modify a response like middleware

An edge handler can call the next stage in the request chain by fetching the original request, then edit the response:

```js
export default async (request) => {
  const response = await fetch(request);
  const headers = new Headers(response.headers);
  headers.set("X-Example-Processed", "true");

  return new Response(response.body, {
    status: response.status,
    statusText: response.statusText,
    headers,
  });
};

export const config = { path: "/about" };
```

This is a middleware pattern: let the site produce its normal response, then adjust the response. Test it with the exact route and ensure you do not accidentally call the same edge route recursively.

## 5. Route patterns and order

Edge Functions can be declared in code or in `netlify.toml`. Patterns can cover one page or a group of pages. If several functions or rules match one request, their processing order matters. For precise ordering, use the current declaration-processing documentation and verify the actual chain in a deploy.

Example TOML declaration:

```toml
[[edge_functions]]
  function = "request-info"
  path = "/products/*"
```

Keep a function's path narrow. A catch-all such as `/*` may affect static files and unrelated routes. With caching configured, edge behavior can shadow a static asset at a matching path.

## 6. A language preference example

The browser may send an `Accept-Language` header. This simple example redirects Spanish-preferring users to a Spanish landing page:

```js
export default async (request) => {
  const languages = request.headers.get("accept-language") ?? "";

  if (languages.toLowerCase().startsWith("es")) {
    return Response.redirect(new URL("/es/", request.url), 302);
  }

  return fetch(request);
};

export const config = { path: "/" };
```

Real language negotiation should account for weighted language preferences, avoid redirect loops, and offer a way for visitors to select a language themselves.

## 7. Edge Functions versus Functions

| Choose an Edge Function when… | Choose a regular Function when… |
| --- | --- |
| A small decision belongs in the request path close to the visitor | You are building a conventional API endpoint |
| You need to redirect, rewrite, or adjust a request/response | You need background or scheduled work |
| Request context such as path or geo informs the response | The operation needs function-specific integrations or longer processing |

Framework adapters may generate their own functions. Avoid creating two handlers for the same route without understanding the request chain.

## 8. Limits and safe design

Edge runtime has its own size, memory, and CPU constraints. For example, current Netlify documentation lists a 20 MB compressed code-size limit and a 50 ms CPU time limit per request; check the official limits page because platform limits can change. Waiting on network I/O is different from CPU time, but external calls still affect latency and reliability.

Good practices:

- Keep edge code small and predictable.
- Do not put secrets in source code or return them to the browser.
- Avoid expensive computation and unnecessary external requests.
- Use narrow paths and test static-file collisions.
- Add a safe fallback for missing request metadata.
- Verify caching behavior in a deployed environment; local testing may not reproduce edge caching.

## Exercises

### Exercise 1: Identify the route

What path invokes a function configured with `path: "/promo"`?

**Answer:** `/promo`.

### Exercise 2: Redirect or rewrite?

Which behavior changes the URL visible in the browser: redirect or rewrite?

**Answer:** A redirect changes the browser URL. A rewrite serves another resource while retaining the requested URL.

### Exercise 3: Choose the execution type

You need a small redirect based on a request header. Edge Function or scheduled Function?

**Answer:** Edge Function, because the decision is part of handling the incoming request.

### Exercise 4: Spot a risk

Why can a `/*` edge path be risky?

**Answer:** It can match many routes and static files, causing unexpected interception, collisions, latency, or caching behavior.

## Challenges

### Challenge 1: Add a regional response

Return JSON with a visitor country code and a fallback when no country is available.

**One solution:**

```ts
import type { Context } from "@netlify/edge-functions";

export default async (_request: Request, context: Context) => {
  const country = context.geo?.country?.code ?? "unknown";
  return Response.json({ country });
};

export const config = { path: "/api/region" };
```

### Challenge 2: Add a response header

Let `/about` return its normal content, then add `X-Lesson: edge`.

**One solution:**

```js
export default async (request) => {
  const upstream = await fetch(request);
  const headers = new Headers(upstream.headers);
  headers.set("X-Lesson", "edge");
  return new Response(upstream.body, {
    status: upstream.status,
    headers,
  });
};

export const config = { path: "/about" };
```

### Challenge 3: Avoid overusing the edge

An endpoint accepts a large upload and stores it in a database. Is an Edge Function automatically the best place?

**Answer:** No. Compare the upload and storage needs with Edge Function limits and APIs. A regular Function or direct-to-storage upload flow may be more appropriate. Check payload limits and keep credentials server-side.

## Key takeaways

- Edge Functions handle requests in the request chain and can return, redirect, rewrite, or modify responses.
- `netlify/edge-functions` is the default source directory.
- Use narrow routes and understand declaration order and static-file interactions.
- Edge code has distinct runtime limits; check current official limits.
- Use regular or scheduled Functions for work that does not belong in the request path.

## Official references

- [Get started with Edge Functions](https://docs.netlify.com/build/edge-functions/get-started/)
- [Edge Functions API](https://docs.netlify.com/build/edge-functions/api/)
- [Edge Function declarations](https://docs.netlify.com/build/edge-functions/declarations/)
- [Edge Function limits](https://docs.netlify.com/build/edge-functions/limits/)
- [Request chain overview](https://docs.netlify.com/resources/troubleshooting/request-chain/)
