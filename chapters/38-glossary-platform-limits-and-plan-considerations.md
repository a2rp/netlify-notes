# Chapter 38: Glossary, Platform Limits, and Plan Considerations

This reference chapter explains common Netlify terms and how to think about platform limits and plan features. Limits, pricing, and product availability change, so use this chapter for concepts and the linked official pages for current numbers.

## 1. Glossary

| Term | Meaning |
| --- | --- |
| **Base directory** | Directory used for dependency setup and the build command; defaults to the repository root unless configured. |
| **Build command** | Command Netlify runs to create deployable output. |
| **Build hook** | Unique URL that can trigger a build when called with a POST request. |
| **CDN** | Distributed network that serves cached content near visitors. |
| **Deploy** | A built version of a site. |
| **Deploy context** | Settings and environment associated with production, preview, branch, or development builds. |
| **Deploy Preview** | A deploy for a pull/merge request or other supported preview workflow. |
| **Edge Function** | Request-time code processed in Netlify's request chain near the visitor. |
| **Environment variable** | Named configuration value supplied to build or server-side code. |
| **Function** | Server-side code invoked by an HTTP request or platform event. |
| **Netlify Blobs** | Key/value and unstructured storage for site data and files. |
| **Netlify Database** | Netlify-managed Postgres integrated with project workflows; availability and billing are plan-dependent. |
| **Package directory** | Site-specific package/source directory, often used in monorepos. |
| **Production branch** | Git branch whose deploy is used for the main live site. |
| **Publish directory** | Folder containing the built files Netlify serves. |
| **Redirect** | Response that tells the browser to navigate to a different URL. |
| **Rewrite** | Internal routing that serves another resource while retaining the requested URL. |
| **Runtime** | Environment that executes server-side code after deployment. |
| **Site/Project** | The Netlify unit connected to a repository, build settings, deploys, and domains; UI naming may differ. |

## 2. Limits matter to architecture

Every platform has constraints: function duration, memory, request/response size, edge CPU, build time, bandwidth, storage, concurrency, log retention, and number of projects. Do not design around a remembered number from an old blog post. Check the current official page for the specific feature and plan.

Ask:

1. What is the expected average and peak workload?
2. What is the maximum request/file size?
3. How long can a function or job run?
4. What happens when a limit is reached?
5. What is the usage meter and alert threshold?
6. Can we test a representative load safely?

## 3. Plan and billing review

Netlify plan names, included usage, credit models, feature gates, and retention can change. Before starting a production workload, check:

- Which features are available on the account's current plan
- How compute, bandwidth, builds, database usage, and other resources are measured
- What happens at quota or credit exhaustion
- How preview and production workloads count
- What support and log retention are included
- Whether a feature is in beta, limited availability, or early access

Do not assume a “free” label means unlimited or suitable for production. Set usage notifications and review actual usage after launch.

## 4. Product lifecycle terms

- **Generally available:** intended for normal use; still check limits and documentation.
- **Beta:** available for evaluation but may have restrictions or changing behavior.
- **Early access:** limited availability; avoid making critical architecture dependent on it without reviewing support and exit plans.
- **Deprecated/retired:** plan a migration according to the provider's published timeline.

The Split Testing chapter gives a current example of why lifecycle status matters: a feature may continue to work for existing projects while no longer being available to new ones.

## 5. Choose primitives by need

| Workload | Consider |
| --- | --- |
| Static pages and assets | CDN-hosted deploy output |
| Short request/response logic | Functions or framework server routes |
| Lightweight request-path decision | Edge Functions |
| Long asynchronous task | Background processing or durable queue pattern |
| Repeated scheduled task | Scheduled Functions or an external scheduler |
| Simple key/value or unstructured uploads | Blobs/object storage |
| Related records and complex queries | Postgres or another database |
| Persistent server process or open connections | Current server/runtime offering or external hosting; verify availability |

This is a starting guide, not a promise that every feature is available to every account.

## 6. Plan a cost estimate

Estimate demand before choosing a plan:

```text
monthly request count × average compute per request
monthly build count × average build duration
monthly data transfer + storage + database compute
```

This is a rough inventory, not a billing formula. The provider's current pricing page defines the actual meters. Measure a test deployment and include retries, previews, and bot traffic in the estimate.

## Exercises

### Exercise 1: Publish directory

Which directory contains the files served to visitors after a build?

**Answer:** The publish directory.

### Exercise 2: Rewrite or redirect

Which one preserves the URL in the browser while serving a different internal resource?

**Answer:** A rewrite.

### Exercise 3: Plan feature gate

Why should you verify feature availability before building a core workflow around it?

**Answer:** The feature may be plan-limited, in beta, or unavailable to new projects; an alternate approach may be needed.

### Exercise 4: Cost drivers

Name three data points needed for a rough serverless cost estimate.

**Answer:** Request count, compute/duration, and data transfer are three useful starting points; include builds, storage, database, and previews where relevant.

## Challenges

### Challenge 1: Make a limit checklist

Your app accepts image uploads, stores records in a database, and generates thumbnails. List relevant limits to check.

**Answer:** Function/request payload size, execution time and memory, database branch/connection/query limits, image CDN source/transform rules, storage object size, bandwidth, and current plan/usage billing.

### Challenge 2: Review a beta dependency

What questions should you answer before making a beta feature critical to production?

**Answer:** Is it supported for production? What are the limitations and change/retirement policy? What is the migration path? Does support cover it? Can you disable or replace it? What data would need migration?

## Key takeaways

- Know the difference between base, package, and publish directories.
- Limits and pricing are dynamic; use current official references.
- Check plan availability and product lifecycle status before committing architecture.
- Measure actual usage and include previews, retries, and traffic spikes.
- Keep an alternative for beta or limited-availability dependencies.

## Official references

- [Netlify glossary](https://docs.netlify.com/start/glossary/)
- [Pricing and plans](https://www.netlify.com/pricing/)
- [Function configuration and limits](https://docs.netlify.com/build/functions/configuration/)
- [Edge Function limits](https://docs.netlify.com/build/edge-functions/limits/)
- [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)
- [Netlify Database billing and usage](https://docs.netlify.com/build/data-and-storage/netlify-database/billing-and-usage/)
