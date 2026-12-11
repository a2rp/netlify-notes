# Chapter 8: Deploy Contexts and Configuration Priority

A deploy context describes why and from which branch Netlify is building. Contexts help you use one repository for production and safe previews without accidentally pointing every build at live services. Netlify's exact UI and variable-scope controls evolve; verify current settings in the official deploy-context and environment-variable docs.

## 1. Common contexts

- **Production:** build associated with the configured production branch.
- **Deploy preview:** temporary preview associated with a pull/merge request.
- **Branch deploy:** deploy for a configured non-production branch.
- **Local development:** local work, often run with Netlify CLI.

Each context can have its own build settings or environment values. Not every branch automatically has a branch deploy enabled.

## 2. Use separate values deliberately

Suppose a site calls an API. Production may use the live API, while previews use a test API. Configure a non-secret `PUBLIC_API_BASE` separately for the contexts that need it. Keep private credentials separate and scope them only to server-side functions or builds that actually need them.

```toml
[context.production]
  command = "npm run build"

[context.deploy-preview]
  command = "npm run build:preview"
```

The scripts should exist and both must produce the configured publish output. For simple sites, the same build command can be used across contexts while context-specific variables change behavior.

## 3. Configuration sources

Settings may come from Netlify's project UI, `netlify.toml`, environment variables, build tooling, or framework defaults. When the same key appears in more than one place, precedence matters. File-based configuration can override some dashboard values; environment variable resolution has its own scope and context rules. Avoid duplicate definitions when possible and consult the current configuration reference for the exact precedence of a setting.

## 4. Test the intended context

When something differs between preview and production, check:

1. which branch and deploy context built the deploy;
2. whether the intended build command was used;
3. which variables were available, including scope and context;
4. whether the framework exposes a variable to browser code;
5. whether the latest commit is the one shown by the deploy.

Do not print secret values to logs to “check” them. Confirm only that a required variable exists, and redact outputs.

## 5. Preview safety

Deploy previews are useful but can still be publicly accessible depending on site configuration. Avoid placing real customer data or production-only credentials into a preview. Use test services and data where possible. Confirm access controls before sharing a preview URL.

## Exercises

### Exercise 1: Pick a context

A pull request needs a temporary URL for review. Which context is intended for it?

**Answer:** A deploy preview.

### Exercise 2: Avoid production writes

Why should preview builds use a test API/database when possible?

**Answer:** Reviewers can test changes without altering live customer data or causing production side effects.

### Exercise 3: Missing runtime key

A build succeeds, but a Function cannot read an expected variable. What should you inspect?

**Answer:** Check that the variable exists for the deploy context and includes the Functions/runtime scope, then redeploy if a value change requires a new deploy. Do not expose its value in logs.

## Challenges

### Challenge 1: Design contexts for a demo app

The app uses an API URL in production and a mock API for previews. State how to configure the values without committing secrets.

**Answer:** Set a context-specific non-secret API base URL in Netlify's environment configuration or supported context settings. Keep the production API key in a protected variable with the narrowest required scope; previews should use a mock service and no production credentials.

### Challenge 2: Diagnose a preview mismatch

A preview shows old content although the latest commit exists. Give an investigation sequence.

**Answer:** Confirm the preview's commit hash and branch, ensure the build completed, inspect its build log and publish directory, verify cache/build behavior, then trigger a new build only after identifying the mismatch. Check whether content is fetched from a stale external API.

## Key takeaways

- Production, deploy preview, branch deploy, and local development are distinct contexts.
- Context-specific settings should protect production data from preview work.
- UI, TOML, environment scope, and framework rules can interact.
- Verify the exact context and source commit before diagnosing differences.
- Never print secret values into deploy logs.

## Further reading

- [Netlify deploy contexts](https://docs.netlify.com/deploy/deploy-overview/)
- [Netlify environment variables](https://docs.netlify.com/build/environment-variables/overview/)
- [Netlify file-based configuration](https://docs.netlify.com/build/configure-builds/file-based-configuration/)
