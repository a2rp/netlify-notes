# Netlify Notes

A beginner-friendly, hands-on course for learning Netlify: connect a Git repository, configure builds, deploy a website, preview changes, and add platform features such as forms, functions, redirects, and edge logic. The course is organized into 40 chapters and ends with a production-readiness capstone.

Netlify product features, terminology, framework adapters, CLI commands, limits, and plan details can change. Check the current official Netlify documentation linked below when a dashboard label or feature differs. Treat build scripts and plugins as code: review what they execute, and never commit access tokens or private environment values.

## Who this course is for

This course is for beginners who want to publish static websites and modern frontend applications. Basic familiarity with folders, a terminal, HTML, and Git is helpful. The early chapters explain the deployment concepts and repository connection before introducing advanced platform features.

## Prerequisites

- A Netlify account and a Git provider account for continuous deployment exercises.
- Git installed locally; a command line is used throughout the CLI chapters.
- A website or small practice project with a known build command and output directory.
- Node.js and npm only when the chosen project or Netlify CLI requires them.

You can read the lessons without connecting a real production domain. Practice deployments with a test project and avoid uploading confidential files.

## Learning outcomes

- Understand sites/projects, teams, deploys, build settings, and deployment contexts.
- Connect Git repositories and use continuous deployment, deploy previews, and branch deploys.
- Configure `netlify.toml`, domains, DNS, HTTPS, redirects, and headers.
- Develop locally with Netlify CLI and test builds before publishing.
- Add forms, serverless functions, edge functions, environment variables, and storage.
- Review deploy logs, handle failures, manage rollbacks, and improve delivery and security.

## How to study

1. Follow the chapter order and make a small practice site as you go.
2. Write down your framework's build command, base directory, and publish directory before deploying.
3. Complete examples and exercises in a test site; read each answer only after trying the task.
4. Use deploy previews to check changes before they reach production.
5. Keep secrets out of source control and verify the target site and deployment context before publishing.
6. Check official docs for current requirements, limits, and feature availability.

## Chapter map
- [Chapter 01: Netlify overview and learning path](chapters/01-netlify-overview-and-learning-path.md)
- [Chapter 02: Accounts, teams, projects, and sites](chapters/02-accounts-teams-projects-and-sites.md)
- [Chapter 03: Static web hosting fundamentals](chapters/03-static-web-hosting-fundamentals.md)
- [Chapter 04: Git providers and repository setup](chapters/04-git-providers-and-repository-setup.md)
- [Chapter 05: Your first site and continuous deployment](chapters/05-first-site-and-continuous-deployment.md)
- [Chapter 06: Build settings, base directory, command, and publish directory](chapters/06-build-settings-base-command-and-publish-directory.md)
- [Chapter 07: netlify.toml file-based configuration](chapters/07-netlify-toml-configuration.md)
- [Chapter 08: Deploy contexts and configuration priority](chapters/08-deploy-contexts-and-configuration-priority.md)
- [Chapter 09: Production branches, branch deploys, and deploy previews](chapters/09-production-branches-branch-deploys-and-previews.md)
- [Chapter 10: Manual deploys, drag-and-drop, and CLI deploys](chapters/10-manual-deploys-drag-and-drop-and-cli-deploy.md)
- [Chapter 11: Netlify CLI installation, authentication, and site linking](chapters/11-netlify-cli-installation-auth-and-site-linking.md)
- [Chapter 12: Local development with Netlify Dev](chapters/12-local-development-with-netlify-dev.md)
- [Chapter 13: Local builds, testing, and deploy simulation](chapters/13-local-builds-testing-and-deploy-simulation.md)
- [Chapter 14: Frameworks, static generators, and adapters](chapters/14-frameworks-static-generators-and-adapters.md)
- [Chapter 15: Domains, custom domains, and DNS](chapters/15-domains-custom-domains-and-dns.md)
- [Chapter 16: HTTPS, certificates, and domain troubleshooting](chapters/16-https-certificates-and-domain-troubleshooting.md)
- [Chapter 17: Redirects, rewrites, and proxying](chapters/17-redirects-rewrites-and-proxying.md)
- [Chapter 18: Headers, security policies, and CORS](chapters/18-headers-security-policies-and-cors.md)
- [Chapter 19: Netlify Forms, submissions, and spam protection](chapters/19-netlify-forms-submissions-and-spam-protection.md)
- [Chapter 20: Serverless Functions fundamentals](chapters/20-serverless-functions-fundamentals.md)
- [Chapter 21: Function routing, background, and scheduled work](chapters/21-functions-routing-background-and-scheduled-work.md)
- [Chapter 22: Edge Functions and request processing](chapters/22-edge-functions-and-request-processing.md)
- [Chapter 23: Environment variables and secrets](chapters/23-environment-variables-and-secrets.md)
- [Chapter 24: Netlify Blobs and file storage](chapters/24-netlify-blobs-and-file-storage.md)
- [Chapter 25: Data storage and database integrations](chapters/25-data-storage-and-database-integrations.md)
- [Chapter 26: Build plugins and build hooks](chapters/26-build-plugins-and-build-hooks.md)
- [Chapter 27: Build logs, errors, and troubleshooting](chapters/27-build-logs-errors-and-troubleshooting.md)
- [Chapter 28: Deploy management, rollbacks, and retention](chapters/28-deploy-management-rollbacks-and-retention.md)
- [Chapter 29: CDN caching, performance, and asset delivery](chapters/29-cdn-caching-performance-and-asset-delivery.md)
- [Chapter 30: Image CDN and media optimization](chapters/30-image-cdn-and-media-optimization.md)
- [Chapter 31: Analytics, monitoring, and observability](chapters/31-analytics-monitoring-and-observability.md)
- [Chapter 32: Split Testing status and alternatives](chapters/32-split-testing-status-and-alternatives.md)
- [Chapter 33: Integrations, webhooks, and automation](chapters/33-integrations-webhooks-and-automation.md)
- [Chapter 34: Team access, security, and account hygiene](chapters/34-team-access-security-and-account-hygiene.md)
- [Chapter 35: Monorepos, multiple sites, and repository strategy](chapters/35-monorepos-multiple-sites-and-repository-strategy.md)
- [Chapter 36: Capstone: deploy a production-ready site](chapters/36-capstone-deploy-a-production-ready-site.md)
- [Chapter 37: Practical troubleshooting checklists](chapters/37-practical-troubleshooting-checklists.md)
- [Chapter 38: Glossary, platform limits, and plan considerations](chapters/38-glossary-platform-limits-and-plan-considerations.md)
- [Chapter 39: Deployment security and privacy review](chapters/39-deployment-security-and-privacy-review.md)
- [Chapter 40: Next steps, references, and study plan](chapters/40-next-steps-reference-and-study-plan.md)
## Official resources

- [Netlify documentation](https://docs.netlify.com/)
- [Netlify CLI documentation](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- [Local development with Netlify CLI](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Build configuration and `netlify.toml`](https://docs.netlify.com/build/configure-builds/file-based-configuration/)
- [Deploy contexts](https://docs.netlify.com/deploy/deploy-overview/)
- [Netlify Forms](https://docs.netlify.com/manage/forms/setup/)
- [Netlify Functions](https://docs.netlify.com/build/functions/overview/)
- [Netlify Edge Functions](https://docs.netlify.com/build/edge-functions/get-started/)
- [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).

## Course status

**Complete:** all 40 chapter files contain beginner-friendly lessons, practical examples, exercises with answers, and challenges with solutions. The course ends with a production-readiness capstone and study plan. Examples are educational starting points; verify current platform requirements and review security/privacy before production use.
