# Chapter 12: Local Development with Netlify Dev

Netlify Dev is the Netlify CLI's local development environment. It runs your app's development server and can proxy requests through local Netlify features such as redirects, headers, environment variables, and Functions. It helps you test before deploying, but local behavior is not a perfect replacement for a production deploy.

## 1. Start the local environment

Install the Netlify CLI, link the project if required, then run this from the project root:

```text
netlify dev
```

The CLI detects many common frameworks and starts the local app behind a Netlify Dev proxy. The terminal prints the local URL, often using port 8888 by default. Use the URL it prints rather than assuming a port.

## 2. Project detection and custom settings

The CLI attempts to detect your framework and development command. If detection is wrong or unsupported, configure the development server in `netlify.toml`:

```toml
[dev]
  command = "npm run dev"
  targetPort = 5173
  port = 8888
  publish = "dist"
```

This is an example for a development server listening on port 5173. Check your framework's actual port and Netlify's current CLI docs. `targetPort` is the app server; `port` is the local Netlify proxy URL.

## 3. Test platform behavior locally

Make a request through the Netlify Dev URL to test redirects, headers, and supported local Function/Edge Function behavior. If you open the framework's own port directly, the request may bypass the Netlify proxy and therefore not exercise those features.

Use the local logs to see which route or function handled a request. Local function runtimes and production environments can differ; verify important behavior with a deploy preview too.

## 4. Environment values

Netlify Dev can use locally configured variables and may access values from the linked Netlify project according to the CLI's context and scope rules. Do not assume a value is safe for browser code just because Netlify supplies it locally. Avoid pulling production secrets into a personal laptop unless necessary and approved. Use test credentials and least privilege.

Never commit `.env` files containing secrets. Add appropriate local secret files to `.gitignore` and document variable names with safe placeholders.

## 5. Troubleshoot local dev

- **Port already occupied:** stop the other server or choose a free proxy/app port.
- **Wrong app opens:** check framework detection, `command`, and `targetPort`.
- **Redirect does not run:** request through the Netlify Dev proxy URL.
- **Function not found:** check directory, file name, route, and local runtime logs.
- **Environment mismatch:** verify site link, CLI context, variable scope, and `.env` handling.

## Exercises

### Exercise 1: Which URL should you test?

Netlify Dev says its proxy is available at `http://localhost:8888`, while the framework server is at port 5173. Which URL should you use to test Netlify redirects?

**Answer:** Use the proxy URL at port 8888 so requests pass through Netlify Dev.

### Exercise 2: Find the port setting

What does `targetPort` represent in the example config?

**Answer:** The port where the underlying framework/dev server listens.

### Exercise 3: Production secret

Should you download a production secret to local development for convenience?

**Answer:** Only when necessary and approved; prefer least-privilege test credentials. Never expose it in browser code or commit it.

## Challenges

### Challenge 1: Run a redirect locally

Add a simple redirect rule in `netlify.toml`, start `netlify dev`, and verify it using the proxy URL.

**One possible answer:** Configure a temporary route such as `/old` to `/new`, run `netlify dev`, request `/old` through the printed proxy URL, and verify the response/status. Check the current redirects syntax in Netlify docs.

### Challenge 2: Fix a detection mismatch

Your app starts on port 3001 but Netlify Dev keeps connecting to 5173. Configure the target port and verify.

**Answer:** Set `targetPort = 3001` in the `[dev]` block, restart `netlify dev`, and confirm requests through the printed proxy URL reach the app.

## Key takeaways

- `netlify dev` runs a local app behind a Netlify-aware proxy.
- Use the printed proxy URL to test Netlify routing features.
- Configure `command` and `targetPort` when detection needs help.
- Local emulation is useful but not identical to production.
- Keep secrets out of browser bundles, logs, and Git.

## Further reading

- [Netlify local development with CLI](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Netlify CLI `dev` command](https://docs.netlify.com/api-and-cli-guides/cli-guides/commands/#dev)
