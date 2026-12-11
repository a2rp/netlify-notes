# Chapter 4: Git Providers and Repository Setup

Connecting a Git provider lets Netlify build a site when repository changes arrive. Git tracks source history; Netlify reads a selected repository and publishes its build output. The Git repository is usually the best source of truth for code and deployment configuration.

## 1. Prepare a clean repository

A website repository may contain:

```text
site-project/
├── index.html
├── package.json       (if a build tool is used)
├── netlify.toml       (optional Netlify settings)
└── .gitignore
```

Do not commit `node_modules/`, generated caches, local secrets, or unrelated personal files. Review `.gitignore` and the staged changes before pushing. Include a README with the build command and output folder for framework projects.

## 2. Connect Git provider access

From Netlify's project creation flow, choose your Git provider and authorize the integration. Select the specific repository to deploy. Organization repositories may require an administrator to grant access. Give the integration only the repository/team permissions needed for the workflow.

Avoid granting access to every repository if only one is required. If you later change repository permissions, check the provider's installed-app settings and Netlify project connection.

## 3. Choose production branch

The production branch is the branch whose successful deploy becomes the production version. Commonly it is `main`, but your repository may use another name. Confirm the branch in both Git and Netlify settings before deploying.

```text
git branch --show-current
git remote -v
```

The first command shows the current local branch; the second shows configured remotes. Do not assume pushing to a branch will update production without confirming the project's settings.

## 4. First connection and builds

After selecting a repository, Netlify may ask for a build command and publish directory. Some frameworks are detected automatically, but verify the values against your project's scripts and build output. Start with a low-risk test commit and inspect the deploy log.

## 5. Disconnecting or changing a repository

If you change repository ownership or provider, ensure the new connection points to the intended repository and production branch. Understand how deploy history, preview builds, and permissions are affected. Keep a local clone and backup of source before removing a project integration.

## Exercises

### Exercise 1: Identify the source of truth

Where should shared code and build configuration live for Git-based deploys?

**Answer:** In the Git repository, so Netlify, contributors, and CI can use the same versioned files.

### Exercise 2: Least privilege

Your personal Netlify site needs one repository from an organization. Should you grant integration access to all organization repositories by default?

**Answer:** No. Request or select access only to the repository needed, subject to the organization's policy.

### Exercise 3: Production branch

You push a commit to `feature/contact-form`, but the production site does not change. What should you verify?

**Answer:** Check whether that branch is configured for production or only as a branch deploy/preview. Confirm the configured production branch.

## Challenges

### Challenge 1: Audit a repository before connecting

Review a practice repo for files that should not be published or committed.

**Answer:** Check secrets, `.env` values, private exports, `node_modules`, caches, and generated artifacts. Keep necessary source and build files; add local-only items to `.gitignore` and rotate any already exposed credentials.

### Challenge 2: Plan repository access

Write down the provider, repository, team owner, production branch, and minimum Netlify access required.

**Answer:** A good plan identifies the exact repository and branch, who owns it, who authorizes integration, and the narrowest provider permission Netlify needs. Do not share personal login credentials.

## Key takeaways

- Git stores project history; Netlify builds from a selected repository and branch.
- Keep source and build configuration in version control.
- Verify production branch, build command, and publish directory.
- Grant integrations only the access they need.
- Inspect deploy logs after the first test commit.

## Further reading

- [Netlify: Get started with deploys](https://docs.netlify.com/deploy/create-deploys/)
- [GitHub: Managing GitHub Apps access](https://docs.github.com/en/apps/using-github-apps/authorizing-github-apps)
- [Netlify continuous deployment](https://docs.netlify.com/build/git-workflows/overview/)
