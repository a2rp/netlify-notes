# Chapter 10: Manual Deploys, Drag-and-Drop, and CLI Deploys

Git-connected continuous deployment is convenient, but Netlify also supports manual deployment workflows. A manual deploy uploads an already-built folder; it does not automatically rebuild source code unless you run the build yourself. Use manual deploys for quick experiments or when a project intentionally has no Git integration, and prefer a repeatable Git workflow for maintained sites.

## 1. Prepare the files first

For a framework project, run its production build locally. Find the output folder and confirm it contains the final `index.html`, assets, and any required files. Do not upload the repository root unless that is the actual publish output.

Example:

```text
npm run build
```

If the build creates `dist/`, upload or deploy that folder. If the project is plain HTML, the folder with `index.html` can be deployed directly.

## 2. Drag-and-drop deploy

The Netlify dashboard may provide a manual deploy area where you can select or drag a prepared site folder. The exact UI wording can change. Confirm the selected folder before upload; publishing the wrong folder can expose files or produce a broken page.

Manual uploads are easy for a first experiment, but they do not provide the same automatic source commit association and build reproducibility as Git-connected deploys.

## 3. Deploy with Netlify CLI

Install and authenticate the CLI according to the current [Netlify CLI guide](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/). Link the local project to the intended Netlify site. Then deploy a prepared folder:

```text
netlify deploy --dir=dist
```

This commonly creates a draft/preview deploy and prints a URL for checking. For a production deploy, the CLI supports a production option such as:

```text
netlify deploy --prod --dir=dist
```

Check the current CLI reference for options and authentication behavior. Always verify the linked site before using a production flag. A CLI deploy can replace the live version.

## 4. Build first or ask Netlify to build

`netlify deploy --dir=...` publishes the directory you provide. If it contains stale files, those stale files are what you deploy. You can run the build first or use the documented build/deploy workflow for your project. Keep the build command and output folder consistent with the repository configuration.

## 5. Choose the right workflow

- Use Git-based deploys for regular development, review, and traceable source history.
- Use a draft CLI deploy to inspect output before production.
- Use manual upload for a small static experiment or one-off artifact.
- Avoid making manual production uploads without a record of the source version and build command.

## Exercises

### Exercise 1: Preview before production

Which command shown here creates a non-production deploy of the prepared `dist` folder?

**Answer:** `netlify deploy --dir=dist`.

### Exercise 2: Wrong folder

Your project has a `dist/` output. Why is deploying the repository root risky?

**Answer:** The root may contain source, config, or files that are not the final website. It can publish the wrong content or expose files that should not be public.

### Exercise 3: Verify the target

What should you check before `netlify deploy --prod`?

**Answer:** Confirm the CLI is linked to the intended site, the prepared output is correct, the build succeeded, and production deployment is intended.

## Challenges

### Challenge 1: Make a draft deploy

Build a test site, deploy its output with the CLI as a draft, then inspect the URL and deploy details.

**One possible answer:** Run the build, inspect `dist/`, execute `netlify deploy --dir=dist`, open the returned URL, and verify the commit/build notes you recorded. Do not use `--prod` for this exercise.

### Challenge 2: Record a manual release

Create a short release note containing source commit, build command, output path, deploy URL, and date.

**Answer:** The exact values are project-specific. A good record lets another person reproduce the same artifact and identify which deploy was published.

## Key takeaways

- Manual deploys upload prepared output; they do not automatically compile source.
- Deploy the actual publish folder, not a guessed directory.
- Use a draft CLI deploy to inspect before production.
- Confirm the linked site before any production deployment.
- Git-based deploys provide better source-to-deploy traceability for ongoing work.

## Further reading

- [Netlify CLI: Get started](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- [Netlify: Create deploys](https://docs.netlify.com/deploy/create-deploys/)
