# Chapter 26: Build Plugins and Build Hooks

Build plugins and build hooks both extend a build workflow, but they solve different problems. A plugin runs code at specific points during a Netlify build. A build hook is a private URL that an external service can call to request a new build.

## 1. What is a Build Plugin?

A Build Plugin is JavaScript or TypeScript code that responds to Netlify build lifecycle events. A plugin can validate files, generate content, modify supported configuration, or report useful build information.

Common lifecycle events include:

| Event | When it runs |
| --- | --- |
| `onPreBuild` | Before the site's build command |
| `onBuild` | After the build command and before Functions bundling |
| `onPostBuild` | After build tasks and bundling, before deploy |
| `onSuccess` | After a successful deploy |
| `onError` | When a build/deploy error occurs |
| `onEnd` | At the end, whether the build succeeded or failed |

Confirm lifecycle timing in the current docs before relying on generated output or trying to block a deploy.

## 2. Build a tiny local plugin

A plugin has a `manifest.yml` and a JavaScript or TypeScript entry point. For a local plugin, create:

```text
plugins/hello-plugin/
├── manifest.yml
└── index.js
```

`plugins/hello-plugin/manifest.yml`:

```yaml
name: hello-plugin
```

`plugins/hello-plugin/index.js`:

```js
export const onPreBuild = async () => {
  console.log("Hello from a local Netlify Build Plugin!");
};
```

Register it in `netlify.toml`:

```toml
[[plugins]]
  package = "./plugins/hello-plugin"
```

Run a local build or linked build workflow to verify the message appears. Plugin behavior depends on the event and Netlify build environment; do not assume a local command covers every hosted deploy event.

## 3. Fail a build with a clear reason

Plugins can validate a requirement and fail the build with a useful message:

```js
export const onPreBuild = async ({ utils }) => {
  const required = process.env.CONTENT_API_URL;
  if (!required) {
    utils.build.failBuild("Set CONTENT_API_URL for this deploy context.");
  }
};
```

Use `utils.build.failBuild` for an intentional validation failure, and include a next step. Avoid printing secret values. An unhandled exception can appear as a plugin error and be less helpful than a deliberate diagnostic.

## 4. Await asynchronous work

Plugin lifecycle handlers must wait for the asynchronous work they start. This is incorrect:

```js
export const onPreBuild = () => {
  saveReportAsync(); // Build may continue before this finishes.
};
```

Use `await`:

```js
export const onPreBuild = async () => {
  await saveReportAsync();
};
```

If the operation fails, catch the error when you can provide a better build message; otherwise allow the failure to be visible in the logs.

## 5. Install a published plugin

Plugins can be published as packages and installed using the Netlify UI or file-based configuration. Example:

```toml
[[plugins]]
  package = "netlify-plugin-example"

  [plugins.inputs]
    mode = "strict"
```

Inputs configure the plugin. Read its documentation before enabling it: plugins execute build-time code and may read environment variables or change files. Pin and review dependencies according to your project's supply-chain policy.

## 6. Build hooks

A build hook is a unique URL that triggers a new build when it receives an HTTP `POST`. Create and manage hooks in the project's build settings. Example:

```bash
curl -X POST -d '{}' "https://api.netlify.com/build_hooks/REPLACE_WITH_PRIVATE_HOOK_ID"
```

The URL is a credential: anyone who gets it may trigger builds. Keep it in the sending service's secret store; do not commit it to source or publish it in a frontend bundle.

Hooks can be useful when a headless CMS publishes new content, an external workflow requests a rebuild, or a scheduled automation triggers a deploy. Builds must be active for the hook to work.

Optional query parameters can select an existing branch, set a deploy title, or clear the build cache. A custom POST body can be exposed in the build as `INCOMING_HOOK_BODY`; validate that content before using it in scripts.

## 7. Plugin or build hook?

| Requirement | Use |
| --- | --- |
| Validate generated files before deploy | Build Plugin |
| Add a custom build lifecycle step | Build Plugin |
| Ask Netlify to build after a CMS event | Build hook |
| Run a one-off external integration without code in the build | Build hook |

They can be combined: a CMS calls a build hook, and the build runs a plugin that validates or transforms the resulting content.

## 8. Troubleshooting

- **Plugin not running:** verify it is registered in the correct base directory and has a valid manifest and entry point.
- **Async output missing:** await promises started by lifecycle handlers.
- **Build hook returns an error:** confirm builds are active, the URL is complete, and the branch exists and has been deployed before.
- **Wrong branch deployed:** check the hook's selected branch and query string.
- **Leaked hook URL:** delete/rotate the hook and update the caller.
- **Secrets unexpectedly visible:** minimize plugin logging and use environment-variable scopes carefully.

## Exercises

### Exercise 1: Match the tool

A CMS should trigger a new production build after publishing an article. Which feature fits?

**Answer:** A build hook, called using an HTTP POST after the CMS publish event.

### Exercise 2: Find the async bug

Why can `onPostBuild = () => uploadFiles()` be unreliable if `uploadFiles` returns a promise?

**Answer:** The handler does not wait for the promise, so the build lifecycle may continue before the upload completes. Make the handler `async` and `await uploadFiles()`.

### Exercise 3: Protect the hook

Should a hook URL be placed in public client-side JavaScript?

**Answer:** No. It can allow anyone to trigger builds. Store it server-side in the external service or automation secret store.

## Challenges

### Challenge 1: Add a content check

Fail a build if `content/index.md` does not exist.

**One solution:**

```js
import { existsSync } from "node:fs";

export const onPreBuild = async ({ utils }) => {
  if (!existsSync("content/index.md")) {
    utils.build.failBuild("Missing content/index.md. Add the homepage content and rebuild.");
  }
};
```

### Challenge 2: Sketch a CMS build integration

Describe the secure flow for triggering a deploy after a CMS publish.

**Answer:** The CMS sends a server-to-server POST to a private Netlify build-hook URL stored as a secret. Restrict who can edit the CMS integration, monitor deploy logs, and rotate the hook if it leaks. Do not expose the URL to visitors.

## Key takeaways

- Plugins run code at build lifecycle events; build hooks trigger builds through a private POST URL.
- Use lifecycle events for validation and build tasks; use hooks for external triggers.
- Await async work and provide actionable errors.
- Treat plugin dependencies and hook URLs as security-sensitive.

## Official references

- [Develop Build Plugins](https://docs.netlify.com/extend/develop-and-share/develop-build-plugins/)
- [Install and use Build Plugins](https://docs.netlify.com/extend/install-and-use/build-plugins/)
- [Build hooks](https://docs.netlify.com/build/configure-builds/build-hooks/)
- [Create deploys](https://docs.netlify.com/deploy/create-deploys/)
