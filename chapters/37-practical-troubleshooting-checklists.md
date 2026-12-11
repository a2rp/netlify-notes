# Chapter 37: Practical Troubleshooting Checklists

Use these checklists when a site or deploy behaves unexpectedly. Start with the URL and deploy context, gather evidence, and change one likely cause at a time.

## 1. The site shows a 404

- Confirm you are opening the correct production, branch, preview, or deploy-permalink URL.
- Check that the intended file exists in the publish directory.
- Confirm the build command created the output.
- Check the configured publish directory and base/package directories.
- Inspect redirects and SPA fallback rules.
- Check whether a Function or Edge Function intercepts the path.
- For an SPA, verify that app routes rewrite to the entry page without overriding real assets.

**Example:** A React route `/account` works after in-app navigation but returns 404 on refresh. A suitable fallback rewrite may be missing or ordered incorrectly.

## 2. The deploy failed

- Open the exact failed deploy, not only the latest build.
- Find the first specific error in the deploy log.
- Note the build stage, branch, commit, and deploy context.
- Compare the lockfile, runtime, and build command with a successful deploy.
- Verify required variables exist for that context, without printing secrets.
- Reproduce with the same build command or `netlify build` locally.
- Clear cache only after reviewing evidence.

## 3. A Function returns 404 or 500

- Confirm the file is in the configured functions directory.
- Check the function name/default endpoint or custom route.
- Verify the handler uses a supported export/entry format.
- Check request method, body parsing, and input validation.
- Read function logs for the matching deploy and time range.
- Check runtime variables and external dependency availability.
- Return safe error text; keep stack traces and secrets out of client responses.

## 4. A redirect loops or goes to the wrong place

- List every matching redirect from first to last.
- Check whether the rule is a browser redirect or an internal rewrite.
- Look for a source path that also matches the destination path.
- Check framework-generated redirects and domain canonicalization.
- Test HTTP and HTTPS, with and without a trailing slash.
- Use a temporary redirect while validating a change.

## 5. A stale response appears

- Check whether you are on the production URL or an old deploy permalink.
- Inspect response headers and cache status.
- Confirm static assets use changed filenames when content changes.
- Check dynamic response cache key and relevant query/header/cookie variations.
- Verify the correct deploy context was invalidated.
- Purge only after confirming the cache is the likely cause.

## 6. A domain or HTTPS check fails

- Confirm the domain is assigned to the intended project.
- Compare DNS records with the exact instructions Netlify provides for that domain.
- Check for conflicting old records or proxy settings at the DNS provider.
- Allow for DNS propagation and certificate provisioning time.
- Confirm the domain resolves to the intended site before debugging app code.
- Avoid copying record values from a different project.

## 7. A form submission is missing

- Confirm the form has a stable name and Netlify detection attributes/configuration.
- Confirm the form exists in the built HTML when build-time detection is used.
- Test a real production deploy; local browser submission alone may not model the platform workflow.
- Check honeypot and spam filtering behavior.
- Inspect the Forms dashboard for the correct project and form name.
- For client-rendered forms, include the static detection form pattern described by the docs.

## 8. An image transformation fails

- Verify the source path and URL encoding.
- Check the image file is deployed and publicly accessible.
- Validate allowed remote-image patterns for an external source.
- Check that transformation parameters are supported.
- Make sure the remote source does not require a private header.
- Test locally with Netlify Dev and verify the deployed result.

## 9. Local and cloud environments differ

Compare:

| Item | Local | Cloud |
| --- | --- | --- |
| Node/package-manager version | ? | ? |
| Working/base directory | ? | ? |
| Environment variable context | ? | ? |
| Build command/output directory | ? | ? |
| Operating system/path casing | ? | ? |
| External service access | ? | ? |

Fix the mismatch instead of adding environment-specific workarounds without understanding them.

## 10. Escalation notes

If you need help from teammates or support, include:

- Project name and deploy ID/permalink
- Commit SHA and branch/context
- Expected behavior and actual behavior
- Exact time and timezone
- Relevant log excerpt with secrets and personal data removed
- Steps already tried and their results

Do not share API keys, passwords, private URLs, or customer data in an issue.

## Exercises

### Exercise 1: Route refresh fails

The homepage loads, but refreshing `/about` returns 404 in a single-page app. Name two things to inspect.

**Answer:** The SPA fallback rewrite and its ordering relative to file and API routes; also verify `/about` is intended to be client-routed.

### Exercise 2: Build-only failure

A build works locally but the cloud build reports a missing import. Name two likely differences.

**Answer:** Case-sensitive file paths and dependency/runtime/working-directory differences. Check the exact lockfile and build logs.

### Exercise 3: Domain issue

The site works on `.netlify.app`, but a custom domain fails HTTPS. Should you rewrite app JavaScript first?

**Answer:** No. Check domain assignment, DNS records, certificate status, and conflicting DNS/proxy configuration first.

### Exercise 4: Secret in logs

You find an API key in a deploy log. What is the first response?

**Answer:** Revoke/rotate the key, then inspect access and remove the logging path. Treat the log as exposed even if it is no longer visible in the latest build.

## Challenges

### Challenge 1: Create a 404 triage

Write an ordered first-three checks for a 404 on a production URL.

**Answer:** Confirm the URL/deploy context; verify the file/output exists in the publish directory; inspect redirect/fallback and function route matching.

### Challenge 2: Capture a useful bug report

Draft a safe bug report for a failed Function.

**One answer:** “Project: trail-guide; deploy: [permalink]; commit: [SHA]; route: `/.netlify/functions/status`; expected JSON status; actual 500 at 14:20 UTC. Reproduced in preview. Relevant redacted log: ‘REPORT_KEY is not configured.’ Checked production variable scope; still failing.”

## Key takeaways

- Identify URL, deploy context, commit, and first specific error before changing settings.
- Separate build, routing, runtime, domain, and cache problems.
- Compare local and cloud configuration systematically.
- Redact secrets and private data from reports and logs.
- Use the smallest change that tests a clear hypothesis.

## Official references

- [Troubleshooting overview](https://docs.netlify.com/resources/troubleshooting/overview/)
- [Build troubleshooting tips](https://docs.netlify.com/build/configure-builds/troubleshooting-tips/)
- [Request chain](https://docs.netlify.com/resources/troubleshooting/request-chain/)
- [Deploy logs](https://docs.netlify.com/deploy/deploy-overview/)
