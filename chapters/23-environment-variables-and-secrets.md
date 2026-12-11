# Chapter 23: Environment Variables and Secrets

An environment variable is a named value supplied to a build or running program from outside its source code. Examples include an API URL, a feature flag, and a private API key. Keeping configuration outside code lets different environments use different values and prevents sensitive values from being committed to Git.

## 1. Variables are configuration

Imagine a frontend calls an API. The API URL can differ between local development and production:

```text
API_BASE_URL=http://localhost:3000
API_BASE_URL=https://api.example.com
```

Your code reads the named value instead of hard-coding one environment's URL. A public setting, such as a public map tile URL, is not a secret just because it is an environment variable. A private key is a secret and must remain server-side.

## 2. Build-time versus runtime

Build-time variables are read while Netlify runs the build command. They can affect generated HTML, bundles, and static assets. Runtime variables are read by server-side code when a Function or Edge Function runs. A variable may need the correct scope for the type of code that uses it.

Never place a private key in a value that a frontend framework embeds in browser files. Framework prefixes differ. Review your framework's documentation and inspect built files when uncertain.

## 3. Set a variable for a function

In the Netlify project configuration, create a variable such as:

```text
EXTERNAL_API_KEY = your-private-value
```

Give it only the scopes and deploy contexts that need it. In a server-side Node.js function, read it with `process.env`:

```js
export default async () => {
  const apiKey = process.env.EXTERNAL_API_KEY;
  if (!apiKey) {
    console.error("EXTERNAL_API_KEY is missing");
    return new Response("Service is not configured.", { status: 500 });
  }

  const response = await fetch("https://api.example.com/data", {
    headers: { Authorization: `Bearer ${apiKey}` },
  });

  if (!response.ok) {
    console.error("External API returned status", response.status);
    return new Response("Could not load data.", { status: 502 });
  }

  return new Response(await response.text(), {
    headers: { "Content-Type": response.headers.get("Content-Type") ?? "text/plain" },
  });
};
```

The browser calls this function; it never receives `EXTERNAL_API_KEY`. Avoid logging the key or returning it in a response.

## 4. Local development

Netlify CLI can make configured Netlify environment variables available during local development. Local values can also be stored in an env file supported by your project and CLI workflow. A common local file is `.env`, but do not assume every build system automatically reads it in every context.

Example `.env` file:

```text
EXTERNAL_API_KEY=replace-with-a-local-development-key
```

Add private env files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

The exact ignore patterns depend on your project. An `.env.example` may document required variable names with harmless placeholder values:

```text
EXTERNAL_API_KEY=replace-me
PUBLIC_API_BASE_URL=https://api.example.test
```

Never place a real secret in `.env.example`.

## 5. Deploy contexts

The same project may have production, deploy preview, and branch deploy environments. Use separate values where needed. For example, production can use a production API key, while preview deploys use a test key.

Before adding a secret, answer:

1. Which code needs the value: build, function, edge function, or frontend?
2. Which contexts need it: production, previews, or selected branches?
3. Which team members or deploys should have access?
4. Can a restricted token replace a full-access token?

If an integration is unavailable in one context, return a safe message and log a non-sensitive diagnostic.

## 6. Configuration in `netlify.toml`

Non-secret build settings can be documented in configuration. Do not commit secret values to `netlify.toml`:

```toml
[build.environment]
  NODE_VERSION = "22"
  PUBLIC_BUILD_LABEL = "site"
```

Use the project settings or an appropriate secret manager for private values. Netlify has separate behavior for build variables and function/edge runtime variables; consult the current variable-scope documentation instead of assuming a TOML build variable is automatically available in every runtime.

## 7. Rotate a leaked secret

If a secret is accidentally committed or pasted into a public location:

1. Revoke or rotate it at the service that issued it. Removing it from a file does not make the old value safe.
2. Replace it in Netlify's environment configuration and any other authorized deployment environment.
3. Review logs and usage for unexpected access.
4. Remove the value from current source and, if needed, follow your repository host's guidance for history cleanup.
5. Add checks to prevent another accidental commit.

Treat screenshots and terminal logs as possible leak locations too.

## 8. Troubleshooting missing values

If code sees `undefined`:

- Confirm the variable name matches exactly, including capitalization.
- Confirm the variable is configured for the right deploy context and runtime scope.
- Trigger a new deploy when a build-time value changes.
- Restart local development after changing local environment files.
- Check whether a framework expects a particular public prefix.
- Do not print the secret while debugging; print only whether it exists, such as `Boolean(process.env.EXTERNAL_API_KEY)`.

## Exercises

### Exercise 1: Secret or public setting?

Classify `PAYMENT_PRIVATE_KEY` and `PUBLIC_SITE_URL`.

**Answer:** `PAYMENT_PRIVATE_KEY` is a secret. `PUBLIC_SITE_URL` is generally public configuration, though it still should be validated where used.

### Exercise 2: Find the exposure

Why is it unsafe for frontend code to run `fetch("https://service.example", { headers: { Authorization: "Bearer " + apiKey } })` when `apiKey` is embedded in the browser bundle?

**Answer:** Visitors can inspect the bundle and recover the key. A server-side function should read the secret and call the service.

### Exercise 3: Choose preview configuration

Should a deploy preview use a live payment key by default?

**Answer:** No. Prefer a sandbox/test key scoped to previews, unless a deliberate and reviewed reason requires otherwise.

### Exercise 4: Fix the Git mistake

You accidentally pushed a real API key. Is deleting the line and pushing a new commit sufficient?

**Answer:** No. Rotate or revoke the exposed key immediately; then remove it from source and clean history if appropriate.

## Challenges

### Challenge 1: Create an env template

Document one required key and one public base URL without revealing secrets.

**One solution:**

```text
EXTERNAL_API_KEY=replace-me
PUBLIC_API_BASE_URL=https://api.example.test
```

Commit this only as `.env.example`; keep the real `.env` ignored.

### Challenge 2: Add a safe missing-key response

Write a function check that logs a safe diagnostic and responds `500` if `REPORT_KEY` is absent.

**One solution:**

```js
export default async () => {
  const key = process.env.REPORT_KEY;
  if (!key) {
    console.error("REPORT_KEY is not configured");
    return new Response("Reports are temporarily unavailable.", { status: 500 });
  }
  return new Response("Report service is configured.");
};
```

## Key takeaways

- Environment variables separate configuration from source code.
- Build-time, runtime, and browser-exposed values have different security implications.
- Scope secrets to the code and deploy contexts that need them.
- Keep real local env files out of Git and use placeholders in examples.
- Rotate a secret immediately if it is exposed; deleting it is not enough.

## Official references

- [Environment variables overview](https://docs.netlify.com/build/environment-variables/overview/)
- [Environment variables in Functions](https://docs.netlify.com/build/functions/environment-variables/)
- [Environment variables in Edge Functions](https://docs.netlify.com/build/edge-functions/environment-variables/)
- [Build configuration](https://docs.netlify.com/build/configure-builds/overview/)
