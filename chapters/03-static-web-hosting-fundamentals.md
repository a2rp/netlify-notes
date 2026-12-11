# Chapter 3: Static Web Hosting Fundamentals

A static website is made from files that can be served directly, such as HTML, CSS, JavaScript, images, fonts, and documents. “Static” describes how the files are delivered; a static site can still include interactive browser code and call remote APIs. Netlify distributes published files through its hosting network and can add dynamic features through server-side products.

## 1. A small website

```text
my-site/
├── index.html
├── styles.css
└── images/
    └── logo.svg
```

The `index.html` file is commonly the entry page. Relative asset links must match the published paths:

```html
<link rel="stylesheet" href="/styles.css">
<img src="/images/logo.svg" alt="Site logo">
```

If the files are published at the site root, these paths resolve from that root. A path that works from a local subdirectory may behave differently after deployment, so test the deployed URL.

## 2. Source folder and publish folder

In a plain site, the repository folder itself may contain ready-to-publish files. In a framework project, source files are transformed during a build and emitted into an output directory. Netlify should publish the finished output, not necessarily the repository root.

Example:

```text
repository: src/, package.json, index.html
build output: dist/
publish directory: dist
```

Publishing the wrong folder can show a file listing, a blank page, or a 404. Confirm that the publish directory contains the generated `index.html` and referenced assets after a local build.

## 3. Static does not mean private

Anything in a public site's published files can be downloaded by visitors. Do not put `.env` files, source maps with sensitive source, API secrets, private data exports, or development credentials in the publish directory. A hidden link is not access control.

## 4. Browser interactivity and APIs

JavaScript in the browser can handle interactions such as menus or form validation. If it needs private credentials or privileged operations, call a server-side endpoint rather than embedding secrets in the browser bundle. Netlify Functions or another trusted backend can provide that boundary.

## 5. Test locally and after deploy

Open the site locally, then test the deployed version. Check links, asset paths, mobile widths, browser console errors, and page refreshes on nested routes. Framework routing may need a redirect/rewrite rule for single-page applications; later chapters cover this.

## Exercises

### Exercise 1: Choose the publish folder

A build creates `dist/index.html` and `dist/assets/app.js`. Which folder should be published?

**Answer:** `dist/`, because it contains the final output and its assets.

### Exercise 2: Protect a secret

Can you safely store a private API token in `public/config.js` because the file name is not obvious?

**Answer:** No. Every published file is accessible to visitors. Use a server-side secret and a backend function for privileged requests.

### Exercise 3: Diagnose a broken image

The HTML refers to `/images/logo.svg`, but the deployed page shows a broken image. Name two checks.

**Answer:** Confirm `images/logo.svg` exists in the publish directory with the same capitalization and verify the base path/deployment path. Also inspect the browser network panel for the requested URL and response status.

## Challenges

### Challenge 1: Create a minimal publishable site

Create `index.html` and `styles.css`, then identify the directory that should be published.

**One possible answer:** Put both files at the root and publish the root directory. Include a heading, a paragraph, responsive viewport metadata, and a linked stylesheet. Verify the output directory contains both files.

### Challenge 2: Make a deployment checklist

List five checks before making a site public.

**Answer:** Inspect published files for secrets/private data; verify the right publish directory; test links and assets; check mobile and keyboard accessibility; confirm domain/visibility and environment-specific configuration.

## Key takeaways

- Static sites consist of deployable files; browser JavaScript can still be interactive.
- Publish the finished build output, not automatically the project root.
- Public files are readable by visitors, so never publish credentials.
- Browser code cannot safely hold privileged secrets.
- Test asset paths and routes on the deployed site.

## Further reading

- [Netlify build configuration overview](https://docs.netlify.com/build/configure-builds/overview/)
- [Netlify deploy overview](https://docs.netlify.com/deploy/deploy-overview/)
