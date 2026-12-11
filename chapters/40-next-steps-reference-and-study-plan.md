# Chapter 40: Next Steps, References, and Study Plan

You have reached the end of the 40-chapter Netlify course. This final chapter turns the lessons into a practical plan for continuing to learn, maintaining a deployed project, and finding authoritative answers when the platform changes.

## 1. Review the learning path

The course moves through six stages:

1. **Foundations:** hosting, accounts, Git, and the first deploy (Chapters 1–5).
2. **Configuration and workflows:** build settings, contexts, previews, CLI, frameworks (Chapters 6–14).
3. **Domains and site behavior:** DNS, HTTPS, redirects, headers, forms (Chapters 15–19).
4. **Dynamic capabilities:** Functions, Edge Functions, variables, Blobs, databases, plugins, and hooks (Chapters 20–26).
5. **Operations:** troubleshooting, deploy management, caching, images, analytics, experiments, integrations, and access (Chapters 27–35).
6. **Practice and review:** capstone, checklists, glossary, security, and this study plan (Chapters 36–40).

If a topic still feels unclear, revisit its chapter and build a tiny example rather than trying to memorize every setting.

## 2. A one-week practice plan

| Day | Practice |
| --- | --- |
| 1 | Deploy a plain HTML site from a Git repository. Record the build and publish settings. |
| 2 | Create a feature branch and inspect its Deploy Preview. |
| 3 | Add one redirect, one response header, and a form; verify the deployed result. |
| 4 | Add a small Function and test success and error paths locally. |
| 5 | Add a responsive image and review cache behavior. |
| 6 | Review access, variables, logs, and the current plan limits. |
| 7 | Complete the capstone checklist and write a short release/rollback runbook. |

Adjust the schedule to your time. The goal is repeated practice with a safe project, not speed.

## 3. Keep a project runbook

For each project, record:

```text
Repository:
Production branch:
Build command:
Base directory:
Package directory:
Publish directory:
Functions directory:
Required environment variable names (never values):
Primary domain:
Deploy Preview workflow:
Rollback steps:
Support/owner contact:
```

Keep this information in an appropriate private or public project document, but do not include secret values. Review it when the framework, build pipeline, or Netlify configuration changes.

## 4. Keep documentation current

When a chapter's example differs from the dashboard or CLI:

1. Check the official documentation for the exact feature.
2. Check the page's update date and current plan availability.
3. Confirm the project's framework and CLI versions.
4. Prefer the current official syntax over an old tutorial.
5. Test the smallest example in a preview before changing production.

This repository is an educational map, not a substitute for current product documentation, security review, or billing terms.

## 5. Suggested next projects

- **Portfolio site:** static pages, custom domain, HTTPS, redirects, and image optimization.
- **Documentation site:** Git previews, branch contexts, and versioned content.
- **Contact workflow:** Netlify Forms or a secured function-backed form, with spam protection.
- **Small API:** validated Function endpoints, environment variables, logs, and tests.
- **Data-driven application:** choose a database or blob store based on query requirements, then test migrations and preview isolation.
- **Monorepo:** deploy two independent sites and correctly rebuild them when shared code changes.

For each project, write down what is static, what runs at request time, what data is stored, and what would happen if each dependency were unavailable.

## 6. Continuing education checklist

- Read release notes or official docs before changing a production feature.
- Keep CLI and framework adapters updated through a tested dependency workflow.
- Recheck limits and billing after traffic or architecture changes.
- Run accessibility and security checks on real user flows.
- Keep test and production credentials separate.
- Test rollback and backup restoration, not just backup creation.
- Replace retired features before their migration deadline.

## Exercises

### Exercise 1: Find a setting

Where should you look first if the current dashboard label differs from this course?

**Answer:** The current official Netlify documentation for that feature, followed by the project's current UI and CLI version-specific help.

### Exercise 2: Runbook safety

Which should go in the runbook: variable names or secret values?

**Answer:** Variable names and purpose may be documented; secret values should stay in the authorized secret manager.

### Exercise 3: Choose a next project

You want to practice preview workflows and static content. Which suggested project is a suitable next step?

**Answer:** A portfolio or documentation site connected to Git, with branch/PR previews.

## Challenges

### Challenge 1: Write a release runbook

Write five steps that another developer could follow to release and recover your site.

**One answer:** Check branch and preview; run build/tests; verify scoped variables and migrations; merge and confirm production deploy; test the primary URL. For recovery, publish a known-good deploy, then fix source and redeploy. Store the exact project-specific URLs and owners in the real runbook.

### Challenge 2: Plan a technology change

Your framework adapter changes its output directory. What should you verify?

**Answer:** Review the adapter's official release notes, update in a branch, run a local build, confirm actual output and publish settings, test Functions/redirects and previews, then promote after review.

## Final self-assessment

You should now be able to explain:

- How a Git commit becomes a Netlify deploy
- How a build command and publish directory fit together
- How previews and contexts differ from production
- When to use static assets, Functions, Edge Functions, Blobs, or a database
- How to keep credentials and previews appropriately protected
- How to inspect logs, identify a failing stage, and roll back safely
- Where to confirm current feature limits, pricing, and syntax

If any answer is uncertain, return to the related chapter and complete its challenge.

## Official references

- [Netlify documentation home](https://docs.netlify.com/)
- [Netlify glossary](https://docs.netlify.com/start/glossary/)
- [Deploy overview](https://docs.netlify.com/deploy/deploy-overview/)
- [Production launch checklist](https://docs.netlify.com/resources/checklists/production-checklist/)
- [Security checklist](https://docs.netlify.com/resources/checklists/security-checklist/)
- [Netlify pricing and plans](https://www.netlify.com/pricing/)

## Course completion

The Netlify Notes course contains 40 chapters, practical examples, exercises with answers, challenges with solutions, and a production deployment capstone. Continue to use current official docs for changing Netlify features and plan details.
