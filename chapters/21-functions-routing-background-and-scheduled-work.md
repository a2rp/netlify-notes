# Chapter 21: Function Routing, Background Work, and Schedules

In Chapter 20, you built a function that answered an HTTP request. This chapter explains how to choose its URL, restrict which requests run it, return quickly while longer work continues, and run a function on a schedule.

## 1. Default routes and custom routes

If a function is named `hello.mjs` in the default `netlify/functions/` directory, its default endpoint is:

```text
/.netlify/functions/hello
```

You can define a more readable route in the file:

```js
export default async (request) => new Response("Hello!");

export const config = {
  path: "/api/hello",
};
```

When a custom `path` is configured, the function is available at that path. Do not assume the default endpoint is still active; verify the current routing behavior in the deploy and function documentation.

Routes may contain named segments:

```js
export default async (request, context) => {
  const { productId } = context.params;
  return Response.json({ productId });
};

export const config = {
  path: "/api/products/:productId",
};
```

A request to `/api/products/sku-42` makes `productId` equal to `sku-42`. Treat route values as untrusted input: validate their format and confirm the caller may access the requested resource.

## 2. Multiple and excluded paths

A function can serve more than one path:

```js
export const config = {
  path: ["/api/cats", "/api/dogs"],
};
```

Patterns can match a family of URLs. An excluded path creates an exception:

```js
export const config = {
  path: "/catalog/*",
  excludedPath: ["/catalog/images/*", "/catalog/styles/*"],
};
```

This configuration lets the function handle catalog routes while leaving image and stylesheet requests out. Choose patterns carefully so a function does not intercept requests intended for static files or other application routes.

## 3. Restrict HTTP methods

Without a method setting, a function may respond to every supported HTTP method. Restrict it when the endpoint has a clear purpose:

```js
export const config = {
  path: "/api/messages",
  method: ["GET", "POST"],
};
```

An application may use `GET` to read and `POST` to create. Even with a platform method restriction, write clear validation in your handler and return useful errors. Method restrictions do not replace user authentication or authorization.

## 4. Prefer a matching static file

When a path could match both a function and a file on the CDN, `preferStatic: true` tells Netlify to serve the static file when it exists:

```js
export const config = {
  path: "/products/:slug",
  preferStatic: true,
};
```

This can be useful when most product pages are static but some requests need dynamic handling. Test the behavior with both an existing static file and a path without a static file.

## 5. Routing with `netlify.toml`

Routing can also be configured with redirects. A `200` rule is a rewrite: the browser keeps the requested URL while Netlify serves the target internally.

```toml
[[redirects]]
  from = "/api/status"
  to = "/.netlify/functions/status"
  status = 200
```

Use one clear routing method per endpoint to avoid confusion. For advanced routing, redirects and function-level configuration have distinct features and precedence rules; read the current docs and test the exact paths your app uses.

## 6. Synchronous work

A synchronous function keeps the request open until its handler returns. The browser can use the response immediately:

```js
export default async () => {
  const status = { service: "catalog", ready: true };
  return Response.json(status);
};
```

Use this for short operations such as validation, a small lookup, or a quick API call. Set timeouts when calling third-party services in production; a network request that never finishes can consume execution time and make the visitor wait.

## 7. Background functions

Some work should begin after a visitor submits a request, but does not need to finish before the visitor receives an acknowledgement. A background function returns `202 Accepted` quickly and continues the work. The original request does not receive the final result.

Current JavaScript configuration uses `config.background`:

```js
export default async (request) => {
  const { reportId } = await request.json();

  // Do longer work here and send the result to a durable destination.
  // The visitor receives the acknowledgement without waiting for the result.
  console.log("Started report:", reportId);
};

export const config = {
  path: "/api/reports",
  method: "POST",
  background: true,
};
```

Do not depend on the handler's return value as a browser response in background mode. If the visitor needs progress or the final result, store job status somewhere durable and create a separate endpoint that reads it. Design operations to tolerate retries and duplicate submissions when appropriate; background work can fail and should be observable.

## 8. Scheduled functions

A scheduled function runs on a cron schedule. The schedule uses UTC. For example, `0 0 * * *` means midnight UTC every day. The `@daily` shortcut represents the same daily schedule.

Example `netlify/functions/daily-report.mjs`:

```js
export default async (request) => {
  const { next_run } = await request.json();
  console.log("Preparing daily report. Next run:", next_run);
  // Fetch data and write the report to a durable store or external service.
};

export const config = {
  schedule: "@daily",
};
```

Alternatively, configure the schedule in `netlify.toml`:

```toml
[functions."daily-report"]
  schedule = "@daily"
```

Do not schedule a function by assuming it can be triggered with an ordinary production URL. Schedules run for published deploys; previews are useful for testing manually but do not automatically run on the schedule. The docs also describe manual invocation from the Netlify UI or CLI for debugging.

Common cron examples:

| Expression | Meaning (UTC) |
| --- | --- |
| `@hourly` | At the start of each hour |
| `@daily` | Every day at midnight |
| `0 8 * * 1` | Mondays at 08:00 |
| `30 2 1 * *` | At 02:30 on the first day of each month |

Cron syntax is easy to misread. Verify the expression with a cron reference and confirm the UTC time you intend.

## 9. Choosing the right mode

| Need | Good starting point |
| --- | --- |
| Return a result to the visitor immediately | Synchronous function |
| Acknowledge quickly, then process work | Background function |
| Run work repeatedly at specific UTC times | Scheduled function |
| Change request/response behavior near the edge | Edge Function; see Chapter 22 |

Execution limits, memory, and payload limits depend on the platform configuration and may change. Check current limits before selecting an approach for long jobs, large uploads, or high traffic.

## Exercises

### Exercise 1: Choose a route

Your function is named `inventory`. What is its default endpoint?

**Answer:** `/.netlify/functions/inventory` unless the function or project configuration gives it a custom route.

### Exercise 2: Interpret a route parameter

The path is `/api/users/:userId`. What value should `context.params.userId` contain for `/api/users/84`?

**Answer:** The string `84`. Validate it before using it to look up a user.

### Exercise 3: Choose a mode

A visitor requests a small public status value that should appear immediately. Which mode is the simplest fit?

**Answer:** A synchronous function, because the response is quick and the visitor needs the result immediately.

### Exercise 4: Read the schedule

When does `0 8 * * 1` run?

**Answer:** Every Monday at 08:00 UTC.

## Challenges

### Challenge 1: Create a method-limited endpoint

Create a route `/api/items/:itemId` that accepts only `GET` and returns the ID as JSON.

**One solution:**

```js
export default async (_request, context) => {
  const itemId = context.params.itemId;
  return Response.json({ itemId });
};

export const config = {
  path: "/api/items/:itemId",
  method: "GET",
};
```

### Challenge 2: Design background reporting

A user starts a report that may take a while. Explain what the initial function should return and how the user can later see the result.

**Answer:** The background function should acknowledge the accepted job quickly (Netlify returns `202`). The application should save a job ID and status to durable storage; a separate endpoint can return `queued`, `running`, `complete`, or `failed` plus a result link when available.

### Challenge 3: Run a weekly cleanup

Write the function config for a cleanup at 03:15 UTC every Sunday.

**Answer:** The cron expression is `15 3 * * 0`. In code: `export const config = { schedule: "15 3 * * 0" };`.

## Key takeaways

- Default function URLs use the function name; custom routes can make APIs clearer.
- Route parameters and request methods should be validated.
- Background functions acknowledge quickly; their final result needs a separate durable path.
- Scheduled functions use cron expressions in UTC and are associated with published deploys.
- Verify current execution limits and routing behavior in the official docs before production use.

## Official references

- [Function configuration and routing](https://docs.netlify.com/build/functions/configuration/)
- [Background Functions](https://docs.netlify.com/build/functions/background-functions/)
- [Scheduled Functions](https://docs.netlify.com/build/functions/scheduled-functions/)
- [Functions API reference](https://docs.netlify.com/build/functions/api/)
- [Redirects and rewrites](https://docs.netlify.com/manage/routing/redirects/overview/)
