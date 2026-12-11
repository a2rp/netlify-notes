# Chapter 6: Build Settings, Base Directory, Command, and Publish Directory

Three settings control many Netlify builds: the **base directory** (where the project/build context starts), the **build command** (what produces deployable files), and the **publish directory** (which finished files Netlify serves). Understanding these terms prevents many failed or blank deploys.

## 1. Base directory

The base directory tells Netlify where the project lives inside the repository. If `package.json` is at the repository root, the base is usually left at the root/default. If the website is in `apps/docs/`, that subdirectory may be the base directory.

Example monorepo:

```text
repository/
├── apps/
│   └── docs-site/
│       ├── package.json
│       └── src/
└── packages/
```

The build must run from the correct context and be able to access any shared workspace dependencies it needs. Monorepo settings are covered later.

## 2. Build command

The build command installs or invokes project tooling and writes production output. For a Vite project, it is commonly `npm run build`, provided that `package.json` defines it:

```json
{
  "scripts": {
    "build": "vite build"
  }
}
```

Run the same command locally first. If it fails locally, fix the project before blaming the deploy environment. If the command succeeds but Netlify fails, compare Node version, environment variables, working directory, and dependency installation.

## 3. Publish directory

The publish directory is the build output folder relative to the configured base directory. Common names include `dist`, `build`, or `public`, but there is no universal value. Run a local build and inspect which folder contains the final `index.html` and assets.

```text
npm run build
Get-ChildItem dist
```

This PowerShell example checks a `dist` output. Use your shell's equivalent. If the folder is empty or missing, check the framework's output setting and build log.

## 4. Install command and package manager

Netlify detects package managers from lockfiles and project files. Keep the correct lockfile in Git (`package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`) and use the matching package manager. Avoid committing multiple conflicting lockfiles unless the project deliberately supports them.

## 5. Configure through dashboard or file

Build settings can be configured in the Netlify UI or a `netlify.toml` file. For reproducibility, use version-controlled configuration where suitable. File-based settings and precedence are covered next. Do not put secrets in a committed TOML file.

## 6. Troubleshooting checklist

1. Confirm the repository and branch are correct.
2. Confirm the base directory contains the expected project files.
3. Run the configured build command locally.
4. Confirm the publish directory exists and contains the site output.
5. Compare Node/package manager versions and required variables.
6. Read the first build error, then fix one issue at a time.

## Exercises

### Exercise 1: Match the settings

Your repository contains `website/package.json`; its build creates `website/out/index.html`. What are likely base, command, and publish values?

**Answer:** Base directory `website`, command based on its package script (often `npm run build`), publish directory `out` relative to that base. Verify the app's actual scripts and output.

### Exercise 2: Blank deploy

The build succeeds, but Netlify shows a 404. What should you inspect?

**Answer:** Check that the configured publish directory points to the build output and contains `index.html`; check the deploy summary for the uploaded file list.

### Exercise 3: Lockfile mismatch

The repo has `pnpm-lock.yaml` but the build command uses npm. Why can that be a problem?

**Answer:** The package manager may install different dependency versions or ignore the intended lockfile. Use the package manager associated with the project's lockfile and scripts.

## Challenges

### Challenge 1: Discover your build output

Run your site's local production build and write down its exact output path and the file that serves as the entry page.

**Answer:** It depends on the framework. Typical examples are `dist/index.html`, `build/index.html`, or `out/index.html`. Use the path actually created by your build rather than guessing.

### Challenge 2: Reproduce a deploy locally

Run the same build command Netlify is configured to run, using the same base directory. Verify the publish folder exists.

**Answer:** A successful reproduction means the command exits successfully and the expected output folder contains final assets. If it differs, compare Node version, lockfile, environment values, and base directory.

## Key takeaways

- Base directory identifies the build context; command creates output; publish directory is served.
- Directory names are framework-specific—inspect actual build output.
- Keep package manager and lockfile aligned.
- Reproduce the configured build locally before deploying.
- Read logs and inspect published files when a deploy is blank or returns 404.

## Further reading

- [Netlify build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
- [File-based configuration](https://docs.netlify.com/build/configure-builds/file-based-configuration/)
