# Chapter 35: Monorepos, Multiple Sites, and Repository Strategy

A monorepo stores several apps or packages in one Git repository. It can make shared code and coordinated changes easier, but each deployed site still needs clear build settings and ownership.

## 1. Example repository layout

```text
company-web/
├── package.json
├── package-lock.json
├── packages/
│   ├── marketing-site/
│   │   ├── package.json
│   │   ├── netlify.toml
│   │   └── src/
│   ├── docs-site/
│   │   ├── package.json
│   │   └── src/
│   └── ui-library/
│       └── package.json
└── tools/
```

One site can be deployed from `packages/marketing-site` and another from `packages/docs-site`. Each Netlify project points to the same repository but uses its own package/build settings.

## 2. Base directory versus package directory

- **Base directory:** where Netlify checks dependency management files and runs installation/build operations. By default, this is the repository root.
- **Package directory:** the site-specific directory containing its source and often its `netlify.toml`.
- **Publish directory:** the generated files that Netlify serves.

These names are easy to mix up. If dependencies are managed from the root but site config lives in a subdirectory, the package directory can point to the site while the base remains the repository root. Check the current monorepo guide for exact path resolution.

Example site-level `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

Configure each Netlify project with the package directory of its app. Use paths relative to the documented base directory; do not copy path values blindly between repositories.

## 3. Automatic detection

Netlify can scan a repository for multiple apps when you create a project and offer detected directories. Review the selected build command and publish directory; automatic detection is a starting point, not a guarantee that workspace scripts or framework configuration are correct.

## 4. Root workspace versus per-app packages

Choose a package-manager workspace strategy deliberately. A root workspace can share dependency installation and tooling. Each app should still declare its direct dependencies so the project remains understandable and reproducible.

Example root `package.json` concept:

```json
{
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "build:marketing": "npm run build --workspace=marketing-site",
    "build:docs": "npm run build --workspace=docs-site"
  }
}
```

Workspace commands differ by package manager and version. Confirm them with your npm, pnpm, or Yarn documentation and lockfile.

## 5. One repository, multiple Netlify projects

Separate projects are useful when apps need independent domains, deploy settings, environment variables, permissions, build notifications, or release schedules. Each project can have its own production branch or contexts, while sharing the Git repository.

Document for each project:

- Its package directory and base directory
- Build command and output directory
- Environment variable contexts
- Production branch and preview behavior
- Which shared package changes should trigger a rebuild

## 6. Avoid unnecessary builds

By default, a change in the repository can trigger builds for linked sites. For a large monorepo, consider an ignore-build command or other supported build filtering so unrelated changes do not rebuild every site. Be careful to include shared packages and root configuration in the dependency logic; otherwise, a necessary deploy may be skipped.

Example decision table:

| Changed path | Rebuild marketing? | Rebuild docs? |
| --- | --- | --- |
| `packages/marketing-site/**` | Yes | Usually no |
| `packages/docs-site/**` | Usually no | Yes |
| `packages/ui-library/**` | Yes | Yes |
| Root lockfile/workspace config | Usually yes | Usually yes |

Actual logic should reflect each app's dependency graph.

## 7. Functions and shared code

Keep each site's functions and `netlify.toml` unambiguous. If multiple apps use shared packages, make those packages buildable and version-compatible. Avoid importing files outside the expected build/package boundary without testing how the build system bundles them.

Keep a site's functions source outside its publish directory so server code is not shipped as static files.

## 8. Common monorepo failures

- **Wrong working directory:** build runs at repository root but script exists only in app package.
- **Wrong publish path:** output path is interpreted relative to a different directory.
- **Wrong config file:** Netlify finds root configuration instead of the intended package configuration.
- **Skipped required build:** ignore logic fails to include a shared dependency or lockfile change.
- **Every site rebuilds:** shared root changes trigger all projects, increasing build time.
- **Dependency mismatch:** an app relies on a package available only because of accidental hoisting.

Inspect the deploy summary and log for the effective base, package, command, and publish directories.

## Exercises

### Exercise 1: Pick the package directory

Your site source and `netlify.toml` are in `apps/store`, while dependencies are managed at the repo root. What should you investigate configuring?

**Answer:** Set the package directory to `apps/store` while keeping the base directory at root if that matches the workspace setup. Verify Netlify's current path behavior.

### Exercise 2: Shared library change

Should a change to `packages/ui-library` rebuild two sites that import it?

**Answer:** Yes, both dependent sites should rebuild. Ignore-build logic must account for shared dependencies.

### Exercise 3: Build output

The app creates `packages/store/dist`, but deploy says `dist` is missing. What paths/settings should you compare?

**Answer:** Check the base directory, package directory, build command's current working directory, and publish directory resolution.

## Challenges

### Challenge 1: Plan two projects

Configure a marketing app and documentation app in one repository. What should each Netlify project define?

**Answer:** Each should select its package directory, correct build command and publish path, production branch/context settings, necessary environment variables, and build filtering that includes its own and shared dependencies.

### Challenge 2: Design build filters

List paths that should trigger both site builds and paths that should trigger one.

**Answer:** Root lockfile, workspace config, or a shared component library should usually trigger both. App-specific source should trigger only its corresponding site. Check scripts, shared plugins, and configuration dependencies before finalizing.

## Key takeaways

- Monorepos can host one or multiple Netlify projects from shared Git history.
- Base, package, and publish directories have distinct jobs.
- Verify automatic detection and actual working directories in deploy logs.
- Build filters must include shared dependencies and root configuration.
- Keep per-site config, credentials, and functions boundaries clear.

## Official references

- [Netlify monorepos](https://docs.netlify.com/build/configure-builds/monorepos/)
- [Build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
- [Ignore builds](https://docs.netlify.com/build/configure-builds/ignore-builds/)
- [Netlify CLI and monorepos](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
