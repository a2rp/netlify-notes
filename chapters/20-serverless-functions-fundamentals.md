# Chapter 20: Serverless Functions Fundamentals

Serverless functions let a website run small pieces of server-side code without you managing a server machine. Netlify deploys the function with your site and runs it when an event or HTTP request calls it. “Serverless” does not mean there are no servers; it means the platform manages the servers and much of their scaling for you.

This chapter builds a small HTTP function from the ground up. It focuses on the current Netlify JavaScript/TypeScript handler shape: a default-exported handler receives a Web `Request` and Netlify `Context`, and returns a Web `Response`.

## 1. Why use a function?

Static HTML, CSS, and browser JavaScript are sent to a visitor. They are great for presentation, but a browser should not hold private credentials or be trusted to decide who is allowed to perform a sensitive action. A server-side function can keep secrets on the server and make a controlled decision.

Common uses include:

- Validate a form submission before sending it to another service.
- Read or write data using a private API key.
- Return a small JSON response to a frontend.
- Check request details and apply server-side rules.
- Run work after a user action or in response to a platform event.

Choose a function when the task needs server-side code. Keep a page static when it can be; a function adds code to build, secure, observe, and maintain.

## 2. Request and response basics

HTTP is a conversation. A client sends a request; a server returns a response. The request includes a method such as `GET` or `POST`, a URL, headers, and sometimes a body. The response includes a status code, headers, and a body.

For example, a browser can request `GET /api/greeting?name=Sam`. A function can read `name` and respond with JSON:

```json
{"message":"Hello, Sam!"}
```

Useful status codes for beginner APIs:

| Status | Meaning | Typical use |
| --- | --- | --- |
| `200` | OK | A successful read or action |
| `201` | Created | A new resource was created |
| `400` | Bad Request | The client sent invalid input |
| `401` | Unauthorized | Authentication is missing or invalid |
| `404` | Not Found | The requested item does not exist |
| `405` | Method Not Allowed | The route exists, but this HTTP method is unsupported |
| `500` | Internal Server Error | An unexpected server-side failure |

## 3. Create a first function

The default functions directory is `netlify/functions/`. Create `netlify/functions/hello.mjs`:

```js
export default async (request, context) => {
  return new Response("Hello from a Netlify Function!");
};
```

The `request` contains the incoming HTTP request. `context` contains Netlify-provided information and helpers. This simplest handler always returns the same text.

With the default route, a function named `hello` is available at a URL under `/.netlify/functions/hello`. You can also configure a friendlier route in the function itself:

```js
export const config = {
  path: "/api/hello",
};
```

With that route configuration, request `/api/hello` to invoke the function. If the route does not behave as expected, check the function’s deploy output and the current Netlify routing documentation; framework adapters may add their own routing behavior.

## 4. Return JSON correctly

JSON responses need a JSON body and the `Content-Type: application/json` header. A helper keeps this pattern consistent:

```js
function json(data, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: { "Content-Type": "application/json; charset=utf-8" },
  });
}

export default async () => {
  return json({ message: "Hello from the API", ready: true });
};
```

`JSON.stringify` converts a JavaScript value to JSON text. The header tells the client how to interpret that text. Status `200` is the default in this helper, but callers can choose another status.

## 5. Read URL parameters and validate input

Query parameters are values after `?` in a URL. `URL` and `URLSearchParams` provide a safe way to read them:

```js
export default async (request) => {
  const url = new URL(request.url);
  const name = url.searchParams.get("name")?.trim();

  if (!name) {
    return new Response(JSON.stringify({ error: "Add a name query parameter." }), {
      status: 400,
      headers: { "Content-Type": "application/json; charset=utf-8" },
    });
  }

  return new Response(JSON.stringify({ message: `Hello, ${name}!` }), {
    headers: { "Content-Type": "application/json; charset=utf-8" },
  });
};
```

Try `/api/hello?name=Sam`, then try `/api/hello` without a name. The first request should return a greeting; the second should explain the input problem with status `400`.

Always validate user-controlled input on the server. Browser validation improves the experience, but users can call an endpoint directly and bypass browser checks.

## 6. Accept a POST request

Use `POST` when a client submits data. Check the method, parse the body, and handle invalid JSON:

```js
function json(data, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: { "Content-Type": "application/json; charset=utf-8" },
  });
}

export default async (request) => {
  if (request.method !== "POST") {
    return json({ error: "Use POST for this endpoint." }, 405);
  }

  let body;
  try {
    body = await request.json();
  } catch {
    return json({ error: "The request body must contain valid JSON." }, 400);
  }

  const message = typeof body.message === "string" ? body.message.trim() : "";
  if (message.length < 3 || message.length > 200) {
    return json({ error: "Message must contain between 3 and 200 characters." }, 400);
  }

  // A real application would save or forward the validated message here.
  return json({ accepted: true, message }, 201);
};
```

The comment marks where persistence would go. This example does not store data; a successful response alone does not make the data permanent.

Call it locally with `curl` (or an API client):

```bash
curl -i -X POST http://localhost:8888/.netlify/functions/message \
  -H "Content-Type: application/json" \
  -d '{"message":"My first function request"}'
```

On PowerShell, quoting rules differ. A convenient form is:

```powershell
$body = @{ message = 'My first function request' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:8888/.netlify/functions/message' `
  -ContentType 'application/json' -Body $body
```

Use the actual function filename and local port shown by `netlify dev` in your project.

## 7. Make a browser request

Frontend code can call the function with `fetch`:

```js
const response = await fetch("/.netlify/functions/message", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ message: "Hello from the page" }),
});

const result = await response.json();
if (!response.ok) {
  console.error(result.error);
} else {
  console.log(result);
}
```

`response.ok` is true for successful status codes and false for error responses. A good client checks it instead of assuming every request succeeded.

## 8. Keep secrets on the server

Never put a private API key in frontend JavaScript, HTML, a public repository, or a value prefixed for exposure to the browser by a framework. Store secrets in Netlify’s environment variable settings with the appropriate runtime scope, then read them in the function:

```js
export default async () => {
  const apiKey = process.env.EXTERNAL_SERVICE_KEY;

  if (!apiKey) {
    console.error("EXTERNAL_SERVICE_KEY is not configured.");
    return new Response("Service is not configured.", { status: 500 });
  }

  // Use apiKey in a server-side fetch. Never return the key to the browser.
  return new Response("The private configuration is available server-side.");
};
```

Set variables for the contexts and scopes that need them. For local development, use the CLI’s environment-variable workflow or a local env file that is excluded from Git. Do not assume a local `.env` file is automatically loaded by every cloud build or runtime. Chapter 23 covers these details.

## 9. What `context` is for

The second handler argument, `context`, provides Netlify-specific request information and platform helpers. You may not need it in a simple greeting function. When a chapter uses context values, consult the API reference for the exact type and availability; values may depend on the event, runtime, or configuration.

TypeScript projects can use types from `@netlify/functions`:

```ts
import type { Context } from "@netlify/functions";

export default async (request: Request, context: Context) => {
  return new Response(`Request method: ${request.method}`);
};
```

The package is optional for plain JavaScript handlers, but it can help TypeScript editors catch mistakes.

## 10. Errors, logs, and safe responses

Do not send stack traces, secret values, or internal system details to the visitor. Log enough context to debug without logging credentials or sensitive user data:

```js
export default async () => {
  try {
    // Replace with a real service call.
    return new Response("Work completed.");
  } catch (error) {
    console.error("The report request failed:", error);
    return new Response("The request could not be completed.", { status: 500 });
  }
};
```

In production, inspect function logs and metrics in Netlify. Locally, run through `netlify dev` and read the terminal output. A function can work on your machine yet fail after deployment if its environment variables, runtime assumptions, permissions, or external service access differ.

## 11. A practical development loop

1. Put the function source in the configured functions directory.
2. Start the project with `netlify dev` so the local environment can route function requests.
3. Call the endpoint with a browser, `curl`, or an API client.
4. Test success cases and invalid input, wrong methods, and missing configuration.
5. Commit and push the source to the connected Git provider, or deploy with the CLI.
6. Inspect the deployed function URL and logs after the deploy completes.

Netlify CLI and framework integrations evolve. Follow the official function quickstart for current commands and directory configuration.

## Exercises

### Exercise 1: Predict a response

Given this handler, what status and body will it return for `/api/hello?name=Lee`?

```js
export default async (request) => {
  const name = new URL(request.url).searchParams.get("name");
  if (!name) return new Response("Name required", { status: 400 });
  return new Response(`Hello, ${name}!`);
};
```

**Answer:** It returns status `200` and body `Hello, Lee!`. The `400` branch runs only when `name` is absent or empty.

### Exercise 2: Find the security problem

Why is this unsafe in a browser file?

```js
const paymentKey = "sk_live_example";
```

**Answer:** Browser code is delivered to visitors and can be inspected. A private key there is exposed. Put it in a server-side environment variable and use it from a function.

### Exercise 3: Choose a status

Your endpoint accepts a message, but the JSON body is malformed. Which status is suitable?

**Answer:** `400 Bad Request`, because the client sent invalid input.

### Exercise 4: Explain `response.ok`

Why should frontend code check `response.ok` before treating a parsed JSON body as a success?

**Answer:** The server may return valid JSON with an error status such as `400` or `500`. Parsing JSON alone does not indicate that the operation succeeded.

## Challenges

### Challenge 1: Add a greeting endpoint

Create a `hello` function that reads `name`, trims whitespace, returns a `400` JSON error for a missing name, and otherwise returns `{ "message": "Hello, NAME!" }`.

**One solution:**

```js
export default async (request) => {
  const name = new URL(request.url).searchParams.get("name")?.trim();
  const headers = { "Content-Type": "application/json; charset=utf-8" };

  if (!name) {
    return new Response(JSON.stringify({ error: "Name is required." }), {
      status: 400,
      headers,
    });
  }

  return new Response(JSON.stringify({ message: `Hello, ${name}!` }), { headers });
};
```

### Challenge 2: Harden a message endpoint

Extend the POST example so it also rejects messages containing only spaces and returns `405` for `GET`.

**One solution:**

```js
export default async (request) => {
  const headers = { "Content-Type": "application/json; charset=utf-8" };
  const json = (data, status = 200) =>
    new Response(JSON.stringify(data), { status, headers });

  if (request.method !== "POST") {
    return json({ error: "Use POST." }, 405);
  }

  let body;
  try {
    body = await request.json();
  } catch {
    return json({ error: "Send valid JSON." }, 400);
  }

  const message = typeof body.message === "string" ? body.message.trim() : "";
  if (message.length === 0 || message.length > 200) {
    return json({ error: "Message must contain 1 to 200 characters." }, 400);
  }

  return json({ accepted: true, message }, 201);
};
```

## Key takeaways

- A function is server-side code managed and invoked by the platform.
- A web handler receives `Request` and can return a standard `Response`.
- Validate input and handle error paths on the server.
- Use correct HTTP status codes and response headers.
- Keep private keys in server-side environment variables.
- Test locally, deploy, and inspect logs; do not assume one environment behaves exactly like another.

## Official references

- [Get started with Netlify Functions](https://docs.netlify.com/build/functions/get-started/)
- [Functions overview](https://docs.netlify.com/build/functions/overview/)
- [Functions API reference](https://docs.netlify.com/build/functions/api/)
- [Functions configuration](https://docs.netlify.com/build/functions/configuration/)
- [Netlify CLI local development](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Environment variables in Functions](https://docs.netlify.com/build/functions/environment-variables/)
