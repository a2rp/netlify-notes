# Chapter 30: Image CDN and Media Optimization

Large images are a common reason a page feels slow. Netlify Image CDN can resize and convert images on demand, then cache the transformed result. Framework integrations may use it automatically; plain sites can request transformations directly.

## 1. Start with good source images

Optimization begins before the CDN:

- Use a source image large enough for the largest intended display, but avoid uploading an enormous original when a smaller source is sufficient.
- Choose the right source format and crop.
- Add useful `alt` text for meaningful images; decorative images can use empty alt text.
- Set explicit `width` and `height` so the browser can reserve layout space.
- Lazy-load below-the-fold images, but do not lazy-load the main hero image by default.

## 2. Transform a local image

The Image CDN endpoint is `/.netlify/images`. Use the `url` query parameter for the source image and parameters such as `w`, `h`, `fit`, `position`, `fm`, and `q` for the output.

Example: resize a local `/images/city.jpg` to 640 pixels wide and request WebP:

```text
/.netlify/images?url=/images/city.jpg&w=640&fm=webp&q=80
```

In HTML:

```html
<img
  src="/.netlify/images?url=/images/city.jpg&w=640&fm=webp&q=80"
  alt="Buildings along a city street at sunset"
  width="640"
  height="427"
  loading="lazy"
>
```

`q` supports integer values from 1 to 100 for lossy formats; higher quality may mean larger files. The default documented quality is 75. Compare the result visually rather than choosing the largest number automatically.

## 3. Fit and crop

For a thumbnail that fills a square, crop with `fit=cover`:

```text
/.netlify/images?url=/images/city.jpg&w=320&h=320&fit=cover&position=center
```

`position` can choose a crop focus such as `top`, `bottom`, `left`, `right`, or `center`. If you omit a crop mode, check the endpoint's current behavior for the dimensions you request. Avoid stretching a portrait into a landscape; crop or preserve aspect ratio instead.

## 4. Responsive image widths

Different screens need different image widths. Use `srcset` and `sizes` to let the browser choose a suitable variant:

```html
<img
  src="/.netlify/images?url=/images/mountains.jpg&w=800&fm=webp"
  srcset="
    /.netlify/images?url=/images/mountains.jpg&w=400&fm=webp 400w,
    /.netlify/images?url=/images/mountains.jpg&w=800&fm=webp 800w,
    /.netlify/images?url=/images/mountains.jpg&w=1200&fm=webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 800px"
  alt="Snow-covered mountains under a clear sky"
  width="1200"
  height="800"
>
```

When using `srcset`, ensure your `src` is a valid fallback. Test on a narrow mobile viewport and a wide display.

## 5. Content negotiation and formats

If no output format is specified, Image CDN can inspect the browser's `Accept` header and serve a supported efficient format such as WebP or AVIF. You can explicitly choose a format with `fm`, for example `fm=avif`. Confirm browser support and use a valid fallback strategy if you serve formats outside the CDN's automatic negotiation.

For remote source images, allowlist the expected hosts in `netlify.toml`:

```toml
[images]
  remote_images = ["https://images.example.com/.*"]
```

Remote source images need to be publicly accessible. Do not add a broad allowlist for arbitrary user-controlled hosts; it can create security and reliability risks.

## 6. Hero images and loading priority

The largest above-the-fold image often affects Largest Contentful Paint. Give the hero an appropriate source width, dimensions, and high priority:

```html
<img
  src="/.netlify/images?url=/images/hero.jpg&w=1400&fm=avif&q=80"
  alt="A quiet coastline at dawn"
  width="1400"
  height="800"
  fetchpriority="high"
>
```

Use `loading="lazy"` for offscreen content, not the primary image the visitor needs immediately. Avoid setting high priority on many images at once.

## 7. Framework integrations

Some frameworks use Netlify Image CDN through their built-in image components or adapters. For example, use the framework's documented image component rather than manually constructing URLs if the adapter provides optimization, responsive sizing, and allowed remote-source configuration.

Check the current framework support table. Integration behavior and prerequisites can change between framework and adapter versions.

## 8. Caching and image changes

Transformed images are cached based on their source and transformation parameters. Netlify's Image CDN respects deploy changes for relative source images by rerunning transformations when needed. If a remote source changes in place, review source caching headers and revalidation behavior. Avoid reusing a URL for different content without a deliberate cache strategy.

Image transformation URLs should be constructed from trusted sources. Validate remote URLs and avoid letting user input choose arbitrary hosts.

## Exercises

### Exercise 1: Resize URL

Write a URL to transform `/photos/park.jpg` to 500 pixels wide in WebP.

**Answer:** `/.netlify/images?url=/photos/park.jpg&w=500&fm=webp`.

### Exercise 2: Crop behavior

You need square product cards and the product should fill the frame. Which fit mode should you try?

**Answer:** `fit=cover`, with a suitable `position` if the subject needs a particular crop focus.

### Exercise 3: Hero loading

Should the main above-the-fold hero image usually use `loading="lazy"`?

**Answer:** Usually no. It may be the page's primary content and should load promptly; use appropriate sizing and consider `fetchpriority="high"`.

### Exercise 4: Remote source safety

Why should you restrict `remote_images` domains?

**Answer:** It limits which hosts Netlify fetches from and reduces abuse, unexpected external dependencies, and arbitrary URL-fetch risk.

## Challenges

### Challenge 1: Add a responsive thumbnail

Write `srcset` variants for widths 320, 640, and 960 for `/images/team.jpg` in WebP.

**Answer:**

```html
srcset="
  /.netlify/images?url=/images/team.jpg&w=320&fm=webp 320w,
  /.netlify/images?url=/images/team.jpg&w=640&fm=webp 640w,
  /.netlify/images?url=/images/team.jpg&w=960&fm=webp 960w
"
```

### Challenge 2: Improve a gallery

List four changes that can reduce image-related page cost without hurting accessibility.

**Answer:** Serve appropriately sized responsive variants, use modern formats where supported, lazy-load offscreen images, and set explicit dimensions to prevent layout shifts. Keep descriptive alt text for meaningful images.

## Key takeaways

- Image CDN transforms images on demand using a URL and parameters.
- Use responsive widths, sensible crops, modern formats, and reasonable quality.
- Prioritize hero media and lazy-load offscreen images.
- Restrict remote source domains and account for caching behavior.
- Use framework integrations when they already provide correct image handling.

## Official references

- [Netlify Image CDN overview](https://docs.netlify.com/build/image-cdn/overview/)
- [Framework image support](https://docs.netlify.com/build/frameworks/overview/)
- [Caching overview](https://docs.netlify.com/build/caching/caching-overview/)
