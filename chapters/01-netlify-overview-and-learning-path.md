# Chapter 1: Netlify Overview and Learning Path

Netlify is a cloud platform for building, deploying, and hosting websites and web applications. A beginner can connect a Git repository, tell Netlify how to build the project, and publish the resulting files to a URL. Netlify can also add request-handling features such as forms, Functions, Edge Functions, redirects, and environment-specific configuration.

Netlify features and terminology change. These notes explain concepts and show representative workflows. Check the current [Netlify documentation](https://docs.netlify.com/) for exact dashboard labels, supported frameworks, limits, and account-plan availability.

## 1. The basic deployment path

For a typical Git-connected site, the flow looks like this:

```text
your source code -> Git provider -> Netlify build -> deploy -> public site URL
```

1. You write source files, perhaps HTML/CSS/JavaScript or a framework project.
2. You push a commit to a Git provider such as GitHub.
3. Netlify checks out that commit and runs the configured build command.
4. Netlify publishes the output directory, such as `dist/` or `build/`.
5. Visitors open the deployed URL.

The source folder and the published folder are often different. For example, a project may keep source code in `src/`, while its build generates ready-to-serve files in `dist/`. Netlify needs the correct publish directory.

## 2. Build versus deploy

A **build** transforms source code into deployable output. A **deploy** uploads and serves that output. Plain HTML sites may not need a build command at all; a JavaScript application often does. If the build command is wrong, Netlify may publish an empty folder or fail before deployment.

Example project scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

For this Vite example, `npm run build` commonly writes the production site into `dist/`. Do not assume every framework uses `dist/`; inspect the project's build output and framework documentation.

## 3. Continuous deployment and deploy previews

With continuous deployment, a Git push can trigger a new build and deploy. This makes updates repeatable and keeps a record of which source revision produced a deploy. A deploy preview can build a proposed change so you can check it before merging it into the production branch.

Always check which deploy context is being built. A production deploy, branch deploy, and deploy preview can use different settings or environment variables.

## 4. What Netlify is not

Netlify can host static files and run supported server-side features, but it does not automatically make every application secure, scalable, or correctly configured. You remain responsible for your source code, dependencies, permissions, data handling, and secrets. A browser-based site must never contain private credentials just because it is hosted on Netlify.

## 5. Course path

The course starts with accounts, projects, repositories, and a first deploy. It then covers build configuration, deploy previews, CLI/local development, domains, HTTPS, redirects, headers, Forms, Functions, Edge Functions, environment variables, storage, logs, performance, security, and a capstone site.

You can study linearly or jump to a topic. For a first website, focus on Chapters 01–10, then use the deployment-preview, domain, and troubleshooting chapters as you need them. Serverless and storage chapters are advanced and should be practiced in a test site.

## Exercises

### Exercise 1: Put the steps in order

Arrange these steps: publish output, push Git commit, run build, write source.

**Answer:** Write source → push Git commit → run build → publish output.

### Exercise 2: Find the publish directory

A framework generates its production files in `dist/`. What directory should Netlify publish?

**Answer:** `dist/`, relative to the configured base directory. Confirm the actual build output because frameworks can be configured differently.

### Exercise 3: Protect a credential

Should a private API key be written into frontend JavaScript that Netlify serves to browsers?

**Answer:** No. Browser code is visible to visitors. Keep secrets in a protected server-side environment and call the provider from a Function or trusted backend when appropriate.

## Challenges

### Challenge 1: Draw your deployment flow

Choose a practice site and write down its source folder, Git provider, build command, output folder, and expected site URL.

**One possible answer:** A Vite site uses a GitHub repository, runs `npm run build`, publishes `dist/`, and receives a Netlify-provided site URL. The exact repository and URL depend on your project.

### Challenge 2: Decide whether to build

You have a single `index.html` with a stylesheet and no package manager. Does the site require a build command?

**Answer:** Not necessarily. Netlify can publish already-built static files directly. The publish directory must contain the HTML and assets; no build command is needed if there is no transformation step.

## Key takeaways

- Netlify builds and publishes website output; Git is commonly the source of truth.
- Build command and publish directory must match the project.
- Deploy contexts may have different settings.
- Public frontend code cannot keep private secrets.
- Use official docs to verify details that can change.

## Further reading

- [Netlify documentation](https://docs.netlify.com/)
- [Build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
- [Netlify CLI: Getting started](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
