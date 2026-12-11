# Chapter 7: `netlify.toml` File-Based Configuration

`netlify.toml` is an optional TOML file that stores Netlify build and deploy settings in your repository. Version-controlled configuration makes settings reviewable and helps reproduce a project setup. Dashboard settings are also available. Netlify documents precedence rules; check the current file-based configuration guide when a value behaves differently than expected.

## 1. Create a basic configuration

Place `netlify.toml` in the repository root (or the configured base directory where Netlify expects it):

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

The command and output are examples for a project whose `package.json` provides that script and whose build creates `dist/`. Use paths and commands that match the actual project.

## 2. Configure a base directory

For a site stored in a subdirectory, use a base directory if appropriate:

```toml
[build]
  base = "website"
  command = "npm run build"
  publish = "dist"
```

Paths are interpreted relative to the project's configured context. In monorepos, shared dependencies and lockfiles may require a different strategy; test the build rather than assuming this simple example covers every workspace.

## 3. Context-specific settings

You can define different settings for production, deploy previews, or a named branch:

```toml
[context.production]
  command = "npm run build"

[context.deploy-preview]
  command = "npm run build:preview"

[context.staging]
  command = "npm run build:staging"
```

Each command must exist in the project and should produce compatible output. Avoid using context-specific configuration to hide undocumented behavior. A named branch context applies to that branch's deploy; verify the context syntax and precedence in the current docs.

## 4. Configure redirects and functions

Netlify TOML can also describe redirects, headers, and a functions directory. Example function directory:

```toml
[functions]
  directory = "netlify/functions"
```

Keep function source outside the publish directory so raw source files are not accidentally served as static content. Redirect and header examples appear in their dedicated chapters.

## 5. Environment values and secrets

TOML can contain non-secret configuration, but committed configuration is visible to repository readers. Store sensitive values in Netlify's environment variable settings or another protected secret store. Do not write production tokens, passwords, or private keys into `netlify.toml`.

Environment variable scope and context matter: a variable intended for a Function at runtime must be available in that runtime scope; a build-only variable may not be available in browser code after build. Never inject a secret into published JavaScript.

## 6. Validate changes

After editing `netlify.toml`:

1. Check TOML syntax and spelling.
2. Confirm the file is in the expected location.
3. Run the build locally or with Netlify CLI.
4. Inspect the deploy log to see which settings were applied.
5. Review the diff to ensure no secrets were added.

## Exercises

### Exercise 1: Identify the output directory

What does `publish = "dist"` mean?

**Answer:** Netlify should serve the finished files in the `dist` directory, relative to the configured base context, assuming that is where the project writes them.

### Exercise 2: Add a secret

Should you add `API_TOKEN = "real-token"` to a committed TOML file?

**Answer:** No. Store the secret in protected environment configuration and make it available only to the server-side scope that needs it.

### Exercise 3: Context mismatch

Your `staging` build uses `npm run build:staging`, but that script is missing. What should you do?

**Answer:** Add and test the intended script or change the context command to a valid project script; then rerun the build and verify output.

## Challenges

### Challenge 1: Configure a Vite sample

Write a basic TOML config for a Vite project whose build script is `npm run build` and output is `dist`.

**Answer:**

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

### Challenge 2: Configure deploy previews

Create a separate build command for previews that runs `npm run build:preview`. Explain one thing to test.

**Answer:**

```toml
[context.deploy-preview]
  command = "npm run build:preview"
```

Verify the script exists and creates the same expected publish directory; then inspect a deploy preview's logs and URL.

## Key takeaways

- `netlify.toml` keeps build settings and deploy rules reviewable in Git.
- Base, command, and publish paths must match the real project.
- Context-specific commands must exist and be tested.
- Keep secrets out of committed TOML and browser bundles.
- Use the current Netlify docs for precedence and supported keys.

## Further reading

- [Netlify file-based configuration](https://docs.netlify.com/build/configure-builds/file-based-configuration/)
- [Build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
