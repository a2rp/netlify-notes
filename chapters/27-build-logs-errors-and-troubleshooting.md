# Chapter 27: Build Logs, Errors, and Troubleshooting

When a deploy fails, the build log is the first place to look. It records the steps Netlify ran and the errors they emitted. A calm, repeatable investigation is faster than changing several settings at once.

## 1. Build versus deploy

A deploy workflow includes source checkout, dependency installation, build command execution, asset/function processing, and publishing. A failure can happen at any stage. First identify the failing stage:

- Dependency install: package manager, lockfile, registry access, or Node version.
- Build command: syntax error, missing variable, failing tests, or framework issue.
- Publish: wrong output directory or missing generated files.
- Function/edge bundling: unsupported import, missing package, or runtime mismatch.
- Deploy processing: configuration error, redirects, headers, or platform processing.

## 2. Find the useful log lines

Open the failed deploy and read from the first error upward. Search the log for terms such as `Error`, `failed`, `not found`, or a package name. The final message often says only that the build exited unsuccessfully; the first specific error usually explains why.

Example:

```text
Could not resolve "./Header" from "src/App.jsx"
```

Check whether the file is named `header.jsx` while the import says `Header`. Case differences may work on one local filesystem and fail on the Linux build environment.

## 3. Reproduce locally

Run the same package install and build command locally. Use `netlify build` when you need Netlify's local build behavior, and `netlify dev` for local request routing and functions. If the failure occurs only in CI, compare Node version, environment variables, working directory, and operating system behavior.

Record the failing command and reproduce with the same lockfile. Do not delete the lockfile as a first troubleshooting step; it may hide dependency drift.

## 4. Common problems and fixes

### Wrong publish directory

The build succeeds but the deploy contains a 404 or no files. Confirm the framework's actual output directory and compare it with the configured publish directory. For example, a Vite project commonly outputs `dist`, while other frameworks use different locations.

### Missing environment variable

The build may fail when a variable is unavailable in the specific deploy context. Check spelling, scope, and context. Do not print the secret to verify it; log only whether it is present.

### Version mismatch

Local success and CI failure may come from different Node or package-manager versions. Pin the version using a supported configuration mechanism and commit the lockfile.

### Dependency drift

If install behavior changes unexpectedly, ensure the lockfile matches the package manifest and use the package-manager command appropriate for your project. Remove caches only after checking logs and dependencies.

### Functions do not appear

Verify the functions directory relative to the base directory, ensure source files use a supported format, and inspect bundling logs. Keep source outside the publish directory.

### Local and production differ

Check context-specific variables, redirects, runtime versions, external API access, and framework adapters. Reproduce using a deploy preview where possible.

## 5. Use cache clearing carefully

Build caches speed up installs and builds, but a stale or corrupted cache can occasionally cause confusing results. First diagnose from logs. Then try one build with cache cleared. If it fixes the issue, identify the stale artifact or cache key so the underlying cause is understood.

## 6. A concise incident checklist

1. Record deploy ID, branch, commit, and time.
2. Identify the stage and first specific error.
3. Compare the deploy's build settings and environment context with a known-good deploy.
4. Reproduce the exact command locally if possible.
5. Change one likely cause and run again.
6. Verify the published result, not only the build's green status.
7. Write down the fix if teammates may see the same issue.

## Exercises

### Exercise 1: Read the error

The log says `Directory 'build' does not exist`. What should you inspect?

**Answer:** Check the actual framework output folder and correct the publish directory. Confirm that the build command generated the folder.

### Exercise 2: Case-sensitive import

Local Windows build passes, Linux deploy fails for import `./Navbar` while the file is `navbar.jsx`. Why?

**Answer:** The import casing does not match. Linux filesystems are generally case-sensitive; make the path match exactly.

### Exercise 3: Secret debugging

How can you confirm an environment variable exists without exposing its value?

**Answer:** Log a boolean such as `Boolean(process.env.API_KEY)`, not the value itself.

## Challenges

### Challenge 1: Diagnose a failed build

The deployment log shows install succeeded, build completed, and publish fails because `dist` is missing. List two likely causes.

**Answer:** The build command may not generate output due to a misconfigured script, or the publish directory setting may point to the wrong folder. Verify the framework output and build command.

### Challenge 2: Compare environments

A branch preview fails while production worked yesterday. Give four checks.

**Answer:** Check branch-preview environment variable scopes, the commit and lockfile, preview-specific build settings, and whether required external services allow preview requests. Also inspect the first error and verify branch deploy configuration.

## Key takeaways

- Locate the first specific failure and identify the failed build stage.
- Compare the configured publish folder to actual build output.
- Check environment context, versions, lockfiles, and filesystem case.
- Clear caches as a diagnostic after reviewing the logs.
- Confirm the live artifact after a successful build.

## Official references

- [Build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
- [Build settings](https://docs.netlify.com/build/configure-builds/get-started/)
- [Netlify CLI local development](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Deploy overview](https://docs.netlify.com/deploy/deploy-overview/)
