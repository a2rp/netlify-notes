# Chapter 36: Capstone — Deploy a Production-Ready Site

This capstone combines the course topics into a small production-minded project: a static catalog page, one serverless status endpoint, a deploy preview workflow, and a release checklist. The goal is not to build a large app; it is to practice making clear choices from source to production.

## Project goal

Build a small “Trail Guide” site with:

- A static homepage and catalog page
- A JSON status Function
- A custom domain (optional for the exercise)
- A Git-connected Netlify project
- A preview review process
- Safe environment-variable and caching choices

## 1. Create the site files

Example layout:

```text
trail-guide/
├── index.html
├── catalog.html
├── assets/
│   ├── styles.css
│   └── trail.jpg
├── netlify/
│   └── functions/
│       └── status.mjs
├── netlify.toml
└── package.json
```

For a plain static site, you may not need a package file or build command. If a framework is used, use its official build command and output directory.

## 2. Add a static page

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Trail Guide</title>
    <meta name="description" content="Explore beginner-friendly local trails.">
    <link rel="stylesheet" href="/assets/styles.css">
  </head>
  <body>
    <header><a href="/">Trail Guide</a></header>
    <main>
      <h1>Find your next trail</h1>
      <p>Simple, clear guides for a day outdoors.</p>
      <a href="/catalog.html">Browse trails</a>
      <p id="status" aria-live="polite">Checking service status…</p>
    </main>
    <script type="module">
      const output = document.querySelector("#status");
      try {
        const response = await fetch("/.netlify/functions/status");
        if (!response.ok) throw new Error("Status request failed");
        const data = await response.json();
        output.textContent = `Service status: ${data.status}`;
      } catch {
        output.textContent = "Service status is temporarily unavailable.";
      }
    </script>
  </body>
</html>
```

The page remains useful if the status request fails. This is graceful degradation: a small dynamic feature does not block the entire page.

## 3. Add the Function

`netlify/functions/status.mjs`:

```js
export default async () => {
  return Response.json({ status: "ok" });
};
```

This endpoint returns public non-sensitive data. Do not add secrets or private system details to the response.

## 4. Configure the build

For the plain HTML project, the repository root can be the publish directory and there may be no build command. Example `netlify.toml`:

```toml
[build]
  publish = "."

[functions]
  directory = "netlify/functions"
```

If you add a build system, publish only the generated output directory rather than the repository source root.

## 5. Test locally

Install and authenticate/link the Netlify CLI as described in Chapter 11, then run:

```bash
netlify dev
```

Open the local address printed by the CLI and check:

- Homepage and catalog links work.
- CSS and images load.
- The status Function returns JSON.
- The page displays a helpful fallback if the Function is unavailable.
- Browser console and CLI logs show no unexpected errors.

## 6. Commit and preview

Push the project to a Git provider and connect it to Netlify. Create a feature branch and open a pull request. Review the Deploy Preview before merging. Check mobile layout, keyboard navigation, page title/description, image alternative text, status endpoint response, and deploy logs.

Do not rely on a preview's random URL as privacy protection. Restrict access if the preview contains private information.

## 7. Production release

Before merging:

1. Confirm the production branch and build settings.
2. Confirm every required environment variable is set for production.
3. Confirm no secrets are committed or exposed in browser assets.
4. Check redirects, headers, and cache rules.
5. Verify the preview and build log.

After the production deploy:

1. Confirm the deploy is published.
2. Open the primary domain over HTTPS.
3. Test `/`, `/catalog.html`, and the status endpoint.
4. Inspect Function logs and performance on a real device/network.
5. Record the deploy permalink or commit SHA.

## 8. Add a cache rule carefully

If assets use content-hashed filenames under `/assets/`, a long cache can be suitable:

```toml
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

Do not apply this blindly to mutable filenames or HTML. Test cache behavior after a deployment.

## 9. Incident drill

Imagine a broken CSS change has reached production:

1. Identify the current published deploy and failing URL.
2. Compare the latest change and deploy logs.
3. If impact is significant, publish the known-good previous deploy.
4. Fix the source in Git and verify a preview.
5. Deploy the corrected source and confirm production again.

A rollback switches the artifact; it does not revert the Git branch. Follow up with a source fix so the next push does not reintroduce the problem.

## Exercises

### Exercise 1: Static or dynamic?

Which part of this capstone is static, and which part runs on the server?

**Answer:** HTML, CSS, and image assets are static. The status endpoint is a serverless Function.

### Exercise 2: Secret review

Does the status Function need an API secret? If you add one later, where should it go?

**Answer:** No secret is needed for the simple status response. A future private key belongs in a scoped server-side environment variable, not the HTML or browser script.

### Exercise 3: Preview purpose

Why review a Deploy Preview before merging?

**Answer:** It allows testing the candidate changes in a Netlify deploy context without publishing them to the main production URL.

### Exercise 4: Rollback limitation

What must you do after rolling back a broken release?

**Answer:** Fix the source on the branch, test it, and publish a corrected deploy; the rollback alone does not update Git history.

## Challenges

### Challenge 1: Add a safe endpoint check

Extend the frontend to handle a non-200 response and keep the page readable.

**Answer:** The provided `try/catch` checks `response.ok` before parsing and writes a safe fallback message. You can further include a “Retry” button that repeats `fetch` without reloading the page.

### Challenge 2: Write the launch checklist

Name one check for functionality, security, performance, and recovery.

**One answer:** Functionality: test all routes and links. Security: scan for exposed secrets and check preview access. Performance: inspect image sizes and mobile load. Recovery: identify a previous good deploy and document rollback steps.

### Challenge 3: Add an accessibility check

Choose three accessibility checks for the capstone.

**Answer:** Navigate with keyboard only, verify visible focus states, and check heading order/meaningful image alt text. Also verify color contrast and that status changes are announced appropriately.

## Capstone completion checklist

- [ ] Git-connected project builds successfully.
- [ ] Static pages and assets load on the production domain.
- [ ] Function endpoint returns the expected JSON and handles errors safely.
- [ ] Preview was reviewed before production release.
- [ ] Secrets are not in source code or browser bundles.
- [ ] Headers, redirects, and caching were checked.
- [ ] HTTPS works and the production deploy is recorded.
- [ ] A rollback and source-fix procedure is understood.

## Key takeaways

- A production-ready site combines clear build configuration, safe server code, and a reviewable release path.
- Keep static pages useful even when optional dynamic features fail.
- Test previews, protect secrets, and verify the real production domain.
- Understand what rollback changes and what it leaves untouched.

## Official references

- [Netlify deploy overview](https://docs.netlify.com/deploy/deploy-overview/)
- [Netlify CLI local development](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Functions quickstart](https://docs.netlify.com/build/functions/get-started/)
- [Headers](https://docs.netlify.com/manage/routing/headers/)
- [HTTPS domains](https://docs.netlify.com/manage/domains/secure-domains-with-https/https-ssl/)
- [Production launch checklist](https://docs.netlify.com/resources/checklists/production-checklist/)
