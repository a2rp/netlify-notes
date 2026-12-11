# Chapter 24: Netlify Blobs and File Storage

Netlify Blobs stores files and other unstructured values for a Netlify site. You can use it for uploads, generated reports, small key/value records, and other data that does not need relational queries. It is a useful building block, but it is not automatically a replacement for every database or object-storage service.

## 1. What is a blob?

A blob is a value stored under a key. Think of a labeled shelf:

```text
store: profile-images
key: users/42/avatar.jpg
value: image bytes
```

The store is a namespace. Different stores can contain the same key with different values. A site can have site-wide stores and deploy-specific stores. Choose the scope based on how long data should live and who needs to read it.

## 2. Install the package and open a store

Install the current package in your project:

```bash
npm install @netlify/blobs
```

From a serverless function, open a store and save/read a value:

```js
import { getStore } from "@netlify/blobs";

export default async (request) => {
  const store = getStore("lesson-data");
  const url = new URL(request.url);
  const key = url.searchParams.get("key") ?? "welcome";

  if (request.method === "POST") {
    const value = await request.text();
    await store.set(key, value);
    return new Response("Saved", { status: 201 });
  }

  const value = await store.get(key);
  if (value === null) return new Response("Not found", { status: 404 });
  return new Response(value);
};
```

In a deployed function, site context and credentials are provided by Netlify. Keep the store access server-side. Never allow arbitrary user-provided keys to read sensitive blobs without authorization and validation.

## 3. Work with JSON values

Store JSON as text and ask the API to parse it when reading:

```js
const store = getStore("settings");

await store.set("site", JSON.stringify({ theme: "dark", version: 1 }));

const settings = await store.get("site", { type: "json" });
console.log(settings.theme); // "dark"
```

Validate the structure of JSON after parsing. Stored content may be old, incomplete, or written by another code version.

## 4. Store an uploaded file

An endpoint can receive a file body, but production upload routes need authentication, size checks, content validation, and abuse protection:

```js
import { getStore } from "@netlify/blobs";

export default async (request) => {
  if (request.method !== "POST") {
    return new Response("Use POST", { status: 405 });
  }

  const contentType = request.headers.get("content-type") ?? "";
  if (!contentType.startsWith("image/")) {
    return new Response("Only image uploads are accepted", { status: 415 });
  }

  const image = await request.blob();
  if (image.size > 2 * 1024 * 1024) {
    return new Response("Image must be 2 MB or smaller", { status: 413 });
  }

  // Example only: production code must authenticate and generate a safe unique key.
  const key = `uploads/${crypto.randomUUID()}`;
  const store = getStore("uploads");
  await store.set(key, image, { metadata: { contentType } });

  return Response.json({ key }, { status: 201 });
};
```

Checking a request's `Content-Type` is not enough to prove that the file really contains a safe image. Inspect file contents with suitable tooling and enforce authorization before saving user data.

## 5. Read, delete, and attach metadata

Common operations include:

```js
const store = getStore("uploads");

const text = await store.get("reports/today.json");
const bytes = await store.get("photos/a.jpg", { type: "arrayBuffer" });
await store.delete("temporary/old-item");
```

The API also supports blobs and streams as read formats. Metadata can be attached when writing:

```js
await store.set("reports/today.json", JSON.stringify({ count: 12 }), {
  metadata: { contentType: "application/json", createdBy: "nightly-report" },
});
```

Avoid putting private information in metadata if it is not needed. Treat metadata and keys as data that can be exposed by application mistakes.

## 6. Site-wide and deploy-specific storage

Use `getStore(name)` for site-wide data that should remain available across deploys. Use `getDeployStore(name)` when data should be scoped to a specific deploy, such as assets generated specifically for that version. Deploy-specific stores align with deploy lifecycle and rollback behavior; they are not the same as a permanent user database.

Build plugins and file-based uploads have restrictions around deploy-specific stores. Read the official guide before choosing which store API to use.

## 7. Consistency and concurrency

Blobs supports configurable consistency. The documented default is eventual consistency: writes become available globally, while updates and deletes may take time to propagate to all edge locations. Strong consistency is available for cases that need immediate read-after-write behavior, with different latency tradeoffs.

Do not assume Blobs provides relational transactions or automatic conflict resolution for concurrent writers. The API documentation describes conditional writes with ETags and options such as `onlyIfNew` and `onlyIfMatch`. Use those when a lost update would matter.

Example create-only write:

```js
const result = await store.set("jobs/job-123", JSON.stringify({ status: "queued" }), {
  onlyIfNew: true,
});
if (!result.modified) {
  // A value already existed; decide whether to reuse or reject the request.
}
```

## 8. Local testing and limits

Netlify Dev uses a sandboxed local store for development. It is not a window into production data. Test with sample values and never rely on a local test to have modified production blobs.

Store names and keys have format and length limits. Individual objects have size limits; the current docs list limits up to 5 GB per object, but that does not mean sending a multi-gigabyte upload through a function is practical. Consider direct-upload patterns and current payload/runtime limits for large files.

## 9. When to choose another data service

Use a relational or purpose-built database when you need joins, indexed queries, transactions across records, complex filtering, or strong concurrency controls. Use a dedicated object store or image service when you need specialized upload workflows, lifecycle policies, broad CDN transformations, or large-scale media delivery. Chapter 25 compares data choices.

## Exercises

### Exercise 1: Identify the parts

In `store.set("users/42/avatar.jpg", file)`, what is the key?

**Answer:** `users/42/avatar.jpg`.

### Exercise 2: Choose a store scope

A generated file should disappear with its deploy and rollback alongside deploy assets. Which store type should you investigate?

**Answer:** A deploy-specific store using `getDeployStore`, after checking the current lifecycle details.

### Exercise 3: Choose a data service

You need to find all customers with a balance below a value and join them with invoices. Is Blobs the natural first choice?

**Answer:** No. Those are relational queries; a database is a better fit.

### Exercise 4: Spot the upload issue

Why is trusting the uploaded filename and content-type header insufficient?

**Answer:** A client can lie about both. Validate bytes and content, enforce size limits, authenticate the user, and generate a safe storage key.

## Challenges

### Challenge 1: Write and read a note

Create a small function that stores request text under `notes/latest` on `POST` and returns it on `GET`.

**One solution:**

```js
import { getStore } from "@netlify/blobs";

export default async (request) => {
  const store = getStore("notes");
  if (request.method === "POST") {
    const note = (await request.text()).trim();
    if (!note) return new Response("Note cannot be empty", { status: 400 });
    await store.set("latest", note);
    return new Response("Saved", { status: 201 });
  }
  if (request.method === "GET") {
    const note = await store.get("latest");
    return note === null ? new Response("Not found", { status: 404 }) : new Response(note);
  }
  return new Response("Method not allowed", { status: 405 });
};
```

This teaching example omits auth and rate limiting; add them before accepting public user data.

### Challenge 2: Handle create-only writes

Change a write so it cannot silently replace an existing key.

**Answer:** Pass `{ onlyIfNew: true }` to `store.set` and inspect the returned `modified` value. If the key already exists, report a conflict or choose a new key.

## Key takeaways

- Blobs stores unstructured values under keys in named stores.
- Use it for simple files/key-value data, not as a universal relational database.
- Choose site-wide or deploy-specific lifecycle deliberately.
- Validate uploads and protect sensitive reads with authorization.
- Understand consistency, concurrency, local sandboxing, and object limits.

## Official references

- [Netlify Blobs overview and API](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)
- [Data and storage overview](https://docs.netlify.com/build/data-and-storage/overview/)
- [Functions overview](https://docs.netlify.com/build/functions/overview/)
