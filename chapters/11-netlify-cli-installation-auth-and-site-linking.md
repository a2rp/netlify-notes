# Chapter 11: Netlify CLI Installation, Authentication, and Site Linking

The Netlify CLI lets you run local development, builds, and deploy commands from a terminal. It is useful when you want to reproduce Netlify behavior locally or deploy a prepared build. CLI requirements can change, so check the current [official installation guide](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/) for supported Node.js versions and install instructions.

## 1. Install the CLI

The official guide currently documents installing the CLI with npm. A global install is convenient for local work:

```text
npm install -g netlify-cli
netlify --version
```

For a project or CI workflow, a local development dependency plus a lockfile can make the version reproducible. Avoid installing an untrusted package with a similar name.

## 2. Authenticate securely

Run the CLI's login command and follow its documented browser/token flow:

```text
netlify login
```

Do not paste an access token into a source file, shell script, or chat transcript. If using a token in CI, store it in the CI provider's protected secret settings and restrict its permissions. Sign out or revoke credentials when a machine is no longer trusted.

## 3. Link a local project

From the project root, link the directory to an existing Netlify project/site:

```text
netlify link
netlify status
```

The CLI may ask you to select a team and site. Verify the selected site before running deploy or environment commands. Local linking metadata can include project identifiers; review the resulting files before committing them.

If you are starting a new Git-connected site, the CLI may offer an initialization flow such as `netlify init`. If you have not yet created a remote Netlify project, follow the current CLI prompts and documentation. Cloning an existing linked project may use `netlify clone`.

## 4. Understand project linking

Linking associates a local folder with a remote project; it does not necessarily connect or change your Git remote. These are separate relationships:

```text
local folder --Git remote--> Git provider repository
local folder --Netlify link--> Netlify project/site
```

Check both independently. A wrong Netlify link can send a deploy to another project even when the Git repository is correct.

## 5. Useful CLI safety habits

- Run commands from the intended project root.
- Check `netlify status` to verify team/site context.
- Use draft deploys for practice.
- Read each command's help before using a destructive or production option.
- Never expose authentication tokens in logs or commits.

## Exercises

### Exercise 1: Install check

Which command confirms the installed CLI version?

**Answer:** `netlify --version`.

### Exercise 2: Git remote versus Netlify link

Does `git remote -v` prove that the directory is linked to the correct Netlify site?

**Answer:** No. It shows the Git remote. Use the Netlify CLI's status/link commands to check its site association separately.

### Exercise 3: Safe deploy habit

What should you verify before a production CLI deploy?

**Answer:** Confirm project directory, linked team/site, build output, production intent, and current CLI options. Use a draft deploy first when learning.

## Challenges

### Challenge 1: Link a practice site

Install the CLI, authenticate, link a local practice repository, and record the site name and status without exposing tokens.

**One possible answer:** Run `netlify login`, then `netlify link`, select the intended practice project, and run `netlify status`. Record only safe project identifiers and confirm that it is not a production project you did not intend to change.

### Challenge 2: Explain the two connections

Draw the Git and Netlify links for your project and show how you would verify each.

**Answer:** `git remote -v` verifies the Git provider URL; `netlify status` verifies the linked Netlify team/site. Neither command proves the other connection.

## Key takeaways

- Install Netlify CLI from the official guide and confirm its version.
- Authenticate without copying tokens into project files.
- Link a local folder to the intended Netlify project and verify status.
- Git remotes and Netlify site links are distinct.
- Check context before deploys or environment-variable changes.

## Further reading

- [Netlify CLI: Get started](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- [Netlify CLI: Local development and linking](https://docs.netlify.com/api-and-cli-guides/cli-guides/local-development/)
