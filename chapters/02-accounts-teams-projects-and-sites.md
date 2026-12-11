# Chapter 2: Accounts, Teams, Projects, and Sites

Before deploying, learn the basic Netlify account structure. An account gives you access to Netlify. A team/workspace groups people and projects, and a project/site represents a deployable website. Netlify's dashboard terminology is evolving, so you may see “Project” in parts of the interface and “site” in docs, APIs, or older tutorials.

## 1. Personal account and team

Your account identifies you. A team is a shared space with members, projects, and settings. A team may have multiple members and roles, depending on its plan. Do not share your password with a teammate; invite them through the platform's access controls and give only the access they need.

If you work alone, you can start in the personal team/workspace. For a shared project, agree on which team owns the project before connecting a repository. Ownership affects billing, permissions, integrations, and who can manage a deploy.

## 2. Project/site basics

A project/site has settings, deploy history, a production URL, and often a link to a Git repository. It may also contain custom domains, environment variables, Forms submissions, Functions, and deploy contexts.

A site ID (also called a project ID in some dashboard areas) is a stable identifier used by the CLI and APIs. It is different from the human-readable site name and public URL. Renaming a site does not necessarily change its ID.

## 3. Names, URLs, and domains

Netlify provides a default subdomain for a deployed project. You can later configure a custom domain you own. Names must be unique according to Netlify's rules; do not assume your preferred subdomain is available until the platform confirms it.

Keep the project name descriptive, such as `portfolio-practice`. A public URL is visible to anyone unless access controls are intentionally configured. Do not deploy private or confidential files by accident.

## 4. Create a project safely

For a learning project:

1. Create or select the correct team/workspace.
2. Decide whether the project will be linked to Git or deployed manually.
3. Review what files the project will publish.
4. Use a test repository and non-sensitive environment values.
5. Record the project name and URL for later lessons.

You can create a project through the dashboard or Netlify CLI. The CLI workflows are covered in later chapters. Dashboard labels may change, so follow current Netlify documentation rather than an old screenshot.

## 5. Account and project security

Use a strong unique password and enable multi-factor authentication if available for your account. Review team members and integration permissions periodically. Protect Netlify access tokens the same way you protect passwords. Never commit tokens to Git or paste them in issue descriptions.

## Exercises

### Exercise 1: Identify the owner

Your personal account and a team workspace both appear in the dashboard. Which should own a site used by your company team?

**Answer:** The appropriate shared team/workspace, so access and settings are managed collectively. Confirm ownership and billing expectations with the team.

### Exercise 2: Site name versus ID

Why might a CLI command use a site ID instead of the site's display name?

**Answer:** The ID is a stable unique identifier; display names and URLs can be changed or may not be unique.

### Exercise 3: Public deployment check

What should you inspect before publishing a folder from your computer?

**Answer:** Confirm the folder contains only intended site assets and no secrets, private documents, local config, or unrelated files.

## Challenges

### Challenge 1: Map your account structure

Write down the account, team/workspace, project name, site ID location, default URL, and project owner for a practice deploy.

**One possible answer:** Account `learner@example.com`; personal workspace; project `portfolio-practice`; site ID shown in project configuration; default URL provided after deploy; owner is the account holder. Use your actual test project values and keep IDs private if your team treats them as sensitive.

### Challenge 2: Design least-privilege access

A teammate needs to review deploy previews but should not change billing or team membership. What should you do?

**Answer:** Invite them with the narrowest role that supports review, then verify the role's current permissions in Netlify's team documentation. Do not share an owner credential.

## Key takeaways

- Accounts identify people; teams/workspaces group shared work; projects/sites represent deployed websites.
- “Project” and “site” wording may differ across current and older Netlify materials.
- A human-readable name, URL, and site ID are different identifiers.
- Confirm ownership, access, and billing before connecting a team repository.
- Treat tokens and public deploy contents carefully.

## Further reading

- [Netlify documentation](https://docs.netlify.com/)
- [Netlify CLI: site linking](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
- [Netlify account security](https://docs.netlify.com/security/secure-access-to-sites/)
