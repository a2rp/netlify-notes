# Chapter 13: Local Builds, Testing, and Deploy Simulation

Running the production build locally catches many issues before a deploy starts. Netlify CLI's `build` command can mimic the Netlify build process using the project's settings and Netlify build plugins. It does not publish the result by itself; deployment is a separate step.

## 1. Run the local framework build

Start with the build command defined by the project:

```text
npm run build
```

Then inspect the configured output directory and open the generated site with the framework's preview command, if available. This catches syntax, bundling, and asset-path problems before involving Netlify.

## 2. Run a Netlify build

From a linked project root, run:

```text
netlify build
```

The CLI uses Netlify build configuration and can run build plugins. It can use environment values configured for the linked project, subject to the current context and scope rules. Treat logs as potentially sensitive and do not print secret values.

The build should end with a clear result and output directory. Compare it with Netlify's deploy log if a cloud build behaves differently.

## 3. Environment parity

Local and cloud builds can differ because of Node versions, package manager versions, environment variables, OS behavior, native modules, case-sensitive paths, or build context. Use the same lockfile and a compatible Node version. Do not assume a local `.env` file is automatically loaded by every Netlify build mode; the cloud build does not simply read files from your laptop.

## 4. Test the built output

After building:

1. Confirm the output directory exists.
2. Check the entry HTML and assets.
3. Use the framework preview or `netlify dev` to run locally.
4. Inspect the browser console and network requests.
5. Test important routes and error states.
6. Compare the resulting deploy preview after pushing.

For a single-page app, refreshing a nested route may need a rewrite. For server-side frameworks, test through their adapter/runtime rather than serving the output folder as plain files.

## 5. Use safe test values

Set local test values that cannot alter production systems. Never copy production database credentials just to make a local build pass. For a required variable, check that it exists without printing its value.

## Exercises

### Exercise 1: Does `netlify build` publish the site?

What is the difference between `netlify build` and `netlify deploy`?

**Answer:** `netlify build` runs the build locally; `netlify deploy` uploads a prepared directory to create a deploy. Separate commands make it possible to inspect output before publishing.

### Exercise 2: Build works on one machine

Name three environment differences to compare with Netlify.

**Answer:** Node version, package manager/lockfile, environment variables, operating system/case sensitivity, and base directory are all useful comparisons.

### Exercise 3: Missing output

The command succeeds, but the expected folder is absent. What should you inspect?

**Answer:** Check the framework's output configuration, build script, current working/base directory, and build log for the actual output path.

## Challenges

### Challenge 1: Compare local and cloud logs

Run `netlify build`, then trigger a deploy preview from a test commit. Compare commands, Node version, variables' presence, and output directory.

**Answer:** Record safe metadata only. If the results differ, align versions, build context, lockfile, and non-secret configuration; keep secret values redacted.

### Challenge 2: Verify a route

Build a site with `/about` and test direct navigation and refresh at that path.

**Answer:** If the route loads through client-side navigation but fails on refresh, configure an appropriate SPA fallback rewrite or framework routing setup, then test both local Netlify Dev and a deploy preview.

## Key takeaways

- Run the framework build and `netlify build` locally before deploying.
- A local build does not upload a deploy.
- Local/cloud differences often come from versions, environment, paths, or OS behavior.
- Inspect generated output and test routes directly.
- Use test credentials and redact logs.

## Further reading

- [Netlify CLI: run builds locally](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- [Environment variables in builds](https://docs.netlify.com/build/configure-builds/environment-variables/)
