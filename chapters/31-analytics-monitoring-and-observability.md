# Chapter 31: Analytics, Monitoring, and Observability

Analytics helps answer what visitors do. Monitoring helps answer whether the site is healthy. Observability connects logs, metrics, and request details so a team can understand what happened when something is slow or broken.

## 1. Know what you are measuring

- **Traffic:** requests, page views, referrers, and broad usage trends.
- **Performance:** response time, asset delivery, cache behavior, and function duration.
- **Reliability:** successful requests, error rates, and availability.
- **Product behavior:** actions users take, such as signing up or completing a task.
- **Build health:** build duration, failure frequency, and deploy outcomes.

Choose a measurement that answers a real question. A large dashboard with no action plan is not useful monitoring.

## 2. Netlify Web Analytics

Netlify Web Analytics provides site visitor activity metrics through the Netlify dashboard. Availability and billing depend on current plan features. Enable it from the project's Analytics & metrics area and review the current analytics docs for the data collected and privacy behavior.

Third-party analytics tools may use browser scripts and cookies. Consider consent requirements, data minimization, and the privacy choices offered to visitors. Server-side traffic analytics and browser behavior analytics answer different questions.

## 3. Logs: add useful context

Functions can write diagnostic messages with `console` methods:

```js
export default async (request) => {
  const requestId = crypto.randomUUID();
  console.info("request_started", {
    requestId,
    method: request.method,
    path: new URL(request.url).pathname,
  });

  return Response.json({ ok: true, requestId });
};
```

Log a request ID, safe operation name, and result. Avoid logging passwords, tokens, full payment data, sensitive query values, or unnecessary personal information. Structured logs are easier to search than long informal paragraphs.

## 4. Read Function logs

Netlify provides logs for Functions and Edge Functions in the UI. The CLI can show recent logs or follow new ones:

```bash
netlify logs --function hello --since 1h
netlify logs --follow
netlify logs --since 24h --level error
```

Check the installed CLI's help and current docs for supported filters. Log retention is limited and differs by plan; export or drain logs if the application requires a longer retention period.

## 5. Metrics and percentiles

Useful function metrics include invocation count, error rate, and duration. Percentiles help explain tail latency:

- **p50:** half of requests completed within this time.
- **p95:** 95% completed within this time; the slowest 5% took longer.
- **p99:** 99% completed within this time; useful for detecting rare slow requests.

An average can hide a small group of very slow requests. Compare a metric before and after a deploy, and filter by function, branch, or time window when available. Metric availability and retention can vary by plan and newer Observability features.

## 6. Connect an error to a deploy

When the error rate rises:

1. Note the time range and affected route/function.
2. Compare the change with deploy markers or recent commits.
3. Open the function logs for the same time window.
4. Check external service latency, status codes, and environment configuration.
5. Reproduce the issue with the relevant deploy or preview URL.
6. Roll back if the production impact is severe, then fix the source.

Correlation does not prove a deploy caused an issue, but it is a useful place to investigate.

## 7. Log drains

Log Drains can send traffic, function, edge function, or deploy logs to an external monitoring service. This is useful for centralized search, alerting, longer retention, and cross-project dashboards. It may be plan-limited. Review the log types, endpoint credentials, format, and privacy filtering before enabling a drain.

Treat the receiving endpoint and its API key as secrets. Limit access and retention to what the team actually needs.

## 8. Alerts and actionable thresholds

An alert should point to a response. Examples:

- Notify when production 5xx rate stays above a threshold for several minutes.
- Notify when a scheduled workflow stops producing its expected report.
- Notify when a build fails on the production branch.

Set thresholds to avoid noise. Include the project, time window, affected route, and a runbook link. Test alert delivery before relying on it.

## 9. Privacy and sampling

Traffic logs may include IP addresses, user agents, URLs, and other request metadata. Reduce personal data when it is not needed, redact sensitive values in application logs, and set appropriate retention. For events analytics, collect only events that support a clear product or reliability question.

## Exercises

### Exercise 1: Choose a metric

Visitors say a page feels slow. Which should you inspect first: function duration, image size, or both?

**Answer:** Both may be relevant. Check page performance and network assets; inspect function duration if a dynamic request is on the critical path.

### Exercise 2: Read p95

What does a p95 duration of 900 ms mean?

**Answer:** About 95% of measured requests completed within 900 ms; the remaining 5% took longer in the measured sample/window.

### Exercise 3: Safe logs

Should a function log the full `Authorization` header to help debug a 401?

**Answer:** No. Log that the token was missing/invalid and include a request ID, but never log the credential itself.

### Exercise 4: Deploy correlation

An error spike begins shortly after a release. What evidence should you gather before deciding to roll back?

**Answer:** Compare affected functions/statuses, logs, request paths, external service status, and the release changes. Roll back promptly if impact is severe, but preserve diagnostic context.

## Challenges

### Challenge 1: Design a useful log entry

List fields for a safe failed checkout log.

**Answer:** Event name, request/correlation ID, deploy or version identifier if available, non-sensitive order ID, result/status code, and duration. Do not log card details, passwords, tokens, or full personal profiles.

### Challenge 2: Create an incident metric pair

Pick one leading indicator and one user-impact metric for an API.

**One answer:** Leading indicator: p95 function duration or dependency latency. User impact: request error rate or successful checkout rate. Pair them to distinguish degradation from actual failures.

## Key takeaways

- Decide what question your analytics or monitoring should answer.
- Use logs for details and metrics for trends, rates, and duration.
- Percentiles reveal slow tails that averages can hide.
- Correlate failures with deploys, logs, and dependencies.
- Protect log data and verify plan-specific retention and observability features.

## Official references

- [Monitoring overview](https://docs.netlify.com/manage/monitoring/overview/)
- [Function logs](https://docs.netlify.com/build/functions/logs/)
- [Function metrics](https://docs.netlify.com/manage/monitoring/function-metrics/)
- [Log Drains](https://docs.netlify.com/manage/monitoring/log-drains/)
- [Web Analytics](https://docs.netlify.com/manage/monitoring/web-analytics/overview/)
