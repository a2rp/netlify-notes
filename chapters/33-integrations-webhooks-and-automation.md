# Chapter 33: Integrations, Webhooks, and Automation

An integration connects Netlify to another service. A webhook is an HTTP message sent when an event happens. Automation can reduce repetitive work, but every automated connection needs clear permissions, safe credentials, failure handling, and monitoring.

## 1. Common integration patterns

- A Git provider sends a push or pull request event that starts a deploy.
- A CMS calls a Netlify build hook after publishing content.
- Netlify sends a deploy notification to chat or a monitoring service.
- A Netlify Function subscribes to a platform event such as deploy success.
- An external workflow calls the Netlify API to perform an authorized action.

Choose the simplest pattern that supports the needed event and security model.

## 2. Webhook vocabulary

A webhook sender sends an HTTP request to a receiver. The request commonly includes an event type and JSON payload. A receiver validates the message, processes it, and returns an HTTP status.

```text
CMS -- POST /build-hook --> Netlify build
```

For application-owned webhooks, never trust the payload just because it came to a URL that is difficult to guess. Use the provider's signature verification, secret, or authenticated delivery mechanism. Make processing idempotent so a retried event does not duplicate an order, email, or record.

## 3. Trigger a build hook from a CMS

Create a build hook in the Netlify project's build settings and copy its unique URL into the CMS's server-side secret settings. When publishing, the CMS sends a POST request:

```bash
curl -X POST -d '{}' "https://api.netlify.com/build_hooks/REPLACE_WITH_PRIVATE_HOOK_ID"
```

Do not put this URL into public JavaScript or a public repository. Anyone with the URL may be able to trigger builds. Rotate/delete it if exposed. Hooks require builds to be active.

A payload can be passed to the hook and made available to build code through `INCOMING_HOOK_BODY`. Treat it as untrusted input; parse and validate it before using it in shell commands or file paths.

## 4. Subscribe to Netlify platform events

Netlify Functions can subscribe to project events. The modern typed style exports an object containing named event handlers. For example, a successful deploy handler can log non-sensitive metadata:

```ts
import type { DeploySucceededEvent } from "@netlify/functions";

export default {
  deploySucceeded(event: DeploySucceededEvent) {
    console.log("deploy_succeeded", {
      deployId: event.deploy.id,
      siteName: event.site.name,
      branch: event.deploy.branch,
    });
  },
};
```

The event handler receives a typed payload and returns `void` or a promise. Netlify signs platform event payloads and verifies them before invocation. Check the current event reference for available events and payload fields.

## 5. Send a notification safely

A deploy event can notify a chat service or monitoring API. Keep the destination URL or token in a server-side environment variable. Handle non-success responses:

```js
async function notifyDeployment(event) {
  const webhookUrl = process.env.CHAT_WEBHOOK_URL;
  if (!webhookUrl) {
    console.warn("Chat notification is not configured");
    return;
  }

  const response = await fetch(webhookUrl, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      text: `Deploy ${event.deploy.id} succeeded for ${event.site.name}`,
    }),
  });

  if (!response.ok) {
    throw new Error(`Notification service returned ${response.status}`);
  }
}
```

This helper shows the pattern, not a complete event handler. Use the destination platform's required payload format, timeout/retry policy, and rate limits.

## 6. Outgoing webhooks and the Netlify API

Netlify supports notifications, API operations, and webhooks for certain events. A public integration intended for other Netlify users should use the correct OAuth2 flow rather than asking users to paste a personal token into an untrusted service. Keep API tokens scoped and rotate them when team membership changes or exposure is suspected.

For an outgoing webhook receiver:

1. Verify the provider's signature against the raw request body when required.
2. Check timestamp/replay protections supported by the provider.
3. Validate event type and payload shape.
4. Deduplicate by event ID.
5. Process quickly or enqueue durable work.
6. Return the status code the provider expects and monitor retries.

Do not invent signature verification. Follow the provider's official algorithm and test it with known examples.

## 7. Retries and idempotency

Webhook senders may retry after a timeout even if your service completed the work. Design a handler so the same event can be safely received more than once. A database unique constraint on provider event ID is a common way to deduplicate.

Example concept:

```text
if event_id has already been processed:
    return success without repeating side effects
else:
    record event_id and process the event
```

For critical work, use a durable queue or database state. A function timeout or process restart should not silently lose a task.

## 8. Build plugins versus automation APIs

Use a Build Plugin to run code within the build lifecycle. Use a build hook to trigger a build. Use the Netlify API for broader management actions that need authenticated API access. Use an event-triggered Function when a supported Netlify platform event should invoke your code.

## 9. Troubleshooting integration failures

- **No build started:** confirm the hook is active, build status is active, and the caller sent POST.
- **Wrong branch:** check selected branch and URL query parameters.
- **Webhook rejected:** verify signature using the exact raw body, timestamp, and correct secret.
- **Duplicate side effect:** add idempotency using a stable event ID.
- **Secret missing:** check scope and deploy context without printing its value.
- **Automation timed out:** move long work to durable background processing and return promptly.
- **Notification service error:** capture status and request ID; do not log authorization headers.

## Exercises

### Exercise 1: Choose a trigger

A CMS publish should rebuild a static site. What is a simple integration mechanism?

**Answer:** A Netlify build hook called by the CMS after publishing.

### Exercise 2: Protect credentials

Where should a chat webhook URL be stored?

**Answer:** In a server-side secret store or scoped environment variable, not in client code or Git.

### Exercise 3: Duplicate deliveries

A payment webhook arrives twice. What design prevents charging the customer twice?

**Answer:** Verify the event and use an idempotency key/event ID with durable state so repeated delivery does not repeat the charge.

### Exercise 4: Payload trust

Why validate `INCOMING_HOOK_BODY` before using it in a build command?

**Answer:** It is external input and could contain malformed or malicious strings. Validate types/allowed values and avoid constructing shell commands from untrusted content.

## Challenges

### Challenge 1: Design an event flow

Draw or describe a CMS publish-to-deploy flow with failure visibility.

**Answer:** CMS publishes content, sends authenticated POST to the private build hook, Netlify starts the build, a plugin validates content, and deploy notifications report success/failure. The CMS or monitoring system records hook response and deploy result; credentials remain secret.

### Challenge 2: Make processing idempotent

Write pseudocode for a webhook that processes `event.id` only once.

**Answer:** Verify signature; start a database transaction; insert `event.id` into a table with a unique constraint; if conflict, return success; otherwise apply the side effect and commit. On failure, roll back and let the provider retry.

## Key takeaways

- Build hooks trigger deploys; event Functions react to Netlify events; the API performs authenticated management actions.
- Keep webhook URLs and API tokens private and scoped.
- Verify signatures and validate all external payloads.
- Expect retries and design idempotent processing.
- Monitor both the trigger and the resulting deploy/action.

## Official references

- [Build hooks](https://docs.netlify.com/build/configure-builds/build-hooks/)
- [Trigger Functions on events](https://docs.netlify.com/build/functions/trigger-on-events/)
- [Netlify API guide](https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/)
- [Deploy notifications](https://docs.netlify.com/deploy/deploy-notifications/)
- [Monitor project activity](https://docs.netlify.com/manage/projects/monitor-project-activity/)
