# Chapter 5: Your First Site and Continuous Deployment

In this chapter, publish a small site from a Git repository. The exact buttons in Netlify's dashboard may change, but the core setup is stable: select a repository, select a production branch, configure build settings, deploy, and inspect the result.

## 1. Prepare a minimal website

For a no-build HTML site, create:

```text
hello-netlify/
├── index.html
└── styles.css
```

Example `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Hello Netlify</title>
    <link rel="stylesheet" href="/styles.css">
  </head>
  <body>
    <main>
      <h1>Hello, Netlify!</h1>
      <p>This is my first continuous deployment.</p>
    </main>
  </body>
</html>
```

Commit and push the files to the branch you intend to deploy.

## 2. Connect the repository

In Netlify, start a new project/site from an existing Git repository. Authorize your Git provider if needed, select the correct repository, and choose its production branch. Verify the repository owner and branch name before continuing.

For this plain HTML example, the build command can be left empty and the publish directory should be the folder containing `index.html` (repository root, represented by `.` in many settings). For a framework site, use its real build command and generated output folder instead.

## 3. Deploy and check the logs

Start the deploy. The deploy log shows repository checkout, any dependency installation, build command, and publish step. A successful deploy provides a URL. Open it and verify the heading, CSS, and page layout.

If the deploy fails, find the first meaningful error. “Deploy failed” is a summary. A missing `npm run build` script, incorrect working directory, or publish folder without `index.html` are common causes.

## 4. Change the site and watch it update

Edit the paragraph, commit, and push to the production branch. Netlify should detect the commit and create a new deploy. Wait until it succeeds, then refresh the site. The deploy record should identify the source commit.

If no deploy starts, check the Git integration, repository permissions, branch configuration, and build status. Avoid clicking retry repeatedly before reading the prior log.

## 5. Understand deploys and production

Every deploy is an immutable version of published output. A successful production deploy becomes the site's current production version. Older deploys can remain available for inspection or restoration according to Netlify's current behavior and plan. Use a test project while learning.

## Exercises

### Exercise 1: Plain HTML build command

Does the example require `npm run build`?

**Answer:** No. It already contains publishable files. Leave the build command empty and publish the directory containing `index.html`.

### Exercise 2: Netlify publishes a blank page

What is the first folder to inspect?

**Answer:** The configured publish directory. Confirm it contains the expected `index.html` and referenced assets after the build.

### Exercise 3: Push did not deploy

Name two settings to inspect.

**Answer:** Verify the Git provider connection/permissions and confirm the pushed branch is configured for production or branch deploys.

## Challenges

### Challenge 1: Deploy a tiny page

Create a page with a heading, paragraph, and stylesheet; connect it to Git; publish it; and record its deploy URL and source commit.

**One possible answer:** A repository with `index.html` and `styles.css`, no build command, and root as publish directory deploys directly. Record the URL Netlify assigns and the commit hash shown in the deploy record.

### Challenge 2: Trace an automated update

Change a sentence, push a commit, and verify Netlify builds the exact commit.

**Answer:** The deploy record should show the pushed branch/commit. Open the deployment URL and confirm the new sentence appears after the deploy succeeds.

## Key takeaways

- Select the intended repository and production branch carefully.
- A plain HTML site may need no build command.
- Publish the folder that contains the finished `index.html`.
- Read deploy logs for the first actual error.
- Verify the deployed URL and source commit after each change.

## Further reading

- [Netlify: Create deploys](https://docs.netlify.com/deploy/create-deploys/)
- [Netlify: Continuous deployment overview](https://docs.netlify.com/build/git-workflows/overview/)
