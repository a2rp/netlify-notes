# Chapter 14: Frameworks, Static Generators, and Adapters

Netlify can deploy plain HTML sites and projects built with many web frameworks. Framework auto-detection may suggest a build command and output directory. These defaults are useful, but the actual project files and current framework guide are authoritative. Framework support, adapter behavior, and build output can change as frameworks release new versions.

## 1. Static site generation

A static site generator turns source content and templates into HTML files during the build. The result can be hosted as static files. Common examples include documentation sites, blogs, and marketing pages.

The workflow is:

```text
content + templates -> build command -> HTML/assets -> publish directory
```

Identify the generator's build command and output directory. For example, a project may run `npm run build` and output `dist/`, while another may output `public/` or `_site/`. Confirm by building locally.

## 2. Client-rendered applications

Single-page applications load an HTML shell and JavaScript bundle, then the browser renders routes. Directly refreshing a nested route such as `/settings` may request a file that does not exist. Configure the framework's supported fallback or a Netlify rewrite when needed. Do not apply a broad rewrite without understanding its effect on APIs and existing files.

## 3. Server-side rendering and adapters

Full-stack frameworks can render some routes on the server, use server actions, or provide API handlers. Netlify uses framework integrations/adapters to map supported framework behavior onto platform capabilities such as Functions, Edge Functions, or other runtime primitives. This is different from publishing only a static output folder.

Before deploying an SSR project, check its current Netlify framework guide for supported features, required adapter setup, build settings, runtime constraints, and known limitations. Avoid copying an old setup tutorial for a newer framework version.

## 4. Check auto-detected settings

When Netlify detects a framework, verify:

- base directory and workspace layout;
- build command and package manager;
- publish directory or adapter output;
- environment-variable prefixes and whether values are public;
- routes that run as static files versus server-side handlers.

Only output inside the configured publish directory is ordinarily deployed as static assets; server-side frameworks may generate additional deploy artifacts through their adapter.

## 5. Framework troubleshooting

- **Build succeeds but page is blank:** inspect browser console and asset paths.
- **Nested URL returns 404:** check framework routing and SPA fallback.
- **Server route is missing:** verify adapter and dependency configuration.
- **Variables are undefined:** check framework-specific public prefixes and deploy context.
- **Works locally only:** compare Node version, build command, base path, and framework adapter versions.

## Exercises

### Exercise 1: Identify site type

Your build generates complete HTML pages for every route. Is this likely static generation or server-side rendering on each request?

**Answer:** Static generation, although a site can combine static routes with server-rendered routes.

### Exercise 2: Route refresh

Client-side navigation to `/about` works, but browser refresh returns 404. What should you investigate?

**Answer:** The framework's route fallback or Netlify rewrite configuration for a single-page app. Also verify that `/about` is intentionally client-routed.

### Exercise 3: Framework adapter

Why should you read a current framework-specific Netlify guide instead of copying an old tutorial?

**Answer:** Build outputs, adapter requirements, runtime behavior, and supported framework versions change. Old setup instructions can produce incompatible or insecure deployments.

## Challenges

### Challenge 1: Trace a framework build

For your project, write the build command, package manager, output location, and whether routes are static or server-rendered.

**Answer:** Values depend on the project. Verify them from `package.json`/build files, a local production build, and the framework's current Netlify guide.

### Challenge 2: Test a server-rendered route

Deploy a supported SSR sample to a deploy preview. Test a server-rendered page, an API route if present, and a static asset; inspect the deploy logs for adapter output.

**Answer:** A correct result has the expected response for each route and no missing adapter/runtime errors. The exact routes depend on the sample framework.

## Key takeaways

- Netlify hosts plain files and supports many framework workflows.
- Auto-detected build settings are suggestions to verify.
- Static generation, client rendering, and SSR have different deployment needs.
- Framework adapters connect server-side framework features to Netlify runtimes.
- Check current framework-specific documentation for version-sensitive details.

## Further reading

- [Netlify framework setup](https://docs.netlify.com/start/framework-setup/)
- [Framework build settings overview](https://docs.netlify.com/build/frameworks/overview/)
- [Netlify Frameworks API](https://docs.netlify.com/build/frameworks/frameworks-api/)
